# ast-grep outline

> Last verified: 2026-12-20 · Applies to: ast-grep 0.51.4 (outline alpha since 0.44.0) · Status: verified
> Sources: [Outline guide](https://ast-grep.github.io/guide/outline-code.html), [outline CLI reference](https://ast-grep.github.io/reference/cli/outline.html), [sgconfig reference](https://ast-grep.github.io/reference/sgconfig.html), [0.51.3 release](https://github.com/ast-grep/ast-grep/releases/tag/0.51.3)

`ast-grep outline` prints a compact, syntax-aware map of source files and directories with line numbers. It is designed as a cheap first pass before reading whole files, especially for coding agents, but is also a table of contents for humans. It parses files with tree-sitter; it does not build an index, resolve types or references, follow re-export chains, or construct a call graph. The feature is an alpha preview introduced in 0.44.0, so language coverage and custom extraction rules may change. Search and rewrite syntax is in [CLI patterns and rewrites](cli-patterns-and-rewrites.md).

## Model

- **Items** are top-level declarations in a file: imports, functions, classes, structs, interfaces, modules, enums, and similar constructs. Items can be marked imported or exported.
- **Members** are direct syntactic children of items: methods, fields, constructors, enum variants, and similar constructs. Members can be public or private when the language exposes visibility.
- Members are direct syntactic children, not resolved semantic members. For example, Rust `impl` blocks and Go receiver methods are shown where they appear in the file.

## Usage and defaults

```sh
# One file: local structure with member names
ast-grep outline src/parser.ts

# A directory: exported surface only, grouped names
ast-grep outline src

# Restrict to local declarations in a subtree
ast-grep outline src --items structure

# Zoom into one top-level class with members
ast-grep outline src/parser.ts --match Parser --type class --view expanded

# Outline changed files during review
ast-grep outline $(git diff --name-only HEAD) --items exports
```

- Defaults adapt to the input: a file (or stdin) uses `--items structure` and `--view digest`; a directory uses `--items exports` and `--view names`. When a command mixes files and directories, directory defaults apply to the whole command.
- Stdin requires explicit `--lang`; path inputs infer language from extensions (or from `languageGlobs`). The output format is text unless `--json` is requested.

## Options

- `--items auto|structure|exports|imports|all`: choose top-level entries. `structure` excludes imports; `exports` shows the public/exported surface; `imports` shows dependencies; `all` includes both. `exports` is syntax-only and does not follow re-export chains.
- `--view auto|names|signatures|digest|expanded`: choose detail. `names` is grouped names, `signatures` gives one source line per item, `digest` adds member name groups, and `expanded` gives one line per item and direct member.
- `--match <REGEX>`: filters top-level items by regex against item names, signatures, first source lines, and import/export signatures; it never matches members. It uses Rust regex syntax and is case-sensitive.
- `--type <TYPE[,TYPE...]>`: keeps only top-level symbol types such as `class,function,struct,enum,interface`. Member types such as `method` or `field` do not match top-level items.
- `--pub-members`: hides non-public members in views that print members. If an extractor cannot determine visibility, the member is treated as public.
- `--json=pretty|stream|compact`: `stream` emits one JSON object per file with precise ranges; use it for piping or post-processing rather than navigation. `--color` controls terminal styling.
- `--lang` selects the input language (required for stdin); `-c/--config`, `--no-ignore`, `--follow`, and `--globs` behave like the search commands. Project discovery and config settings such as `languageGlobs` apply to `outline`.

## Language injection and custom extraction

- When a built-in or configured language injection exists and the injected language has outline rules, host and injected entries are merged in source order with ranges relative to the original file. For example, JavaScript declarations inside an HTML or Vue `<script>` element appear in that document's outline.
- Since 0.51.3, `sgconfig.yml` `outlineRules` can map built-in language names or aliases to outline extraction rule files, resolved relative to the config. Keys are ASCII case-insensitive; custom language names are not accepted there.
- `--outline-rules <FILE>` adds extraction rule files on the command line after configured rules; `--no-default-outline-rules` disables only the bundled extractors. Custom languages can configure `customLanguages.<name>.outlineRules`; these load only when custom language loading is allowed or the project is trusted.
- The extraction rule format is documented in the [outline extraction rules reference](https://ast-grep.github.io/reference/outline-rules.html).

## Limits

- `outline` is a local syntax view. It cannot tell you types, resolve references, infer call graphs, or follow re-export chains.
- Directory output defaults to the exported surface; use `--items structure` when you need private/local declarations.
- `--match` and `--type` filter only top-level items; once an item is kept, `--view` controls member display.
- Use `ast-grep run`, ripgrep, or compiler-backed tools to find candidate files or symbols, then outline those candidates and read the indicated ranges.

The official [ast-grep agent skill](https://github.com/ast-grep/agent-skill) documents the `ast-grep-outline` workflow in more detail.
