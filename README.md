# atto-event-sourcing.atto

Experimental AttoLang proof of concept. No executed evidence yet.

<!-- atto-poc-roadmap-v1 -->
## Status

- **Executed lane:** `src/main.atto` (pinned Java guest qualification).
- **Tip-of-spec implementation (2026-12-26, TARGET SOURCE, NOT_EXECUTED):** `tip/` holds a typed cart aggregate with optimistic appends, verified snapshots, a v1-to-v2 upcaster, an aggregate actor and an idempotent projection. It also exercises both annotation styles. `tip/parity_test.atto` checks it against the executed lane on all 256 histories. See [docs/TIP_CONSTRUCTS.md](docs/TIP_CONSTRUCTS.md).

## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Append events, reconstruct state from log and compare projection.

### Architecture
- aggregate
- event store
- projection worker
- snapshot codec

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Replay equivalence; monotonic event revisions.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

### Components and ownership
Aggregate actor, versioned event store, snapshot codec, projection worker. Typed message contracts, explicit owners, bounded buffers.

### Algorithm and implementation order
Implement expected-version append with stable event IDs; pure fold reconstructs aggregate; snapshots carry event version and checksum; projections checkpoint sequence and apply idempotently.

### Executable acceptance workload
Model shopping cart add/remove/checkout; replay full history and snapshot+suffix, inject duplicate event and stale expected version, restart projection.

### Formal obligations
Check fold determinism, version monotonicity, snapshot equivalence and no mutation on failed append. Document assumptions, bounds, solver and counterexamples; model results do not certify compiled guests.

### Benchmark
Append p99, replay time by history size and projection lag. Pin workload, source/compiler SHA, environment and actual runner; report raw samples, allocation and peak memory.

### Delivery gates
- Deterministic Atto fixture and independent oracle; negative cases.
- Execute real guest, then add persistence/transport and interruption tests as applicable.
- Formal checks and applicable backend parity; AOT/zero-guest-GC require evidence. Host-only and zero-step CI are not executed guest evidence.
<!-- /atto-poc-implementation-v2 -->

## Executable foundation (PR qualification pending)

Bounded shopping-cart event log: expected revision append, duplicate rejection, terminal checkout, deterministic replay and snapshot/suffix equivalence. No disk persistence or actor worker yet.

The exact-head workflow compiles and executes the Atto package with a pinned Java compiler and independently runs Z3. A successful model is not a refinement proof or a native AOT receipt.
