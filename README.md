# GitRAM 2

Adaptive, source-pinned distributed computation for Asolaria. Dedicated second-generation repository, distinct from [GitRAM v1](https://github.com/JesseBrown1980/GitRAM).

**Status: source prototype; hosted acceptance required.** No production scheduler, active queue cancellation, remote federation, or measured speedup is claimed.

## Architecture

HEB-C: reversible ternary kernel. Hilbra: discovery, full SHA identity and access policy. HTTP-0: native transport. HBI/HBP: indexed memory and hash-chained receipts. GitRAM 2: scheduling and partition planning.

- [Architecture, project strategies and upstream interfaces](docs/GITRAM-V2-FABRIC.md)
- [20-slot queue policy and safe reconciliation](docs/FEDERATED-QUEUE-20261214.md)
- [Source provenance and import inventory](docs/IMPORT-20261214.md)
- [Original doctrine](docs/GITRAM-DOCTRINE.md) and [template](templates/gitram-template.yml)

| Mode | Purpose | Current state |
|---|---|---|
| DIRECT | Single native check | One-batch planning |
| GRID | Independent tasks | Balanced partition planner |
| STREAM | Ordered corpus slices | Contiguous partition planner |
| REUSE | Exact prior work | Identity and coverage checks; store pending |
| TREE | Certificate fan-in | Level planner; reducers pending |
| DUET | Independent verification | Proposed |
| DAG | Dependency readiness | Proposed |

Fixed quotas: 8/4/4/2 compute and 2 verification. Elastic mode lends idle compute slots without borrowing verification capacity. Global enforcement requires a trusted controller with complete occupancy data.

## Native verification

Rust 1.81.0, integer-only, no unsafe, no Node/V8, no hot-path JSON.

```bash
cargo +1.81.0 test --offline --manifest-path v2/Cargo.toml --all-targets
cargo +1.81.0 clippy --offline --manifest-path v2/Cargo.toml --all-targets -- -D warnings
```

Hosted combined-source gate targets 373,248 synthetic trits, five conserved integer invariants, exact reversal, HBI/HBP identity and receipts, Hilbra policy and original HTTP-0 loopback.

Queue inspection: `bash scripts/reconcile-queue.sh` (dry run). Historical cancellation candidates require fresh authenticated checks and explicit apply.

## Next milestones

1. Native acceptance and independent source replay.
2. Immutable authenticated checkpoint memory, exact lookup and replay.
3. Dependency readiness and hierarchical independent verification.
4. Single-writer admission controller and project adapters.
5. Comparative benchmarks with identical acceptance gates.

Historical v1 large evidence remains in its original repository, pinned in the import inventory.
