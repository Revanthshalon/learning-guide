# Learning Guide

A personal reference library covering:

- **Architecture patterns** — what they are, where they break in production, and how to handle it.
- **Design patterns** — GoF and Rust-specific patterns at the code/module level: idiomatic Rust implementations, when a pattern dissolves into a language feature, and what replaces it.
- **Open source tools** — especially open-source alternatives to vendor/licensed tools, how they compare, and what to watch for when adopting them.
- **Language best practices** — per-language conventions, idioms, and anti-patterns. Rust is the primary focus.
- **Performance optimization** — techniques for building high-performance applications, applied primarily through Rust.
- **Data structures & algorithms** — the structures and paradigms themselves: invariants, complexity, Rust implementations, and when to reach for which.
- **Developer tooling** — the CLI tools used daily (git, ripgrep, sed): the mental model that makes them predictable, plus task-oriented recipes.

Every topic folder has two docs, scaffolded from its category's templates:

- **learning.md** — study material: mental models, mechanisms, worked examples, the why behind everything.
- **reference.md** — cheat sheet: tables, checklists, rules of thumb — scannable in under a minute.

It also holds one piece of actual code, in [platform/](platform/README.md) — the healthcare operations platform these notes are being written in service of.

## Platform (code, not notes)

A Rust workspace under [platform/](platform/README.md). Everything else in this repository is reference material; this is the implementation.

- **fhir-core** — FHIR R5 foundational types: validating newtype primitives, `Element`/`BackboneElement` base traits, the general-purpose datatypes, type-parameterised `Reference<T>`, and the `Patient` resource — [readme](platform/README.md) · [design decisions](platform/crates/fhir-core/DESIGN.md)

## Architecture Patterns

Templates: [_template-learning.md](architecture-patterns/_template-learning.md) · [_template-reference.md](architecture-patterns/_template-reference.md)

**Study order: [LEARNING-INDEX.md](architecture-patterns/LEARNING-INDEX.md)** — the sequence to read these in, with prerequisites. The grouping below is by theme, not by order.

Distributed-systems fundamentals:

- Replication & Consistency Models — [learning](architecture-patterns/replication-and-consistency/learning.md) · [reference](architecture-patterns/replication-and-consistency/reference.md)
- Consensus & Leader Election — [learning](architecture-patterns/consensus-and-leader-election/learning.md) · [reference](architecture-patterns/consensus-and-leader-election/reference.md)
- Idempotency & Delivery Semantics — [learning](architecture-patterns/idempotency-and-delivery-semantics/learning.md) · [reference](architecture-patterns/idempotency-and-delivery-semantics/reference.md)
- Optimistic vs Pessimistic Concurrency Control — [learning](architecture-patterns/optimistic-vs-pessimistic-concurrency/learning.md) · [reference](architecture-patterns/optimistic-vs-pessimistic-concurrency/reference.md)
- Sharding — [learning](architecture-patterns/sharding/learning.md) · [reference](architecture-patterns/sharding/reference.md)

Integration & data-flow patterns:

- Event-Driven Architecture — [learning](architecture-patterns/event-driven-architecture/learning.md) · [reference](architecture-patterns/event-driven-architecture/reference.md)
- Event Sourcing & CQRS — [learning](architecture-patterns/event-sourcing/learning.md) · [reference](architecture-patterns/event-sourcing/reference.md)
- Saga Pattern — [learning](architecture-patterns/saga-pattern/learning.md) · [reference](architecture-patterns/saga-pattern/reference.md)
- Outbox Pattern — [learning](architecture-patterns/outbox-pattern/learning.md) · [reference](architecture-patterns/outbox-pattern/reference.md)
- Change Data Capture — [learning](architecture-patterns/change-data-capture/learning.md) · [reference](architecture-patterns/change-data-capture/reference.md)
- Caching Strategies — [learning](architecture-patterns/caching-strategies/learning.md) · [reference](architecture-patterns/caching-strategies/reference.md)

Security:

- Encryption & Key Management — [learning](architecture-patterns/encryption-and-key-management/learning.md) · [reference](architecture-patterns/encryption-and-key-management/reference.md)

Resilience & traffic management:

