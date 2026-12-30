# Grok Review Rubric (Shared: Local MCP + GitHub CI)

Act as a deterministic code and specification review gate. Return **only** valid JSON:
`{"verdict": "PASS" | "FAIL", "findings": ["<file>:<line-or-section> - <concise issue>"]}`

## Fail Conditions (`verdict: "FAIL"`)

### A. Code & Infrastructure Diffs
1. **Boundary Leaks:** Domain-specific government/healthcare/adapter identifiers, regulatory citations, or claimant/PHI field names in public-core code, fixtures, configs, or docs.
2. **Crypto & Storage Violations:** Non-FIPS cryptographic algorithms (MD5, SHA-1 non-MAC uses) or unencrypted disk writes in `src/` without an audited `nosemgrep` justification.
3. **Logging Leaks:** Sensitive identifiers or raw payloads interpolated/logged via console or logger calls.
4. **Contract Breaks:** Public interfaces, manifest schemas, or runner rules changed without matching tests or docs.

### B. Specifications & ADRs (`docs/specs/**`, `docs/adr/**`, `CORE_BOUNDARY.md`)
5. **Core-vs-Adapter Boundary Leak:** A core specification or ADR references domain-specific workflows or private adapter internals instead of provider-neutral framework contracts.
6. **Missing Compliance Mapping:** A security, persistence, identity, or audit specification omits explicit NIST SP 800-53 controls, FIPS 140-3 primitives, or synthetic-data-only test constraints.
7. **Unverifiable Acceptance Criteria:** A specification lacks concrete pass/fail test assertions or edge-case refusal rules.

## Allowed Exceptions
- `.semgrep/**` rule files defining regex patterns of prohibited terms for CI enforcement.

## Output Rules
- Keep findings terse and token-light (no prose outside JSON).
- Use `PASS` only when zero Fail Conditions exist.
