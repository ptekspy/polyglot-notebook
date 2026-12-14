# Polyglot Notebook · revised enterprise implementation plan

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md) · [Dependency graph](Dependencies.json) · [Release criteria](Release-criteria.md) · [Audit changes](Audit-changes.md)

**28 epics · 133 tasks.** Priority 3 (tied). Product ambition is enterprise-scale; the 15-engineer / 12-month baseline is a planning assumption, not a validated effort estimate. No code is implemented yet.

## Reference journey

Python obtains a synthetic table, Rust computes an aggregate, TypeScript applies rules, SQL queries results; cancel and rerun affected pure cells, inspect provenance, call an explicitly exported cross-runtime function and execute the graph from CLI offline.

## Start parallel work

The following 10 tasks have no hard start dependencies. Several are independent architectural specifications and proof-of-feasibility experiments. Shared schema owners should agree fixtures before locking contracts. All start-ready items below are real separate outcomes, not artificially duplicated setup work.

- [E1-T1 · Bootstrap reproducible workspace](E1-Workspace-and-reference-notebook/E1-Task-1-Bootstrap-reproducible-workspace/E1-Task-1.md)
- [E1-T2 · Define product semantics and trust model](E1-Workspace-and-reference-notebook/E1-Task-2-Define-product-semantics-and-trust-model/E1-Task-2.md)
- [E1-T3 · Create independent verification fixtures](E1-Workspace-and-reference-notebook/E1-Task-3-Create-independent-verification-fixtures/E1-Task-3.md)
- [E22-T1 · Specify portable value algebra](E22-Formal-execution-and-trust-semantics/E22-Task-1-Specify-portable-value-algebra/E22-Task-1.md)
- [E22-T2 · Define reference identity and ownership model](E22-Formal-execution-and-trust-semantics/E22-Task-2-Define-reference-identity-and-ownership-model/E22-Task-2.md)
- [E22-T3 · Define cell effects and transaction semantics](E22-Formal-execution-and-trust-semantics/E22-Task-3-Define-cell-effects-and-transaction-semantics/E22-Task-3.md)
- [E22-T4 · Define execution authority and threat model](E22-Formal-execution-and-trust-semantics/E22-Task-4-Define-execution-authority-and-threat-model/E22-Task-4.md)
- [E22-T5 · Specify dependency and invalidation invariants](E22-Formal-execution-and-trust-semantics/E22-Task-5-Specify-dependency-and-invalidation-invariants/E22-Task-5.md)
- [E22-T6 · Specify protocol capability negotiation](E22-Formal-execution-and-trust-semantics/E22-Task-6-Specify-protocol-capability-negotiation/E22-Task-6.md)
- [E22-T7 · Define local operational architecture and failure budgets](E22-Formal-execution-and-trust-semantics/E22-Task-7-Define-local-operational-architecture-and-failure-budgets/E22-Task-7.md)

Use the graph for start and completion readiness. Its hard start critical path is 11 task layers; full completion graph has 33 layers including integration and the terminal launch gate. Layers are not calendar estimates.

## Schedule and execution

[E22 · Formal execution and trust semantics](E22-Formal-execution-and-trust-semantics/E22.md) is an **early** architecture epic despite its later numeric identifier. Do not read epic IDs as schedule order. Early security, feasibility and operations design are required, while actual hosting/provisioning waits for the final epic.

| Month | Indicative checkpoint |
| --- | --- |
| 1 | Contracts, threat model, feasibility and independent fixtures |
| 2 | Foundational stores, identity, protocol and integration proofs |
| 3 | First end-to-end vertical slice; start domain work in parallel |
| 4 | Core semantics and error handling |
| 5 | Expanded domain and compatibility functionality |
| 6 | Local reference journey, persistence and recovery |
| 7 | Independent feature modules and interoperable interfaces |
| 8 | Collaboration/orchestration/operations and boundary coverage |
| 9 | Compatibility, migration and extension depth |
| 10 | Performance, security, failure and recovery verification |
| 11 | Complete local qualification, review, external approvals where applicable |
| 12 | Final approved staging, rollout and deployment only |

## Epic directory

