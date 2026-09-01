# Optimistic vs Pessimistic Concurrency Control — Learning Notes

## Mental Model

**Two writers reading the same row and both writing back is not an edge case — it's the default outcome of concurrency, and left unhandled it silently loses one of the writes.** Concurrency control is the mechanism that decides what happens when that overlap occurs. There are exactly two philosophies, and the difference is *when* you pay the cost of coordination.

**Pessimistic concurrency control (PCC)** assumes conflict is likely and prevents it structurally: acquire a lock *before* touching the data, so no other writer can even begin a conflicting update until you release it. The cost is paid up front, by every writer, whether or not a conflict would have happened.

**Optimistic concurrency control (OCC)** assumes conflict is rare and detects it *after the fact*: read the data along with a version marker, do the work with no lock held, then at write time verify the version hasn't moved. If it has, someone else won — abort and retry. The cost is paid only when a conflict actually occurs, but it's paid as wasted work and a retry rather than a wait.

This is the same fork as `try_lock` versus compare-and-swap in [lock-free concurrency](../../performance-optimization/lock-free-concurrency/learning.md) — literally the same idea, one level up the stack, with a database row standing in for a memory word. Read them as one concept expressed at two granularities.

The variable that decides which one wins is **contention**, not size or importance of the data:

```
low contention  → OCC wins: locks are rarely needed, so paying for them is waste,
                   and most "conflicts" detected are actually zero — they never happen.
high contention → PCC wins: OCC's retries pile up as the same writers keep colliding,
                   burning work and CPU on read-modify-fail-retry loops that never
                   converge fast enough; a lock, held briefly, is cheaper than N retries.
```

Neither philosophy is "more correct" — both prevent lost updates when implemented properly. What they trade is **when contention becomes visible**: PCC turns it into *waiting* (queued behind a lock, visible as latency); OCC turns it into *wasted work and retries* (visible as retry-rate metrics and, if the retry budget is wrong, as failed requests). Choosing wrong doesn't produce incorrect data — it produces a system that's slow or wasteful in a way that gets worse exactly when load increases, which is the worst time to discover it.

A last piece of vocabulary worth fixing early: this doc is about **application-level concurrency control** — deciding when two *logical* operations conflict — which is a different (though related) question from a database's internal **[isolation level](#isolation-levels-the-database-internal-relative)** (READ COMMITTED, SERIALIZABLE, …). Isolation levels are what the database guarantees about what one transaction can *see* of another's uncommitted work; OCC/PCC are what your *application* does to prevent two committed transactions from clobbering each other's business-level intent. You can run serializable isolation and still lose an update if the application logic itself doesn't check a version — isolation protects reads within a transaction, not the read-then-later-write gap across two separate requests, which is where most real lost updates live.

## Core Concepts

### Optimistic concurrency control (version-based)

