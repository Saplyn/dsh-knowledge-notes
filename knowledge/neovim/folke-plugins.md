# Folke's Neovim plugin ecosystem

> Last verified: 2026-12-26 · Applies to: Neovim 0.13.0 (plugin docs as of this date) · Status: verified
> Sources: [folke on GitHub](https://github.com/folke), [lazy.nvim](https://github.com/folke/lazy.nvim), [LazyVim](https://github.com/LazyVim/LazyVim), and individual plugin READMEs linked below

Folke Lemaitre (`folke`) maintains many of the most-starred plugins in the
Neovim ecosystem. They are ordinary Lua plugins, mostly developed alongside
`lazy.nvim`. Snapshot of the most-starred repos (GitHub API, 2026-12-26):
`lazy.nvim` (~21.9k), `tokyonight.nvim` (~8.4k), `snacks.nvim` (~8.3k),
`which-key.nvim` (~7.4k), `trouble.nvim` (~7.0k), `noice.nvim` (~5.8k),
`flash.nvim` (~4.3k), `todo-comments.nvim` (~4.2k), `sidekick.nvim` (~2.9k),
`zen-mode.nvim` (~2.2k), `lazydev.nvim` (~1.6k), `twilight.nvim` (~1.5k),
`edgy.nvim` (~1.1k), `persistence.nvim` (~1.0k), `neoconf.nvim` (~1.0k).

## Plugin management and distribution

- **lazy.nvim** — plugin manager with lazy-loading (events, commands,
  filetypes, keymaps), bytecode caching, a UI, and `lazy-lock.json`. Requires
  Neovim >= 0.8.0 with LuaJIT and Git >= 2.19.0. See
  [plugin-management.md](plugin-management.md).
- **LazyVim** — a distribution/framework built on lazy.nvim, not a plugin.
  Requires Neovim >= 0.11.2 and Git >= 2.19.0. Its starter template creates
  `lua/config/{options,keymaps,autocmds,lazy}.lua` and a `lua/plugins/`
  directory of plugin specs. Customize by adding specs there.

## UI, navigation, and editing

| Plugin | What it does / key facts |
|---|---|
| **which-key.nvim** | Popup showing available keymaps as you type. v3 reads descriptions from `desc` on `vim.keymap.set`; use `require("which-key").add({...})` for group labels. Nvim >= 0.9.4. |
| **trouble.nvim** | Pretty list for diagnostics, LSP results, quickfix/location lists, symbols, calls. Full rewrite with a command API: `:Trouble diagnostics toggle`, `:Trouble symbols toggle`, `:Trouble lsp`, etc. Nvim >= 0.9.2. |
| **noice.nvim** | Replaces messages/cmdline/popupmenu UI with configurable views and routes; `:Noice` history, LSP progress/hover/signature. Requires `MunifTanjim/nui.nvim`; optional `rcarriga/nvim-notify`. Uses the experimental `vim.ui_attach` API; run `:checkhealth noice`. Nvim >= 0.9.0. |
| **flash.nvim** | Jump/motion plugin: labeled search (`/`), enhanced `f/t/F/T`, Treesitter node selection, remote actions, dot-repeatable jumps. Map `s`/`S`/`r`/`R` to `function() require("flash").jump() end` (not `:lua`). Nvim >= 0.8.0, LuaJIT. |
| **todo-comments.nvim** | Highlights `TODO:`/`FIX:`/`HACK:` etc. and searches them: `:TodoQuickFix`, `:TodoLocList`, `:TodoTelescope`, `:TodoFzfLua`, `:Trouble todo`. Search needs ripgrep + plenary.nvim; `jump_next()`/`jump_prev()` for keymaps. Nvim >= 0.8.0. |
| **tokyonight.nvim** | Dark/light theme with `night`, `storm`, `moon`, `day` styles. Call `require("tokyonight").setup({...})` before `colorscheme tokyonight`, or use `colorscheme tokyonight-night` etc. Nvim >= 0.8.0. |
| **zen-mode.nvim** | Full-screen floating window (`:ZenMode`), hides statusline/columns, can hide tmux status and resize terminal fonts. Optionally enables Twilight. Nvim >= 0.5. |
| **twilight.nvim** | Dims inactive code around the cursor using Treesitter. `:Twilight`, `:TwilightEnable`, `:TwilightDisable`. Nvim >= 0.5. |
| **edgy.nvim** | Predefined edgebar layouts (left/right/top/bottom) that manage windows from any plugin. Recommends `vim.opt.laststatus = 3` and `vim.opt.splitkeep = "screen"`. Nvim >= 0.9.2. |
| **persistence.nvim** | Session management: saves on exit under `stdpath("state")/sessions`, restores only on demand (`require("persistence").load()`, `.select()`, `:stop()`). Options: `need` (min buffers), `branch` (per git branch). Nvim >= 0.7.2. |

### snacks.nvim

Not one feature but a collection of small QoL modules. Enable each module
explicitly; the setup is intended to run early (`priority = 1000`, `lazy = false`):

```lua
{
  "folke/snacks.nvim",
  priority = 1000,
  lazy = false,
  opts = {
    bigfile = { enabled = true },
    picker = { enabled = true },
    notifier = { enabled = true },
    explorer = { enabled = true },
    indent = { enabled = true },
    scope = { enabled = true },
    statuscolumn = { enabled = true },
    words = { enabled = true },
  },
}
```

Modules include `picker`, `explorer`, `dashboard`, `notifier`, `input`, `indent`,
`scope`, `scroll`, `statuscolumn`, `words`, `quickfile`, `bigfile`, `terminal`,
`lazygit`, `gitbrowse`, `image`, `scratch`, `zen`, `dim`, `toggle`, `win`,
`layout`. Nvim >= 0.9.4. Run `:checkhealth snacks`. It overlaps several
single-purpose plugins (picker vs Telescope/fzf-lua, notifier vs nvim-notify,
zen vs zen-mode, image vs image.nvim), so avoid installing duplicates.

## Lua development and AI

- **lazydev.nvim** — configures LuaLS/EmmyLua for Neovim config development.
  Lazily adds plugin type libraries based on `require` statements,
  `-- lazydev: module` comments, or `---@module` annotations; also completion
  sources for nvim-cmp/blink.cmp/coq. Requires Nvim >= 0.10.0 and lazy.nvim or
  a native-package-based manager. Load with `ft = "lua"`. Replaces the archived
  **neodev.nvim**; disable/remove neodev when migrating.
- **neoconf.nvim** — global/project-local JSON settings (`.neoconf.json`),
  imports VS Code/coc/nlsp settings, live-reloads LSP settings. Its README
  targets `nvim-lspconfig` setup order (set up before LSP config). Older
  plugin; verify against Neovim 0.13's native `vim.lsp.config` workflow.
  Nvim >= 0.7.2.
- **sidekick.nvim** — AI sidekick with two parts:
  - **Next Edit Suggestions** powered by Copilot LSP: diff previews, hunk
    navigation, `<Tab>` jump/apply; requires a GitHub Copilot subscription.
  - **AI CLI terminal** for Claude, Codex, Gemini, etc., with prompts and
    context variables (`{file}`, `{selection}`, `{diagnostics}`, ...); optional
    tmux/zellij session persistence. Works without Copilot.
  Requires Nvim >= 0.11.2 and a configured `copilot` LSP
  (`lsp/copilot.lua` + `vim.lsp.enable`; commonly from nvim-lspconfig).
  `:checkhealth sidekick`; sign in with `:LspCopilotSignIn`. Optional
  `snacks.nvim` for pickers/prompts.

## Requirements at a glance

| Plugin | Minimum Neovim |
|---|---|
| lazy.nvim, tokyonight, flash, todo-comments | 0.8.0 |
| zen-mode, twilight | 0.5 |
| persistence, neoconf | 0.7.2 |
| noice | 0.9.0 |
| trouble, edgy | 0.9.2 |
| which-key, snacks | 0.9.4 |
| lazydev | 0.10.0 |
| LazyVim, sidekick | 0.11.2 |

## How to choose

- Start with one plugin per need; these plugins are independent and share
  conventions (`opts = {}`, `:checkhealth <name>`).
- LazyVim (and other distributions) preconfigure much of this stack; a plain
  config uses only the pieces you install.
- `lazy.nvim` is third-party; Neovim 0.13's built-in `vim.pack` installs and
  updates plugins but has no lazy-loading or UI. Use `lazy.nvim` if you want
  its lazy-loading, or keep it simple with `vim.pack` and manual lazy `require`
  inside keymap/autocmd functions.
- Several plugins now target newer Neovim (0.11.2+ for LazyVim and sidekick), so
  check versions before mixing old and new.
