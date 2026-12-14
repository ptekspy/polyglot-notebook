# E3-T3 · Implement type evolution and adapters

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E3 · Cross-language type system](../E3.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/types` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Define compatible schema changes, nullable fields and explicit conversion operations.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T1 · Bootstrap reproducible workspace](../../E1-Workspace-and-reference-notebook/E1-Task-1-Bootstrap-reproducible-workspace/E1-Task-1.md) — Fresh checkout opens and runs a static reference notebook without cloud or Docker.
- [E22-T1 · Specify portable value algebra](../../E22-Formal-execution-and-trust-semantics/E22-Task-1-Specify-portable-value-algebra/E22-Task-1.md) — Python integer 9007199254740993 roundtrips through TypeScript bigint and SQL supported representation.
- [E22-T6 · Specify protocol capability negotiation](../../E22-Formal-execution-and-trust-semantics/E22-Task-6-Specify-protocol-capability-negotiation/E22-Task-6.md) — Worker and host choose common protocol and type capabilities.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E3-T2 · Implement validation and canonical encoding](../E3-Task-2-Implement-validation-and-canonical-encoding/E3-Task-2.md) — TypeScript and Python validators agree on test corpus.
- [E23-T1 · Implement exact integer and decimal codecs](../../E23-Shared-data-interchange-and-streaming/E23-Task-1-Implement-exact-integer-and-decimal-codecs/E23-Task-1.md) — Large bigint, money decimal and negative zero survive supported conversions.
- [E23-T2 · Implement temporal and timezone representation](../../E23-Shared-data-interchange-and-streaming/E23-Task-2-Implement-temporal-and-timezone-representation/E23-Task-2.md) — Ambiguous local DST fixture preserves selected fold and original zone.
- [E23-T3 · Implement missingness and null mapping](../../E23-Shared-data-interchange-and-streaming/E23-Task-3-Implement-missingness-and-null-mapping/E23-Task-3.md) — Record with absent field and explicit null roundtrips distinctly.
- [E23-T4 · Implement nested collections and cycle detection](../../E23-Shared-data-interchange-and-streaming/E23-Task-4-Implement-nested-collections-and-cycle-detection/E23-Task-4.md) — Nested mixed record encodes with canonical order and value hash.
- [E23-T9 · Implement value conversion diagnostics](../../E23-Shared-data-interchange-and-streaming/E23-Task-9-Implement-value-conversion-diagnostics/E23-Task-9.md) — TS number-to-decimal conversion prompts precision policy.
- [E3-T4 · Implement tagged canonical value hash](../E3-Task-4-Implement-tagged-canonical-value-hash/E3-Task-4.md) — Equivalent values yield stable hash across adapters.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Define compatible schema changes, nullable fields and explicit conversion operations. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** An added optional field remains compatible with declared consumers.

**Boundary input and expected result:** Incompatible column or timezone changes invalidate consumers.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] An added optional field remains compatible with declared consumers.
- [ ] Incompatible column or timezone changes invalidate consumers.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E23-T1 · Implement exact integer and decimal codecs](../../E23-Shared-data-interchange-and-streaming/E23-Task-1-Implement-exact-integer-and-decimal-codecs/E23-Task-1.md)
- [E23-T2 · Implement temporal and timezone representation](../../E23-Shared-data-interchange-and-streaming/E23-Task-2-Implement-temporal-and-timezone-representation/E23-Task-2.md)
- [E23-T3 · Implement missingness and null mapping](../../E23-Shared-data-interchange-and-streaming/E23-Task-3-Implement-missingness-and-null-mapping/E23-Task-3.md)
- [E23-T4 · Implement nested collections and cycle detection](../../E23-Shared-data-interchange-and-streaming/E23-Task-4-Implement-nested-collections-and-cycle-detection/E23-Task-4.md)
- [E23-T9 · Implement value conversion diagnostics](../../E23-Shared-data-interchange-and-streaming/E23-Task-9-Implement-value-conversion-diagnostics/E23-Task-9.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E4-T1 · Implement immutable value snapshots](../../E4-Shared-value-store/E4-Task-1-Implement-immutable-value-snapshots/E4-Task-1.md)
- [E5-T1 · Build explicit cell dependency graph](../../E5-Dependency-graph-and-invalidation/E5-Task-1-Build-explicit-cell-dependency-graph/E5-Task-1.md)
- [E6-T1 · Define versioned worker protocol](../../E6-Kernel-protocol-and-lifecycle/E6-Task-1-Define-versioned-worker-protocol/E6-Task-1.md)
- [E15-T1 · Implement typed output renderer](../../E15-Output-rendering-and-exploration/E15-Task-1-Implement-typed-output-renderer/E15-Task-1.md)
- [E19-T1 · Implement local file and dataset connectors](../../E19-Data-connectors-and-workspace-files/E19-Task-1-Implement-local-file-and-dataset-connectors/E19-Task-1.md)
- [E27-T1 · Qualify full four-language journey](../../E27-Local-production-readiness/E27-Task-1-Qualify-full-four-language-journey/E27-Task-1.md)
