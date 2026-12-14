# Release criteria and evidence gates

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Local qualification (before hosting)

- [ ] Reference journey works from fresh CPU-only checkout without Docker, AI/ML or paid external infrastructure.
- [ ] All feature tasks completed with actual positive, failure and integration evidence; unresolved unsupported combinations excluded from support claims.
- [ ] Early threat model and architecture decisions reviewed, high/critical security findings fixed and independently rechecked; permissions and recovery exercised.
- [ ] Reproducible artifacts, pinned dependencies, license/SBOM inventory, versioned migration and rollback; backup restored and verified locally. No credentials or private records committed.
- [ ] Operational topology, monitoring, capacity, failure drills, upgrade, incident response, operator/user docs and support matrix rehearsed with local fixtures.
- [ ] Performance: 1,000-cell DAG and multi-gigabyte streamed synthetic data; measure scheduling p95, throughput, peak RSS and cancellation. Start with 1GB batch flow, target bounded working memory rather than loading full datasets. Actual observed numbers and limitations must be recorded.

## Product-specific gate

Portable values, runtime-local handles and external effects are distinct. Atomic export publication does not roll back external writes. Use explicit typed conversion and effect declarations; unknown effects do not automatically retry.

Do not claim universal serialization, automatic external rollback, safe execution of untrusted code or perfect static dependency inference.

The local candidate and regulated/live approval are separate evidence: synthetic development is possible without access to live systems. Actual external authorizations, approved specialist reviews and security/operational evidence must exist before any affected production scope can launch. No unchecked approval can be inferred from a software test.

## Final hosting and deployment only

Follow [E28 · Hosting and final deployment](E28-Hosting-and-final-deployment/E28.md) only after [E27 · Local production readiness](E27-Local-production-readiness/E27.md) is complete. Select approved infrastructure, configure production secrets and network policies, provision hosted staging, rehearse rollback and restore, perform smoke checks, then launch approved scope. No production resources are created by this planning repository.
