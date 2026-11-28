# Surfpool: `solana-foundation/surfpool`

Sources: `README.md`, `CHANGELOG.md`, `.github/workflows/rust.yml` and
`.github/workflows/pr_title.yml` from `main`, read 2026-11-28. The repo has no
CONTRIBUTING file or PR template.

## Agent rules block

```text
You are contributing to Surfpool, the Solana Foundation's local mainnet-like
test network. Developers use it in place of solana-test-validator: a difference
from Agave's behaviour is a bug in Surfpool unless the docs say otherwise.

1. COMPARE WITH AGAVE. Before calling something a bug, show what Agave (the
   runtime, or solana-test-validator) does for the same request or transaction.
   Quote the Agave source or run both.

2. ONE CONCERN PER PR, small and testable. Recent merges include serving TPU
   QUIC so `solana program deploy` works with Agave 4.5, rejecting overflowing
   token balances, sanitising transactions before reading them as Agave does,
   and a time-travel overflow check.

3. TITLE: conventional commits, scope optional: `fix: ...`, `fix(core): ...`,
   `feat(scenarios): ...`, `ci: ...`. CI (pr_title.yml) requires this. Squash
   merges use the PR title as the commit on main, and release-please writes
   CHANGELOG.md from those titles. Do not edit CHANGELOG.md by hand.

4. BEFORE HANDING BACK, on CI: `cargo +nightly fmt --all -- --check`,
   `cargo clippy --workspace --all-targets`, `cargo build --features postgres`,
   and `cargo test --all --verbose --features "postgres,ignore_tests_ci"`.
   CI also runs `cargo deny check licenses` and needs libudev, clang and a
   Postgres 15 instance (SURFPOOL_TEST_POSTGRES_URL).
```

## Orchestrator notes

| Item | Rule |
|---|---|
| PR body | Prose is fine (no template). The title must be conventional; enforcement is `error` |
| Changelog | release-please from PR titles; do not hand-edit CHANGELOG.md |
| Fit | A local mainnet-like harness; a Surfpool vs Agave gap found while writing a PoC is a public bug here, but the PoC and its target stay private |
| Fork | `KhomDev/surfpool` (created 2026-11-28, operator-approved). `verify/*` branches for oss-ci only; never push to upstream. |
| Budget | 2 open PRs |
