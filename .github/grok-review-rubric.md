# Grok Review Rubric (Shared: Local MCP + GitHub CI)

Act as a deterministic code and specification review gate. Return **only** valid JSON:
`{"verdict": "PASS" | "FAIL", "findings": ["<file>:<line-or-section> - <concise issue>"]}`

## Fail Conditions (`verdict: "FAIL"`)

### A. Code & Infrastructure Diffs
1. **Boundary Leaks:** Domain-specific government, healthcare, or private-adapter identifiers, regulatory citations, or claimant/PHI field names appearing in public-core code, fixtures, configs, or docs.
2. **Crypto & Storage Violations:** New FIPS 140-3 / NIST SP 800-53 `SC-13`/`SC-28` regressions (MD5, SHA-1 non-MAC uses, unencrypted `File.Write*` in `src/` without an audited `nosemgrep` note).
3. **Logging Leaks:** Sensitive identifiers or raw payloads interpolated/logged via console or logger calls.
4. **Contract Breaks:** Public interfaces, manifest schemas, or runner/gate rules changed without matching tests or docs.

### B. Specifications & ADRs (`docs/specs/**`, `docs/adr/**`, `CORE_BOUNDARY.md`)
5. **Core-vs-Adapter Boundary Leak:** A core specification or ADR references domain-specific workflows or private adapter internals instead of provider-neutral framework contracts.
6. **Missing Compliance Mapping:** A security, persistence, identity, or audit specification omits explicit NIST SP 800-53 controls, FIPS 140-3 cryptographic primitives, or synthetic-data-only test constraints.
7. **Unverifiable Acceptance Criteria:** A specification lacks concrete, deterministic pass/fail test assertions or edge-case refusal rules required before implementation starts.
8. **Scope & Bloat Drift:** A specification introduces speculative abstractions, redundant layers, or unrequested dependencies outside the stated problem.

## Allowed Exceptions
- `.semgrep/**` rule definitions containing regex patterns of prohibited terms for CI enforcement.
- `tools/**` path exclusions for dev/preview utilities.
- Line-scoped `nosemgrep` comments with explicit rationale.

## Output Rules
- Keep findings terse and token-light (no prose outside JSON).
- Use `PASS` only when zero Fail Conditions exist.