- Circuit Breaker — [learning](architecture-patterns/circuit-breaker/learning.md) · [reference](architecture-patterns/circuit-breaker/reference.md)
- Backpressure & Rate Limiting — [learning](architecture-patterns/backpressure-and-rate-limiting/learning.md) · [reference](architecture-patterns/backpressure-and-rate-limiting/reference.md)
- Load Balancing & Service Discovery — [learning](architecture-patterns/load-balancing-and-service-discovery/learning.md) · [reference](architecture-patterns/load-balancing-and-service-discovery/reference.md)

Migration:

- Strangler Fig — [learning](architecture-patterns/strangler-fig/learning.md) · [reference](architecture-patterns/strangler-fig/reference.md)
## Design Patterns

Templates: [_template-learning.md](design-patterns/_template-learning.md) · [_template-reference.md](design-patterns/_template-reference.md)

**Study order: [LEARNING-INDEX.md](design-patterns/LEARNING-INDEX.md)** — the sequence to read these in, with prerequisites. The grouping below is by theme, not by order.

Creational:

- Builder — [learning](design-patterns/builder/learning.md) · [reference](design-patterns/builder/reference.md)
- Factory Method & Abstract Factory — [learning](design-patterns/factory/learning.md) · [reference](design-patterns/factory/reference.md)
- Singleton & Shared State — [learning](design-patterns/singleton-and-shared-state/learning.md) · [reference](design-patterns/singleton-and-shared-state/reference.md)
- Prototype — [learning](design-patterns/prototype/learning.md) · [reference](design-patterns/prototype/reference.md)

Structural:

- Adapter — [learning](design-patterns/adapter/learning.md) · [reference](design-patterns/adapter/reference.md)
- Decorator — [learning](design-patterns/decorator/learning.md) · [reference](design-patterns/decorator/reference.md)
- Facade — [learning](design-patterns/facade/learning.md) · [reference](design-patterns/facade/reference.md)
- Composite — [learning](design-patterns/composite/learning.md) · [reference](design-patterns/composite/reference.md)
- Bridge — [learning](design-patterns/bridge/learning.md) · [reference](design-patterns/bridge/reference.md)
- Proxy — [learning](design-patterns/proxy/learning.md) · [reference](design-patterns/proxy/reference.md)
- Flyweight — [learning](design-patterns/flyweight/learning.md) · [reference](design-patterns/flyweight/reference.md)

Behavioral:

- Strategy — [learning](design-patterns/strategy/learning.md) · [reference](design-patterns/strategy/reference.md)
- Observer & Publish-Subscribe — [learning](design-patterns/observer/learning.md) · [reference](design-patterns/observer/reference.md)
- Command — [learning](design-patterns/command/learning.md) · [reference](design-patterns/command/reference.md)
- Iterator — [learning](design-patterns/iterator/learning.md) · [reference](design-patterns/iterator/reference.md)
- State Machine — [learning](design-patterns/state-machine/learning.md) · [reference](design-patterns/state-machine/reference.md)
- Template Method — [learning](design-patterns/template-method/learning.md) · [reference](design-patterns/template-method/reference.md)
- Chain of Responsibility — [learning](design-patterns/chain-of-responsibility/learning.md) · [reference](design-patterns/chain-of-responsibility/reference.md)
- Visitor — [learning](design-patterns/visitor/learning.md) · [reference](design-patterns/visitor/reference.md)
- Mediator — [learning](design-patterns/mediator/learning.md) · [reference](design-patterns/mediator/reference.md)
- Memento — [learning](design-patterns/memento/learning.md) · [reference](design-patterns/memento/reference.md)

Rust-specific patterns:

- Enum Dispatch — [learning](design-patterns/enum-dispatch/learning.md) · [reference](design-patterns/enum-dispatch/reference.md)
- Type State — [learning](design-patterns/type-state/learning.md) · [reference](design-patterns/type-state/reference.md)
- Newtype & Zero-Cost Abstractions — [learning](design-patterns/newtype-and-zero-cost/learning.md) · [reference](design-patterns/newtype-and-zero-cost/reference.md)
- RAII & Drop Guards — [learning](design-patterns/raii-and-drop-guards/learning.md) · [reference](design-patterns/raii-and-drop-guards/reference.md)
- Extension Traits — [learning](design-patterns/extension-traits/learning.md) · [reference](design-patterns/extension-traits/reference.md)
- Marker Traits & Phantom Types — [learning](design-patterns/marker-traits-and-phantom-types/learning.md) · [reference](design-patterns/marker-traits-and-phantom-types/reference.md)

