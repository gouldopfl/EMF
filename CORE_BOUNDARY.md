# Core Boundary Contract (`gouldopfl/EMF`)

1. **Provider-Neutral Core Only:** This repository contains exclusively domain-agnostic workflow, document ingestion, persistence, and security primitives.
2. **Zero Domain or Adapter Leaks:** Domain-specific healthcare, government, or proprietary adapter logic belongs strictly in private downstream adapter repositories.
3. **Synthetic Data Only:** All fixtures, unit tests, and integration tests in this repository must use strictly synthetic, non-identifiable sample data.
4. **Security & Cryptographic Baseline:** All security controls align with NIST SP 800-53 and FIPS 140-3 approved primitives, enforced on every PR by `Semgrep Deterministic Gate` and `Grok Compliance & Boundary Gate`.
