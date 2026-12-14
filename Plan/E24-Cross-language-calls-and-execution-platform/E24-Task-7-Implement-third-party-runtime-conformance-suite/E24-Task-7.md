# E24-T7 · Implement third-party runtime conformance suite

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E24 · Cross-language calls and execution platform](../E24.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/runtime,packages/sdk,apps/cli` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Publish standalone fixtures for execution, values, error, cancel, timeouts, restart and protocol negotiation.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E24-T1 · Define language-neutral RPC function descriptor](../E24-Task-1-Define-language-neutral-RPC-function-descriptor/E24-Task-1.md) — Python exports sum function callable from TS and SQL supported adapter.
- [E24-T3 · Implement cross-runtime error mapping](../E24-Task-3-Implement-cross-runtime-error-mapping/E24-Task-3.md) — Python exception reaches TS cell with source location and cause.
- [E24-T4 · Implement async cancellation and nested calls](../E24-Task-4-Implement-async-cancellation-and-nested-calls/E24-Task-4.md) — Cancelling caller terminates owned downstream work when supported.
- [E24-T6 · Implement runtime adapter discovery and compatibility](../E24-Task-6-Implement-runtime-adapter-discovery-and-compatibility/E24-Task-6.md) — Third-party adapter passes handshake and typed conformance cases.
- [E1-T1 · Bootstrap reproducible workspace](../../E1-Workspace-and-reference-notebook/E1-Task-1-Bootstrap-reproducible-workspace/E1-Task-1.md) — Fresh checkout opens and runs a static reference notebook without cloud or Docker.
- [E22-T1 · Specify portable value algebra](../../E22-Formal-execution-and-trust-semantics/E22-Task-1-Specify-portable-value-algebra/E22-Task-1.md) — Python integer 9007199254740993 roundtrips through TypeScript bigint and SQL supported representation.
- [E22-T6 · Specify protocol capability negotiation](../../E22-Formal-execution-and-trust-semantics/E22-Task-6-Specify-protocol-capability-negotiation/E22-Task-6.md) — Worker and host choose common protocol and type capabilities.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E6-T1 · Define versioned worker protocol](../../E6-Kernel-protocol-and-lifecycle/E6-Task-1-Define-versioned-worker-protocol/E6-Task-1.md) — Reference worker and controller interoperate across protocol fixtures.
- [E22-T3 · Define cell effects and transaction semantics](../../E22-Formal-execution-and-trust-semantics/E22-Task-3-Define-cell-effects-and-transaction-semantics/E22-Task-3.md) — A cell fails after external fixture write: exports not published, external side effect reported.
- [E22-T4 · Define execution authority and threat model](../../E22-Formal-execution-and-trust-semantics/E22-Task-4-Define-execution-authority-and-threat-model/E22-Task-4.md) — Opening unknown notebook displays content without running cells or active HTML.
- [E22-T5 · Specify dependency and invalidation invariants](../../E22-Formal-execution-and-trust-semantics/E22-Task-5-Specify-dependency-and-invalidation-invariants/E22-Task-5.md) — Changing A invalidates descendants only; unrelated cell remains valid.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Publish standalone fixtures for execution, values, error, cancel, timeouts, restart and protocol negotiation. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Reference adapter passes documented mandatory subset.

**Boundary input and expected result:** Unsupported optional feature is reported; mandatory mismatch blocks registration.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Reference adapter passes documented mandatory subset.
- [ ] Unsupported optional feature is reported; mandatory mismatch blocks registration.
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

- [E11-T3 · Implement extension discovery and version policy](../../E11-Additional-language-adapter-SDK/E11-Task-3-Implement-extension-discovery-and-version-policy/E11-Task-3.md)
- [E27-T1 · Qualify full four-language journey](../../E27-Local-production-readiness/E27-Task-1-Qualify-full-four-language-journey/E27-Task-1.md)
