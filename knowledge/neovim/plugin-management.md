# Neovim plugin management

> Last verified: 2026-12-26 · Applies to: Neovim 0.13.0 · Status: verified
> Sources: [Nvim packages and vim.pack](https://neovim.io/doc/user/pack.html), [Nvim 0.13 release notes](https://neovim.io/doc/user/news.html), [kickstart.nvim README](https://github.com/nvim-lua/kickstart.nvim), [lazy.nvim README](https://github.com/folke/lazy.nvim)

Neovim has a built-in plugin manager since 0.12: **`vim.pack`**. It needs the
`git` executable; plugins must be Git repositories.

## vim.pack quickstart

Add plugins in `init.lua` (see
[configuration-layout.md](configuration-layout.md) for the config layout):

```lua
vim.pack.add({
  'https://github.com/user/plugin1',
  { src = 'https://github.com/user/plugin2', name = 'plugin2' },
  -- semver range: install the latest tag inside the range
  { src = 'https://github.com/user/plugin3', version = vim.version.range('1.0') },
  -- branch, tag, or commit hash
  { src = 'https://github.com/user/plugin4', version = 'main' },
})
```

- Installs into `site/pack/core/opt` under `stdpath('data')`
  (`~/.local/share/nvim`).
- Restart (`:restart`) after config changes. `:restart` saves/restores the
  current session; `:restart!` does not.
- Plugins installed from `vim.pack.add()` are usable right after the call
  (module code can be `require`d).
- `vim.pack.add` options: `confirm` (default true) and `load` (controls
  sourcing `plugin/`/`ftdetect/`; default is false during `init.lua` and true
  afterwards). Use a function to take full responsibility for loading.

## Managing plugins (0.13)

| Action | Command |
|---|---|
| Update all (interactive diff, `:write` applies, `:quit` discards) | `:packupdate` |
| Update without confirmation | `:packupdate!` |
| Update without fetching, or from lockfile | `:packupdate ++offline` / `++lockfile` |
| Remove a plugin | `:packdel <name>` (inactive only unless `!`); `:packdel ++all` removes all inactive |
| Check health | `:checkhealth vim.pack` |

- Lockfile: `nvim-pack-lock.json` in `stdpath('config')` (path controlled by
  `'packlockfile'`). Commit it to version control so other machines install
  the exact revisions on first `vim.pack.add()`; `:packupdate ++lockfile`
  re-applies it.
- Changing a plugin's `version`/`src` in `init.lua` then restarting only
  updates the lockfile; run `:packupdate` (add `++offline` if only switching
  tags) to change files on disk.
- `PackChangedPre` / `PackChanged` autocommand events fire on install/update/
  delete; `ev.data` has `spec`, `path`, `kind`, `active`. Use them for build
  steps (e.g. run a compiler in `ev.data.path`).
- Plugins may ship a `pkg.json` manifest (see https://packspec.org/) declaring
  dependencies and install/update scripts; `vim.pack` honors it.

## Traditional Vim packages

Still supported: `pack/*/start/<plugin>` is loaded at startup, and
`pack/*/opt/<plugin>` loads on demand with `:packadd <name>` (or `:packadd!`
in config). Search path is `'packpath'`, not `'runtimepath'`.

## Third-party managers

- **lazy.nvim** is a widely used third-party manager that adds lazy-loading on
  events/commands/filetypes/keymaps, a UI, and a `lazy-lock.json` lockfile.
  Requires Neovim built with LuaJIT and Git >= 2.19.0 for partial clones.
- Third-party managers are optional; built-in `vim.pack` covers install/update
  without lazy-loading. Do not mix manager-managed and `vim.pack`-managed
  copies of the same plugin.
- See [folke-plugins.md](folke-plugins.md) for a survey of the plugins built
  around lazy.nvim (LazyVim, snacks, which-key, trouble, noice, and others).

## Starter configurations

- **kickstart.nvim** (`nvim-lua/kickstart.nvim`): single-file, fully
  documented starting point, now built on `vim.pack`; not a distribution.
  Good for learning what every line does.
- **LazyVim** and similar: pre-configured distributions built on lazy.nvim.
  Faster start, more magic; harder to reason about when debugging.
- Cloning a starter requires backing up your existing config and data
  directories. Use `NVIM_APPNAME=nvim-name` to try an alternate config
  directory in parallel.

## Practical advice

- Start with no plugins (or only a theme/picker); add a plugin for a concrete
  need and read its docs for the minimum supported Nvim version.
- Check `:checkhealth` and `:checkhealth vim.pack` when a plugin misbehaves.
- Prefer plugins that ship a `packspec`/`pkg.json` manifest when using
  `vim.pack`, so dependencies and build steps are handled.
- An optional config collection for the built-in LSP client is
  `neovim/nvim-lspconfig`; it is not required to start the client. See
  [lsp.md](lsp.md).
