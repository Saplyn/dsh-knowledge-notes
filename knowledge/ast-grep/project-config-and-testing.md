# ast-grep project configuration, scanning, and tests

> Last verified: 2026-12-20 · Applies to: ast-grep 0.51.4 · Status: verified
> Sources: [Project configuration](https://ast-grep.github.io/guide/project/project-config.html), [sgconfig reference](https://ast-grep.github.io/reference/sgconfig.html), [scan reference](https://ast-grep.github.io/reference/cli/scan.html), [test guide](https://ast-grep.github.io/guide/test-rule.html), [test reference](https://ast-grep.github.io/reference/cli/test.html), [new reference](https://ast-grep.github.io/reference/cli/new.html), [Error reports](https://ast-grep.github.io/guide/project/severity.html)

`scan`, `test`, and `new` use a project rooted at `sgconfig.yml`; `run` and `outline` can read project configuration but do not require it. Rule-object semantics are in [rules and linting](rules-and-linting.md); one-off search and rewrite syntax is in [CLI patterns and rewrites](cli-patterns-and-rewrites.md).

## Project discovery and configuration

- `ast-grep scan` looks for `sgconfig.yml` in the current directory, then walks up parents. `-c/--config` selects a config file explicitly. A global config in the home directory is supported for shared settings; XDG config directories are not supported (0.51.4).
- `scan` requires project configuration unless given `--rule` or `--inline-rules`. `run` works without a project, but project discovery still applies settings such as `languageGlobs`, `noIgnore`, and `customLanguages`; `--inspect summary` prints the discovered `projectDir` and config path.
- `ast-grep new` scaffolds `sgconfig.yml`, `rules/`, `rule-tests/`, and `utils/`; `ast-grep new rule`, `new test`, and `new util` create individual items. Use `-y/--yes` for non-interactive creation with required arguments supplied.
- `sgconfig.yml` fields:
  - `ruleDirs` (required): directories searched recursively for YAML rule files. Any YAML file under them is loaded as a rule; files outside those dirs are ignored.
  - `testConfigs`: list of `{testDir, snapshotDir?}`. `snapshotDir` is relative to `testDir` and defaults to `__snapshots__` under it (verified with `ast-grep test --help` in 0.51.4).
  - `utilDirs`: directories of global utility rule definitions, referenced via `matches`.
  - `noIgnore`: list from `hidden`, `dot`, `exclude`, `global`, `parent`, `vcs`. CLI `--no-ignore` values override the configured list.
  - `languageGlobs`: map language name/alias to glob patterns; overrides the default extension mapping. Examples: `html: ['*.vue', '*.svelte', '*.astro']`, `tsx: ['*.ts']`, `cpp: ['*.c']`. Useful when reusing a rule across TS/TSX or C/C++.
  - `outlineRules` (0.51.3+): for [outline](outline.md), map built-in language names/aliases to outline extraction rule files, resolved relative to the config. Keys are case-insensitive, custom language names are not accepted, and these rules load without the custom-language trust prompt.
  - `customLanguages`: native tree-sitter parser configuration with `libraryPath` (path string or map from target triple to path), `extensions`, optional `outlineRules`, `expandoChar`, and `languageSymbol`. Since 0.50.0, native parser libraries listed here load only with explicit permission or saved project trust, controlled by the global `--custom-languages allow|ignore|trust|revoke` option; default is `ignore`.
  - `languageInjections` (experimental): list of `{hostLanguage, rule, injected}` entries for embedded languages, such as CSS-in-JS or JS in HTML/Vue. `injected` can be one language or a list of candidates selected by a `$LANG` metavariable captured in `rule`.

## Scanning

- `ast-grep scan [OPTIONS] [PATHS]` loads rules from `ruleDirs` and reports diagnostics with rule ids, severities, messages, notes, and labels.
- Ad-hoc rules:
  - `ast-grep scan -r path/to/rule.yml [PATHS]` runs one rule file; the reference lists it as conflicting with `--config`.
  - `ast-grep scan --inline-rules 'id: ...\nlanguage: ...\nrule: ...' [PATHS]` runs inline YAML; multiple rules are separated by `---`. It is incompatible with `--rule`. Inline and rule-file scans can reference project global utilities when a config is found.
  - `--filter <REGEX>` restricts scanning to rule ids matching the regex; it conflicts with `--rule`.
- Severity and exit status:
  - `error` fails the scan; `warning`, `info`, and `hint` do not. In 0.51.4, an `error`-severity match exits 1 while warning-only matches exit 0.
  - Override severity with `--error[=RULE_ID]`, `--warning[=RULE_ID]`, `--info[=RULE_ID]`, `--hint[=RULE_ID]`, and `--off[=RULE_ID]`; omitting the id applies to every rule. Overrides happen before `--min-severity <hint|info|warning|error|off>` filtering; `off` as the threshold disables filtering.
  - Built-in `unused-suppression` and `no-suppress-all` are enabled or raised through these severity flags; `unused-suppression` is active by default only when all rules run, while `no-suppress-all` is opt-in. See [rules and linting](rules-and-linting.md).
  - `--inspect entity` outputs each rule's `finalSeverity` to stderr for debugging; `--inspect summary` reports project/file filtering totals.
- Output and input options: `--json=pretty|stream|compact`, `--format github|sarif`, `--report-style rich|medium|short`, `--include-metadata` (requires JSON), `-A/-B/-C` context, `--color`, `--no-ignore`, `--globs`, `--follow`, `--stdin`, `-j/--threads`.
- JSON rule matches carry `ruleId`, `severity`, `message`, optional `note`, plus the base match fields and metavariables. Positions are 0-based; byte offsets are UTF-8 byte offsets.

## Rule tests

```yaml
id: no-await-in-loop
valid:
  - for (let a of b) { console.log(a) }
invalid:
  - async function foo() { for (var bar of baz) await bar; }
```

- Test files are YAML with `id`, `valid` (snippets where the rule must report nothing), and `invalid` (snippets where it must report at least one issue). They are discovered under `testConfigs[].testDir`.
- `ast-grep test` runs matching rules and, by default, snapshot tests. `--skip-snapshot-tests` checks only valid/invalid behavior while iterating; `-U/--update-all` writes or updates snapshots; `-i/--interactive` reviews snapshot changes one by one.
- Snapshots capture full diagnostic details such as message, labels, and spans. They live under the test dir's `__snapshots__` directory by default; `--snapshot-dir` changes the directory name. 0.51.4 creates nested snapshot directories when updating and rejects snapshot paths that would escape the test directory.
- Test output distinguishes `Noisy` (diagnostic on valid code) from `Missing` (no diagnostic on invalid code).
- Since 0.51.2, `ast-grep test` fails when a selected test `id` has no loaded matching rule, when no cases run (empty test dir, `--filter` matches nothing, or empty `valid`/`invalid` lists), or when all selected rules are skipped because of `severity: off`. Pass `--include-off` to include off rules.
- Other options: `--filter <REGEX>` filters tests (0.51.4 help describes REGEX), `-t/--test-dir` overrides test directories, `--snapshot-dir`, `--follow`, and `--color`.
