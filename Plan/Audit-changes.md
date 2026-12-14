# Revision 2 audit changes

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Changes accepted from the technical audit

- New product direction: A language-neutral execution platform and notebook with typed shared data, explicit dependencies, independently replaceable adapters, deterministic run planning, streaming, RPC calls and a headless SDK/CLI.
- Early architecture, threat model and feasibility proofs; later epic IDs are not chronological.
- Concrete engineering slices with non-uniform task counts, feature-specific implementation, normal/failure scenarios and explicit handoff.
- Separate start and integration dependency graphs; actual release completion waits on all prior work.
- Operational design and rehearsals early; actual hosting, staging and production launch strictly final.
- Provisional measurable benchmark: 1,000-cell DAG and multi-gigabyte streamed synthetic data; measure scheduling p95, throughput, peak RSS and cancellation. Start with 1GB batch flow, target bounded working memory rather than loading full datasets.

## Scope and remaining planning uncertainty

This revision retains the original functional requirements, except where superseded by the accepted product direction. Original broad tasks remain integration envelopes, not parallel duplicate implementations. The release epic numbers changed because the planning repositories were not published. No existing code or completion history was migrated.

The previous audit's indicative task-count target was a decomposition estimate, not a quota. This revision contains 133 tasks, not a claim that all remaining fine-grained work is exhausted. Domain and feasibility owners may split complex tasks further after concrete contracts and benchmarks exist. No implementation, external approval, hardware qualification or publication has been performed by this revision.

## Graph corrections

No integration dependency cycles required removal.
