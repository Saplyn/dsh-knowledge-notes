# Vite

> Last verified: 2026-12-17 · Applies to: Vite 8.4.4 (docs at 8.4.2) · Status: verified
> Sources: [Vite Guide](https://vite.dev/guide/), [Vite 8 announcement](https://vite.dev/blog/announcing-vite8.html), [Features](https://vite.dev/guide/features), [Env and modes](https://vite.dev/guide/env-and-mode), [Migration from v7](https://vite.dev/guide/migration), [CLI](https://vite.dev/guide/cli)

Vite is the default development server and build tool for Vue and Nuxt
projects. It provides fast startup, native-ESM development, framework HMR, and
production bundling. Use it with `@vitejs/plugin-vue` for Vue, or let Nuxt
configure it.

## Vite 8 architecture

Vite 8 replaces the esbuild + Rollup pairing with **Rolldown** as its single
Rust-based bundler and **Oxc** for JavaScript/TypeScript transforms. The
announcement reports up to 10–30x faster builds while maintaining plugin
compatibility. Check plugin compatibility and release notes when upgrading a
toolchain, especially plugins that reach into esbuild options.

- `optimizeDeps.esbuildOptions` is deprecated in favor of
  `optimizeDeps.rolldownOptions`.
- The `esbuild` config option is deprecated in favor of `oxc`; legacy options
  are converted for compatibility.
- `vite optimize` is deprecated; dependency pre-bundling runs automatically.
- The default browser target moved with Baseline Widely Available updates:
  Chrome/Edge 111, Firefox 114, Safari 16.4 (as of 2026-01-01).
- Vite requires Node.js 20.19+ or 22.12+. Check the active Node version before
  installing; some templates require a higher version.

## Starting and scripts

```bash
npm create vite@latest
npm run dev
npm run build
npm run preview
```

- `vite` starts the dev server; `vite build` writes production assets (by
  default to `dist/`); `vite preview` serves the build locally for checking.
- `vite preview` is **not** a production server. Deploy `dist/` to a static
  host or the framework's production server.
- A project using `fnm` may switch Node versions by directory; check
  `fnm current` before installing or building.

## Configuration

```ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': '/src',
    },
  },
  server: {
    proxy: {
      '/api': 'http://localhost:3000',
    },
  },
})
```

- `plugins` is the main extension point. The plugin API is compatible with the
  Rollup plugin model; check the plugin registry and each plugin's current
  compatibility before adding one.
- Common options: `root`, `base`, `resolve.alias`, `server.proxy`,
  `server.port`, `build.outDir`, `build.target`, and `define`.
- `base` must match the deployment subpath. A wrong base produces broken asset
  URLs in production.
- Prefer checking `vite.config.*` and the current docs for new options rather
  than copying configuration from old projects.

## Environment variables and modes

- Vite exposes built-ins on `import.meta.env`: `MODE`, `BASE_URL`, `PROD`,
  `DEV`, and `SSR`.
- Variables prefixed with `VITE_` are exposed to client code. Values are
  strings, even if they look like numbers or booleans.
- Never put secrets in `VITE_*`; they are bundled into client output.
- `.env` and `.env.local` load in all modes; `.env.[mode]` and
  `.env.[mode].local` load for that mode. Mode-specific values take precedence.
- `.env` files are loaded at startup; restart the dev server after changing
  them.
- Use `import.meta.env` in code and the `envPrefix` option if a different
  prefix is required. Do not expose server credentials.
- Bun automatically loads `.env` files before scripts run; this can interact
  with Vite's own env loading when using Bun as the package manager.

## TypeScript, CSS, and assets

- Vite transpiles `.ts`/`.tsx` with Oxc but **does not type-check**. Run
  `vue-tsc --noEmit` for Vue or `tsc --noEmit` for TypeScript in a separate
  script/process. Vite's Handbook page recommends `isolatedModules: true` and
  type-only imports (`import type`) for compatibility with per-file
  transpilation.
- For Vue, use `@vitejs/plugin-vue`; for Tailwind v4, use
  `@tailwindcss/vite`; for Nuxt UI in a plain Vue app, use
  `@nuxt/ui/vite`. Plugin order matters for some integrations; follow each
  integration's install guide.
- Imported assets are hashed and emitted as files; `public/` files are copied
  as-is and referenced by absolute URL. Do not put imported, hashed assets in
  `public/` or expect processing for files there.
- Vite supports `?raw`, `?url`, and similar query suffixes for asset/import
  forms, and `import.meta.glob` for glob imports. Use them deliberately and
  keep types accurate.

## HMR and development

- Vite serves source as native ES modules; frameworks integrate HMR through
  the Vite HMR API. Vue single-file-component HMR is provided by the Vue
  plugin.
- Dependency pre-bundling converts CommonJS/UMD packages to ESM for the dev
  server and strongly caches them.
- `--force` ignores the dependency cache and re-bundles. Use it when the cache
  is stale, not as a routine fix.
- The dev server is not a security boundary. Do not expose it publicly with
  secrets or unrestricted proxy targets.

## Text, TypeScript, and tooling compatibility

- Vite does not type-check, lint, or test. Pair it with `tsc`/`vue-tsc`,
  ESLint, and Vitest.
- Vite 8 uses Oxc for transforms; the old `esbuild` options are deprecated.
  Check migration warnings when upgrading from Vite 7.
- Vite's `tsconfig` use is partial: `isolatedModules`, `useDefineForClassFields`,
  and certain transform options matter; `target` is ignored by Vite. Follow
  [typescript.md](../typescript/typescript.md) for compiler settings.
- Vitest 5 requires Vite >=6.4 and Node >=22.12. See [testing.md](../web/testing.md).
- Nuxt configures Vite internally. Prefer Nuxt's module/config hooks over
  adding a second independent Vite pipeline.

## Sources

- [Vite Guide](https://vite.dev/guide/)
- [Vite 8 announcement](https://vite.dev/blog/announcing-vite8.html)
- [Vite Features](https://vite.dev/guide/features)
- [Env Variables and Modes](https://vite.dev/guide/env-and-mode)
- [Migration from v7](https://vite.dev/guide/migration)
- [CLI](https://vite.dev/guide/cli)
