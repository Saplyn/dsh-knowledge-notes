# Neovim tree-sitter integration

> Last verified: 2026-12-26 · Applies to: Neovim 0.13.0 · Status: verified
> Sources: [Neovim treesitter documentation](https://neovim.io/doc/user/treesitter.html), [nvim-treesitter README](https://github.com/nvim-treesitter/nvim-treesitter), [nvim-treesitter help](https://github.com/nvim-treesitter/nvim-treesitter/blob/main/doc/nvim-treesitter.txt), [Neovim 0.13 release notes](https://neovim.io/doc/user/news.html)

Neovim embeds the tree-sitter library for incremental parsing. Tree-sitter
powers syntax highlighting, folds, indentation, injections, and selection
(`v_an`/`v_in`, `v_]N`). The documentation warns that support is experimental.

## Parsers

- Parsers are found as `parser/<lang>.*` in any `runtimepath` directory; the
  first match wins, so priority is user config > plugins > bundled.
- Bundled parsers: **C, Diff, Lua, Markdown, Vimscript, Vimdoc** (plus their
  query files).
- Load a parser by path:
  `vim.treesitter.language.add('python', { path = '/path/to/python.so' })`
  (WASM parsers work if Nvim was built with WASMTIME).
- Register a parser under other filetypes:
  `vim.treesitter.language.register('xml', { 'svg', 'xslt' })`.

## Highlighting and queries

Highlighting must be started per buffer; it is not automatic for every filetype:

```lua
vim.api.nvim_create_autocmd('FileType', {
  pattern = 'lua',
  callback = function(ev)
    vim.treesitter.start(ev.buf) -- language derived from 'filetype'
  end,
})
```

- Calling `vim.treesitter.start()` disables regex syntax by default; if you
  need both, set `vim.bo[ev.buf].syntax = 'ON'` right after. Stop with
  `vim.treesitter.stop(buf)`.
- Queries live in `queries/<lang>/*.scm` on `runtimepath` (e.g.
  `highlights.scm`). Query files can start with `; extends` to extend an
  earlier query instead of replacing it.
- Capture names such as `@comment` map directly to highlight groups and can be
  overridden per language.

## Folds

```lua
vim.wo[0][0].foldexpr = 'v:lua.vim.treesitter.foldexpr()'
vim.wo[0][0].foldmethod = 'expr'
```

Put this in a filetype plugin/`FileType` autocmd for the languages you want.

## Installing more parsers: nvim-treesitter

The current `nvim-treesitter` `main` branch is a full rewrite; treat it as a
new plugin. It installs/updates/removes parsers and ships queries, but it no
longer turns on highlighting or folds itself.

- Requirements: Neovim 0.12+, `tar` and `curl`, a C compiler, and
  `tree-sitter-cli` 0.26.1+ (from a package manager, **not** npm).
- It does not support lazy-loading. Install it eagerly (e.g.
  `lazy = false` plus a build step `:TSUpdate` in lazy.nvim).
- Setup is optional; defaults work:

```lua
require('nvim-treesitter').setup {
  install_dir = vim.fn.stdpath('data') .. '/site',
}
require('nvim-treesitter').install({ 'rust', 'javascript', 'lua' }) -- async
```

- Install other parsers with `:TSInstall <lang>` (or the `install()` API).
  `:TSUpdate` updates installed parsers after upgrading the plugin; `:TSLog`
  shows previous install/update messages. Check installed parsers and queries
  with `:checkhealth nvim-treesitter`. See `:h nvim-treesitter-commands`.
- Then enable highlighting/folds with the built-in `vim.treesitter.start()` /
  `foldexpr` snippets above; indentation is enabled via
  `vim.bo.indentexpr = "v:lua.require'nvim-treesitter'.indentexpr()"` and is
  experimental.
- The plugin only guarantees specific parser versions pinned in its
  `parser.lua`. The old `master` branch is frozen for Neovim 0.11.

## Practical notes

- Start with the bundled parsers; add nvim-treesitter only when you need a
  language it does not bundle.
- If highlighting looks broken, check `:checkhealth` and run `:Inspect` to see
  which highlight group/capture is active.
- Related: [configuration-layout.md](configuration-layout.md),
  [plugin-management.md](plugin-management.md), [lsp.md](lsp.md).
