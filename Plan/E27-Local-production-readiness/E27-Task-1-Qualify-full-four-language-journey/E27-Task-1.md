# E27-T1 · Qualify full four-language journey

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E27 · Local production readiness](../E27.md)

**Phase:** Local production readiness · **Ownership:** `release,docs` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Run clean offline fixture, invalidation, cancellation, typed transfer and reproducibility on supported runtimes.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

All implementation and qualification tasks in the preceding epics must be complete. The [dependency graph](../../Dependencies.json) enumerates every prerequisite.

- [E1 · Workspace and reference notebook](../../E1-Workspace-and-reference-notebook/E1.md)
- [E2 · Notebook document schema](../../E2-Notebook-document-schema/E2.md)
- [E3 · Cross-language type system](../../E3-Cross-language-type-system/E3.md)
- [E4 · Shared value store](../../E4-Shared-value-store/E4.md)
- [E5 · Dependency graph and invalidation](../../E5-Dependency-graph-and-invalidation/E5.md)
- [E6 · Kernel protocol and lifecycle](../../E6-Kernel-protocol-and-lifecycle/E6.md)
- [E7 · Python runtime adapter](../../E7-Python-runtime-adapter/E7.md)
- [E8 · JavaScript and TypeScript adapter](../../E8-JavaScript-and-TypeScript-adapter/E8.md)
- [E9 · SQL runtime adapter](../../E9-SQL-runtime-adapter/E9.md)
- [E10 · Rust runtime adapter](../../E10-Rust-runtime-adapter/E10.md)
- [E11 · Additional language adapter SDK](../../E11-Additional-language-adapter-SDK/E11.md)
- [E12 · Execution scheduler and transactions](../../E12-Execution-scheduler-and-transactions/E12.md)
- [E13 · Reproducibility and environment locking](../../E13-Reproducibility-and-environment-locking/E13.md)
- [E14 · Editor and cell UX](../../E14-Editor-and-cell-UX/E14.md)
- [E15 · Output rendering and exploration](../../E15-Output-rendering-and-exploration/E15.md)
- [E16 · Debugging and inspection](../../E16-Debugging-and-inspection/E16.md)
- [E17 · Collaboration and revision control](../../E17-Collaboration-and-revision-control/E17.md)
- [E18 · Security and trust boundaries](../../E18-Security-and-trust-boundaries/E18.md)
- [E19 · Data connectors and workspace files](../../E19-Data-connectors-and-workspace-files/E19.md)
- [E20 · Interchange and publishing](../../E20-Interchange-and-publishing/E20.md)
- [E21 · Performance and reliability](../../E21-Performance-and-reliability/E21.md)
- [E22 · Formal execution and trust semantics](../../E22-Formal-execution-and-trust-semantics/E22.md)
- [E23 · Shared data interchange and streaming](../../E23-Shared-data-interchange-and-streaming/E23.md)
- [E24 · Cross-language calls and execution platform](../../E24-Cross-language-calls-and-execution-platform/E24.md)
- [E25 · Effects provenance and reproducibility](../../E25-Effects-provenance-and-reproducibility/E25.md)
- [E26 · Notebook engineering UX and verification](../../E26-Notebook-engineering-UX-and-verification/E26.md)

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- None.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Run clean offline fixture, invalidation, cancellation, typed transfer and reproducibility on supported runtimes. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Independent colleague obtains canonical expected summary without Docker or GPU.

**Boundary input and expected result:** Unsupported types and failed runs demonstrate exact diagnostics.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Independent colleague obtains canonical expected summary without Docker or GPU.
- [ ] Unsupported types and failed runs demonstrate exact diagnostics.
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

- [E27-T2 · Qualify security and compatibility](../E27-Task-2-Qualify-security-and-compatibility/E27-Task-2.md)
