# Optimistic vs Pessimistic Concurrency Control — Quick Reference

Core model: two writers touching the same row is not an edge case — it's routine. **OCC** pays the coordination cost only when a conflict actually happens (a wasted retry); **PCC** pays it on every write (a lock, held briefly). The variable that decides which wins is **contention**, not the data's importance. Details in [learning.md](learning.md).

## When to Use / When Not

| Use OCC when | Use PCC when |
| --- | --- |
| Low concurrent-writer count per row (most CRUD edits) | High, sustained concurrent writers on a specific row |
| Conflicts are rare — most reads never race a concurrent write | Conflicts would be frequent enough that OCC's retries pile up |
| You want no locks held across app logic / network calls | The critical section is short and purely local (no I/O inside it) |
| Read-heavy workload, occasional write | Write-heavy workload on one hot key |
| A version/CAS-friendly store (most SQL DBs, event stores) | You need a hard guarantee no conflicting write is ever *attempted* (e.g. selling the literal last seat) |

Neither is "more correct" — both prevent lost updates correctly when implemented right. The difference is *where* the cost surfaces: OCC → wasted work + retries; PCC → queueing + latency.

## The Mechanisms

| Mechanism | How | Cost model |
| --- | --- | --- |
| OCC (version/CAS) | Read version → compute → `UPDATE ... WHERE version = ?` → check rows_affected | Paid only on actual conflict (retry) |
| PCC (locking) | `SELECT ... FOR UPDATE` before read → work → commit releases lock | Paid on every write (brief wait, or queue under contention) |

## Conflict Token Choices (OCC)

| Token | Pros | Cons |
| --- | --- | --- |
| Integer version (incremented by DB) | Precise, no false negatives from clock skew | Requires a dedicated column |
| `updated_at` timestamp | Often already exists | Clock resolution/skew can hide simultaneous writes on different servers |
| Content hash / full-row compare | No dedicated column needed | Expensive to compute/compare; identical-content rewrite fools it |

Default: integer version column. It's the one with no clock-related failure mode.

## Isolation Level ≠ Concurrency Control

- Isolation level (`SERIALIZABLE`, etc.) governs what one transaction sees of another's uncommitted work — **within** a transaction's boundary.
- OCC/PCC prevent lost updates **across** two separate transactions (e.g. a `GET` then a later `POST`) — a gap no isolation level spans.
- A database can implement `SERIALIZABLE` itself via an optimistic mechanism internally; that's a different layer from application-level OCC.
- Rule: any read-then-later-write spanning more than one transaction needs explicit app-level concurrency control, regardless of isolation level.

## Rules of Thumb

- Default to OCC; reach for PCC only with a measured contention reason.
- Add a version column to anything editable through more than one code path — retrofitting it later is a migration.
- Bound OCC retries (small max attempts + short backoff) — unbounded retry on a hot row is a self-inflicted retry storm.
- Minimize the PCC critical section: never do network I/O while holding a lock.
- Enforce a canonical lock order (e.g. ascending PK) everywhere multi-row locks are taken, to prevent deadlocks.
- Catch deadlock errors and retry the whole transaction automatically — deadlock is recoverable, not fatal.
- Choose per *operation*, not per table — the same table can need OCC for most rows and PCC (or a redesign) for the few that go hot.
- A row that defeats both OCC and PCC under load is usually a sharding problem, not a locking problem — split the hot key.
- Prefer a DB-native lock over a distributed lock (Redis/etcd) when the resource is already in that DB — distributed locks add a network hop *inside* the critical section plus a new failure mode.

## Pitfalls → Mitigations

| Pitfall | Mitigation | Watch out for |
| --- | --- | --- |
| Unbounded OCC retries on a hot row | Bounded retries + backoff; per-key conflict-rate metric | A global low conflict rate can hide one row conflicting 80% of the time |
| Long-held PCC locks (I/O inside the critical section) | Do slow work outside the lock; statement/lock timeout | `queued ≈ arrival_rate × hold_time` — same arithmetic as circuit-breaker held slots |
| Assuming isolation level alone prevents lost updates | Explicit version check (or held lock) across the *whole* read-then-write cycle | `SERIALIZABLE` doesn't span two separate transactions |
| Deadlocks from inconsistent lock order | Canonical lock ordering (e.g. by ascending PK) everywhere | Rule must hold at *every* call site, not just the obvious ones |
| Choosing by "importance" instead of contention profile | Measure/estimate concurrent-writer count per operation | Important ≠ contended; the mismatch is rare and therefore easy to miss |

## Worked Numbers (flash-sale inventory, 500 req/s on one row)

```
OCC:  ~450 requests hit conflict+retry as stock nears zero near the end of the burst
      — correct, cheap per-retry, but worth metering in aggregate

PCC:  ~2ms critical section → theoretical max ~500/s on that one row
      — right at the edge; any slowdown in the critical section
        turns into unbounded queue growth for late arrivals

Genuinely hot single row → neither alone may be enough;
consider splitting the counter / a dedicated atomic-decrement primitive /
a serial reservation queue (the sharding-style answer).
```

## Test Checklist

- [ ] OCC: a test that forces two concurrent writers to actually race (not a mocked predicate) — assert loser retries, data ends correct
- [ ] PCC: a test that holds a lock deliberately and confirms a second transaction blocks or times out as designed
- [ ] Deadlock drill: two code paths locking the same two rows in opposite order, reproduced and then fixed by canonical ordering
- [ ] Load test both approaches on the same hot-row scenario; find the contention crossover point

## Key References

- Kung & Robinson, ["On Optimistic Methods for Concurrency Control"](https://dl.acm.org/doi/10.1145/319566.319567) (1981) — the original OCC paper.
- [PostgreSQL: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) — concrete `FOR UPDATE`/`FOR SHARE` semantics and deadlock detection.
- Kleppmann, *Designing Data-Intensive Applications*, ch. 7 — the isolation-level-vs-application-conflict distinction.
