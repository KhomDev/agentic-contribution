# Codama: `codama-idl/codama`

Sources: `CONTRIBUTING.md` and `package.json` from `1.x`, read 2026-11-28. The
repo has no PR template.

## Agent rules block

```text
You are contributing to Codama, a TypeScript monorepo that generates clients,
CLIs and docs from Solana program IDLs. The default branch is `1.x` (the
current major). Do not retarget work at `main` or a future `2.x` line unless
the task says so.

1. NEVER EDIT GENERATED CODE BY HAND. Everything under a `generated/`
   directory is produced by `@codama-internal/spec-generators` from the pinned
   `@codama/spec`. CI runs `pnpm generate` and fails on any diff. Change the
   generator or the spec pin, then regenerate.

2. ONE CONCERN PER PR. User-facing changes need a changeset: `npx changeset
   add --empty`, then edit the file. One changeset per concern; entries start
   with a verb. Never edit CHANGELOG.md files (the release workflow generates
   them). Core packages version in lockstep; all public packages share the
   same major (the era, matching the branch name).

3. TITLE: conventional commits, for example
   `fix(library): validate root structure at the JSON boundary`. Recent 1.x
   merges follow that form; do not use a `[2.x]` prefix on this branch.

4. BEFORE HANDING BACK, on CI: `pnpm install`, `pnpm build`, `pnpm lint`
   (`oxlint && oxfmt --check`), `pnpm test`, then `pnpm generate` and confirm
   a clean tree (`test -z "$(git status --porcelain)"`). Node is >=20.18
   (CI uses 24); package manager is pnpm 10.15.1.
```

## Orchestrator notes

| Item | Rule |
|---|---|
| Default branch | `1.x`, not `main`. CI also runs on `main` and `[0-9]+.x`. Next-major work belongs on the line described in CONTRIBUTING / the spec repo's RELEASING.md, not on 1.x |
| PR body | Prose, plus a changeset file for user-facing changes |
| Changelog | Changesets; never hand-edit CHANGELOG.md |
| Sibling | `codama-idl/codama-rs` is the Rust sibling. It is not a target of this skill; mention it only if a TypeScript change needs a matching Rust fix, and stop for operator approval before adding it |
| Fork | `KhomDev/codama` (created 2026-11-28, operator-approved). `verify/*` branches for oss-ci only; never push to upstream. |
| Budget | 2 open PRs |
