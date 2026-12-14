# E4-T3 · Implement retention and garbage collection

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E4 · Shared value store](../E4.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/store` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Track live notebook revisions, run leases, output references and quotas.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T1 · Bootstrap reproducible workspace](../../E1-Workspace-and-reference-notebook/E1-Task-1-Bootstrap-reproducible-workspace/E1-Task-1.md) — Fresh checkout opens and runs a static reference notebook without cloud or Docker.
- [E22-T1 · Specify portable value algebra](../../E22-Formal-execution-and-trust-semantics/E22-Task-1-Specify-portable-value-algebra/E22-Task-1.md) — Python integer 9007199254740993 roundtrips through TypeScript bigint and SQL supported representation.
- [E22-T6 · Specify protocol capability negotiation](../../E22-Formal-execution-and-trust-semantics/E22-Task-6-Specify-protocol-capability-negotiation/E22-Task-6.md) — Worker and host choose common protocol and type capabilities.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E4-T2 · Implement large tabular and binary storage](../E4-Task-2-Implement-large-tabular-and-binary-storage/E4-Task-2.md) — A multi-million-row fixture transfers without loading all rows twice.
- [E23-T5 · Implement Arrow-compatible table schema](../../E23-Shared-data-interchange-and-streaming/E23-Task-5-Implement-Arrow-compatible-table-schema/E23-Task-5.md) — Python table imported into SQL retains schema and exact null count.
- [E23-T6 · Implement streamed batch transfer](../../E23-Shared-data-interchange-and-streaming/E23-Task-6-Implement-streamed-batch-transfer/E23-Task-6.md) — Rust produces 1GB synthetic table without whole-buffer memory allocation.
- [E23-T7 · Implement zero or low-copy local transport](../../E23-Shared-data-interchange-and-streaming/E23-Task-7-Implement-zero-or-low-copy-local-transport/E23-Task-7.md) — Two local workers read a large immutable buffer with bounded incremental memory.
- [E23-T8 · Implement lazy dataset descriptor](../../E23-Shared-data-interchange-and-streaming/E23-Task-8-Implement-lazy-dataset-descriptor/E23-Task-8.md) — SQL query reads only required partitions and reports materialization.
- [E4-T4 · Implement content-store publication lease](../E4-Task-4-Implement-content-store-publication-lease/E4-Task-4.md) — Concurrent readers see prior or complete new snapshot.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Track live notebook revisions, run leases, output references and quotas. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Removing obsolete runs reclaims only unreachable values.

**Boundary input and expected result:** Concurrent execution protects leased values.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Removing obsolete runs reclaims only unreachable values.
- [ ] Concurrent execution protects leased values.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E23-T5 · Implement Arrow-compatible table schema](../../E23-Shared-data-interchange-and-streaming/E23-Task-5-Implement-Arrow-compatible-table-schema/E23-Task-5.md)
- [E23-T6 · Implement streamed batch transfer](../../E23-Shared-data-interchange-and-streaming/E23-Task-6-Implement-streamed-batch-transfer/E23-Task-6.md)
- [E23-T7 · Implement zero or low-copy local transport](../../E23-Shared-data-interchange-and-streaming/E23-Task-7-Implement-zero-or-low-copy-local-transport/E23-Task-7.md)
- [E23-T8 · Implement lazy dataset descriptor](../../E23-Shared-data-interchange-and-streaming/E23-Task-8-Implement-lazy-dataset-descriptor/E23-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E6-T1 · Define versioned worker protocol](../../E6-Kernel-protocol-and-lifecycle/E6-Task-1-Define-versioned-worker-protocol/E6-Task-1.md)
- [E12-T1 · Implement run planning and scheduling](../../E12-Execution-scheduler-and-transactions/E12-Task-1-Implement-run-planning-and-scheduling/E12-Task-1.md)
- [E15-T1 · Implement typed output renderer](../../E15-Output-rendering-and-exploration/E15-Task-1-Implement-typed-output-renderer/E15-Task-1.md)
- [E17-T1 · Implement revision checkpoints and branches](../../E17-Collaboration-and-revision-control/E17-Task-1-Implement-revision-checkpoints-and-branches/E17-Task-1.md)
- [E19-T1 · Implement local file and dataset connectors](../../E19-Data-connectors-and-workspace-files/E19-Task-1-Implement-local-file-and-dataset-connectors/E19-Task-1.md)
- [E27-T1 · Qualify full four-language journey](../../E27-Local-production-readiness/E27-Task-1-Qualify-full-four-language-journey/E27-Task-1.md)
