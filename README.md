# EMF Core Framework

Provider-neutral, zero-trust workflow and document orchestration framework.

## Repository Governance & Security Baseline
- **Boundary Contract:** Governed by [`CORE_BOUNDARY.md`](CORE_BOUNDARY.md). Domain-specific adapters and regulated datasets are strictly excluded from this repository.
- **Compliance Alignment:** Designed around NIST SP 800-53 security controls and FIPS 140-3 approved cryptographic primitives, tested exclusively against synthetic data.
- **Deterministic Merge Gates:** Every pull request targeting `main` must pass `Semgrep Deterministic Gate` (`.semgrep/public-boundary.yaml`) and `Grok Compliance & Boundary Gate` (`.github/grok-review-rubric.md`).
