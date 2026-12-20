# ast-grep CLI, patterns, and rewrites

> Last verified: 2026-12-20 · Applies to: ast-grep 0.51.4 · Status: verified
> Sources: [Introduction](https://ast-grep.github.io/guide/introduction.html), [Quick start](https://ast-grep.github.io/guide/quick-start.html), [Pattern syntax](https://ast-grep.github.io/guide/pattern-syntax.html), [Pattern deep dive](https://ast-grep.github.io/advanced/pattern-parse.html), [run reference](https://ast-grep.github.io/reference/cli/run.html), [JSON mode](https://ast-grep.github.io/guide/tools/json.html), [FAQ](https://ast-grep.github.io/advanced/faq.html), [0.45.0 release](https://github.com/ast-grep/ast-grep/releases/tag/0.45.0)

`ast-grep` is a tree-sitter-based structural search, lint, and rewrite CLI. `run` is the default command, so `ast-grep -p 'foo()'` is equivalent to `ast-grep run -p 'foo()'`. Durable lint/search/rewrite rules live in [rules and linting](rules-and-linting.md); project configuration and tests live in [project configuration and testing](project-config-and-testing.md); `outline` is covered in [outline](outline.md).

## Command, installation, and language selection

- The canonical command is `ast-grep`. `sg` is deprecated since ast-grep 0.45.0 and prints a deprecation warning in 0.51.4. On Linux, `sg` also collides with shadow-utils' `setgroups` command; use `ast-grep` (or an explicit shell alias). The quick-start page still mentions `sg` in places, but the 0.45.0 release and current binaries treat it as deprecated.
- Install from npm (`@ast-grep/cli`), Cargo (`ast-grep`), PyPI (`ast-grep-cli`), Homebrew, MacPorts, or Nix; `cargo install ast-grep --locked` and `npm i @ast-grep/cli -g` are common choices.
- `--lang`/`-l` is inferred from file extensions for path inputs, but is required for `--stdin` and `--debug-query`. Common aliases include `js`, `ts`, `tsx`, `py`, `rs`, `go`, `yml`, and `md`; built-in support includes C/C++, Go, Java, Kotlin, Python, Ruby, Rust, JavaScript/TypeScript/TSX, HTML/CSS, JSON/YAML/HCL, Bash, and more (see the [language list](https://ast-grep.github.io/reference/languages.html)).
- ast-grep has no multi-language rule. To reuse a rule across similar languages, parse the files with one superset parser via `languageGlobs` (for example `tsx: ['*.ts']`) or duplicate the rule.

## Quick search and rewrite

```sh
# Search: single-quote the pattern so the shell does not expand $
ast-grep -p 'console.log($A)' -l js src

# Rewrite with confirmation; --update-all applies without prompting
ast-grep -p '$PROP && $PROP()' -r '$PROP?.()' -l ts --interactive src
```

- Patterns are code, not regular expressions: ast-grep parses the pattern and matches AST structure, so it can find nested expressions regardless of whitespace/formatting and does not match plain text in comments or strings.
- Without `--interactive` or `--update-all` (`-U`), a rewrite prints a diff and leaves files unchanged (verified in 0.51.4). `--interactive` accepts changes selectively; `-U` applies every match. Rewrites are indentation-sensitive and substitute captured metavariables textually.
- Input/output helpers include `--stdin`, `--globs`, `--no-ignore`, `--follow`, `-A/-B/-C` context, `--files-with-matches`, and `--inspect summary|entity` (to stderr).
- Exit codes in 0.51.4: `run` exits 0 if at least one match and 1 if no match; `scan` exits nonzero when an `error`-severity diagnostic matches, and 0 when only warnings/info/hints match or nothing matches.
- Other subcommands: `scan` (project rules), `test` (rule tests), `new` (scaffold project/rule/test/util), `lsp`, `outline`, `completions`.

## Pattern metavariables

- `$NAME` matches one AST node. Names use uppercase `A-Z`, digits `1-9`, and underscores; valid examples are `$META`, `$META_VAR1`, `$_`, and `$_123`; `$invalid`, `$Svalue`, `$123`, `$KEBAB-CASE`, and bare `$` are invalid.
- By default a metavariable captures named nodes only. `$$VAR` matches unnamed nodes (keywords/operators/punctuation), and `$$$` matches zero or more nodes. `$$$ARGS` in `console.log($$$ARGS)` matches zero, one, or many arguments, including spread syntax.
- Reusing a name constrains the match: `$A == $A` matches only equal AST content on both sides. A name starting with underscore (`$_`, `$_FUNC`) is non-capturing and can match different content at each occurrence.
- Multi-metavariables are lazy/non-greedy: `foo($$$A, b, $$$C)` matches `foo(a, c, b, b, c)` with `$A` = `a, c`; matching stops at the first node that lets the rest of the pattern match.
- Metavariables must occupy an entire AST node. They do not work inside identifiers or strings, such as `use$HOOK`, `io_uring_$FUNC`, `obj.on$EVENT`, `"Hello $WORLD"`, or `$OP` in `a $OP b`. Use a YAML rule for those cases: capture the whole identifier/call and add a `constraints` regex (`$HOOK($$$ARGS)` with `HOOK: {regex: '^use'}`), or use `kind`/`has` with `$$OP` for an operator field.
- A bare pattern selects an effective innermost structural node. For example, `foo(bar)` matches `call_expression` and `123` matches `number`. Use a pattern object (or `--selector`) to match a different node, such as the whole `expression_statement` including its semicolon.

## Pattern objects and debugging

```yaml
pattern:
  context: 'class A { $FIELD = $INIT }'
  selector: field_definition
```

- `context` is required and provides a complete, parseable snippet. `selector` chooses the sub-node to use as the actual pattern. `strictness` is optional. This is the fix for ambiguous or incomplete patterns, such as JSON `"key": "$VAL"` (context `{"key": "$VAL"}`, selector `pair`) or JavaScript class fields.
- `kind` is a separate rule, not a way to reparse a pattern. `pattern` + `kind` only filters nodes already parsed as that pattern; use a pattern object when the parse itself is wrong.
- `--selector <KIND>` extracts a sub-node from the pattern at the CLI; `--kind <KIND>` matches a node kind directly and also accepts ESQuery-style selectors (for example `call_expression > identifier`).
- Debug with `ast-grep run -p '<pattern>' -l <lang> --debug-query=ast` (also `cst`, `pattern`, `sexp`); this requires explicit `--lang`. The CLI is UTF-8 whereas the web playground is UTF-16, and their parser versions can differ, so results may diverge; compare ASTs with `--debug-query` before blaming the rule.

## Strictness

`--strictness` (or `strictness` in a pattern object) controls how much of the AST is compared. The default `smart` requires all pattern nodes to match but skips unnamed nodes in the target; for example, `function $F() {}` matches `async function f() {}` because `async` is unnamed. Other modes, from strict to loose:

- `cst`: all nodes in pattern and target must match.
- `smart`: skip unnamed nodes in the target (default).
- `ast`: match named AST nodes only.
- `relaxed`: match named nodes, ignoring comments and unnamed nodes.
- `signature`: match named node kinds only, ignoring comments, unnamed nodes, and text.
- `template`: similar to `smart` but compares text only and ignores node kinds (0.51.4 `run --help`).

## JSON output

- `--json[=pretty|stream|compact]`; the `=` is required when supplying a value. `pretty` is an indented array (default), `stream` emits one object per line for streaming/large results, and `compact` emits a single-line array.
- Match objects include `text`, `range` (0-based line/column and UTF-8 byte offsets), `file`, `lines`, optional `replacement`, and `metaVariables.{single,multi,transformed}`. Rule matches add `ruleId`, `severity`, `message`, and optional `note`.
- JSON output is designed for tools such as `jq`; ensure line/column consumers account for the 0-based, LSP-style positions.
