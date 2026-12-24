# atto-crdt.rs

Convergent replicated data types. A public, independently adoptable component of [Atto Open Infra](https://github.com/atto-open-infra). Initial design; capabilities are planned, not verified.

## Architecture and interfaces

Implement grow-only counters, observed-remove sets and registers with explicit causal metadata and merge contracts. Document tombstone retention and compaction.

Expose typed Rust APIs with explicit errors, versioned data formats and bounded resource consumption. Propagate cancellation and deadlines where applicable.

## Proposed dependencies

- [atto-clock.rs](https://github.com/atto-open-infra/atto-clock.rs)

No private Atto Infra dependencies. Product-specific management and billing are out of scope.

## Correctness and qualification

Verify merge associativity, commutativity and idempotence; test reordered and duplicated updates. Document failure assumptions, safety and liveness. Add deterministic simulation, negative tests, concurrency tests and formal models where applicable. Publish conformance evidence and distinguish unexecuted tests from passing tests.

## Language policy

Rust first; progressively adopt Atto as compiler and runtime support mature. Atto guest code must be fully AOT compiled and zero-GC capable, with deterministic reclamation and single/multithread parity where applicable.

**Python is blacklisted.** No Python source, scripts, tests, benchmarks, notebooks, generators, build tooling, CI automation or Python runtime/package dependencies. Use Rust, Atto, shell or declarative tooling.

## Roadmap

1. Specify interfaces and invariants.
2. Implement Rust reference and deterministic tests.
3. Qualify failure recovery, resource bounds and interoperability.
4. Add Atto implementations or bindings and compare conformance.

## Contributing

Build instructions will be published when code exists. Use pull requests and identify AI model/flavor in AI-assisted commits and PR metadata. Do not claim production readiness without evidence.
