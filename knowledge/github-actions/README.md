# Github Actions

## Topic index

| Topic | Use it for |
|---|---|
| [workflows-and-triggers.md](workflows-and-triggers.md) | Workflow YAML structure, events and filters, permissions, concurrency, expressions, runner images, and reusable workflows. |
| [caching-and-artifacts.md](caching-and-artifacts.md) | Cache versus artifacts, key matching and branch scope, cache poisoning defenses, and Rust-specific caching with Swatinem/rust-cache. |
| [security-and-supply-chain.md](security-and-supply-chain.md) | Least-privilege tokens, OIDC, action pinning and lockfiles, untrusted triggers, gitleaks, cargo audit, dependency review, Dependabot, CodeQL limits, and release integrity. |
| [cargo-binstall-and-releases.md](cargo-binstall-and-releases.md) | cargo-binstall mechanics and CI usage, package.metadata.binstall for binary-named release assets, release archive publishing, draft/publish flow, and cargo-dist tradeoffs. |
| [rust-ci.md](rust-ci.md) | Rust CI job layout, toolchain setup, locked check/clippy/test commands, caching for heavy dependency graphs, MSRV, and current action versions. |

## Additional resources

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
- [Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)
- [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
- [Workflow dependency lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles)
- [GitHub runner images](https://github.com/actions/runner-images)
- [actions/cache](https://github.com/actions/cache)
- [Swatinem/rust-cache](https://github.com/Swatinem/rust-cache)
- [gitleaks-action](https://github.com/gitleaks/gitleaks-action)
- [rustsec/actions cargo-audit-install](https://github.com/rustsec/actions/tree/main/cargo-audit-install)
- [cargo-binstall](https://github.com/cargo-bins/cargo-binstall)
- [cargo-binstall SUPPORT.md](https://github.com/cargo-bins/cargo-binstall/blob/main/SUPPORT.md)
- [taiki-e/upload-rust-binary-action](https://github.com/taiki-e/upload-rust-binary-action)
- [cargo-dist](https://github.com/axodotdev/cargo-dist)
- [dependency-review-action](https://github.com/actions/dependency-review-action)
- [zizmor](https://docs.zizmor.sh/)
