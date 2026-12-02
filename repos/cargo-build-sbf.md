# cargo-build-sbf: `anza-xyz/cargo-build-sbf`

Sources: `README.md` and `.github/workflows/main.yml` from `master`, read
2026-11-28. The repo has no CONTRIBUTING file or PR template.

## Agent rules block

```text
You are contributing to cargo-build-sbf (and cargo-test-sbf), Anza's toolchain
for building Rust (and C) Solana programs. Build output and install behaviour
must stay reproducible and match the docs.

1. ONE CONCERN PER PR with a test. Recent merges include finding rustc.exe on
   Windows when a non-default tools version is requested, honouring
   SOLANA_PLATFORM_TOOLS_DIR, and install PATH warnings.

2. Do not bump platform-tools, MSRV or crate versions as an incidental part of
   a fix. Read the README for SBPFv3 (`--arch v3`) and tools-version pinning
   (`[package.metadata.solana] tools-version`, or `--tools-version`).

3. TITLE: conventional commits are welcome (`fix: ...`, `feat: ...`, `ci: ...`)
   but merged titles are mixed (`Harden tool installation`). Do not end with a
   period.

4. BEFORE HANDING BACK, on CI, through the repo wrappers: `./cargo nightly fmt
   --all --check`, `./cargo nightly clippy --workspace --all-targets --` with
   `-D warnings` plus the denied lints in `.github/workflows/main.yml`
   (default_trait_access, arithmetic_side_effects, manual_let_else,
   uninlined-format-args, used_underscore_binding), and `./cargo test
   --workspace`. CI also checks the crate MSRV. Nightly is set up by
   `./scripts/set-up-nightly-ci.sh`.
```

## Orchestrator notes

| Item | Rule |
|---|---|
| PR body | Prose is fine (no template) |
| Title | Enforcement is `warn` because merged titles mix conventional and sentence forms |
| Fork | `KhomDev/cargo-build-sbf` (created 2026-11-28, operator-approved). `verify/*` branches for oss-ci only; never push to upstream. |
| Budget | 1 open PR |

## Lessons

- 2026-12-02, PR #128 review: the maintainer called the diff sloppy. No comment that restates the code
  or says what the code "used to do", no explanatory comment in test fixtures, and say a thing once
  (the test, the fixture and the assert messages each said "must not panic"). Write tests in the
  `assert_cmd` predicate style already in `tests/crates.rs` (`.assert().failure().stderr(...)`).
