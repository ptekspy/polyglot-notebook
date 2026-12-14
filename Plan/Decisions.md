# Decision register

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Accepted product direction

A language-neutral execution platform and notebook with typed shared data, explicit dependencies, independently replaceable adapters, deterministic run planning, streaming, RPC calls and a headless SDK/CLI.

Portable values, runtime-local handles and external effects are distinct. Atomic export publication does not roll back external writes. Use explicit typed conversion and effect declarations; unknown effects do not automatically retry.

These constraints supersede the previous plan where it conflicts. Engineering implementation choices remain proposals until reviewed. The new early contract epic [E22 · Formal execution and trust semantics](E22-Formal-execution-and-trust-semantics/E22.md) owns feasibility and formal interfaces.

## D1 · Shared type algebra

**Open for engineering verification.** Decide exact numeric, temporal, binary and table representations and unsupported objects.

Owner: [E3-T1 · Define shared value algebra](E3-Cross-language-type-system/E3-Task-1-Define-shared-value-algebra/E3-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D2 · Execution and trust

**Open for engineering verification.** Define trusted code, verified isolation, side effects and refusal rules before remote execution.

Owner: [E18-T1 · Implement notebook trust and consent](E18-Security-and-trust-boundaries/E18-Task-1-Implement-notebook-trust-and-consent/E18-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D3 · Kernel process protocol

**Open for engineering verification.** Choose framing, streaming and cancellation semantics across adapters.

Owner: [E6-T1 · Define versioned worker protocol](E6-Kernel-protocol-and-lifecycle/E6-Task-1-Define-versioned-worker-protocol/E6-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D4 · Reproducibility boundary

**Open for engineering verification.** Define pinned external data, package resolution, and what cannot be replayed.

Owner: [E13-T1 · Implement notebook environment manifest](E13-Reproducibility-and-environment-locking/E13-Task-1-Implement-notebook-environment-manifest/E13-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D5 · Runtime support

**Open for engineering verification.** Select actual language versions and adapter capabilities from test evidence.

Owner: [E11-T1 · Define adapter authoring SDK](E11-Additional-language-adapter-SDK/E11-Task-1-Define-adapter-authoring-SDK/E11-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.

## Cross-cutting open decisions

- Reference VM capabilities and benchmark hardware; capture actual evidence before claiming support.
- Shared contract versioning, schema migrations and data retention/recovery targets; decide early with domain owners.
- Final production provider and hosting region; defer procurement and provisioning until the terminal deployment epic.
- For regulated projects, qualified independent approval of scope, interfaces, safety, privacy and operational responsibilities; never substitute agent judgement for required approval.
