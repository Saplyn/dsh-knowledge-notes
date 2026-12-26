# Neovim configuration layout and Lua basics

> Last verified: 2026-12-26 · Applies to: Neovim 0.13.0 · Status: verified
> Sources: [Using Lua in Nvim](https://neovim.io/doc/user/lua-guide.html), [Nvim 0.13 release notes](https://neovim.io/doc/user/news.html), [Neovim 0.13 announcement](https://neovim.io/news/release-0.13/)

Neovim is configured in Lua from a config directory. Get its path with
`:echo stdpath('config')` (default `$XDG_CONFIG_HOME/nvim`, usually
`~/.config/nvim`). Related standard paths: `stdpath('data')`
(`~/.local/share/nvim`), `stdpath('state')` (`~/.local/state/nvim`),
`stdpath('cache')` (`~/.cache/nvim`). Since 0.13 logs moved to
`stdpath('state')/logs` (the `stdpath('log')` alias still exists).

## Entry point

- Use `init.lua` **or** `init.vim`, not both. Lua is the normal choice.
- Lua can call Vimscript (`vim.cmd`, `vim.fn`) and Vimscript can embed Lua
  (`lua << EOF ... EOF`), so migration is incremental.
- Test snippets with `:lua print('hi')` or `:lua =expr`. `:lua` commands each
  have their own scope; `local` variables do not survive between them.

## Directory layout (runtimepath)

| Path | Loaded |
|---|---|
| `lua/` | On demand with `require('name')` (no `.lua` suffix). Subdirectories map to `/` or `.`; a directory with `init.lua` is requireable directly. |
| `plugin/` | Automatically at startup. |
| `ftplugin/`, `syntax/`, `ftdetect/` | For matching filetypes. |
| `after/` | Added to the end of `runtimepath` so it overrides earlier files. |

`require()` searches every `lua/` on `runtimepath` and caches the result.
To force a module to run again, clear it:
`package.loaded['myname'] = nil; require('myname')`. A module with a syntax
error aborts the caller; guard optional modules with `pcall(require, 'name')`.

## The three API layers

1. **Vim API** (commands/`vimscript` functions): `vim.cmd()`, `vim.fn`.
2. **Nvim API** (C, stable, for GUIs/RPC): `vim.api.*`, e.g.
   `vim.api.nvim_create_autocmd()`.
3. **Lua API** (Lua-only stdlib): remaining `vim.*`, e.g. `vim.keymap.set`,
   `vim.treesitter`, `vim.lsp`.

Nvim API functions always require their full argument list (unlike Lua's
optional trailing args), and some use 0-based indexing.

## Options

```lua
-- vim.opt behaves like :set and accepts Lua tables for list/map options
vim.opt.number = true
vim.opt.wildignore = { '*.o', '*.a' }
vim.opt.shortmess:append({ I = true })
vim.opt.whichwrap:remove({ 'b', 's' })

-- vim.o / vim.bo / vim.wo read and write values directly
vim.o.tabstop = 4
vim.bo.shiftwidth = 4      -- current buffer
vim.wo[0].number = true    -- current window
```

- `vim.opt` / `vim.opt_local` / `vim.opt_global` mirror `:set` /
  `:setlocal` / `:setglobal`.
- `vim.o` (global/current), `vim.go` (global), `vim.bo` (buffer),
  `vim.wo` (window); index with a buffer number or window ID to target
  another one.
- `vim.opt` values are wrapper objects; use `:get()` to read a value
  (`vim.opt.listchars:get()`). `vim.o` gives plain values.

## Keymaps

```lua
vim.keymap.set('n', '<leader>ex', '<cmd>echo "hi"<cr>', { desc = 'Say hi' })
vim.keymap.set({ 'n', 'x' }, '<leader>f', function() require('fmt').run() end)
```

- `vim.keymap.set(mode, lhs, rhs, opts)`: `mode` is a string or list; `rhs` is
  a Vim command string or a Lua function.
- Always add `desc` (shown by `:map` and in help).
- Useful options: `silent`, `expr`, `buf` (0 = current buffer), `remap`
  (default is non-recursive).
- Wrap `require('plugin')` in `function() ... end` to defer loading the
  plugin until the mapping is pressed.
- Remove with `vim.keymap.del(mode, lhs, opts)`.

## Autocommands

```lua
local group = vim.api.nvim_create_augroup('my.config', { clear = true })
vim.api.nvim_create_autocmd({ 'BufRead', 'BufNewFile' }, {
  pattern = '*.md',
  group = group,
  callback = function(ev)
    -- ev.match, ev.buf, ev.file, ev.data
    vim.bo[ev.buf].textwidth = 80
  end,
  desc = 'Wrap markdown files at 80 columns',
})
```

- `vim.api.nvim_create_autocmd(event, opts)`; set `pattern`, and exactly one
  of `callback` or `command`.
- Group with `vim.api.nvim_create_augroup(name, { clear = true })` to prevent
  duplicate autocommands when a config is reloaded. If the callback takes an
  argument, keep it as `function(ev)`; wrap argument-less callbacks if needed.
- Remove with `vim.api.nvim_clear_autocmds(opts)`.
- `~` and `$VAR` in `pattern` are **not** expanded; call `vim.fn.expand()`.

## User commands

```lua
vim.api.nvim_create_user_command('Upper', function(opts)
  print(string.upper(opts.fargs[1]))
end, { nargs = 1, desc = 'Uppercase first argument' })
```

Names must start with an uppercase letter. The callback receives a table with
`fargs`, `bang`, `line1`, `line2`, `range`, `count`, `smods`; `complete` may be
a Lua function. Buffer-local variant: `nvim_buf_create_user_command`.

## Practical starting point

- Begin with a single well-commented `init.lua`; split into `lua/<topic>.lua`
  modules (`require('topic')`) once it grows.
- Set options first, then keymaps/autocommands, then plugin manager setup.
- Keep personal config reloadable: clear augroups, define keymaps/commands
  behind functions, and use `:checkhealth` to diagnose.

## See also

- [plugin-management.md](plugin-management.md) — installing and updating plugins
- [lsp.md](lsp.md) — built-in LSP client setup
- [treesitter.md](treesitter.md) — tree-sitter highlighting and parsers
