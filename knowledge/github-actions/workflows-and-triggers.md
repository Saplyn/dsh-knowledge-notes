# GitHub Actions workflows, triggers, jobs, and reuse

> Last verified: 2026-12-30 · Applies to: GitHub.com Actions as of 2026-12-30; runner images of December 2026; actions/checkout v7.0.1; actions/cache v6.1.0 · Status: verified
> Sources: [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use), [Workflow dependency lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles), [Runner images](https://github.com/actions/runner-images), [Reusable workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)

Workflows are YAML files under `.github/workflows/`. An event starts a run; a run
contains jobs; each job executes on a fresh runner; a job's steps run
sequentially. Jobs run in parallel unless linked with `needs`. Check the event
semantics, permissions, and action runtimes rather than copying YAML from older
examples.

## Events and filters

- `push` filters with `branches`, `tags`, and `paths`; `pull_request` filters on
  the target branch. Path patterns must match the whole path.
- `pull_request` runs by default for `opened`, `synchronize`, and `reopened`.
  Other activity types (for example `closed` or `labeled`) need `types:`. A PR
  with merge conflicts does not trigger `pull_request` workflows. The checked-out
  code is the PR merge commit (`refs/pull/<N>/merge`), not the head branch.
- Fork PRs receive a read-only `GITHUB_TOKEN` and no repository secrets. A
  `pull_request` workflow is therefore the safe default for untrusted code.
- `pull_request_target` runs in the base repository's privileged context
  (write token, secrets). Do not check out or execute untrusted PR code there;
  `workflow_run` has similar risks with artifacts from untrusted runs.
- `workflow_dispatch` adds a manual trigger (and can be started with
  `gh workflow run`); inputs can be typed.
- `schedule` uses cron in UTC, runs only on the default branch, can be delayed,
  and is disabled in public repositories after 60 days without activity.
- `workflow_call` defines a reusable workflow; a caller job uses
  `jobs.<id>.uses: owner/repo/.github/workflows/file.yml@<ref>`.
- `merge_group` supports merge queues.
- A `paths`/`paths-ignore` filter can skip the whole workflow, which produces no
  check run. Avoid path filters on workflows required by branch protection, or
  keep an always-running job that reports the required status.

## Permissions and tokens

- `GITHUB_TOKEN` is created per job and expires when the job finishes. Set the
  least privilege at workflow level, for example:

  ```yaml
  permissions:
    contents: read
  ```

  Grant writes only on the jobs that need them (for example `contents: write`
  for a release job). Once any permission is specified, unspecified permissions
  are `none`.
- Fork PR runs have write permissions downgraded to read. Events created with
  `GITHUB_TOKEN` generally do not start new workflow runs, which prevents
  accidental recursive workflows.
- Secrets are not available to fork PRs. Pass sensitive values through `env`,
  never through command lines, and do not put them in caches.
- For `pull_request_target` and `workflow_run`, remember that the job token and
  secrets are privileged; treat all PR-controlled content as hostile.

## Concurrency and timeouts

- Cancel superseded PR runs while keeping main and release runs intact:

  ```yaml
  concurrency:
    group: ci-${{ github.workflow }}-${{ github.ref }}
    cancel-in-progress: ${{ github.event_name == 'pull_request' }}
  ```

- Never enable `cancel-in-progress` for a release/upload workflow.
- Default job timeout is 6 hours on hosted runners; set `timeout-minutes` on
  expensive builds so a hung step fails early.

## Expressions, contexts, and outputs

- `${{ ... }}` works in `if`, `env`, `with`, and `run`; contexts include
  `github`, `env`, `vars`, `secrets`, `inputs`, `needs`, `matrix`, `runner`,
  `steps`, and `job`. `hashFiles()` is useful for cache keys.
- Step outputs use `$GITHUB_OUTPUT`; environment variables use `$GITHUB_ENV`.
  Job outputs are consumed through `needs.<job>.outputs`.
- Never interpolate untrusted contexts (PR titles, commit messages, issue
  bodies) directly into shell `run:` strings. Assign them to an intermediate
  `env:` variable and quote it, or pass them as action arguments.
- `env` values cannot reference other variables in the same map.

## Runners and action runtimes

- `ubuntu-latest` is Ubuntu 26.04 as of December 2026. Pin `ubuntu-24.04` when
  reproducibility matters; `ubuntu-22.04` began deprecation on 2026-09-17 and is
  unsupported from 2027-04-17.
- Prefer actions that declare `using: node24` or are composite actions. Older
  `node20` actions are obsolete on current runners; for example
  `rustsec/audit-check` v2.0.0 was end-of-life and `gitleaks-action` v3 moved to
  Node 24.
- Matrix jobs: use `fail-fast: false` when all results matter, and
  `include`/`exclude` for explicit combinations. Set a distinct cache key per
  matrix variant if the cache action does not include matrix dimensions.

## Reuse and pinning

- Reusable workflows accept typed inputs, outputs, and secrets; prefer explicit
  `secrets:` mapping over `secrets: inherit` unless the callee is fully trusted.
- A caller must pin a reusable workflow to a full commit SHA; a workflow
  dependency lockfile does not cover `jobs.<id>.uses` calls. Action dependencies
  can alternatively be covered by a lockfile (`gh actions-lock`, created at
  `.github/workflows/actions.lock`) when that feature is available. Otherwise pin
  each `uses:` reference to a full commit SHA with a version comment.
- Run `actionlint` for syntax and expression checking, and `zizmor` for
  workflow-security findings such as credential persistence and cache poisoning.
