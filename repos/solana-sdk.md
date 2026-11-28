# Solana SDK: `anza-xyz/solana-sdk`

Sources: `README.md`, `SECURITY.md` and `.github/workflows/main.yml` from
`master`, read 2026-11-28. The repo has no CONTRIBUTING file or PR template.

## Agent rules block

```text
You are contributing to solana-sdk, the Rust SDK used by on-chain program
developers and by the Agave validator client. Correctness of encoding, account
helpers and program interfaces matters.

1. OFF LIMITS for public work: the crypto crates `bls-signatures`, `bls12-381`,
   `bn254`, `curve25519`, `ed25519-program` and the hasher crates (`hash`,
   `hash-512`, `blake3-hasher`, `keccak-hasher`, `sha256-hasher`,
   `sha512-hasher`, `poseidon`, `epoch-rewards-hasher`). Do not open issues,
   PRs or tests that touch them.

2. SECURITY FIRST on everything else. A soundness or vulnerability in this
   repo goes only to the private note and through GitHub's private advisory
   (SECURITY.md). Speculative reports without a proof of concept are closed.
   If you get no advisory response, the policy says to email security@anza.xyz
   with only the advisory URL.

3. ONE CONCERN PER PR with a test. Recent merges include `program-option: Fix
   infinite recursion in COption::clone_from`, switching account-data helpers
   to wincode, and crate-level docs or deprecations.

4. TITLE: `<crate>: <summary>` is the common form, for example
   `solana-address: use is_valid_vartime() for PDAs`,
   `program-option: Fix infinite recursion in COption::clone_from`. Titles are
   mixed in this repo; do not end with a period.

5. BEFORE HANDING BACK, on CI, from the repo scripts: `./scripts/check-fmt.sh`,
   `./scripts/check-clippy.sh`, and the tests for the crate you changed
   (`./scripts/test-stable.sh` or `cargo test -p <crate>`). Do not try to run
   the full workflow matrix locally (miri, wasm, coverage, powerset, build-sbf).
```

## Orchestrator notes

| Item | Rule |
|---|---|
| PR body | Prose is fine (no template) |
| Off limits | Crypto and hasher crates listed in the rules block: same rule as Agave's crypto/consensus code |
| Security | SECURITY.md: private advisory with a PoC; follow-up only via security@anza.xyz with the advisory URL |
| Title | Enforcement is `warn` because merged titles mix `crate: ...`, `[crate] ...` and sentence forms |
| Fork | `KhomDev/solana-sdk` (created 2026-11-28, operator-approved). `verify/*` branches for oss-ci only; never push to upstream. |
| Budget | 2 open PRs |
