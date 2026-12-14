# Architecture and product contract

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Product promise

A language-neutral execution platform and notebook with typed shared data, explicit dependencies, independently replaceable adapters, deterministic run planning, streaming, RPC calls and a headless SDK/CLI.

## Core system boundaries

Shared algebra / immutable CAS values / leased handles and RPC / adapter protocol / dependency planner / effect-aware scheduler / provenance / local or explicitly trusted remote workers / notebook and headless SDK.

Keep cross-boundary messages versioned, with stable IDs, explicit authority and capability checks. Use the actual host constraints, avoid unsupported platform claims and publish an ADR with fixtures for every foundational choice. Contract examples below are proposals that the owner tasks must validate; they are not working API responses.

## Illustrative contract fixture

```text
value: {"tag":"int","decimal":"9007199254740993"}; cell: {"id":"c2","runtime":"rust","inputs":{"rows":"c1/table"},"exports":["total"],"effects":"pure"}; run: {"revision":"r1","status":"committed","outputs":{"total":"sha256:fixture"}}.
```

## Reference journey

Python obtains a synthetic table, Rust computes an aggregate, TypeScript applies rules, SQL queries results; cancel and rerun affected pure cells, inspect provenance, call an explicitly exported cross-runtime function and execute the graph from CLI offline.

## Trust boundaries and limits

CPU-only, no Docker or AI/ML; TypeScript control plane and UI, actual language runtimes Python/Node/SQL/Rust and optional adapters. Trusted local execution first, verified isolation only where available.

Portable values, runtime-local handles and external effects are distinct. Atomic export publication does not roll back external writes. Use explicit typed conversion and effect declarations; unknown effects do not automatically retry.

Do not claim universal serialization, automatic external rollback, safe execution of untrusted code or perfect static dependency inference.

## Implementation order

Start with the independent feasibility and security contracts in [E22 · Formal execution and trust semantics](E22-Formal-execution-and-trust-semantics/E22.md). They constrain the existing original feature epics and detailed work packages. Shared contract owners publish deterministic fixture revisions so independent contributors can develop simultaneously. Do not commit to a major model until its feasibility proof has passed. Where a proof fails, document the limitation, revisit scope and reject false claims. Operational design, data recovery and security are local engineering from the beginning; provisioning, hosted staging and production promotion are solely in the last epic.

## Provisional non-functional requirements

1,000-cell DAG and multi-gigabyte streamed synthetic data; measure scheduling p95, throughput, peak RSS and cancellation. Start with 1GB batch flow, target bounded working memory rather than loading full datasets.

Record reference CPU, RAM, disk, kernel/browser/runtime versions, fixture seed, test commands and raw results. A target is not a demonstrated result. Revise thresholds via reviewed ADR with rationale, not by silently reducing benchmark size or dropping failures.

## Failure semantics

Prefer explicit unsupported, conflict, stale, denied, unknown and recoverable-error states over fabricated success. Persist evidence and preserve previously valid state. Use independent oracles and fault injection. No live regulated data or real payment/clinical action until independently authorized for precise scope.