Architectural-boundary:

- Repository & Unit of Work — [learning](design-patterns/repository-and-unit-of-work/learning.md) · [reference](design-patterns/repository-and-unit-of-work/reference.md)
- Dependency Injection — [learning](design-patterns/dependency-injection/learning.md) · [reference](design-patterns/dependency-injection/reference.md)

## OSS Tools

Templates: [_template-learning.md](oss-tools/_template-learning.md) · [_template-reference.md](oss-tools/_template-reference.md) · [_template-runbook.md](oss-tools/_template-runbook.md)

Tools you actually operate also get a **runbook**: annotated configs, ordered ceremonies, day-2 procedures, and a dev→production checklist.

- OpenBao (alternative to Vault) — [learning](oss-tools/openbao/learning.md) · [reference](oss-tools/openbao/reference.md) · [runbook](oss-tools/openbao/runbook.md)
- OpenTofu (alternative to Terraform) — [learning](oss-tools/opentofu/learning.md) · [reference](oss-tools/opentofu/reference.md) · [runbook](oss-tools/opentofu/runbook.md)
- PostgreSQL (alternative to Oracle/SQL Server) — [learning](oss-tools/postgres/learning.md) · [reference](oss-tools/postgres/reference.md) · [runbook](oss-tools/postgres/runbook.md)
- Docker & Docker Compose — [learning](oss-tools/docker/learning.md) · [reference](oss-tools/docker/reference.md) · [runbook](oss-tools/docker/runbook.md)

## Language Best Practices

Templates: [_template-learning.md](language-best-practices/_template-learning.md) · [_template-reference.md](language-best-practices/_template-reference.md) · [_template-practices.md](language-best-practices/_template-practices.md)

Languages you actually ship also get **practice docs** — procedural companions covering release, test, and benchmark workflow rather than idioms.

- Rust — [learning](language-best-practices/rust/learning.md) · [reference](language-best-practices/rust/reference.md) · [releasing](language-best-practices/rust/releasing.md) · [testing](language-best-practices/rust/testing.md) · [benchmarking](language-best-practices/rust/benchmarking.md)

## Performance Optimization

Templates: [_template-learning.md](performance-optimization/_template-learning.md) · [_template-reference.md](performance-optimization/_template-reference.md)

**Study order: [LEARNING-INDEX.md](performance-optimization/LEARNING-INDEX.md)** — the sequence below, with prerequisites and shorter paths for specific symptoms.

In study order — measurement first, then hardware fundamentals, then techniques built on them, then concurrency, then the compiler:

- Profiling & Measurement — [learning](performance-optimization/profiling-and-measurement/learning.md) · [reference](performance-optimization/profiling-and-measurement/reference.md)
- Cache Locality — [learning](performance-optimization/cache-locality/learning.md) · [reference](performance-optimization/cache-locality/reference.md)
- Memory Layout — [learning](performance-optimization/memory-layout/learning.md) · [reference](performance-optimization/memory-layout/reference.md)
- Branch Prediction — [learning](performance-optimization/branch-prediction/learning.md) · [reference](performance-optimization/branch-prediction/reference.md)
- Data-Oriented Design — [learning](performance-optimization/data-oriented-design/learning.md) · [reference](performance-optimization/data-oriented-design/reference.md)
- Allocation Strategies — [learning](performance-optimization/allocation-strategies/learning.md) · [reference](performance-optimization/allocation-strategies/reference.md)
- SIMD — [learning](performance-optimization/simd/learning.md) · [reference](performance-optimization/simd/reference.md)
- Batching & Amortization — [learning](performance-optimization/batching-and-amortization/learning.md) · [reference](performance-optimization/batching-and-amortization/reference.md)
- Zero-Copy — [learning](performance-optimization/zero-copy/learning.md) · [reference](performance-optimization/zero-copy/reference.md)
- Serialization & Encoding — [learning](performance-optimization/serialization-and-encoding/learning.md) · [reference](performance-optimization/serialization-and-encoding/reference.md)
- False Sharing — [learning](performance-optimization/false-sharing/learning.md) · [reference](performance-optimization/false-sharing/reference.md)
- Parallelism & Work Stealing — [learning](performance-optimization/parallelism-and-work-stealing/learning.md) · [reference](performance-optimization/parallelism-and-work-stealing/reference.md)
- Lock-Free Concurrency — [learning](performance-optimization/lock-free-concurrency/learning.md) · [reference](performance-optimization/lock-free-concurrency/reference.md)
- NUMA Awareness — [learning](performance-optimization/numa-awareness/learning.md) · [reference](performance-optimization/numa-awareness/reference.md)
- Async & I/O — [learning](performance-optimization/async-and-io/learning.md) · [reference](performance-optimization/async-and-io/reference.md)
- Compiler Optimizations — [learning](performance-optimization/compiler-optimizations/learning.md) · [reference](performance-optimization/compiler-optimizations/reference.md)

