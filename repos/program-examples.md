# Program examples: `solana-foundation/program-examples`

Sources: `CONTRIBUTING.md`, `AGENTS.md` and `.github/PULL_REQUEST_TEMPLATE.md`
from `main`, read 2026-11-28.

## Agent rules block

```text
You are contributing to the Solana Foundation's official program examples, a
teaching repo: every example should be small enough to read in one sitting,
runnable standalone, and correct enough to copy. These are examples, not
production programs. A missing production hardening measure is a normal issue
or PR, not a vulnerability report.

1. ISSUE FIRST. Open an issue and wait for a maintainer to label it `accepted`
   before a PR. The PR must say `Fixes #<issue>`. CI labels PRs without that
   `needs-issue` and closes them. The only exception is typo, broken-link or
   comment-only fixes, which declare `Linked issue: trivial` in the template.
   Search existing issues and PRs first. Small PRs. Never commit secrets,
   keypairs or seed phrases; program keypairs belong in gitignored `keys/`.

2. SIGNED COMMITS are required on Solana Foundation repos. CI requests changes
   on unverified commits. Do not add a `Generated with Claude Code` footer, a
   `Co-Authored-By: Claude` trailer, a `cursor/` or `codex/` branch name, or
   the `Authored by KhomDev with AI assistance.` line: CI labels those
   `ai-unreviewed`, fails the check, and PRs left in that state are closed.
   AI disclosure is required in the PR template: check exactly one box and,
   if AI was used, name the tool and the extent.

3. TITLE: conventional commits (`fix(token-swap): ...`, `chore: ...`,
   `docs(...): ...`, `test(anchor): ...`). Fill every template section:
   Linked issue, What and why, Testing, AI disclosure. Resolve Greptile
   comments before maintainers review. You must be able to explain every line
   of the diff without an LLM.

4. BEFORE HANDING BACK: `pnpm install` then `pnpm check` (and `pnpm format` if
   you need to write), `cargo fmt` at the root, and the tests for the affected
   examples (`anchor test` for Anchor, `pnpm build-and-test` for native and
   Pinocchio). Do not bump rust-toolchain.toml, .nvmrc, packageManager, or an
   example's anchor_version / solana_version as part of another change. Follow
   AGENTS.md for the test stack (LiteSVM, no node:test, no bankrun) and the
   traps (resolver-2 features, kit 8 signer metas, no solana-program 5 in
   native examples). Prefer the shortest version that teaches the mechanism.
   Do not spread a change across every framework flavor unless it genuinely
   applies to all of them.
```

## Orchestrator notes

| Item | Rule |
|---|---|
| Lane | Issue lane first. Discovery may find a problem, but a PR still needs an `accepted` issue (or `Linked issue: trivial` for typo/link/comment-only) |
| Template | `## Linked issue`, `## What and why`, `## Testing`, `## AI disclosure`. Check exactly one disclosure box |
| Footer / trailer | Forbidden (`pr_footer: "none"`, `commit_trailer: "none"`). Disclosure lives only in the template checkboxes |
| Signed commits | Required (`process.signed_commits`) |
| Scope | Examples and their tests/docs only, not production programs |
| Security | Real vulnerabilities go through private reporting, not public issues. A missing hardening step in an example is a public issue or PR, and should flag the unsafe pattern in the example's docs |
| Fork | `KhomDev/program-examples` (created 2026-11-28, operator-approved). `verify/*` branches for oss-ci only; never push to upstream. |
| Budget | 2 open PRs |