| Epic | Tasks | Phase |
| --- | ---: | --- |
| [E1 · Workspace and reference notebook](E1-Workspace-and-reference-notebook/E1.md) | 3 | Architecture and feasibility |
| [E2 · Notebook document schema](E2-Notebook-document-schema/E2.md) | 5 | Local implementation and qualification |
| [E3 · Cross-language type system](E3-Cross-language-type-system/E3.md) | 4 | Local implementation and qualification |
| [E4 · Shared value store](E4-Shared-value-store/E4.md) | 4 | Local implementation and qualification |
| [E5 · Dependency graph and invalidation](E5-Dependency-graph-and-invalidation/E5.md) | 5 | Local implementation and qualification |
| [E6 · Kernel protocol and lifecycle](E6-Kernel-protocol-and-lifecycle/E6.md) | 5 | Local implementation and qualification |
| [E7 · Python runtime adapter](E7-Python-runtime-adapter/E7.md) | 5 | Local implementation and qualification |
| [E8 · JavaScript and TypeScript adapter](E8-JavaScript-and-TypeScript-adapter/E8.md) | 5 | Local implementation and qualification |
| [E9 · SQL runtime adapter](E9-SQL-runtime-adapter/E9.md) | 5 | Local implementation and qualification |
| [E10 · Rust runtime adapter](E10-Rust-runtime-adapter/E10.md) | 5 | Local implementation and qualification |
| [E11 · Additional language adapter SDK](E11-Additional-language-adapter-SDK/E11.md) | 4 | Local implementation and qualification |
| [E12 · Execution scheduler and transactions](E12-Execution-scheduler-and-transactions/E12.md) | 4 | Local implementation and qualification |
| [E13 · Reproducibility and environment locking](E13-Reproducibility-and-environment-locking/E13.md) | 4 | Local implementation and qualification |
| [E14 · Editor and cell UX](E14-Editor-and-cell-UX/E14.md) | 4 | Local implementation and qualification |
| [E15 · Output rendering and exploration](E15-Output-rendering-and-exploration/E15.md) | 4 | Local implementation and qualification |
| [E16 · Debugging and inspection](E16-Debugging-and-inspection/E16.md) | 4 | Local implementation and qualification |
| [E17 · Collaboration and revision control](E17-Collaboration-and-revision-control/E17.md) | 4 | Local implementation and qualification |
| [E18 · Security and trust boundaries](E18-Security-and-trust-boundaries/E18.md) | 4 | Local implementation and qualification |
| [E19 · Data connectors and workspace files](E19-Data-connectors-and-workspace-files/E19.md) | 4 | Local implementation and qualification |
| [E20 · Interchange and publishing](E20-Interchange-and-publishing/E20.md) | 4 | Local implementation and qualification |
| [E21 · Performance and reliability](E21-Performance-and-reliability/E21.md) | 4 | Local implementation and qualification |
| [E22 · Formal execution and trust semantics](E22-Formal-execution-and-trust-semantics/E22.md) | 7 | Architecture and feasibility |
| [E23 · Shared data interchange and streaming](E23-Shared-data-interchange-and-streaming/E23.md) | 9 | Local implementation and qualification |
| [E24 · Cross-language calls and execution platform](E24-Cross-language-calls-and-execution-platform/E24.md) | 8 | Local implementation and qualification |
| [E25 · Effects provenance and reproducibility](E25-Effects-provenance-and-reproducibility/E25.md) | 6 | Local implementation and qualification |
| [E26 · Notebook engineering UX and verification](E26-Notebook-engineering-UX-and-verification/E26.md) | 7 | Local implementation and qualification |
| [E27 · Local production readiness](E27-Local-production-readiness/E27.md) | 3 | Local production readiness |
| [E28 · Hosting and final deployment](E28-Hosting-and-final-deployment/E28.md) | 3 | Final hosting and deployment |

## Product constraints

CPU-only, no Docker or AI/ML; TypeScript control plane and UI, actual language runtimes Python/Node/SQL/Rust and optional adapters. Trusted local execution first, verified isolation only where available.

Portable values, runtime-local handles and external effects are distinct. Atomic export publication does not roll back external writes. Use explicit typed conversion and effect declarations; unknown effects do not automatically retry.

Local qualification is [E27 · Local production readiness](E27-Local-production-readiness/E27.md); final hosting is [E28 · Hosting and final deployment](E28-Hosting-and-final-deployment/E28.md). Read [release criteria](Release-criteria.md) before making support claims.
