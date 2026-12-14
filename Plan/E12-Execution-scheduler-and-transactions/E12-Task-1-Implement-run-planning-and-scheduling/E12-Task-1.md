# E12-T1 · Implement run planning and scheduling

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E12 · Execution scheduler and transactions](../E12.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/execution` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Execute topological dependency graph with bounded parallelism and deterministic run IDs.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T1 · Bootstrap reproducible workspace](../../E1-Workspace-and-reference-notebook/E1-Task-1-Bootstrap-reproducible-workspace/E1-Task-1.md) — Fresh checkout opens and runs a static reference notebook without cloud or Docker.
- [E22-T1 · Specify portable value algebra](../../E22-Formal-execution-and-trust-semantics/E22-Task-1-Specify-portable-value-algebra/E22-Task-1.md) — Python integer 9007199254740993 roundtrips through TypeScript bigint and SQL supported representation.
- [E22-T6 · Specify protocol capability negotiation](../../E22-Formal-execution-and-trust-semantics/E22-Task-6-Specify-protocol-capability-negotiation/E22-Task-6.md) — Worker and host choose common protocol and type capabilities.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E4-T3 · Implement retention and garbage collection](../../E4-Shared-value-store/E4-Task-3-Implement-retention-and-garbage-collection/E4-Task-3.md) — Removing obsolete runs reclaims only unreachable values.
- [E5-T3 · Implement incremental invalidation and scheduling plan](../../E5-Dependency-graph-and-invalidation/E5-Task-3-Implement-incremental-invalidation-and-scheduling-plan/E5-Task-3.md) — Unchanged pure branch stays cached while affected cells rerun.
- [E6-T3 · Implement cancellation and resource controls](../../E6-Kernel-protocol-and-lifecycle/E6-Task-3-Implement-cancellation-and-resource-controls/E6-Task-3.md) — Long-running fixture cancels and reports outcome.
- [E7-T3 · Implement dependency environment support](../../E7-Python-runtime-adapter/E7-Task-3-Implement-dependency-environment-support/E7-Task-3.md) — Notebook reproduces under a fresh Python environment.
- [E8-T3 · Implement pinned module environments](../../E8-JavaScript-and-TypeScript-adapter/E8-Task-3-Implement-pinned-module-environments/E8-Task-3.md) — Fresh locked Node environment runs reference cells.
- [E9-T3 · Implement transaction and connection semantics](../../E9-SQL-runtime-adapter/E9-Task-3-Implement-transaction-and-connection-semantics/E9-Task-3.md) — Explicit transaction commits only after successful run.
- [E10-T3 · Implement compile cache and dependency locks](../../E10-Rust-runtime-adapter/E10-Task-3-Implement-compile-cache-and-dependency-locks/E10-Task-3.md) — Repeated unchanged cell reuses valid build artifact.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Execute topological dependency graph with bounded parallelism and deterministic run IDs. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Independent cells execute concurrently and dependent cells wait.

**Boundary input and expected result:** Failed prerequisite blocks only affected dependants.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Independent cells execute concurrently and dependent cells wait.
- [ ] Failed prerequisite blocks only affected dependants.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- None.

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E12-T2 · Implement atomic export publication](../E12-Task-2-Implement-atomic-export-publication/E12-Task-2.md)
- [E12-T4 · Implement scheduler resource budget and fairness](../E12-Task-4-Implement-scheduler-resource-budget-and-fairness/E12-Task-4.md)
- [E27-T1 · Qualify full four-language journey](../../E27-Local-production-readiness/E27-Task-1-Qualify-full-four-language-journey/E27-Task-1.md)
