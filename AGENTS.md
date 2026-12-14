# Contributor and coding-agent instructions

Read [Plan/README.md](Plan/README.md), [architecture](Plan/Architecture.md), [task index](Plan/Tasks.md), [working guide](Plan/Working-on-a-task.md), [decisions](Plan/Decisions.md) and [release criteria](Plan/Release-criteria.md).

- Claim one start-ready task and verify its hard prerequisites. Agree versioned fixtures and a shared interface owner. Integration prerequisites must be real before marking completion.
- Detailed engineering slices own feature implementation; broad original envelopes own integration and remaining scope. Do not implement overlapping modules twice.
- Implement actual behavior and independent tests; record commands, revision, observed output, limitations and downstream changes. Never invent completion, test evidence, support claims or regulatory approval.
- CPU-only, no Docker or AI/ML; TypeScript control plane and UI, actual language runtimes Python/Node/SQL/Rust and optional adapters. Trusted local execution first, verified isolation only where available.
- Portable values, runtime-local handles and external effects are distinct. Atomic export publication does not roll back external writes. Use explicit typed conversion and effect declarations; unknown effects do not automatically retry.
- No actual hosting, staging, production deployment, live financial/clinical data or unsupported privilege escalation before the relevant approved gates. Local synthetic fixtures, CI-ready checks and operational rehearsals are encouraged.
- Keep task IDs stable, update all links and graph edges when splitting a task, and preserve independent workstreams.
