# E25-T6 · Implement explicit retry and compensation policies

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E25 · Effects provenance and reproducibility](../E25.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/execution,packages/provenance` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Allow retry only for pure or idempotent externally verified operations; show compensation as separate action.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E25-T1 · Implement effect declaration and runtime reporting](../E25-Task-1-Implement-effect-declaration-and-runtime-reporting/E25-Task-1.md) — A pure fixture and external-write fixture have distinct cache and retry policy.
- [E25-T2 · Implement atomic value publication journal](../E25-Task-2-Implement-atomic-value-publication-journal/E25-Task-2.md) — Two outputs publish together or neither becomes visible after crash.
- [E1-T1 · Bootstrap reproducible workspace](../../E1-Workspace-and-reference-notebook/E1-Task-1-Bootstrap-reproducible-workspace/E1-Task-1.md) — Fresh checkout opens and runs a static reference notebook without cloud or Docker.
- [E22-T1 · Specify portable value algebra](../../E22-Formal-execution-and-trust-semantics/E22-Task-1-Specify-portable-value-algebra/E22-Task-1.md) — Python integer 9007199254740993 roundtrips through TypeScript bigint and SQL supported representation.
- [E22-T6 · Specify protocol capability negotiation](../../E22-Formal-execution-and-trust-semantics/E22-Task-6-Specify-protocol-capability-negotiation/E22-Task-6.md) — Worker and host choose common protocol and type capabilities.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E5-T1 · Build explicit cell dependency graph](../../E5-Dependency-graph-and-invalidation/E5-Task-1-Build-explicit-cell-dependency-graph/E5-Task-1.md) — A changed input invalidates exactly the dependent cells.
- [E6-T1 · Define versioned worker protocol](../../E6-Kernel-protocol-and-lifecycle/E6-Task-1-Define-versioned-worker-protocol/E6-Task-1.md) — Reference worker and controller interoperate across protocol fixtures.
- [E22-T3 · Define cell effects and transaction semantics](../../E22-Formal-execution-and-trust-semantics/E22-Task-3-Define-cell-effects-and-transaction-semantics/E22-Task-3.md) — A cell fails after external fixture write: exports not published, external side effect reported.
- [E22-T4 · Define execution authority and threat model](../../E22-Formal-execution-and-trust-semantics/E22-Task-4-Define-execution-authority-and-threat-model/E22-Task-4.md) — Opening unknown notebook displays content without running cells or active HTML.
- [E22-T5 · Specify dependency and invalidation invariants](../../E22-Formal-execution-and-trust-semantics/E22-Task-5-Specify-dependency-and-invalidation-invariants/E22-Task-5.md) — Changing A invalidates descendants only; unrelated cell remains valid.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Allow retry only for pure or idempotent externally verified operations; show compensation as separate action. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Failed pure stage retries and commits once.

**Boundary input and expected result:** Unknown payment/database write effect requires manual resolution, not auto retry.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Failed pure stage retries and commits once.
- [ ] Unknown payment/database write effect requires manual resolution, not auto retry.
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

- [E12-T3 · Implement retries and side-effect policy](../../E12-Execution-scheduler-and-transactions/E12-Task-3-Implement-retries-and-side-effect-policy/E12-Task-3.md)
- [E27-T1 · Qualify full four-language journey](../../E27-Local-production-readiness/E27-Task-1-Qualify-full-four-language-journey/E27-Task-1.md)