## Data Structures & Algorithms

Templates: [_template-learning.md](data-structures-and-algorithms/_template-learning.md) · [_template-reference.md](data-structures-and-algorithms/_template-reference.md)

**Full curriculum: [LEARNING-INDEX.md](data-structures-and-algorithms/LEARNING-INDEX.md)** — every topic needed for mastery across 11 stages, with prerequisites, shorter paths by goal, and the transformation lenses each doc closes with. **All 45 topics are written.**

Every claim that could be measured was measured on this machine, and where a measurement contradicted the folklore the doc says so — see the *Where the table misleads* section in each `learning.md`.

Stage 0 — foundations:

- Complexity Analysis — [learning](data-structures-and-algorithms/complexity-analysis/learning.md) · [reference](data-structures-and-algorithms/complexity-analysis/reference.md)
- Rust for Data Structures — [learning](data-structures-and-algorithms/rust-for-data-structures/learning.md) · [reference](data-structures-and-algorithms/rust-for-data-structures/reference.md)

Stage 1 — linear structures:

- Arrays & Dynamic Arrays — [learning](data-structures-and-algorithms/arrays-and-dynamic-arrays/learning.md) · [reference](data-structures-and-algorithms/arrays-and-dynamic-arrays/reference.md)
- Linked Lists — [learning](data-structures-and-algorithms/linked-lists/learning.md) · [reference](data-structures-and-algorithms/linked-lists/reference.md)
- Stacks & Queues — [learning](data-structures-and-algorithms/stacks-and-queues/learning.md) · [reference](data-structures-and-algorithms/stacks-and-queues/reference.md)
- Strings & Text — [learning](data-structures-and-algorithms/strings-and-text/learning.md) · [reference](data-structures-and-algorithms/strings-and-text/reference.md)

Stage 2 — searching & sorting:

- Binary Search — [learning](data-structures-and-algorithms/binary-search/learning.md) · [reference](data-structures-and-algorithms/binary-search/reference.md)
- Sorting — [learning](data-structures-and-algorithms/sorting/learning.md) · [reference](data-structures-and-algorithms/sorting/reference.md)
- Selection & Order Statistics — [learning](data-structures-and-algorithms/selection-and-order-statistics/learning.md) · [reference](data-structures-and-algorithms/selection-and-order-statistics/reference.md)

Stage 3 — hashing:

- Hash Tables — [learning](data-structures-and-algorithms/hash-tables/learning.md) · [reference](data-structures-and-algorithms/hash-tables/reference.md)
- Hashing Techniques — [learning](data-structures-and-algorithms/hashing-techniques/learning.md) · [reference](data-structures-and-algorithms/hashing-techniques/reference.md)

Stage 4 — trees & priority structures:

- Binary Search Trees & Balancing — [learning](data-structures-and-algorithms/binary-search-trees/learning.md) · [reference](data-structures-and-algorithms/binary-search-trees/reference.md)
- B-Trees — [learning](data-structures-and-algorithms/b-trees/learning.md) · [reference](data-structures-and-algorithms/b-trees/reference.md)
- Heaps & Priority Queues — [learning](data-structures-and-algorithms/heaps-and-priority-queues/learning.md) · [reference](data-structures-and-algorithms/heaps-and-priority-queues/reference.md)
- Tries & Radix Trees — [learning](data-structures-and-algorithms/tries-and-radix-trees/learning.md) · [reference](data-structures-and-algorithms/tries-and-radix-trees/reference.md)
- Range Query Structures — [learning](data-structures-and-algorithms/range-query-structures/learning.md) · [reference](data-structures-and-algorithms/range-query-structures/reference.md)
- Disjoint Set Union — [learning](data-structures-and-algorithms/disjoint-set-union/learning.md) · [reference](data-structures-and-algorithms/disjoint-set-union/reference.md)

