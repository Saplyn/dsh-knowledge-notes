# Rust CI on GitHub Actions

> Last verified: 2026-12-30 · Applies to: Rust stable 1.101 / Cargo 1.101 (2026-12); actions-rust-lang/setup-rust-toolchain v2.0.2; Swatinem/rust-cache v2.9.3; actions/checkout v7.0.1; gitleaks 8.30.1; cargo-audit 0.23.0 · Status: verified
> Sources: [setup-rust-toolchain](https://github.com/actions-rust-lang/setup-rust-toolchain), [Swatinem/rust-cache](https://github.com/Swatinem/rust-cache), [Cargo and tooling](../rust/cargo-and-tooling.md), [dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching), [zizmor](https://docs.zizmor.sh/)

## Pipeline shape

- Keep cheap independent checks in separate jobs: formatting, gitleaks, cargo
  audit, and dependency review. They finish quickly and give fast feedback.
- Put `cargo check`, `clippy`, and `test` in **one** heavy job on the normal
  stable toolchain. Splitting them into parallel jobs multiplies cold builds of
  expensive dependencies (embedded databases, crypto/C++ crates) and cache
  storage.
- Make the heavy job restore the main-branch cache and only main write it.
  Security tools can be installed quickly with prebuilt binaries (see
  [security and supply chain](security-and-supply-chain.md) and
  [cargo-binstall and releases](cargo-binstall-and-releases.md)).
- Optionally add a separate MSRV job (`cargo check --locked`) using the declared
  `rust-version`. It needs its own toolchain cache; do not make it the main
  cache writer.

## Toolchain and checks

- `actions-rust-lang/setup-rust-toolchain` is a composite action; installs the
  toolchain and components, configures problem matchers, and can call
  Swatinem/rust-cache (`cache: true` by default). Its `build-warnings` input
  defaults to `deny`; set `build-warnings: ""` if you want clippy's `-D warnings`
  to be the only warning gate.
- `dtolnay/rust-toolchain` is a minimal composite alternative with explicit
  `toolchain`, `components`, and `targets` inputs.
- Install the toolchain before any cache action. Both toolchain and cache keys
  depend on the resolved compiler version.
- Standard locked checks:

  ```bash
  cargo fmt --all -- --check
  cargo check --workspace --all-targets --locked
  cargo clippy --workspace --all-targets --locked -- -D warnings
  cargo test --workspace --locked
  ```

  `--locked` prevents CI from silently rewriting `Cargo.lock`. `clippy
  --all-targets` covers tests, examples, and benches; keep `-D warnings` in CI
  so warnings do not accumulate.
- A minimal matrix can test stable plus the declared MSRV. On a matrix, set
  distinct cache keys per toolchain; avoid letting the MSRV job save the main
  cache.
- If the repository has a binary target, `cargo check` alone does not validate
  release packaging; run a release build in a tag workflow
  (see [cargo-binstall and releases](cargo-binstall-and-releases.md)).

## Caching for slow dependency graphs

- Use `Swatinem/rust-cache` with `save-if: ${{ github.ref == 'refs/heads/main' }}`
  and `cache-on-failure: true`; see
  [caching and artifacts](caching-and-artifacts.md) for key mechanics and cache
  poisoning rules.
- Reduce compile and cache size for CI-only builds with
  `CARGO_PROFILE_DEV_DEBUG=0` and `CARGO_PROFILE_TEST_DEBUG=0`, plus
  `CARGO_INCREMENTAL=0`. These variables are part of the cache key, so changing
  them requires a fresh cache.
- Do not cache release build artifacts in a tag publishing workflow; release
  builds are infrequent and the cache adds poisoning risk. Build the release
  job cold.
- Use `timeout-minutes` on the heavy job (for example 60 for checks/tests and
  more for a release build) so hung compilers fail rather than consuming the
  six-hour default.

## Actions snapshot (2026-12-30)

| Action | Version | Runtime |
| --- | --- | --- |
| `actions/checkout` | v7.0.1 | node24 |
| `actions/cache` | v6.1.0 | node24 |
| `actions-rust-lang/setup-rust-toolchain` | v2.0.2 | composite |
| `Swatinem/rust-cache` | v2.9.3 | node24 |
| `actions/upload-artifact` / `download-artifact` | v7.0.2 / v8.0.2 | node24 |
| `actions/dependency-review-action` | v5.0.1 | node24 |
| `gitleaks/gitleaks-action` | v3.0.0 | node24 |
| `cargo-bins/cargo-binstall` | v1.31.0 | composite |
| `taiki-e/upload-rust-binary-action` | v1.31.0 | composite |
| `taiki-e/install-action` | v2.91.13 | composite |

Pin actions to full commit SHAs (with version comments) or use an action
lockfile; verify `using:` in `action.yml` when adopting a new major version.
