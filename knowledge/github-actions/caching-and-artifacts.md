# Caching and artifacts in GitHub Actions

> Last verified: 2026-12-30 · Applies to: GitHub.com Actions as of 2026-12-30; actions/cache v6.1.0; Swatinem/rust-cache v2.9.3; actions/upload-artifact v7.0.2; actions/download-artifact v8.0.2 · Status: verified
> Sources: [Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching), [actions/cache README](https://github.com/actions/cache), [Swatinem/rust-cache README](https://github.com/Swatinem/rust-cache), [zizmor audits](https://docs.zizmor.sh/audits/)

## Cache versus artifacts

- **Cache** is a keyed store reused across workflow runs: dependency downloads
  and compiled dependencies. Entries are immutable; changing content requires a
  new key. Default repository limit is **10 GB** (configurable, billed above
  that), entries unused for **7 days** are evicted, and there are upload/download
  rate limits.
- **Artifacts** are per-run files used to pass data between jobs or retain logs
  and reports. They are not a cross-run dependency cache, require authentication,
  expire under retention policy, and should not replace GitHub Release assets for
  downloadable binaries.
- Current cache/artifact actions (`actions/cache` v6, `upload-artifact` v7,
  `download-artifact` v8) run on Node 24.

## Keys, matching, and scope

- `key` is matched exactly first, then by prefix, then through ordered
  `restore-keys`; the action restores the most recent matching cache. Use
  `hashFiles('Cargo.lock')` (or lockfiles) for exact keys and a broader prefix as
  fallback.
- Workflows can restore caches from the current branch and the default branch.
  PR runs use the merge ref and can restore base/default-branch caches, but their
  own cache writes are scoped to that PR merge ref. Sibling/child branches and
  different tags cannot share tag caches.
- `cache-hit` is true only on an exact key match; `fail-on-cache-miss` and
  `lookup-only` support restore-only checks.
- Never cache secrets, credentials, tokens, or files that contain them. Anyone
  who can open a PR can read caches in the base/default branch scope.

## Security and cache poisoning

- Caches are not signed or verified. A job that restores a poisoned cache can
  execute attacker-controlled build artifacts.
- Low-trust triggers (for example `pull_request_target`, `issue_comment`,
  `workflow_run`) get read-only cache access by default; only trusted triggers
  such as `push`, `workflow_dispatch`, and `schedule` can write default-branch
  caches. Where the `cache-mode` feature is available, set `read`/`none` for
  low-trust jobs and never grant `write` unless the job cannot process untrusted
  input.
- Write caches only from trusted branches/triggers. A common pattern is
  `save-if: ${{ github.ref == 'refs/heads/main' }}` so PRs restore and only main
  saves. This also avoids PR caches consuming the repository quota.
- **Publishing workflows should not restore build caches.** If a release or
  publish job restores build artifacts from a cache, a poisoned cache can end up
  in a published artifact. `zizmor` reports this as `cache-poisoning`. Prefer a
  cold, isolated build for releases; a cacheless tag build is slow but safer.

## Rust caching with Swatinem/rust-cache

- Install the Rust toolchain **before** the cache action; the cache key includes
  the installed `rustc` version. `actions-rust-lang/setup-rust-toolchain` can
  invoke Swatinem internally (`cache: true` by default), or you can run
  Swatinem explicitly.
- The action caches `~/.cargo` and workspace `target` directories, keys them by
  job id, toolchain, `Cargo.lock`/`Cargo.toml` hash, and relevant `CARGO`/`RUST`
  environment variables, and restores from earlier lockfile versions. Before
  saving it removes workspace crates, incremental artifacts, unused deps, and
  artifacts with mtime older than one week; it sets `CARGO_INCREMENTAL=0`.
- Useful inputs for CI:
  - `save-if: ${{ github.ref == 'refs/heads/main' }}` — PRs restore only.
  - `cache-on-failure: true` — keep dependency artifacts when tests fail.
  - `cache-bin: false` — skip `~/.cargo/bin` when no cargo-installed tools are
    needed; avoids caching toolchain shims.
  - `cache-targets`, `cache-all-crates`, `cache-workspace-crates` control what is
    cached; defaults cache dependency build artifacts, not workspace crates.
  - Use distinct `shared-key`/`key` values for matrix variants; concurrent jobs
    with the same key can race to save.
- For large embedded-database builds, reduce cache size and compile work:
  - Consolidate `cargo check`, `clippy`, and `test` into one job instead of
    separate cold jobs.
  - Disable debug info for CI dependencies with
    `CARGO_PROFILE_DEV_DEBUG=0` and `CARGO_PROFILE_TEST_DEBUG=0`, and set
    `CARGO_INCREMENTAL=0`; those `CARGO_*` values participate in the cache key.
  - Use `--locked` so the restored cache matches the lockfile.
  - Keep release builds out of the cache so they cannot evict CI caches or be
    poisoned.
- `actions/cache` versus `Swatinem/rust-cache`: use `Swatinem` for a Rust
  workspace; it understands Cargo fingerprints and cleanup. Use raw
  `actions/cache` only for extra directories such as a custom tool cache.