- **What it is:** Every row carries a version marker — an integer counter, a `updated_at` timestamp, or a content hash. A writer reads the row (version included), computes the new state, then issues an update predicated on the version being unchanged: `UPDATE t SET data = ?, version = version + 1 WHERE id = ? AND version = ?`. If the predicate matches zero rows, someone else committed first; the writer must re-read and retry (or give up).
- **Why it exists:** No lock is held between read and write, so readers never block writers and writers never block each other during the "thinking" part of the operation — only the atomic compare-and-swap at commit time contends, and that's microseconds. This is exactly the mechanism [event sourcing](../event-sourcing/learning.md) uses for `expected_version` on appends: the aggregate's version *is* the OCC token, and a version mismatch on append is the append rejected, not corrupted.
- **Example:** A product-edit form: user A and user B both open the same product (version 10). A saves first — `UPDATE ... WHERE id=42 AND version=10` matches, version becomes 11. B saves next — `UPDATE ... WHERE id=42 AND version=10` matches zero rows (it's 11 now). B's client is told "this was edited since you loaded it," which is both the correct behavior and the same shape as a merge conflict — a person, not the database, has to reconcile it.

### Pessimistic concurrency control (locking)

- **What it is:** Acquire an explicit lock before reading data you intend to modify, so no other transaction can acquire a conflicting lock until you release yours (commit or rollback). In SQL, `SELECT ... FOR UPDATE` takes a row-level exclusive lock; `SELECT ... FOR SHARE` takes a shared (read) lock that still blocks writers. Locks can also be taken outside the database — advisory locks, a distributed lock in Redis/etcd — when the critical section spans more than one statement or one system.
- **Why it exists:** Under high contention, OCC degenerates: many writers race for the same row, most of them fail the version check, and they all retry — often colliding again with the writers who are *also* retrying. A lock sidesteps this entirely by serializing access structurally: whoever gets the lock does its work with zero risk of a concurrent conflicting write, and everyone else queues rather than races.
- **Example:** A ticket-booking system selling the last seat: `SELECT * FROM seats WHERE id=7 FOR UPDATE` on the read means only one transaction can be mid-purchase for seat 7 at a time — the second buyer's `SELECT ... FOR UPDATE` simply blocks until the first commits or rolls back, then sees the updated (sold) state and fails cleanly, with zero risk of both transactions believing they got the seat.

### Conflict detection mechanisms (the OCC token)

- **What it is:** The specific thing compared to decide "did this change." Three common choices: a monotonic **version integer** (simplest, requires the writer to increment it), an **`updated_at` timestamp** (convenient if it already exists, but coarser — two writes within clock resolution are indistinguishable), and a **content hash / full-row comparison** (works without a dedicated column, but is more expensive to compute and compare and is fooled by a write that happens to reproduce the exact same content).
- **Why it exists:** The token is the entire correctness mechanism — everything else in OCC is bookkeeping around "does this value still match." Its granularity determines the false-conflict rate: a whole-row version rejects a write if *any* column changed, even one the writer never touched, while a column-level or field-level version (used in some CRDT-adjacent designs) would accept it. Whole-row versioning is the correct default because it's simple and safe, but it produces more false conflicts than strictly necessary.
- **Example:** A `version` column beats `updated_at` because clock resolution and clock skew across app servers can make two genuinely sequential writes appear simultaneous — a timestamp-based check can silently accept a lost update if both writes land in the same millisecond bucket on different servers. An integer version, incremented atomically by the database itself, has no such window.

### Lock granularity and duration

- **What it is:** How much data one lock covers (a row, a page, a table) and how long it's held (a single statement, the whole transaction, an entire user think-time). Row-level locks are the default target; table-level locks are a blunt instrument that serializes unrelated writers.
- **Why it exists:** Granularity and duration are the two knobs that determine PCC's real cost. Coarse granularity (locking a table to update one row) creates contention between transactions that don't actually conflict. Long duration (holding a lock across a network call, a user's think-time, or an unrelated computation) turns a brief structural wait into an outage-shaped queue, because every other writer for that row — or that table, if granularity is coarse too — piles up behind one slow holder.
- **Example:** `BEGIN; SELECT * FROM accounts WHERE id=1 FOR UPDATE; -- call a payment gateway here --; UPDATE accounts ...; COMMIT;` holds a row lock for the full duration of a network round-trip to a third party. If that gateway is slow, every other transaction touching account 1 queues behind a lock that's blocked on a system with no idea it's holding up a database. The fix is always to shrink the critical section: do the network call *before* acquiring the lock, hold the lock only for the local read-modify-write.

### Retry strategy for OCC failures

- **What it is:** What the application does when an OCC write is rejected — re-read the current state, decide whether the operation is still valid, reapply the change, and retry the conditional write, usually bounded by a retry count or budget.
- **Why it exists:** A version mismatch is not an error, it's expected, routine behavior under OCC — treating it as a hard failure defeats the entire point of the pattern, which is graceful handling of the common case. But *unbounded* retry is its own hazard: under sustained contention on one hot row, unlimited retries produce the same unbounded-work problem that ungoverned [retries elsewhere](../backpressure-and-rate-limiting/learning.md) produce — a retry storm concentrated on a single row instead of spread across a dependency.
- **Example:** Incrementing a view counter with OCC: read `version=5, count=1000`, compute `count=1001`, write predicated on `version=5`. If it fails, re-read (now `version=6, count=1001` — someone else's increment already landed), recompute `count=1002`, retry. A bounded retry loop (e.g. 3 attempts with a small backoff) converges quickly for a simple increment; for a hot counter under heavy write load, this is precisely the shape of workload where [PCC or a dedicated increment primitive](#design-decisions--trade-offs) wins instead.

### Isolation levels: the database-internal relative

- **What it is:** A database transaction's isolation level (READ COMMITTED, REPEATABLE READ, SERIALIZABLE, …) controls what one transaction can observe of another's concurrent, uncommitted work — dirty reads, non-repeatable reads, phantom reads. `SERIALIZABLE` in some databases (Postgres, CockroachDB) is itself implemented as an *optimistic* mechanism: transactions proceed without blocking and one is aborted at commit time if a serialization conflict is detected — the database doing, internally, exactly the read-then-verify-then-commit dance this doc describes at the application level.
- **Why it exists:** Isolation level answers "what can I see," concurrency control (OCC/PCC as described here) answers "how do I stop two callers from stepping on each other's write across a gap that spans more than one transaction" — e.g. a user reads a value, thinks about it for ten seconds, then writes: no isolation level protects that gap, because it isn't one transaction, it's two, with human time in between.
- **Example:** `SERIALIZABLE` prevents a lost update *within one transaction's boundary* (e.g. `read → compute → write` all inside `BEGIN...COMMIT`, where the database detects the conflict and aborts one transaction automatically). It does nothing for a web form that reads on `GET`, and writes on a later `POST` — those are two separate transactions, and only an application-level version check (OCC) or a held lock across the whole interaction (PCC, rarely viable for human think-time) closes that gap.

## Worked Example

An e-commerce flash sale: 500 requests/second all trying to decrement inventory on the same hot product (`stock = 50`), oversold if two requests both read `stock=1` and both decrement.

**Naive — no concurrency control:**

```sql
SELECT stock FROM products WHERE id = 42;        -- reads 1
-- application checks: stock > 0, proceeds
UPDATE products SET stock = stock - 1 WHERE id = 42;
```

Two requests both read `stock=1`, both pass the check, both decrement. Final stock: `-1` (or the UPDATE's own arithmetic silently produces a wrong-but-plausible number). This is the canonical lost update, and it's invisible in low-traffic testing — it only appears under real concurrent load, which is exactly why it survives into production undetected.

**OCC approach:**

```sql
SELECT stock, version FROM products WHERE id = 42;   -- stock=1, version=87
-- application checks: stock > 0
UPDATE products SET stock = stock - 1, version = version + 1
  WHERE id = 42 AND version = 87;
-- check rows_affected: 1 = success, 0 = conflict, retry from SELECT
```

```
t+0ms   req A reads stock=1, version=87
t+1ms   req B reads stock=1, version=87
t+3ms   req A writes: version=87 matches → stock=0, version=88.  SUCCESS
t+4ms   req B writes: version=87 no longer matches (it's 88)     CONFLICT
t+4ms   req B retries: re-reads stock=0, version=88 → check fails, "sold out"
```

Correct outcome, zero locks held, and B's failed attempt cost one wasted round-trip. Under flash-sale load (500 req/s against 50 units), roughly 450 requests will hit this conflict-and-retry path in the closing seconds as stock nears zero — each one cheap individually, but worth measuring in aggregate (see Pitfalls).

**PCC approach:**

```sql
BEGIN;
SELECT stock FROM products WHERE id = 42 FOR UPDATE;  -- blocks if locked; else acquires lock
-- application checks: stock > 0
UPDATE products SET stock = stock - 1 WHERE id = 42;
COMMIT;                                                 -- releases lock
```

```
t+0ms    req A: SELECT ... FOR UPDATE succeeds immediately, lock held
t+0.1ms  req B: SELECT ... FOR UPDATE blocks (A holds the lock)
t+2ms    req A: COMMIT, releases lock
t+2.1ms  req B: lock acquired, sees stock already decremented by A, proceeds correctly
```

Also correct, and no wasted work — every request that eventually runs does useful work exactly once. The cost instead shows up as **queueing latency**: with 500 req/s all serializing through one row's lock, and each critical section taking ~2ms, the theoretical max throughput on that single row is ~500/s (1/2ms) — right at the edge, meaning tail latency for late arrivals in the burst grows without bound if the critical section is even slightly slower than assumed. This is the PCC failure mode: it doesn't corrupt data, it queues, and under enough contention the queue depth becomes the outage.

**The actual lesson:** both are correct; the choice is about *where the cost surfaces*. At 500 req/s against one row, this is genuinely a hard case for either mechanism alone — many production systems handle exactly this scenario with neither approach directly, instead moving the hot counter out of the row entirely (a dedicated atomic-decrement primitive, or a reservation queue that processes serially by design) rather than fighting contention at the SQL layer. OCC and PCC are the right tools when contention is real but moderate; a genuinely hot single row is a sharding-style problem in miniature (see [Sharding & Hot Partitions](../sharding/learning.md)) and sometimes needs the same answer: split the counter, don't just lock or version it harder.

## Pitfalls in Depth

### Pitfall: Unbounded OCC retries becoming a self-inflicted retry storm

- **What goes wrong:** Under sustained write contention on one row, the naive retry loop (`while conflict: reread; recompute; rewrite`) runs indefinitely for some fraction of requests. As load rises, the *retry* traffic itself becomes a meaningful fraction of total load on that row, which increases the conflict rate further, which produces more retries — a positive feedback loop with the same shape as an uncontrolled [retry storm](../backpressure-and-rate-limiting/learning.md), just scoped to a single hot row instead of a whole dependency.
- **Why it happens (the mechanism):** OCC's cost model assumes conflicts are rare, so the retry path is often implemented without the same rigor as the happy path — no retry cap, no backoff, sometimes not even a log line. That's a reasonable simplification exactly until contention crosses the threshold where it stops being rare, at which point the unmonitored retry path becomes the dominant cost center with nobody watching it.
- **How to handle it in production, and why that works:** Bound retries with a small max attempt count and short backoff (the same shape as network retries, at millisecond rather than second scale, since the "dependency" here is a local row, not a remote call). Track conflict/retry rate as a metric *per hot key*, not just in aggregate — a global 2% conflict rate can hide one row conflicting 80% of the time. When a specific key's conflict rate crosses a threshold persistently (not a one-time burst), that's a signal to route that key to PCC, a dedicated atomic operation, or a redesign (batch the writes, shard the counter) rather than continuing to retry it.
- **Trade-offs of the fix:** A retry cap means some requests now fail outright under extreme contention instead of eventually succeeding — which is correct (better to fail fast and let the caller decide than to spin silently), but it does mean OCC alone cannot promise eventual success the way an infinite retry loop naively appears to.

### Pitfall: Long-held locks turning PCC into a queue-shaped outage

- **What goes wrong:** A lock acquired with `FOR UPDATE` (or equivalent) is held across something slow — a network call, application logic, unrelated queries, or simply a transaction that never explicitly commits promptly. Every other transaction wanting that row (or, with coarse granularity, that table) queues behind it. Latency for the queued transactions grows linearly with queue depth, and past a threshold the queue itself becomes the visible incident, indistinguishable from an outage to anyone downstream.
- **Why it happens (the mechanism):** This is exactly the [circuit breaker](../circuit-breaker/learning.md) mental model's "in-flight ≈ rate × hold-time" arithmetic, applied to database locks instead of thread-pool slots: `queued transactions ≈ arrival_rate × lock_hold_time`. A lock held for 2ms is invisible; the same lock held for 200ms because a transaction made an HTTP call inside it turns a low-single-digit-percent contention rate into a saturating queue at the same request volume.
- **How to handle it in production, and why that works:** Shrink the critical section to the minimum: do all slow work (network calls, computation not requiring the lock) *before* acquiring the lock or *after* releasing it, so the lock spans only the local read-modify-write. Set a lock/statement timeout so a stuck transaction fails loudly rather than blocking everyone silently forever. Never call out to another service while holding a database lock — treat it as an absolute rule, not a judgment call, the same way [holding a resource while calling an unreliable dependency](../circuit-breaker/learning.md) is a rule elsewhere in this repo.
- **Trade-offs of the fix:** Doing slow work outside the lock sometimes means re-validating state after reacquiring it (the world may have changed in the gap) — which reintroduces a smaller version of the exact race the lock was meant to prevent, and often means a lock plus a version check together, not either alone.

### Pitfall: Believing the isolation level already solved this

- **What goes wrong:** A team sets the database to `SERIALIZABLE` (or relies on `REPEATABLE READ`) and assumes lost updates are impossible, then discovers a lost update in production anyway — because the read and the write were in two *separate* transactions (a `GET` then a later `POST`, a cache read then a DB write, a job that reads state and schedules a write for later), and no isolation level protects a gap that isolation itself doesn't span.
- **Why it happens (the mechanism):** Isolation levels are a guarantee *within* one transaction's view of the world; they say nothing about two independently-committed transactions separated by application logic, network latency, or human think-time. This is a common conceptual conflation because both "isolation level" and "concurrency control" use the vocabulary of conflicts and consistency, and interview-level explanations of ACID often stop at the isolation-level table without drawing this boundary.
- **How to handle it in production, and why that works:** Treat any read-then-later-write spanning more than one transaction (or one HTTP request cycle) as requiring explicit application-level concurrency control — OCC via a version check, or PCC via an explicit lock held across the whole cycle (rare, since it means holding a DB lock across user think-time, almost never viable). Isolation level then does its job *within* each of those transactions; it's a complement, not a substitute.
- **Trade-offs of the fix:** This means version columns (or equivalent) end up needed on far more tables than a first pass would predict — anywhere state is read in one request and conditionally written in a later one, which in a typical CRUD application is most editable entities.

### Pitfall: Deadlocks from inconsistent lock ordering under PCC

- **What goes wrong:** Transaction A locks row 1 then tries to lock row 2; transaction B, running concurrently, locks row 2 then tries to lock row 1. Neither can proceed — each holds what the other needs. The database eventually detects the cycle and aborts one transaction (a deadlock error), but until that detection fires both transactions are stuck, and the aborted one's work is wasted and must be retried by the application.
- **Why it happens (the mechanism):** PCC's safety depends on locks being acquired in a *consistent global order* across all transactions that might touch overlapping sets of rows. Nothing in SQL enforces this — it's an invariant the application must maintain by convention, and it's easy to violate accidentally (two code paths that update the same two tables in a different order, e.g. a transfer function doing `debit then credit` in one place and `credit then debit` in another).
- **How to handle it in production, and why that works:** Establish and enforce a canonical lock order (e.g. always lock rows in ascending primary-key order, regardless of business direction — "always lock the smaller account ID first" in a transfer), and apply it everywhere multi-row locks are taken. Where order can't be made consistent, catch the database's deadlock error explicitly and retry the whole transaction — deadlock is recoverable, not fatal, as long as the retry is automatic and bounded.
- **Trade-offs of the fix:** A canonical ordering rule must be applied at *every* call site touching those rows, forever — a single unreviewed code path that violates it reintroduces deadlocks that then appear rarely and nondeterministically, which makes them expensive to diagnose after the fact.

### Pitfall: Choosing the mechanism from the data's importance instead of its contention profile

- **What goes wrong:** A team defaults to "this is important data (payments, inventory), so let's lock it" — applying PCC everywhere sensitive, and OCC (or nothing) everywhere else, treating the choice as a statement about risk tolerance rather than about the actual read/write concurrency pattern. The result: PCC locks on rows that are almost never contended (needless serialization and latency for no benefit), or OCC on a genuinely hot row (a retry storm on exactly the data that mattered most to get right).
- **Why it happens (the mechanism):** "Important" and "contended" are correlated often enough (payment rows *are* frequently hot) that the shortcut mostly works, which is precisely what makes the exception costly and rare enough to go unnoticed until a specific row's traffic profile changes — a product going viral, a batch job suddenly touching rows a human process used to touch one at a time.
- **How to handle it in production, and why that works:** Choose per access pattern, not per table: measure or estimate the concurrent-writer count for the *specific* operation, not the table in the abstract. Low concurrent writers on a row (most user-profile edits, most one-off admin changes) → OCC, cheap and simple. High concurrent writers on a specific row (flash-sale inventory, a shared counter, a single popular queue) → PCC, or a redesign that avoids single-row contention entirely (batching, sharding the counter, a queue). The same table can reasonably use OCC for most rows and need a different approach for the handful that go hot.
- **Trade-offs of the fix:** This means the concurrency strategy is a per-*operation* decision, not a single schema-wide policy — more design surface to reason about, but the alternative (one blanket policy) is exactly what produces both the needless-lock and the retry-storm failure modes above.

## Design Decisions & Trade-offs

**Default to OCC unless you have a specific, measured reason not to.** Most application data has low concurrent-writer counts per row — OCC's cost (a version column, a conditional update, an occasional retry) is cheap and the mechanism is simple to reason about and test. Reach for PCC when contention is measured to be high on a specific access pattern, not preemptively.

**A version column is close to free; add it by default on anything editable through more than one code path.** The absence of a version column is what turns a two-request read-then-write gap into a silent lost update — and by the time contention appears, retrofitting a version column onto a live table with existing rows and existing callers is a migration, not a five-minute fix.

**When PCC is chosen, minimize the critical section ruthlessly.** Every rule in the pitfalls above (no network calls under a lock, consistent lock ordering, statement timeouts) exists because lock duration is the entire cost model of PCC — a correct-but-slow critical section is functionally the same failure as a correct-but-oversized bulkhead in the [circuit breaker](../circuit-breaker/learning.md) doc: it works until load reveals the queue behind it.

**A row that's contended enough to defeat both is a sharding problem wearing a concurrency-control costume.** If OCC's retry rate on a specific key stays high even with correct retry budgets, or PCC's queue on a specific row is the throughput ceiling regardless of critical-section size, the fix usually isn't a smarter locking strategy — it's removing the single point of contention: split a hot counter into N shards summed on read, move it to a purpose-built atomic-increment store, or convert the operation into an append-only log processed serially by one consumer (the [event sourcing](../event-sourcing/learning.md) answer to the same problem — `expected_version` on an aggregate is OCC by another name, and a genuinely hot aggregate is split the same way a hot shard is).

**Distributed locks (Redis, etcd, ZooKeeper) are a much bigger commitment than a database row lock and should be treated that way.** They add a network hop to the critical section (making duration worse, not better), introduce a new component that can itself fail or partition, and require careful fencing to avoid the classic "lock expired while I still thought I held it" bug. Prefer a database-native lock when the resource is already in that database; reach for a distributed lock only when the resource being protected genuinely spans systems.

**Test the failure path, not just the happy path, for whichever mechanism is chosen.** For OCC: write a test that forces two concurrent writers to actually race (not just unit-test the SQL predicate in isolation) and assert the loser retries and the data ends up correct. For PCC: write a test that holds a lock deliberately and confirms a second transaction blocks (and, separately, times out or deadlocks-and-recovers as designed) rather than silently succeeding against a mocked-out lock.

## Exercises & Self-Test

Answer from the model, then check against the doc:

1. State the one-sentence rule for choosing OCC over PCC, and explain why "how important is this data" is the wrong axis to decide on.
2. A version-column check in OCC fails (`rows_affected = 0`). Is this an error? What should the application do, and what's the risk of doing it unboundedly?
3. Explain why `SERIALIZABLE` isolation does not, by itself, prevent a lost update between a `GET` and a later `POST`.
4. Derive the queueing arithmetic for a lock held 5ms under 300 req/s of contention on one row, and say what happens to tail latency as hold time increases past the inter-arrival interval.
5. Two transactions deadlock by locking the same two rows in opposite order. What's the general-purpose fix, and why must it be applied at every call site rather than just the two involved?
6. Why is an `updated_at` timestamp a weaker OCC token than an integer version column? Give the specific failure scenario.
7. A single product row is oversold under flash-sale load even though both OCC and PCC were implemented "correctly." What does that usually mean about the actual problem?

Design exercises:

- Take a table in a real (or hypothetical) schema and, for each of its update code paths, classify the concurrent-writer count as low/medium/high and pick OCC or PCC per path — not per table.
- Implement the flash-sale inventory example both ways (OCC with a version column, PCC with `SELECT ... FOR UPDATE`) against a real database, then load-test both at increasing concurrency and plot conflict-rate (OCC) against queue-depth/p99-latency (PCC) as contention rises. Find the crossover point where the "wrong" choice starts to visibly suffer.
- Deliberately introduce a lock-ordering bug (two code paths locking two rows in opposite order) and reproduce the deadlock under concurrent load; then fix it with a canonical ordering rule and confirm it's gone.

## Open Questions

- Are there well-adopted Rust crates or Postgres extensions that make version-column OCC boilerplate-free (auto-incrementing version, auto-retry-with-backoff wrapper) the way ORMs in other ecosystems (JPA's `@Version`) do natively?
- What's the actual crossover contention rate in practice — at what conflict-rate percentage do teams typically observe OCC becoming worse than PCC for a given workload shape, and does it vary meaningfully by database engine?
- CRDTs and multi-version approaches (rather than single-version-wins) as a third option for specific data shapes (counters, sets) — when do they replace OCC/PCC entirely rather than complementing them?
- How do distributed OCC schemes (e.g. CockroachDB/Spanner-style optimistic transactions across nodes) change the retry-storm calculus versus the single-node case described here?

## References

- Gray & Reuter, *Transaction Processing: Concepts and Techniques* — the foundational text distinguishing pessimistic and optimistic scheduling; dense but the original source for most of this vocabulary.
- H.T. Kung & John T. Robinson, ["On Optimistic Methods for Concurrency Control"](https://dl.acm.org/doi/10.1145/319566.319567) (1981) — the paper that coined OCC; the original argument for why validation-at-commit beats locking under low contention still holds.
- PostgreSQL documentation, ["Explicit Locking"](https://www.postgresql.org/docs/current/explicit-locking.html) — the concrete `FOR UPDATE`/`FOR SHARE` semantics and deadlock detection behavior referenced throughout this doc.
- Martin Kleppmann, *Designing Data-Intensive Applications*, ch. 7 (Transactions) — clean treatment of the isolation-level-vs-application-level-conflict distinction this doc leans on.
- Related topics in this repo: [Event Sourcing & CQRS](../event-sourcing/learning.md) (`expected_version` is OCC on an aggregate), [Sharding](../sharding/learning.md) (a hot row and a hot shard are the same underlying problem), [Circuit Breaker](../circuit-breaker/learning.md) (the held-resource-duration arithmetic this doc reuses for locks), [Backpressure & Rate Limiting](../backpressure-and-rate-limiting/learning.md) (retry budgets, applied here to OCC conflicts instead of network calls), [Lock-Free Concurrency](../../performance-optimization/lock-free-concurrency/learning.md) (the same CAS-vs-mutex fork one layer down, in memory instead of a database row).