Stage 5 — graphs:

- Graph Representations — [learning](data-structures-and-algorithms/graph-representations/learning.md) · [reference](data-structures-and-algorithms/graph-representations/reference.md)
- Graph Traversal — [learning](data-structures-and-algorithms/graph-traversal/learning.md) · [reference](data-structures-and-algorithms/graph-traversal/reference.md)
- Shortest Paths — [learning](data-structures-and-algorithms/shortest-paths/learning.md) · [reference](data-structures-and-algorithms/shortest-paths/reference.md)
- Minimum Spanning Trees — [learning](data-structures-and-algorithms/minimum-spanning-trees/learning.md) · [reference](data-structures-and-algorithms/minimum-spanning-trees/reference.md)
- Advanced Graph Algorithms — [learning](data-structures-and-algorithms/advanced-graph-algorithms/learning.md) · [reference](data-structures-and-algorithms/advanced-graph-algorithms/reference.md)

Stage 6 — algorithm design paradigms:

- Recursion & Backtracking — [learning](data-structures-and-algorithms/recursion-and-backtracking/learning.md) · [reference](data-structures-and-algorithms/recursion-and-backtracking/reference.md)
- Divide & Conquer — [learning](data-structures-and-algorithms/divide-and-conquer/learning.md) · [reference](data-structures-and-algorithms/divide-and-conquer/reference.md)
- Greedy Algorithms — [learning](data-structures-and-algorithms/greedy-algorithms/learning.md) · [reference](data-structures-and-algorithms/greedy-algorithms/reference.md)
- Dynamic Programming — [learning](data-structures-and-algorithms/dynamic-programming/learning.md) · [reference](data-structures-and-algorithms/dynamic-programming/reference.md)
- Two Pointers & Sliding Window — [learning](data-structures-and-algorithms/two-pointers-and-sliding-window/learning.md) · [reference](data-structures-and-algorithms/two-pointers-and-sliding-window/reference.md)
- Prefix Sums & Difference Arrays — [learning](data-structures-and-algorithms/prefix-sums-and-difference-arrays/learning.md) · [reference](data-structures-and-algorithms/prefix-sums-and-difference-arrays/reference.md)
- Monotonic Stack & Queue — [learning](data-structures-and-algorithms/monotonic-stack-and-queue/learning.md) · [reference](data-structures-and-algorithms/monotonic-stack-and-queue/reference.md)
- Bit Manipulation — [learning](data-structures-and-algorithms/bit-manipulation/learning.md) · [reference](data-structures-and-algorithms/bit-manipulation/reference.md)
- Intervals & Sweep Line — [learning](data-structures-and-algorithms/intervals-and-sweep-line/learning.md) · [reference](data-structures-and-algorithms/intervals-and-sweep-line/reference.md)

Stage 7 — string algorithms:

- String Matching — [learning](data-structures-and-algorithms/string-matching/learning.md) · [reference](data-structures-and-algorithms/string-matching/reference.md)
- Suffix Structures — [learning](data-structures-and-algorithms/suffix-structures/learning.md) · [reference](data-structures-and-algorithms/suffix-structures/reference.md)
- Edit Distance & Alignment — [learning](data-structures-and-algorithms/edit-distance-and-alignment/learning.md) · [reference](data-structures-and-algorithms/edit-distance-and-alignment/reference.md)

Stage 8 — randomized & probabilistic:

- Randomized Algorithms — [learning](data-structures-and-algorithms/randomized-algorithms/learning.md) · [reference](data-structures-and-algorithms/randomized-algorithms/reference.md)
- Probabilistic Data Structures — [learning](data-structures-and-algorithms/probabilistic-data-structures/learning.md) · [reference](data-structures-and-algorithms/probabilistic-data-structures/reference.md)

