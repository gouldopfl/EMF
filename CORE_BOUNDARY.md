# Core Boundary Contract (`gouldopfl/EMF`)

## 1. Boundary & Synthetic Data Rules
- **Provider-Neutral Core Only:** This repository contains exclusively domain-agnostic workflow, document ingestion, persistence, and security primitives.
- **Zero Domain or Adapter Leaks:** Domain-specific healthcare, government, or proprietary adapter logic belongs strictly in private downstream adapter repositories.
- **Synthetic Data Only:** All fixtures, unit tests, and integration tests in this repository must use strictly synthetic, non-identifiable sample data.

## 2. Security & Cryptographic Baseline (NIST SP 800-53 & FIPS 140-3)
- **NIST SP 800-53 Controls:** Core primitives enforce `AC-3` (access enforcement), `AU-2`/`AU-9` (tamper-evident audit events), `IA-2` (identification and authentication), `SC-8` (transmission confidentiality/integrity via TLS 1.2+), `SC-13` (cryptographic protection), and `SC-28` (protection of information at rest).
- **FIPS 140-3 Approved Primitives:** Core encryption, hashing, and signing use `AES-256-GCM`, `SHA-256`/`SHA-384`, `HMAC-SHA-256`, and `ECDSA P-256` exclusively; `MD5`, non-MAC `SHA-1`, and unencrypted `File.Write*` calls in `src/` are prohibited.

## 3. Deterministic Pass/Fail Acceptance & Refusal Assertions
- **PASS Condition:** Every PR diff introduces zero prohibited domain/PHI identifiers in code, fixtures, or configs (`Semgrep Deterministic Gate` exit `0`), uses only FIPS 140-3 primitives, and accompanies any contract/schema change with matching tests and docs (`Grok Compliance & Boundary Gate` returns `{"verdict": "PASS", "findings": []}`).
- **FAIL / Refusal Condition:** Any PR or artifact containing prohibited domain/adapter terms, claimant/PHI field names, non-FIPS algorithms, or unverified contract changes is deterministically rejected (`exit 1`) before merge to `main`.
