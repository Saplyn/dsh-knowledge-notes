# ast-grep rules and linting

> Last verified: 2026-12-20 · Applies to: ast-grep 0.51.4 · Status: verified
> Sources: [Rule essentials](https://ast-grep.github.io/guide/rule-config.html), [Atomic rule](https://ast-grep.github.io/guide/rule-config/atomic-rule.html), [Relational rule](https://ast-grep.github.io/guide/rule-config/relational-rule.html), [Composite rule](https://ast-grep.github.io/guide/rule-config/composite-rule.html), [Utility rule](https://ast-grep.github.io/guide/rule-config/utility-rule.html), [Lint rule](https://ast-grep.github.io/guide/project/lint-rule.html), [Error reports](https://ast-grep.github.io/guide/project/severity.html), [FAQ](https://ast-grep.github.io/advanced/faq.html)

A rule matches one AST node at a time. YAML rules are the durable form of quick CLI patterns (see [CLI patterns and rewrites](cli-patterns-and-rewrites.md)) and power linting through `ast-grep scan` (see [project configuration and testing](project-config-and-testing.md)).

## Rule object

A rule object can combine fields from these categories. All fields in one object must match the same node, equivalent to an implicit `all`.

### Atomic rules

- `pattern`: string or object `{context, selector?, strictness?}`. The object parses a complete, unambiguous snippet and selects the sub-node to use as the actual pattern. `kind` is a separate rule and does not change how `pattern` is parsed; use a pattern object instead.
- `kind`: tree-sitter node kind name. Since 0.39.1 it also accepts an ESQuery-style selector, for example `call_expression > identifier`; ast-grep converts this to relational rules internally. Use `kind` for node types that are hard to express as a pattern or for kinds with many optional modifiers.
- `regex`: Rust `regex` matching the node's full text, including children. A match anywhere in that text satisfies the rule; anchor with `^` and `$` to match the whole text. Inline flags such as `(?i)` work; look-ahead and backreferences do not. Regex is expensive and cannot be optimized by node kind, so combine it with `pattern` or `kind`.
- `nthChild`: position among named siblings, 1-based (unlike CSS). Accepts a number or An+B string, or an object with `position`, optional `reverse`, and optional `ofRule` to filter the sibling list by a rule.
- `range`: source range match with `start` and `end`, each `{line, column}`; line and column are 0-based, character-wise, start inclusive, end exclusive.

### Relational rules

- `inside`, `has`, `follows`, `precedes` accept another rule that matches the surrounding node: target is inside a node, has a child/descendant, follows a sibling, or precedes a sibling matching the sub-rule.
- Default traversal stops after one level (`stopBy: neighbor`). `stopBy: end` searches to the tree edge; `stopBy` also accepts a rule object, and the stop is inclusive. Without `stopBy: end`, `inside` only checks the parent and `has` only checks direct children.
- `has` supports `field` to require a child in a named tree-sitter field, for example `kind: pair` + `has: {field: key, regex: 'prototype'}`.
- `follows` and `precedes` compare statements or sibling nodes; select the statement rather than an inner expression when that distinction matters, using a pattern object with `selector`.

### Composite rules

- `all`: ordered list; the node must satisfy every rule. Order is guaranteed, which matters for metavariable capture.
- `any`: ordered list; the node must satisfy at least one rule.
- `not`: a single rule that the node must not satisfy.
- `matches`: refers to a utility rule by id.
- `all` and `any` test one node against multiple rules; they do not quantify over multiple nodes. `has: {all: [{kind: number}, {kind: string}]}` can never match; to require both a number child and a string child, write `all: [{has: {kind: number}}, {has: {kind: string}}]`.
- A rule object is an unordered dictionary. Implementation order is currently atomic rules, then composite rules, then relational rules. If a later rule depends on a metavariable first bound by an earlier pattern, use an explicit `all` list to force the order.

### Utility rules

- Local utilities live in the `utils` dictionary of a rule/config file and are referenced with `matches: id`. They must use the same language as the file and cannot carry separate `constraints`.
- Global utilities live in separate YAML files under `utilDirs`, with `id`, `language`, `rule`, and optional `constraints` and local `utils`. They are available to rules across the project, including `scan --rule` and `--inline-rules` when project configuration is found.
- A local utility with the same name overrides the global one. A utility may reference itself through `inside`/`has` for recursive matching, but direct cycles in `matches` are rejected.

## Lint rule fields

```yaml
id: no-await-in-loop
language: TypeScript
rule:
  pattern: await $_
  inside:
    any:
      - kind: for_in_statement
      - kind: while_statement
    stopBy: end
message: Do not await inside loops
severity: warning
note: Awaiting each iteration serializes the loop.
```

- Core fields: `id`, `language`, `rule`. Common lint fields: `message`, `severity`, `note`, `fix`, `constraints`, `files`, `ignores`, `labels`, `transform`, `utils`.
- `severity`: `error`, `warning`, `info`, `hint` (default), or `off`. Only `error` causes `ast-grep scan` to exit nonzero. CLI flags override severity: `--error[=RULE_ID]`, `--warning[=RULE_ID]`, `--info[=RULE_ID]`, `--hint[=RULE_ID]`, `--off[=RULE_ID]`; omitting the rule id applies to all rules. `--min-severity <level>` filters after overrides; `off` as the threshold disables filtering. `--inspect entity` prints each rule's final severity.
- `constraints`: filters captured single metavariables after `rule`, e.g. `constraints: {HOOK: {regex: '^use'}}`. It does not apply to multi-metavariables (`$$$ARGS`) and cannot make a `not` rule work as intended, because `constraints` runs after the main rule.
- `files` / `ignores`: lists of glob patterns relative to the directory containing `sgconfig.yml`; `ignores` is tested first. Do not start patterns with `./`.
- `labels`: dictionary keyed by metavariable name without `$`; each entry has `style: primary|secondary` and optional `message`. The metavariable must be captured by `rule` or `constraints`, not only produced by `transform`.
- `fix`: a textual template, not parsed code. Captured metavariables are replaced textually (even inside an otherwise invalid template), and an unmatched metavariable becomes the empty string. Indentation in the fix is preserved relative to the match's position in the source. For deleting surrounding syntax, use object form `{template, expandStart, expandEnd}`; `expandStart`/`expandEnd` expand the patched range while their rule matches.
- Adding literal text after a metavariable can be ambiguous: `$VARName` parses as metavariable `$VARN` plus `ame`. Use a `transform` with `replace` to build such values. `transform` can also slice strings, convert case, and regex-replace; `rewriter` applies other rules. Their syntax is in the official [transform](https://ast-grep.github.io/guide/rewrite/transform.html) and [rewriter](https://ast-grep.github.io/guide/rewrite/rewriter.html) guides.
- Multiple rules may share one YAML file using `---` document separators.

## Suppressions and built-in rules

- Put `ast-grep-ignore` in a comment on the line above the diagnostic or on the same line; `ast-grep-ignore: rule-id, other-id` suppresses listed rules. The directive must be the first alphabetic text in the comment.
- Whole-file suppression requires `ast-grep-ignore` on the very first line of the file and a blank second line.
- Built-in `unused-suppression` reports suppression comments that hide nothing. It is active by default only when all rules run (no CLI `--off`, `--rule`, `--inline-rules`, or `--filter`) and is a hint with auto-fix; raise it for CI with `--error=unused-suppression`.
- Built-in `no-suppress-all` flags bare `ast-grep-ignore` comments without rule ids; enable it with `--warning=no-suppress-all` or `--error=no-suppress-all`.

## Matching-order pitfall

Metavariables bound by an earlier rule constrain later rules. This rule finds recursive calls:

```yaml
rule:
  all:
    - pattern: function $F() { $$$ }
    - has:
        pattern: $F()
        stopBy: end
```

The pattern binds `$F` to the function name, then `has` looks for a call to that name. Reversing the two rules makes `has` run first and bind `$F` to the first matching call, so the rule silently stops matching. Use `all` whenever one rule's metavariable is consumed by another.

## Limits and pitfalls

- ast-grep is syntax-level. It has no scope analysis, type inference, control-flow/data-flow analysis, taint analysis, or constant propagation; it cannot reliably find undefined variables, types, unreachable code, or input flow.
- One rule has one language. For similar languages, either parse both with the same superset parser via `languageGlobs` (for example `tsx: ['*.ts']` or `cpp: ['*.c']`) or write separate rules. A `language` value cannot list multiple languages.
- Invalid patterns are recovered best-effort by tree-sitter; recovery is not guaranteed across parser versions. Prefer valid code plus a pattern object.
- Playground and CLI can differ because of parser versions and UTF-8 vs UTF-16 error recovery. Debug the CLI parse with `--debug-query`.
