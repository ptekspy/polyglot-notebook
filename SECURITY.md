# Security policy

This is a planning-stage open-source project. Do not publish credentials, private data or exploitable sensitive evidence in public issues. Use the repository's private vulnerability reporting facility if enabled; otherwise contact the maintainer privately before disclosure. Enable and document a supported security contact before release.

No claim that arbitrary objects or side effects can be transferred or replayed. Execution of trusted code is not a sandbox; untrusted execution requires a proven authorized isolation backend.

Only tested capabilities may be advertised. Critical/high security findings and material data-loss risks block release. Use synthetic fixtures and authorized systems only.

## Revised architecture constraints

Portable values, runtime-local handles and external effects are distinct. Atomic export publication does not roll back external writes. Use explicit typed conversion and effect declarations; unknown effects do not automatically retry.
