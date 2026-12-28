# Publishing Rust crates to crates.io

> Last verified: 2026-12-28 · Applies to: Cargo 1.100.1, crates.io as of 2026-12-28 · Status: verified
> Sources: [Cargo Book: Publishing on crates.io](https://doc.rust-lang.org/cargo/reference/publishing.html), [Cargo Book: Manifest metadata](https://doc.rust-lang.org/cargo/reference/manifest.html#package-metadata), [cargo publish](https://doc.rust-lang.org/cargo/commands/cargo-publish.html), [crates.io PR #15413](https://github.com/rust-lang/crates.io/pull/15413)

## Required and recommended metadata

- crates.io requires `description` and either `license` or `license-file`.
  Cargo warns when `description`, `license`/`license-file`, `documentation`,
  `homepage`, or `repository` are missing.
- `license` is an SPDX 2.3 expression (for example `MIT OR Apache-2.0`).
  Use `license-file` only for a nonstandard license.
- crates.io now rejects a missing or case-mismatched README declared by the
  package. Put `README.md` in each package root (or point `readme` at the
  packaged path); `readme = true` means `README.md`.
- Discovery fields: `repository`, `homepage` (only if a dedicated site exists,
  otherwise omit), `readme`, `keywords` (max 5, ASCII, max 20 chars each), and
  `categories` (max 5, exact crates.io slugs). Omit `documentation` to let
  crates.io link to docs.rs automatically.
- Set `rust-version` to the real MSRV and test it. Edition 2024 needs Rust
  1.85+, but transitive dependencies can raise the effective MSRV.
- `authors` is deprecated; do not rely on it.

## First-time setup

- A crates.io account requires GitHub login and a verified email address. Create
  an API token at <https://crates.io/settings/tokens>; `cargo login` stores it
  in `~/.cargo/credentials.toml`. Treat the token as a secret and revoke it if
  leaked.
- Crate names are allocated first-come-first-served. Check the desired name on
  crates.io before committing to it.

## Packaging and verification

- `cargo package --list` shows the files that will be packaged;
  `cargo package --workspace --list` does the same for all workspace members.
- `cargo publish --dry-run` (or `cargo package`) runs the checks, builds the
  `.crate`, and verifies it without uploading. Inspect `target/package/` and the
  generated archive.
- Package contents come from VCS rules, so ignored files are omitted. Use
  `include`/`exclude` to control extra files. Sub-packages (directories with a
  `Cargo.toml`), `target/`, and subpackage trees are always excluded; Cargo
  always includes the package `Cargo.toml`, a minimized `Cargo.lock`, and a
  declared `license-file`.
- crates.io limits a `.crate` upload to 10 MB.
- The working tree must be clean for a real publish (and for dry-run unless
  `--allow-dirty`). Commit before publishing.
- Publishing is permanent: a version cannot be overwritten and code cannot be
  deleted. Bump the version deliberately, keep a changelog, and tag the release
  commit.

## Workspace publishing and path dependencies

- For a publishable crate that depends on a workspace sibling, the dependency
  needs both `path` and `version`. With inherited workspace dependencies, add
  `version = "..."` to the `[workspace.dependencies]` entry; the published
  manifest drops `path` and resolves the version from crates.io.
- `cargo publish --workspace` publishes all workspace members; `-p`/`--package`
  selects individual packages and `--exclude` removes packages. Publish leaves
  first (model/database/protocol before the crates that depend on them). If a
  dependent fails during verify because the dependency is not yet visible in
  the index, wait for index propagation and retry.
- Every path dependency in the published graph must itself be published, unless
  the dependency is rewritten. Mark private crates with `publish = false`.
  Publishing binaries follows the same rule: their internal dependencies must be
  available on the registry.
- `cargo package --workspace` resolves sibling `path + version` dependencies
  against the local workspace, which is useful for pre-publish checks.

## Versions and release workflow

- Follow SemVer. `0.0.0` is a placeholder and should not be a first release;
  use `0.1.0` or an explicit pre-release such as `0.1.0-alpha.1`.
- Windows and other targets are not verified by a Linux-only build; a package
  that is Unix-only should say so in its description/README and metadata.
- In a multi-crate workspace, keep versions and sibling requirement versions in
  sync. Tools such as `cargo-release` or `release-plz` can automate the bump and
  publish order; `cargo publish --workspace` plus a token in CI is the minimal
  manual alternative.
- Keep API tokens out of source and logs. For CI, inject the token as a secret
  environment variable.

## Common failures

- `all dependencies must have a version requirement specified when publishing`:
  a path/workspace dependency has no `version`.
- Manifest warning about `description`, `license`, `repository`: metadata is
  incomplete.
- Missing/README case mismatch: add or correct the README at the declared path.
- Dirty working directory: commit first; do not bypass with `--allow-dirty` for
  an actual release.
- Name or version already taken: names are first-come-first-served and versions
  are immutable.
