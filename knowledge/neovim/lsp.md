# Neovim built-in LSP client

> Last verified: 2026-12-26 · Applies to: Neovim 0.13.0 · Status: verified
> Sources: [Neovim LSP documentation](https://neovim.io/doc/user/lsp.html), [Neovim 0.13 release notes](https://neovim.io/doc/user/news.html)

Neovim ships an LSP client (`vim.lsp`). Language servers are separate programs
you install with your package manager or from upstream. You do **not** need a
plugin to configure them.

## Minimal setup

```lua
vim.lsp.config['emmylua_ls'] = {
  cmd = { 'emmylua_ls' },
  filetypes = { 'lua' },
  root_markers = { { '.emmyrc.json', '.luarc.json' }, '.git' },
  settings = { runtime = { version = 'LuaJIT' } },
}

vim.lsp.enable('emmylua_ls')
```

- `root_markers`: files that identify the workspace root; nested lists are
  equal priority. Buffers that share a root reuse one client/connection.
- Put a config in `lsp/<name>.lua` on `runtimepath` returning the config table
  as an alternative to `vim.lsp.config`; `after/lsp/<name>.lua` overrides
  configs provided by plugins.
- `vim.lsp.enable()` activates the config for matching filetypes when
  `buftype` is empty or `help` and a root resolves (or
  `workspace_required=false`). It also attaches to existing buffers.

## Config merge order

Lowest to highest priority (deep merge with force semantics):

1. The `'*'` config (`vim.lsp.config('*', {...})`).
2. All `lsp/<name>.lua` files on `runtimepath`, merged.
3. All `after/lsp/<name>.lua` files.
4. Configs defined elsewhere, e.g. `vim.lsp.config('name', {...})`.

`neovim/nvim-lspconfig` is an optional collection of `lsp/*.lua` configs that
feeds into this same system; it is not required to start the client.

## Built-in defaults

When a server supports them and the option/keymap is not already customized:

- Global keymaps: `gra` code action (normal/visual), `gri` implementation,
  `grn` rename, `grr` references, `grt` type definition, `grx` run code lens,
  `gO` document symbols, Insert `<C-S>` signature help.
- Buffer-local: `K` hover, `'omnifunc'`, `'tagfunc'`, `'formatexpr'`;
  diagnostics; document colors.

Defining an `LspAttach` handler is how you customize or opt out:

```lua
vim.api.nvim_create_autocmd('LspAttach', {
  group = vim.api.nvim_create_augroup('my.lsp', { clear = true }),
  callback = function(ev)
    local client = assert(vim.lsp.get_client_by_id(ev.data.client_id))

    -- remove a buffer-local default
    vim.keymap.del('n', 'K', { buf = ev.buf })
    vim.bo[ev.buf].formatexpr = nil
    vim.bo[ev.buf].omnifunc = nil
    vim.lsp.document_color.enable(false, { bufnr = ev.buf })

    -- completion is disabled by default; opt in when supported
    if client:supports_method('textDocument/completion') then
      vim.lsp.completion.enable(true, client.id, ev.buf, { autotrigger = true })
    end

    -- format on save if the server has no willSaveWaitUntil support
    if not client:supports_method('textDocument/willSaveWaitUntil')
        and client:supports_method('textDocument/formatting') then
      vim.api.nvim_create_autocmd('BufWritePre', {
        buffer = ev.buf,
        callback = function()
          vim.lsp.buf.format({ bufnr = ev.buf, id = client.id, timeout_ms = 1000 })
        end,
      })
    end
  end,
})
```

Remove global defaults with `vim.keymap.del` or `:unmap`. Features disabled by
default and enabled manually include code lens, linked editing range, inlay
hints, and inline completion.

## Commands and diagnostics

| Command | Effect |
|---|---|
| `:lsp enable [config]` / `:lsp disable [config]` | Activate / deactivate a config for current and future buffers |
| `:lsp restart [client]` / `:lsp stop [client]` | Restart / stop running clients (current buffer if no name) |
| `:checkhealth vim.lsp` | Diagnose enabled configs, attached clients, file watching |

- `vim.diagnostic.config()` customizes diagnostics display.
- Large workspaces with poor performance: check `:checkhealth vim.lsp` for
  "file watching"; disabling `workspace.didChangeWatchedFiles` in the `'*'`
  capability is the documented workaround.
- The LSP workspace root does not change Neovim's current directory. Use `:bcd`
  to set a buffer-local directory to the workspace root when commands should
  run there.
