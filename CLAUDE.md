# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This is a personal reference knowledge base — not a software project with a build/test/lint pipeline. It has seven categories of reference documentation:

- `architecture-patterns/` — system architecture patterns (e.g. `event-sourcing/` for Event Sourcing & CQRS): what the pattern is, its pitfalls, and how to handle those pitfalls in a production environment.
- `design-patterns/` — software design patterns at the code/module level (e.g. `strategy/`, `builder/`, `enum-dispatch/`): the GoF patterns and Rust-specific patterns (type state, enum dispatch, newtype, RAII), explained with idiomatic Rust implementations rather than Java transliterations, including when Rust's type system dissolves or replaces the classical pattern.
- `oss-tools/` — open source software the user is evaluating or adopting, especially open-source alternatives to vendor/licensed tools (e.g. `openbao/` as an alternative to Vault, `opentofu/` as an alternative to Terraform): what it is, how it compares to the tool it replaces, its pitfalls, and migration considerations.
- `language-best-practices/` — per-language conventions and idioms (e.g. `rust/`): best practices, anti-patterns, and tooling. Rust is the primary language of focus.
- `performance-optimization/` — techniques for building high-performance applications (e.g. `cache-locality/`, `memory-layout/`, `simd/`): what the technique exploits, when it helps vs. hurts, implementation notes, and how to benchmark it. Code examples, crates, and tooling in this category should be Rust-first (other languages only when illustrating something Rust can't).
- `developer-tooling/` — CLI tools the user *uses* daily rather than *operates* (e.g. `git/`, `ripgrep-and-grep/`, `sed-and-text-processing/`): the mental model that makes the tool predictable, portability/variant differences (GNU vs BSD, versions — state what *this machine* has), and pitfalls. These get `recipes.md` instead of a runbook, because CLI tools have tasks rather than an install/harden/backup lifecycle.
- `data-structures-and-algorithms/` — the structures and paradigms themselves (e.g. `hash-tables/`, `dynamic-programming/`, `graph-traversal/`): the invariant each maintains, complexity tables, idiomatic Rust implementations with the ownership story made explicit, when to use which against competing structures, and the transformation lenses that let a reader *derive* variants rather than memorize them. Rust-first, like `performance-optimization/`.

Outside those six categories there is one code directory:

- `platform/` — a Rust workspace for the healthcare operations platform the notes serve. This is real code with a build and test pipeline, not documentation. Its first crate is `crates/fhir-core` (FHIR R5 foundational types and the `Patient` resource). Work there follows normal Rust practice — `cargo test`, `cargo clippy --all-targets`, `cargo fmt` from `platform/` — and the conventions in `language-best-practices/rust/`. Record non-obvious design decisions in the crate's `DESIGN.md` rather than in commit messages, and keep its "Deliberately not here yet" table current when a gap is closed or a new one is accepted.

Apart from `platform/`, there is no code to build or run here. Work in this repo is writing/organizing Markdown documentation.

## Doc structure: learning vs. reference

Every topic folder contains at least two documents serving different purposes:

- `learning.md` — study material, written to be read top-to-bottom and understood: mental models, mechanisms, worked examples, the "why" behind everything. This is where new material lands when the user is learning a topic.
- `reference.md` — quick-reference cheat sheet, scannable in under a minute: tables, checklists, rules of thumb, commands. Distilled from `learning.md`, never explanatory prose.

`oss-tools/` entries may add a third document when the tool is something the user will actually operate:

- `runbook.md` — procedural setup and operations: annotated config files, ordered ceremonies, day-2 procedures (backup/restore, upgrades, rotation), a monitoring-signals table, a dev→production checklist, and a "common mistakes → what actually happens" table. Scaffold it from `oss-tools/_template-runbook.md`.

`developer-tooling/` entries use a third document instead of a runbook:

- `recipes.md` — a task-oriented cookbook ("I want to do X" → the command), copy-pasteable, ending with a **recovery** section for destructive tools. Scaffold from `developer-tooling/_template-recipes.md`.

`language-best-practices/` entries may add **practice docs** for a language the user actually ships — procedural companions rather than idiom guides, scaffolded from `language-best-practices/_template-practices.md`:

- `releasing.md` — publishing a library (semver, features, MSRV, the publish checklist) and shipping a binary (build profiles, size, portability, reproducibility).
- `testing.md` — unit vs. integration vs. doc tests and what each structurally catches, property tests, isolation, what not to test.
- `benchmarking.md` — harness choice, defeating the optimizer, sweeps over single points, noise floors, CI regression gates.

When adding content, put depth in `learning.md`, procedure in `runbook.md`, and distill the actionable summary into `reference.md`. Don't duplicate explanations across them — the runbook states *what to run and what it prevents*, and links to `learning.md` for *why*.

## Working in this repo

- Each category root has two templates: `_template-learning.md` and `_template-reference.md`. Always scaffold new entries from both templates (replace the `<...>` title placeholder) rather than improvising structure.
- When asked to "document" or "learn" a new topic, create a new folder under the relevant category named after the topic (kebab-case, e.g. `saga-pattern/`, `openbao/`, `cache-locality/`) containing `learning.md` and `reference.md` copied from that category's templates.
- Keep documentation concrete and production-focused (real failure modes, real mitigations, real migration gotchas, real benchmarking pitfalls) rather than abstract textbook/marketing descriptions — the user is building this to reference back when actually implementing these patterns, adopting these tools, or optimizing real code.
- `architecture-patterns/event-sourcing/` covers Event Sourcing and CQRS together, since the user treats them as one combined topic.
- Update `README.md`'s index whenever a new entry is added.
- `architecture-patterns/`, `design-patterns/`, `performance-optimization/`, and `data-structures-and-algorithms/` each have a `LEARNING-INDEX.md` giving the study order with a prerequisites column. When adding a topic to one of those categories, place it in that index too — the order is derived from what the docs actually cross-reference, so a new entry's prerequisites must all sit above it.
- `README.md` ends with a "Deferred Topics" table — topics intentionally not scaffolded yet, with the reason and the trigger for picking them up. When the user starts one, scaffold it from the category's templates, move it from that table into the index, and add newly-identified future topics to the table rather than scaffolding them immediately.

## Cross-linking convention

- Reference other docs with folder/file paths in kebab-case, matching the actual path on disk (e.g. `architecture-patterns/event-sourcing/learning.md`, `oss-tools/openbao/reference.md`).
- Use inline Markdown links (`[text](path)`) only. Do not use reference-style/alias link definitions (e.g. `[text][ref]` with a separate `[ref]: path` line).
