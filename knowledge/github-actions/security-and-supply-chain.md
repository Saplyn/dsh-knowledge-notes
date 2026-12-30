# GitHub Actions security and supply-chain hardening

> Last verified: 2026-12-30 · Applies to: GitHub.com Actions as of 2026-12-30; gitleaks-action v3.0.0; gitleaks 8.30.1; cargo-audit 0.23.0; dependency-review-action v5.0.1; cargo-binstall v1.31.0 · Status: verified
> Sources: [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use), [GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token), [OIDC](https://docs.github.com/en/actions/concepts/security/openid-connect), [Workflow dependency lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles), [gitleaks-action](https://github.com/gitleaks/gitleaks-action), [cargo-audit-install](https://github.com/rustsec/actions/tree/main/cargo-audit-install), [dependency-review-action](https://github.com/actions/dependency-review-action), [zizmor](https://docs.zizmor.sh/)

## Least privilege and untrusted input

- Treat PRs, issues, commit messages, and fork branches as untrusted. A
  compromised action in a job can use that job's `GITHUB_TOKEN` and secrets.
- `GITHUB_TOKEN` is per job and expires with it. Start with `contents: read` and
  grant writes only to the jobs that need them; specifying any permission sets
  the unlisted ones to `none`. Fork PR runs get write permissions downgraded to
  read and no secrets.
- Avoid `pull_request_target` and `workflow_run` unless privileged context is
  actually required. Never check out or execute untrusted PR code in a
  privileged workflow; artifacts from untrusted runs are untrusted input too.
- Pass untrusted context values through `env:` and quote them; never interpolate
  `github.event.*` directly into shell `run:` scripts. Prefer actions that accept
  the value as an argument.
- Secrets belong in `env`, not command lines or logs. Use environments with
  required reviewers for sensitive deployments, and rotate/delete exposed
  values. Never put secrets in caches.
- OIDC (`id-token: write` plus a trust policy) issues short-lived cloud tokens
  instead of long-lived credentials. This removes long-lived cloud secrets but
  still requires tight subject/claim conditions in the provider's trust policy.

## Pinning and supply-chain policy

- Pin third-party actions to a full commit SHA with a version comment such as
  `# v3.0.0`. Tags and branches can move. Also check the action's runtime:
  prefer `using: node24` or composite actions; old `node20` actions are obsolete
  on current hosted runners.
- Workflow dependency lockfiles (`gh actions-lock`, stored at
  `.github/workflows/actions.lock`) pin every action commit, including
  transitive dependencies, and record source repository IDs. They do **not** pin
  reusable workflow calls, which must be referenced by full commit SHA. As of
  2026-12-30 this is a feature-gated GitHub.com capability; if it is unavailable,
  SHA pinning remains the baseline.
- Dependabot version updates cover both Cargo and GitHub Actions and can update
  commit-pinned action references. Dependabot **alerts** only cover semantically
  versioned action references, not SHA-pinned ones, so pair pinned actions with
  dependency review or a scheduled pin review.
- Set `persist-credentials: false` on `actions/checkout` unless later steps
  actually need git credentials (for example to push). Otherwise the job token
  remains in `.git/config` and can leak through artifacts. `zizmor`'s
  `artipacked` audit catches this.
- Use `CODEOWNERS` for `.github/workflows` on shared repositories so workflow
  changes require a trusted reviewer.
- Do not restore caches in publish/release workflows; a poisoned cache can
  become a published artifact. See [caching and artifacts](caching-and-artifacts.md).

## Secret scanning with gitleaks

- `gitleaks/gitleaks-action` v3.0.0 is a Node 24 action. Check out full history
  (`fetch-depth: 0`) so scans are not truncated. The action requires
  `GITHUB_TOKEN` for PR scans.
- A `GITLEAKS_LICENSE` is required for organization-owned repositories only;
  individually owned repositories do not need one.
- The action auto-detects `.gitleaks.toml` at the repository root. Set
  `GITLEAKS_VERSION` to pin the scanner: v3.0.0 defaults to 8.24.3; 8.30.1 was
  the current release on 2026-12-30 and the action's flags worked with it in
  local testing.
- PR review comments require `pull-requests: write`. To keep the job read-only,
  set `GITLEAKS_ENABLE_COMMENTS: "false"` and grant only `contents: read` plus
  `pull-requests: read`; findings still fail the job and appear in the summary
  and SARIF artifact.
- Full-history scanning matters: a secret removed in a later commit is still
  reachable in history. Rotate real leaks; gitleaks cannot revoke them.

## Rust dependency auditing

- `cargo audit` exits non-zero on vulnerabilities. Informational findings
  (unmaintained/unsound/yanked) are warnings by default; add `--deny warnings`
  only when the dependency tree is clean enough to enforce that.
- `.cargo/audit.toml` supports `[advisories] ignore = [...]`, target filters
  (`[target] arch`/`os`, or `--target-arch`/`--target-os`), output format, and
  yanked checks. Ignore only with a written reason (for example, an advisory in
  an optional feature or a transitive dependency that is not reachable), and
  revisit periodically. Do not hide findings silently.
- `rustsec/audit-check` is end-of-life (README marked EOL in December 2026) and
  v2.0.0 still declares Node 20. Migrate to
  [`rustsec/actions/cargo-audit-install`](https://github.com/rustsec/actions/tree/main/cargo-audit-install),
  which uses `cargo-binstall` and has no tags yet—pin it by commit (for example
  `1d0b89e904527e962e0423d2add11ea2208817bc` as of 2026-12-30). Alternatively
  install `cargo-audit` via `cargo-binstall` or `taiki-e/install-action` and run
  `cargo audit` directly.
- cargo-audit 0.23.0 is current as of 2026-12-30. Pin the tool version and pass
  `--no-confirm` plus `--strategies crate-meta-data,compile` when installing it
  with cargo-binstall to avoid the third-party QuickInstall source.

## Dependency review, Dependabot, and CodeQL

- `actions/dependency-review-action` v5.0.1 (Node 24) runs on `pull_request`
  (and PR-like events) and fails PRs that introduce vulnerable or disallowed
  dependencies. It works on public repositories and GitHub Advanced Security
  private repositories; the basic example needs `contents: read`. License
  checking is on by default; add `pull-requests: write` only if comments are
  enabled. Configure branch protection to require its check.
- Dependabot config can track both `cargo` and `github-actions`; group low-risk
  updates if the PR volume is high, and keep majors visible for review.
- CodeQL supports Rust only as a public preview as of 2026-12-30, requires a
  compiled-language build, and (per the open overlay/caching request) lacks
  incremental analysis and dependency caching in `codeql-action`. For a large
  embedded-database build it is expensive; evaluate it separately rather than
  making it a default required check.

## Release integrity

- Give `contents: write` only to jobs that create releases or upload assets.
  Create a draft release, upload all assets, then publish it; a failed build
  leaves only a draft.
- Consider `actions/attest-build-provenance` plus `gh attestation verify` for
  release archives. Artifact attestations link an artifact to its build
  instructions; they are not a guarantee that the code is secure.
- `cargo-bins/cargo-binstall` verifies its own downloaded installer with
  `gh attestation verify` when `verify-attestation` is enabled. Grant
  `attestations: read` so that verification can call the attestations API.
- For user-facing binaries, publish from project-controlled GitHub Releases and
  disable the third-party QuickInstall fallback where possible
  (`disabled-strategies = ["quick-install"]`). QuickInstall artifacts are not
  produced by your release workflow.
