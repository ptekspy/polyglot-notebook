# E23-T5 · Implement Arrow-compatible table schema

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E23 · Shared data interchange and streaming](../E23.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/values,packages/arrow,tests/interchange` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Map nullable columns, decimals, timestamps, dictionary values and nested data to Arrow IPC; qualify supported types.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E23-T1 · Implement exact integer and decimal codecs](../E23-Task-1-Implement-exact-integer-and-decimal-codecs/E23-Task-1.md) — Large bigint, money decimal and negative zero survive supported conversions.
- [E23-T2 · Implement temporal and timezone representation](../E23-Task-2-Implement-temporal-and-timezone-representation/E23-Task-2.md) — Ambiguous local DST fixture preserves selected fold and original zone.
- [E23-T3 · Implement missingness and null mapping](../E23-Task-3-Implement-missingness-and-null-mapping/E23-Task-3.md) — Record with absent field and explicit null roundtrips distinctly.
- [E23-T4 · Implement nested collections and cycle detection](../E23-Task-4-Implement-nested-collections-and-cycle-detection/E23-Task-4.md) — Nested mixed record encodes with canonical order and value hash.
- [E1-T1 · Bootstrap reproducible workspace](../../E1-Workspace-and-reference-notebook/E1-Task-1-Bootstrap-reproducible-workspace/E1-Task-1.md) — Fresh checkout opens and runs a static reference notebook without cloud or Docker.
- [E22-T1 · Specify portable value algebra](../../E22-Formal-execution-and-trust-semantics/E22-Task-1-Specify-portable-value-algebra/E22-Task-1.md) — Python integer 9007199254740993 roundtrips through TypeScript bigint and SQL supported representation.
- [E22-T6 · Specify protocol capability negotiation](../../E22-Formal-execution-and-trust-semantics/E22-Task-6-Specify-protocol-capability-negotiation/E22-Task-6.md) — Worker and host choose common protocol and type capabilities.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E3-T1 · Define shared value algebra](../../E3-Cross-language-type-system/E3-Task-1-Define-shared-value-algebra/E3-Task-1.md) — Fixtures round-trip without unintended numeric precision loss.
- [E22-T3 · Define cell effects and transaction semantics](../../E22-Formal-execution-and-trust-semantics/E22-Task-3-Define-cell-effects-and-transaction-semantics/E22-Task-3.md) — A cell fails after external fixture write: exports not published, external side effect reported.
- [E22-T4 · Define execution authority and threat model](../../E22-Formal-execution-and-trust-semantics/E22-Task-4-Define-execution-authority-and-threat-model/E22-Task-4.md) — Opening unknown notebook displays content without running cells or active HTML.
- [E22-T5 · Specify dependency and invalidation invariants](../../E22-Formal-execution-and-trust-semantics/E22-Task-5-Specify-dependency-and-invalidation-invariants/E22-Task-5.md) — Changing A invalidates descendants only; unrelated cell remains valid.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Map nullable columns, decimals, timestamps, dictionary values and nested data to Arrow IPC; qualify supported types. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Python table imported into SQL retains schema and exact null count.

**Boundary input and expected result:** Unsupported extension type reports incompatibility.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Python table imported into SQL retains schema and exact null count.
- [ ] Unsupported extension type reports incompatibility.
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

- [E4-T3 · Implement retention and garbage collection](../../E4-Shared-value-store/E4-Task-3-Implement-retention-and-garbage-collection/E4-Task-3.md)
- [E23-T6 · Implement streamed batch transfer](../E23-Task-6-Implement-streamed-batch-transfer/E23-Task-6.md)
- [E23-T8 · Implement lazy dataset descriptor](../E23-Task-8-Implement-lazy-dataset-descriptor/E23-Task-8.md)
- [E27-T1 · Qualify full four-language journey](../../E27-Local-production-readiness/E27-Task-1-Qualify-full-four-language-journey/E27-Task-1.md)
