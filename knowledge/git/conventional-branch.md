# Conventional Branch

> Last verified: 2026-12-21 · Applies to: Conventional Branch 1.1.0 · Status: verified
> Sources: [Conventional Branch](https://conventionalbranch.org/), [spec.json (v1.1.0)](https://conventionalbranch.org/v1.1.0/spec.json), [Enforce](https://conventionalbranch.org/enforce/)

Conventional Branch is a naming convention for Git branches that adds human-
and machine-readable structure to branch names. It is inspired by
[Conventional Commits](conventional-commits.md) but standardizes branch names
instead of commit messages; it is a team/tooling convention, not a Git feature.
The purpose is to make a branch's intent obvious, to let CI/CD pipelines trigger
on branch type (for example deploy from `release/*`), and to keep large teams
consistent. The specification is published under CC BY 4.0 and is versioned
(currently 1.1.0).

## Format and types

- Trunk branches (`main`, `master`, `develop`) have no prefix.
- Every other branch is `<type>/<description>`.

| Type | Aliases | Use for |
|---|---|---|
| `feature/` | `feat/` | New features |
| `bugfix/` | `fix/` | Bug fixes |
| `hotfix/` | — | Urgent production fixes |
| `release/` | — | Release preparation (typically `release/v1.2.0`) |
| `chore/` | — | Non-code work: dependencies, docs, config |
| `ai/`, `claude/`, `codex/`, `copilot/`, `cursor/` | — | Branches created by AI coding agents (since v1.1.0) |

- The branch type set is deliberately smaller than Conventional Commits:
  maintenance such as docs, build, CI, style, and refactors goes under `chore/`.
- AI agent prefixes record that an agent (or which agent) created the branch;
  `ai/` is the vendor-neutral fallback for any agent without a dedicated prefix.
  Agents should use one when they create a branch on their own rather than at a
  person's direction.

## Description grammar

- Lowercase letters `a-z`, digits `0-9`, hyphens, and dots only. No uppercase,
  spaces, underscores, or other special characters.
- Hyphens separate words; dots are allowed inside segments, typically for
  version numbers (`release/v1.2.0`, `chore/upgrade-node-v20.11`).
- Hyphens and dots must not be consecutive, and must not lead or trail the
  description: `feature/new--login`, `feature/-new-login`, `release/v1.-2.0`, and
  `release/v1.2.0.` are invalid.
- Keep the description descriptive but concise. If the work has a ticket
  number, include it in lowercase in the description
  (`feature/issue-123-new-login`); `PROJ-123` becomes `proj-123`.
- The published regex in `spec.json` is the authoritative validator. Fetch and
  pin it rather than copying prose:

```text
^(?:main|master|develop|(?:feature|feat|bugfix|fix|hotfix|release|chore|ai|copilot|cursor|claude|codex)/[a-z0-9]+(?:\.[a-z0-9]+)*(?:-[a-z0-9]+(?:\.[a-z0-9]+)*)*)$
```

- ABNF equivalent: `prefixed-branch = type "/" description`,
  `description = desc-segment *("-" desc-segment)`,
  `desc-segment = 1*(ALPHA / DIGIT) *("." 1*(ALPHA / DIGIT))`, with
  `ALPHA = %x61-7A` (only lowercase `a-z`).
- The regex uses a portable subset (no lookaround or backreferences) so it
  compiles under RE2 and PCRE and works in GitHub, GitLab, Python, JavaScript,
  and Go alike. POSIX `grep -E` does not understand `(?:`, so shell hooks rewrite
  non-capturing groups as plain groups.

## Versions, extensions, and compatibility

- Current version is 1.1.0. It adds the AI agent source prefixes and a versioned
  website; every 1.0.0 branch name remains valid (no breaking changes). Pin a
  versioned spec URL such as `https://conventionalbranch.org/v1.1.0/spec.json`
  so a future release cannot silently change what tooling accepts.
- The type set is fixed for conformance: an unlisted prefix such as
  `unknown/some-task` is invalid under the specification itself. A team needing
  more types (for example `experiment/` or `dependabot/`) must list them
  explicitly in its validator and document them, so people and tooling agree.
- Long-lived environment branches beyond the three trunk names (for example
  `staging` or `production`) are team-specific extensions outside the grammar;
  name them consistently within a project.
- Git refs are files under `.git/refs/heads/` on case-insensitive default
  filesystems (macOS, Windows), so `Feature/login` and `feature/login` can
  collide or diverge across clones. Lowercase-only avoids that and makes
  case-sensitive tool matching (`release/*`) simple.

## Enforcement and tooling

Enforcement has two layers: local checks catch mistakes early but can be
skipped; server-side rules cannot be bypassed but only trigger on push. CI
checks report in the pull request. All configurations use the same regex from
`spec.json`.

- **[commit-check](https://github.com/commit-check/commit-check)**: pre-commit
  hook `check-branch`; `conventional_branch = true` is the default. Its default
  type list is a superset of the spec (it also accepts Conventional Commits
  types such as `docs/`, plus `dependabot/`, `renovate/`, and `agents/`), so
  configure `commit-check.toml` with the exact `allow_branch_types`,
  `require_description_grammar = true` (commit-check 2.19+), and
  `allow_branch_names` to match the spec. `ignore_authors` skips bots. The
  same binary works as `commit-check --branch` on any CI that runs Python.
- **commit-check-action** on GitHub Actions checks branch names by default,
  can check commit messages with `message: true`, and can post PR comments. It
  reads the same `commit-check.toml`.
- **GitHub rulesets** (`branch_name_pattern` rule) reject non-conforming
  branches outright. Import the JSON in Settings → Rules → Rulesets, or use
  `gh api repos/OWNER/REPO/rulesets --method POST --input file.json`. Start
  with `"enforcement": "evaluate"` to measure impact, then switch to
  `"active"`. Available on public repositories on every plan and private
  repositories with GitHub Pro, Team, or Enterprise Cloud.
- **GitLab push rules** reject at `pre-receive`, before the push reaches the
  server, but require Premium or Ultimate; the default branch is always
  allowed. On Free, run the regex in a CI job against
  `CI_MERGE_REQUEST_SOURCE_BRANCH_NAME`. GitLab evaluates in multiline mode
  (irrelevant for valid branch names).
- **Bitbucket**: Data Center can run a pre-receive hook on the server; Cloud
  cannot, so a Pipelines job reports failure instead of refusing the push.
- **Git aliases** such as `git feature add login page` lowercase and replace
  spaces/underscores before creating the branch; they make correct naming
  easier but are not validation.

### Dependency and release bots

Bot branch names usually do not conform, for example
`dependabot/npm_and_yarn/lodash-4.17.21`, `renovate/lodash-4.x`, and
`release-please--branches--main`. Either exclude their branches from the check
(GitHub ruleset `exclude` patterns, or commit-check `ignore_authors`) or make
them fit:

- Renovate: set `"branchPrefix": "chore/"` and `"branchNameStrict": true`; add
  `"branchPrefixOld": "renovate/"` so existing pull requests are still found.
- Dependabot: `pull-request-branch-name` supports `prefix`, `template`,
  `word-separator`, and `branch-name-case`, but a scoped package name
  containing `/` still violates the grammar, so excluding Dependabot is the
  reliable choice.
- release-please has no branch-name option yet; leave it out of the check.
- `peter-evans/create-pull-request` accepts `branch`; pass a conforming value
  such as `chore/update-generated-files` instead of the default
  `create-pull-request/patch`.

### AI coding agents

- Add the convention to `AGENTS.md` or `CLAUDE.md`; the
  [Enforce page](https://conventionalbranch.org/enforce/) provides a copy-paste
  snippet, including the instruction to prefix agent-created branches with the
  agent's own prefix.
- Install the official agent skill with
  `npx skills add conventional-branch/conventional-branch --skill conventional-branch`.
- Validate tool implementations against the conformance fixtures at
  `https://github.com/conventional-branch/conventional-branch/blob/main/tests/fixtures.json`.

## Examples

| Valid | Invalid |
|---|---|
| `main`, `master`, `develop` | `Feature/Add-Login` (uppercase) |
| `feature/add-login-page`, `feat/add-login-page` | `feature/new--login` (consecutive hyphens) |
| `bugfix/fix-header-bug`, `fix/header-bug` | `feature/-new-login`, `feature/new-login-` (leading/trailing hyphen) |
| `hotfix/security-patch` | `release/v1.-2.0` (hyphen adjacent to dot) |
| `release/v1.2.0`, `chore/upgrade-node-v20.11` | `fix/header bug`, `fix/header_bug` (space/underscore) |
| `chore/update-dependencies`, `feature/issue-123-new-login` | `unknown/some-task` (unknown type) |
| `ai/refactor-auth-flow`, `copilot/add-login-page`, `cursor/fix-header-bug`, `claude/security-patch`, `codex/optimize-query` | |

## Related notes

- [Conventional Commits](conventional-commits.md) — commit message counterpart;
  branch and commit type vocabularies differ, and the two conventions are
  independent.
