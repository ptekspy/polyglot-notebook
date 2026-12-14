# Polyglot Notebook

A language-neutral execution platform and notebook with typed shared data, explicit dependencies, independently replaceable adapters, deterministic run planning, streaming, RPC calls and a headless SDK/CLI.

**Status:** Planning only · **Priority:** 3 (tied) · **Licence:** Apache-2.0

## Product target

Python obtains a synthetic table, Rust computes an aggregate, TypeScript applies rules, SQL queries results; cancel and rerun affected pure cells, inspect provenance, call an explicitly exported cross-runtime function and execute the graph from CLI offline.

## Technical constraints

CPU-only, no Docker or AI/ML; TypeScript control plane and UI, actual language runtimes Python/Node/SQL/Rust and optional adapters. Trusted local execution first, verified isolation only where available.

Portable values, runtime-local handles and external effects are distinct. Atomic export publication does not roll back external writes. Use explicit typed conversion and effect declarations; unknown effects do not automatically retry.

## Start here

- [Plan and parallel starting tasks](Plan/README.md)
- [Architecture and product contract](Plan/Architecture.md)
- [All 133 tasks](Plan/Tasks.md)
- [Contributor/agent workflow](Plan/Working-on-a-task.md)
- [Decision register](Plan/Decisions.md)
- [Release gates](Plan/Release-criteria.md)
- [Audit changes](Plan/Audit-changes.md)
- [Dependency graph](Plan/Dependencies.json)

The 28-epic plan is locally verifiable first, with hosting and deployment last. No features are implemented or verified yet. All code and future contributions are subject to the [licence](LICENSE) and [security policy](SECURITY.md).
