# cargo-binstall and binary releases on GitHub Actions

> Last verified: 2026-12-30 · Applies to: cargo-binstall 1.31.0; cargo-dist 0.34.0; taiki-e/upload-rust-binary-action 1.31.0; cargo-audit 0.23.0; GitHub.com Actions as of 2026-12-30 · Status: verified
> Sources: [cargo-binstall README](https://github.com/cargo-bins/cargo-binstall), [cargo-binstall SUPPORT.md](https://github.com/cargo-bins/cargo-binstall/blob/main/SUPPORT.md), [cargo-binstall action](https://github.com/cargo-bins/cargo-binstall/blob/main/action.yml), [cargo-dist](https://github.com/axodotdev/cargo-dist), [upload-rust-binary-action](https://github.com/taiki-e/upload-rust-binary-action), [GitHub runner images](https://github.com/actions/runner-images)

## What cargo-binstall does

- `cargo binstall` is a faster `cargo install`: it reads crate metadata from
  crates.io, looks for a prebuilt archive on the repository's release host
  (GitHub, GitLab, Bitbucket, SourceForge, Codeberg), then falls back to
  QuickInstall and finally building from source. `--no-confirm` makes it
  non-interactive for CI.
- It uses `GITHUB_TOKEN` or `GH_TOKEN` for GitHub API access when present. Useful
  flags: `--locked` (passed to source fallbacks), `--disable-telemetry`,
  `--strategies crate-meta-data,compile` (skip QuickInstall), and
  `--install-path`.
- A crate is only discoverable by normal `cargo binstall <crate>` after it is
  published on crates.io. Local manifests can be tested with
  `--manifest-path <Cargo.toml>`; `--pkg-url`, `--pkg-fmt`, and `--bin-dir`
  override packaged metadata for debugging.

## Installing cargo-binstall and tools in CI

- First-party action `cargo-bins/cargo-binstall` (v1.31.0) is composite and
  installs a prebuilt `cargo-binstall`. It verifies the downloaded installer
  with `gh attestation verify`; `verify-attestation` is `auto` by default, or
  `true`/`false`. The job token is passed only to `gh`. When verification is
  enabled, grant `attestations: read` (in addition to `contents: read`) so the
  attestations API call succeeds.
- Alternative: `taiki-e/install-action` (v2.91.13) installs many development
  tools from verified prebuilt releases, supports explicit versions and
  checksums, and falls back to cargo-binstall for unsupported tools.
- Example CI install:

  ```yaml
  permissions:
    contents: read
    attestations: read

  steps:
    - uses: actions/checkout@<sha>
    - uses: cargo-bins/cargo-binstall@<sha> # v1.31.0
      with:
        version: "1.31.0"
        verify-attestation: "true"
    - name: Install cargo-audit
      env:
        GITHUB_TOKEN: ${{ github.token }}
      run: >-
        cargo binstall --no-confirm --locked --disable-telemetry
        --strategies crate-meta-data,compile cargo-audit@0.23.0
  ```

- `rustsec/actions/cargo-audit-install` is the official RustSec installer and
  also uses cargo-binstall. It has no release tags, so pin it by commit
  (`1d0b89e904527e962e0423d2add11ea2208817bc` as of 2026-12-30).
- For CI tool installation, `--strategies crate-meta-data,compile` avoids the
  third-party QuickInstall host. For user installs, the crate's
  `disabled-strategies` metadata can do the same.

## Making a crate cargo-binstall-able

1. Publish the package to crates.io (provides the version, binary names, and
   repository URL).
2. Publish release assets for each supported target.
3. Ensure the release tag matches what the metadata expects. The explicit
   examples use `v{version}`.

By default, binstall tries package-name archive patterns such as
`{name}-{target}-v{version}`, `{name}-{version}-{target}`, and versionless
`{name}-{target}` under `/releases/download/v{version}/`. If a repository has
one binary whose name differs from the crate, it also tries archives named after
the binary before QuickInstall. Explicit metadata avoids ambiguity:

```toml
[package.metadata.binstall]
pkg-url = "{ repo }/releases/download/v{ version }/{ bin }-{ target }.tar.gz"
bin-dir = "{ bin }{ binary-ext }"
pkg-fmt = "tgz"
disabled-strategies = ["quick-install"]
```

- `pkg-url` is templated; useful variables include `{ repo }`, `{ name }`,
  `{ version }`, `{ bin }`, `{ target }`, `{ archive-suffix }`, `{ binary-ext }`,
  `{ target-arch }`, `{ target-os }`, and `{ target-env }`. `{bin}` in
  `pkg-url` enables one archive per binary (supported since binstall 1.29).
- `bin-dir` is the path inside the archive, not the install prefix. An archive
  with the binary and `LICENSE`/`README` at its root can use
  `bin-dir = "{ bin }{ binary-ext }"`. The default search list tries several
  leading-directory layouts, but an explicit path is safer.
- Spell the filename literally when the uploader emits `.tar.gz`. binstall's
  documented `archive-suffix` for the `tgz` format is `.tgz`, so relying on it
  for `.tar.gz` assets is easy to get wrong. An explicit `pkg-fmt = "tgz"`
  with a literal `.tar.gz` URL works.
- `disabled-strategies` can disable `quick-install`, `compile`, or
  `crate-meta-data`; aliases and per-target overrides are also supported.
- Test metadata against a local manifest with `--manifest-path`; a real test
  still requires a release or a local override URL.

## Building and uploading release archives

- `taiki-e/upload-rust-binary-action` (v1.31.0, composite) builds,
  archives, and uploads one binary per invocation:
  - default archive name is `$bin-$target` (`.tar.gz` on Unix), root-level
    contents unless `leading-dir: true`;
  - use `package`, `bin`, `target`, `locked: true`, `include: LICENSE,README.md`,
    `checksum: sha256`, `tar: unix`, `zip: none`;
  - it uploads with `gh release upload ... --clobber`, so reruns replace assets;
  - it supports `dry-run` and needs a release to already exist.
- Create a **draft** release first (`gh release create "$TAG" --draft
  --generate-notes`), upload assets, then publish with
  `gh release edit "$TAG" --draft=false`. A failed build leaves only a draft.
- Validate the tag against the manifest before building; for example, compare
  `vX.Y.Z` with the workspace version. Build with `--locked`. Do not restore
  build caches in the publishing workflow.
- `cargo-dist` (v0.34.0, also known as `dist`) is a heavier alternative: it
  plans and builds binaries, creates tarballs/installers, generates release CI,
  and publishes/hosts releases. Use it when you want generated installers and a
  fully managed release pipeline; for two simple binaries a small explicit
  workflow is easier to audit.
- Release binaries inherit the build runner's glibc floor. As of 2026-12-30,
  `ubuntu-22.04` is deprecated (unsupported 2027-04-17); `ubuntu-24.04` gives
  glibc 2.39; `ubuntu-latest` is Ubuntu 26.04. Native Linux x86_64 builds on
  `ubuntu-24.04` are straightforward; cross-compiling crates with C/C++/crypto
  dependencies is not.

## Related notes

- [Workflows and triggers](workflows-and-triggers.md) for tag filters and
  permissions.
- [Security and supply chain](security-and-supply-chain.md) for attestations,
  pinning, and audit policy.
- [Caching and artifacts](caching-and-artifacts.md) for why release workflows
  should not restore caches.
