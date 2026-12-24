# Solana program libraries: `solana-program/libraries`

Sources: `README.md`, `Makefile` and `.github/workflows/main.yml` from `main`,
read 2026-11-28 (`Makefile` re-read 2026-12-24). The repo has no CONTRIBUTING file or PR template.

## Agent rules block

```text
You are contributing to solana-program/libraries, the helper crates for Solana
on-chain programs (collections, discriminator, type-length-value,
tlv-account-resolution, pod, program-error, list-view, generic-token, and
their derive/JS siblings). Programs holding funds compile against these:
panics on malformed input and unpack errors are real bugs.

1. FAIL SAFELY ON BAD INPUT. A helper that panics, truncates, or writes a
   header after an allocation failure on malformed input is the bug class
   maintainers merge. Recent merges: `tlv-account-resolution: error instead
   of panicking on malformed input`, `type-length-value: don't write the
   entry header when alloc fails`, `tlv-account-resolution: return the unpack
   error in init and update`.

2. ONE CONCERN PER PR with a regression test. Do not bump the nightly
   toolchain or publish versions as an incidental part of a fix.

3. TITLE: `<crate>: <summary>`, for example
   `tlv-account-resolution: error instead of panicking on malformed input`,
   `collections: write wincode vec elements via schema to match reader`.
   Breaking changes use `pod!: ...`.

4. BEFORE HANDING BACK, on CI, through the Makefile for the crate you changed
   (`make format-check-<crate>`, `make clippy-<crate>`, `make test-<crate>`,
   and `make powerset-<crate>` / `make format-check-js-<crate>` when those
   targets apply). Nightly comes from `make rust-toolchain-nightly`
   (currently nightly-2026-01-22). Clippy denies warnings plus
   default_trait_access, arithmetic_side_effects, manual_let_else and
   used_underscore_binding. The reusable workflow is
   solana-program/actions `.github/workflows/main.yml`.
```

## Orchestrator notes

| Item | Rule |
|---|---|
| PR body | Prose is fine (no template) |
| Fit | On-chain helper libraries; malformed-input and unpack-error fixes are in-lane |
| Fork | `KhomDev/libraries` (created 2026-11-28, operator-approved). `verify/*` branches for oss-ci only; never push to upstream. |
| Budget | 1 open PR |
