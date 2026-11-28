# wincode: `anza-xyz/wincode`

Sources: `README.md` and `.github/workflows/ci.yml` from `master`, read
2026-11-28. The repo has no CONTRIBUTING file or PR template.

## Agent rules block

```text
You are contributing to wincode, Anza's fast bincode-compatible
serializer/deserializer, including wincode-derive and the fuzz harness under
`fuzz/`. It is used on untrusted inputs; length checks and in-place decode
must stay sound and compatible with bincode.

1. COMPARE WITH BINCODE. A decode or length result that differs from bincode
   on the same bytes is the bug class maintainers merge. Quote both behaviours
   and add a regression test or a fuzz case.

2. UNSOUNDNESS IS SECURITY. A memory-safety or unsound-decode issue goes only
   to the private note (and a GitHub advisory if you file one), never into an
   issue, PR, branch or test name. Public work is the failing-safe kind:
   length-check mismatches, derive panics on legal input, docs, and fuzz
   harness fixes. Recent public merges include `fix(len): validate length in
   write_bytes_needed to match write` and `fix(schema): check size before
   allocating for Vec`.

3. ONE CONCERN PER PR with a test. TITLE: prefer conventional commits with a
   scope, `fix(derive): ...`, `fix(len): ...`, `feat(schema): ...`.

4. BEFORE HANDING BACK, on CI: `cargo +nightly-2025-06-23 fmt --all -- --check`,
   `cargo +nightly-2025-06-23 clippy --all-targets --all-features -- -D warnings`
   (also `--no-default-features` and `--features alloc`),
   `cargo test --all-features --all-targets --no-fail-fast --workspace`,
   `cargo test --all-features --doc --no-fail-fast --workspace`, and
   `cargo deny check`. If you touched `fuzz/`, also fmt/clippy the fuzz
   manifest and a short `cargo +nightly fuzz run roundtrip` smoke. CI overrides
   RUSTFLAGS so builds are portable (do not rely on target-cpu=native).
```

## Orchestrator notes

| Item | Rule |
|---|---|
| PR body | Prose is fine (no template) |
| Fit | Serializer used by the Solana stack; length and allocation checks are in-lane. v0.1.2 had reviews by Neodyme, OtterSec and Asymmetric Research |
| Security | Unsoundness stays private; fail-safe length-check fixes have been merged in public |
| Title | Conventional commits preferred; enforcement is `warn` because some merged titles are untyped (`update fuzzing harness...`) |
| Fork | `KhomDev/wincode` (created 2026-11-28, operator-approved). `verify/*` branches for oss-ci only; never push to upstream. |
| Budget | 2 open PRs |
