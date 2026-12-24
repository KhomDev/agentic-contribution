# Kora: `solana-foundation/kora`

Sources: `CONTRIBUTING.md`, `CLAUDE.md`, `AGENTS.md`, `SECURITY.md`,
`.github/PULL_REQUEST_TEMPLATE.md` and `justfile` from `main`, read 2026-11-28; template and CONTRIBUTING re-read 2026-12-11,
`justfile` 2026-12-24.

## Agent rules block

```text
You are contributing to Kora, the Solana Foundation's fee-payer relayer
(paymaster). It signs transactions with a funded fee payer whose contents it
does not control. Fee-theft, mispricing, skipped assertions or signer-handling
bugs are security issues: they go only to the private note and through
GitHub's private advisory (SECURITY.md). Never into an issue, PR, branch,
test name or comment.

1. ISSUE FIRST. Open an issue and wait for a maintainer to label it `accepted`
   before a PR. The PR must say `Fixes #<issue>`. CI labels PRs without that
   `needs-issue` and closes them. The only exception is typo, broken-link or
   comment-only fixes, which declare `Linked issue: trivial`. Target `main`
   from `feat/*`, `fix/*`, `chore/*` or `hotfix/*` (CI rejects `release/*`).
   Never inline secrets; signers.toml references them by `*_env` names only.

2. SIGNED COMMITS are required. Do not add a `Generated with Claude Code`
   footer, a `Co-Authored-By: Claude` trailer, a `cursor/` or `codex/` branch
   name, or the `Authored by KhomDev with AI assistance.` line: CI labels
   those `ai-unreviewed` and closes PRs left in that state. The template no
   longer has an AI disclosure section (removed in #821, 2026-12); leave no
   tool attribution anywhere. Never bypass pre-commit hooks (`just fmt`, TS
   format, conventional-commit validation) with `--no-verify`.

3. TITLE: conventional commits, because the changelog and version bump are
   generated from them: `fix(payment): ...`, `fix(cli): ...`, `feat(rpc): ...`,
   `docs: ...`. Fill every template section. Resolve Greptile comments before
   maintainers review. Read CLAUDE.md before changing validation, fees or
   signing: new fee-payer policy flags must default to `false` and carry
   drain-safety property tests under
   `crates/lib/src/validator/transaction_validator/fee_payer_policy_props/`.

4. BEFORE HANDING BACK: `just check` and `just unit-test`. Also run
   `just integration-test` when you touch validation, signing, fees or the
   RPC surface. TypeScript SDK changes: `just install-ts-sdk`,
   `just build-ts-sdk`, `just unit-test-ts`. Do not bump the Rust toolchain,
   Solana CLI or package-manager versions as part of another change. Public
   work is docs, CLI, examples, tests and fail-safe behaviour; anything that
   could steal or misprice fees stays private.
```

## Orchestrator notes

| Item | Rule |
|---|---|
| Lane | Issue lane first, same `accepted` / `Fixes #` rule as program-examples |
| Off limits (public) | Fee-theft, mispricing, skipped fee-payer assertions, signer-handling or drain-guard bypasses: private security note only, then SECURITY.md (GitHub advisory). Do not hint at them in issues, PRs or tests |
| Template | `## Linked issue`, `## What and why`, `## Testing` (AI disclosure section removed in #821) |
| Footer / trailer | Forbidden (`pr_footer: "none"`, `commit_trailer: "none"`). No disclosure section since #821 |
| Signed commits | Required (`process.signed_commits`) |
| Changelog | release-please since #870 (2026-12): do not hand-edit any `CHANGELOG.md` (root, `kora-deploy`, `sdks/ts`) or bump versions. `docs`, `test` and `refactor` titles no longer appear in it |
| Security | SECURITY.md: private advisory, typically a response within 72 hours |
| Agent docs | AGENTS.md points at CLAUDE.md; treat CLAUDE.md as binding. It documents Lighthouse no-op on signAndSend, ungated drain guards, payment-destination stability, V0 lookup-table resolution and middleware order |
| Fork | `KhomDev/kora` (created 2026-11-28, operator-approved). `verify/*` branches for oss-ci only; never push to upstream. |
| Budget | 1 open PR |