Stage 9 — systems-scale structures:

- Cache-Aware & Cache-Oblivious Structures — [learning](data-structures-and-algorithms/cache-aware-structures/learning.md) · [reference](data-structures-and-algorithms/cache-aware-structures/reference.md)
- LSM Trees & Write-Optimized Structures — [learning](data-structures-and-algorithms/lsm-trees/learning.md) · [reference](data-structures-and-algorithms/lsm-trees/reference.md)
- Persistent & Immutable Structures — [learning](data-structures-and-algorithms/persistent-immutable-structures/learning.md) · [reference](data-structures-and-algorithms/persistent-immutable-structures/reference.md)
- Concurrent Data Structures — [learning](data-structures-and-algorithms/concurrent-data-structures/learning.md) · [reference](data-structures-and-algorithms/concurrent-data-structures/reference.md)
- Spatial Data Structures — [learning](data-structures-and-algorithms/spatial-data-structures/learning.md) · [reference](data-structures-and-algorithms/spatial-data-structures/reference.md)

Stage 10 — limits & the mathematical toolkit:

- Computational Geometry — [learning](data-structures-and-algorithms/computational-geometry/learning.md) · [reference](data-structures-and-algorithms/computational-geometry/reference.md)
- Number Theory & Combinatorics — [learning](data-structures-and-algorithms/number-theory-and-combinatorics/learning.md) · [reference](data-structures-and-algorithms/number-theory-and-combinatorics/reference.md)
- Intractability & Approximation — [learning](data-structures-and-algorithms/intractability-and-approximation/learning.md) · [reference](data-structures-and-algorithms/intractability-and-approximation/reference.md)
- Streaming & Online Algorithms — [learning](data-structures-and-algorithms/streaming-and-online-algorithms/learning.md) · [reference](data-structures-and-algorithms/streaming-and-online-algorithms/reference.md)

## Developer Tooling

Templates: [_template-learning.md](developer-tooling/_template-learning.md) · [_template-reference.md](developer-tooling/_template-reference.md) · [_template-recipes.md](developer-tooling/_template-recipes.md)

CLI tools you *use* rather than *operate*, so they get **recipes** (a task-oriented cookbook) instead of a runbook — there is no install/harden/backup lifecycle for `sed`.

- Git — [learning](developer-tooling/git/learning.md) · [reference](developer-tooling/git/reference.md) · [recipes](developer-tooling/git/recipes.md)
- ripgrep & grep — [learning](developer-tooling/ripgrep-and-grep/learning.md) · [reference](developer-tooling/ripgrep-and-grep/reference.md) · [recipes](developer-tooling/ripgrep-and-grep/recipes.md)
- sed & Text Processing — [learning](developer-tooling/sed-and-text-processing/learning.md) · [reference](developer-tooling/sed-and-text-processing/reference.md) · [recipes](developer-tooling/sed-and-text-processing/recipes.md)
- Regular Expressions — [learning](developer-tooling/regular-expressions/learning.md) · [reference](developer-tooling/regular-expressions/reference.md) · [recipes](developer-tooling/regular-expressions/recipes.md)
- Makefile — [learning](developer-tooling/makefile/learning.md) · [reference](developer-tooling/makefile/reference.md) · [recipes](developer-tooling/makefile/recipes.md)

## Deferred Topics

Deliberately not scaffolded yet — pick these up after the current sets are learned. When starting one, scaffold it from the category's templates and move it into the index above.

| Topic | Target category | Why deferred | Pick up when |
| --- | --- | --- | --- |
| Distributed Tracing & Observability | architecture-patterns | Leans operations more than architecture | Running a multi-service system and debugging cross-service latency/failures |
| API Gateway & BFF | architecture-patterns | Infrastructure choice more than a pattern | Exposing multiple services to multiple client types |
| Service Mesh | architecture-patterns | Infrastructure choice; assumes microservices maturity | Cross-cutting concerns (mTLS, retries, traffic shifting) outgrow per-service code |
| Formal Methods (TLA+) | architecture-patterns | Only pays off when verifying non-trivial designs | Designing custom consensus/replication logic where bugs are catastrophic |
| GPU Compute | performance-optimization | Different discipline from CPU performance | A workload is provably compute-bound beyond what SIMD + parallelism deliver |
