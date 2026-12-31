# CLAUDE.md

Guidance for AI coding sessions that work on EMF Core, a provider-neutral workflow and document
orchestration framework.

## Read first

`CORE_BOUNDARY.md` binds every change. If this file and `CORE_BOUNDARY.md` disagree, the stricter rule
counts.

This repository is public. Write every commit, file, comment and pull request as something a stranger will
read.

## What belongs here

- Only domain-neutral workflow, document ingestion, persistence and security parts that any adapter can use
  unchanged.
- Domain logic, domain names and private adapter details stay in their own private repositories. This also
  covers comments, test names, sample data, commit messages and pull request text.
- Core never needs an adapter to build, start or be tested. Core defines the contract, and an adapter
  registers its own values.
- When in doubt, leave it out. Adding something later is easy. Taking back something published is not.

## Data and secrets

- Use synthetic, non-identifiable data only, in fixtures, tests, documents and examples.
- Never commit secrets, keys, tokens, passwords, real personal data, machine names, network addresses, or
  file paths that name a person.
- Never log sensitive identifiers or raw payloads.

## Security baseline

`CORE_BOUNDARY.md`, section 2, holds the full list. In short:

- Encrypt, hash and sign only with the approved primitives named there. MD5, SHA-1 outside a MAC, and
  unencrypted `File.Write*` calls in `src/` are not allowed.
- A specification for security, persistence, identity or audit names its NIST SP 800-53 controls and its
  FIPS 140-3 primitives.
- Never remove, weaken or make optional an existing protection to make a change easier.

## Before coding: specifications

1. Write or update the specification (`docs/specs/`) or decision record (`docs/architecture/`) first. Give it
   exact pass and fail conditions, and say what is refused.
2. Send it to `mcp__grok-reviewer__grok_spec_review` (`repo_path` and `path`).
3. Fix every finding and send it again until the answer is PASS. After three failed rounds, ask the owner.
4. Start coding only after the PASS.

## Changes and pull requests

- Work on your own branch from the current `main`. Never commit to `main`, and never force-push to it.
- Keep a pull request to one purpose. Add tests with every fix.
- A change to a public interface, a schema, a manifest or a gate rule comes with its tests and documents in
  the same pull request.
- Say what changed and why, in plain words.
- A review comes from a different session or person than the author.

## Merge gates

The active GitHub ruleset `30934817` protects `main`. A pull request can merge only when:

- `Semgrep Deterministic Gate` passes (`.github/workflows/semgrep.yml`, rules in `.semgrep/`);
- `Grok Compliance & Boundary Gate` passes (`.github/workflows/grok-gate.yml`, instructions in
  `.github/grok-review-rubric.md`);
- GitHub shows no Code Owner review as still required (`.github/CODEOWNERS` names the owners);
- the branch is up to date with `main`, and every review conversation is resolved.

Both gates start by themselves on every pull request to `main`, and again on every new push to that pull
request. A timeout or an error is not a pass.

Before a merge, also run `mcp__grok-reviewer__grok_merge_gate` locally on the pull request's newest commit.

`GROK_MODEL` sets the model for the automatic gate. Never change a gate, its rules, its instructions or the
ruleset to let a change through. Fix the change, or ask the owner.

Merge with squash. Never use `--admin` or `--auto`.
