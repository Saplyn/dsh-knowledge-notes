# Upgrading Next.js: Next 16 changes, 16.x timeline, LTS and security

> Last verified: 2026-12-30 · Applies to: Next.js 16.5.3 (upgrading from 15.5.x and earlier 16.x) · Status: verified
> Sources: [Upgrading to version 16](https://nextjs.org/docs/app/guides/upgrading/version-16), [Codemods](https://nextjs.org/docs/app/guides/upgrading/codemods), [Next.js 16](https://nextjs.org/blog/next-16), [Next.js 16.5](https://nextjs.org/blog/next-16-5), [December 2026 security release](https://nextjs.org/blog/december-2026-security-release)

Next 16 is a large release: Turbopack is the default, synchronous request APIs are gone, middleware became Proxy, caching APIs changed, and image defaults moved. Next 16.1–16.5 then added Instant Navigations/Partial Prefetching, TypeScript 7 support, root params, `catchError`, Cache Components recommendations, and cross-deployment caching. This note is a migration checklist and version map; the [official upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16) remains authoritative.

## Release and support snapshot

| Version | Date | Notes |
|---|---|---|
| 16.0.0 | 2025-10-21/22 | Turbopack default, Cache Components, async-only request APIs, Proxy, React 19.2, image changes |
| 16.1.0 | 2025-12-18 | Turbopack File System Cache for dev; bundle analyzer (experimental) |
| 16.2.0 | 2026-03-18 | Faster dev/render; adapters stable (`adapterPath`); new error page; `transitionTypes` |
| 16.3.0 | 2026-08-03 | Instant Navigations + Partial Prefetching, TS 7, root params, `catchError`, `import.meta.glob` |
| 16.4.0 | 2026-10-06 | Cache Components recommended and default for new apps; React 19.3; `ensureStatic`, `prefetch()`, `navigation()` |
| 16.5.0 | 2026-12-02 | Faster Turbopack builds, cross-deployment caching, `next build --analyze`, GC on by default, `prefetch="navigation"`, experimental Go endpoints |
| 16.5.2 | 2026-12-15 | Security release (Active LTS) |
| 15.5.31 | 2026-12-15 | Security release (Maintenance LTS) |
| 16.5.3 | 2026-12-17 | Current patch/backport (not a feature release) |

Dates are from the release posts and npm; 16.5.3 is the latest npm `next` at verification ([npm](https://www.npmjs.com/package/next/v/16.5.3), [v16.5.3 release](https://github.com/vercel/next.js/releases/tag/v16.5.3)). LTS labels are those used in the security posts; the exact support windows were not stated on the pages reviewed — confirm the current policy before planning long-term support (`needs-recheck`).

## Recommended upgrade path

1. **Check runtime prerequisites**: Node.js >= 20.9.0, TypeScript >= 5.1.0, React 19 (`react`, `react-dom`, `@types/react`, `@types/react-dom` at latest), browsers Chrome/Edge/Firefox 111+, Safari 16.4+ ([upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#nodejs-runtime-and-browser-support)).
2. **Point coding agents at version-matched docs** (optional but useful): `npx @next/codemod@canary agents-md`; `next dev` maintains an `AGENTS.md` block pointing at `node_modules/next/dist/docs/`.
3. **Run the upgrade codemod**: `npx @next/codemod@canary upgrade latest` (or `npx next@canary upgrade --agent=latest` with an agent). It handles Turbopack config, `next lint` → ESLint CLI, `middleware` → `proxy`, `unstable_` prefixes, and `experimental_ppr`.
4. **Run the async request API codemod** if the app still used Next 15's synchronous compatibility: `npx @next/codemod@canary next-async-request-api .`.
5. **Generate route types**: `next typegen`, then migrate `params`/`searchParams` typings to `PageProps`/`LayoutProps`/`RouteContext`.
6. **Walk the breaking-change checklist** below; run build, type-check, lint, and E2E. A green build does not prove runtime behavior (Server Action IDs, caches, auth).
7. **Patch to 16.5.3** (or the 15.5.31 line if staying on 15.5) and re-test.

## Breaking changes in Next 16

### Async request APIs (removed synchronous access)

- `cookies()`, `headers()`, `draftMode()` are async only.
- `params` is a Promise in `layout`, `page`, `route`, `default`, `opengraph-image`, `twitter-image`, `icon`, `apple-icon`; `searchParams` is a Promise in `page`.
- Image-generating functions receive `params` **and** `id` as Promises; `sitemap({ id })` receives `id` as a Promise ([upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#async-request-apis-breaking-change)).
- Use the generated `PageProps<'/route'>`, `LayoutProps<'/route'>`, and `RouteContext<'/route'>` helpers. Client Component pages can read `searchParams` with `use()`.

### Turbopack and build tooling

- Turbopack is stable and the default for `next dev` and `next build`; remove `--turbopack` from scripts.
- A custom `webpack` config makes `next build` **fail** unless `--webpack` is passed or the config is migrated. Plugins that inject `webpack` config trigger this too ([Turbopack by default](https://nextjs.org/docs/app/guides/upgrading/version-16#turbopack-by-default)).
- `experimental.turbopack` → top-level `turbopack`. New options include advanced loader conditions and debug IDs.
- Webpack's `resolve.fallback` equivalent is `turbopack.resolveAlias`; prefer fixing client imports of Node built-ins.
- Sass tilde imports (`~pkg/...`) are unsupported; use `pkg/...` or `resolveAlias`.
- Turbopack File System Cache is on by default for dev and build; `next dev` writes to `.next/dev`; dev and build can run concurrently; a lockfile blocks duplicate instances ([upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#concurrent-dev-and-build)).
- `next dev` loads config once; `process.argv` no longer contains `dev` in the config (check `NODE_ENV` or `phase` instead).

### Caching and rendering

- `revalidateTag(tag)` → `revalidateTag(tag, profile)`; the recommended profile is `'max'`. `updateTag` (Server Actions only, read-your-own-writes) and `refresh` (Server Actions, re-run dynamic work) are new; `cacheLife`/`cacheTag` are stable without the `unstable_` prefix ([caching APIs](https://nextjs.org/docs/app/guides/upgrading/version-16#caching-apis)).
- `experimental.ppr` and `experimental_ppr` are removed; PPR is now enabled by `cacheComponents`. PPR in 16 behaves differently from Next 15 canaries; if you used PPR in a 15 canary, follow the migration guide rather than assuming parity.
- `experimental.dynamicIO` and `experimental.useCache` are removed; migrate to top-level `cacheComponents` (a semantic change, not a rename).
- With `cacheComponents`, route segment `dynamic`, `dynamicParams`, `revalidate`, and `fetchCache` are unsupported; `runtime` is unsupported. Use `use cache`/`cacheLife`/Suspense/`ensureStatic`/`instant` instead.
- `next/image` defaults changed: `minimumCacheTTL` 4 h, `qualities` `[75]`, no 16px in `imageSizes`, `maximumRedirects` 3, local IPs blocked, local query strings need `localPatterns.search`, `images.domains` deprecated, `next/legacy/image` deprecated ([image changes](https://nextjs.org/docs/app/guides/upgrading/version-16#nextimage-changes)).

### Routing, runtime, and API surface

- `middleware.ts` → `proxy.ts`, export `middleware` → `proxy`; Proxy is Node-runtime only. Keep `middleware.ts` only for Edge cases; it is deprecated. Config flags renamed (`skipProxyUrlNormalize`, etc.) ([middleware to proxy](https://nextjs.org/docs/app/guides/upgrading/version-16#middleware-to-proxy)).
- Parallel route slots now **require** `default.js`; builds fail without them.
- `next lint` is removed and `next build` no longer lints; `eslint-config-next@16` uses flat config and `eslint-plugin-react-hooks` v7 (new error rules such as `react-hooks/set-state-in-effect` can fail existing code) ([ESLint](https://nextjs.org/docs/app/guides/upgrading/version-16#eslint-flat-config)).
- `serverRuntimeConfig`/`publicRuntimeConfig` removed; use env vars.
- AMP removed; `devIndicators` options removed; `unstable_rootParams` replaced by `next/root-params`; `next build` no longer prints `size`/`First Load JS`.
- Scroll behavior: Next no longer overrides global `scroll-behavior: smooth` during navigation; add `data-scroll-behavior="smooth"` to `<html>` to restore the old behavior.
- `experimental.viewTransition` removed in 16.3 (works without config), `experimental.appNewScrollHandler` removed in 16.4, `experimental.lockDistDir` removed in 16.5. Remove these flags when upgrading ([flag removals](https://nextjs.org/docs/app/guides/upgrading/version-16#other-experimental-flags-removed-in-nextjs-16)).

### New in 16.3–16.5 worth adopting

- **16.3**: Instant Navigations and Partial Prefetching (`cacheComponents` + `partialPrefetching`); TypeScript 7 support via local `tsc`; `next/root-params`; `catchError`/`retry` stable; `import.meta.glob`; faster SSR with Node streams.
- **16.4**: Cache Components recommended for every app and enabled by default for new `create-next-app` projects; React 19.3; `ensureStatic`; `prefetch()`/`navigation()`; experimental lazy dynamic imports, worker threads, disk-cache GC, and the Rust React Compiler ([Next 16.4](https://nextjs.org/blog/next-16-4#new-experimental-features)).
- **16.5**: faster Turbopack builds, cross-deployment caching for `use cache: remote`, `next build --analyze`, GC on by default, Request Insights (`experimental.requestInsights`), `<Link prefetch="navigation">`, `next upgrade --ci`, experimental Go `route.go`/`proxy.go` and `next start --experimental-new-server`, experimental safe image optimization (`experimental.imgOptSafeMode`) ([Next 16.5](https://nextjs.org/blog/next-16-5)).

## Security releases and patching

- **December 15, 2026 — 16.5.2 (Active LTS) and 15.5.31 (Maintenance LTS)**: high-severity fixes for Server Action redirect-chain credential disclosure, unsafe `distDir` exposing build artifacts/action keys, unauthenticated HEAD-handling DoS on streaming Route Handlers, and image-optimization DoS (TIFF, extreme-aspect PNG); medium fixes for cross-origin link-prefetch XSS, a duplicate-query-parameter Proxy authorization bypass, and Turbopack font fetching trusting compromised CAs. Proxy bypasses are no longer classified as vulnerabilities ([December 2026 security release](https://nextjs.org/blog/december-2026-security-release)).
- **November 3, 2026 — 16.4.5 (Active LTS) and 15.5.29 (Maintenance LTS)**: cross-tenant cache disclosure via `unstable_cache` + `use cache` and nested `use cache` root params, binary `use cache` argument identity collisions, shared shell cache poisoning when Partial Prefetching was off, and response-framing issues ([November 2026 security release](https://nextjs.org/blog/november-2026-security-release)).
- **16.5.3** (2026-12-17) is a small backport patch on the 16.5 line, not a feature release ([v16.5.3](https://github.com/vercel/next.js/releases/tag/v16.5.3)).
- After patching: rebuild, re-run auth/action/image/streaming tests, and verify multi-instance cache coordination and `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` are in place. For streaming `GET` Route Handlers, add an explicit `HEAD`; restrict image sources; keep `distDir` outside served static roots.

## Do not carry forward

| Stale or common advice | Current position (16.5.3) |
|---|---|
| "`fetch` is cached by default" | Uncached by default since Next 15; opt in with `use cache` (Cache Components) or `cache: 'force-cache'` (previous model) |
| "Use `middleware.ts` for auth" | `proxy.ts` for optimistic redirects only; Proxy is not an authorization boundary |
| "Add `'use cache'` and you're done" | Requires `cacheComponents`; runtime APIs must be passed as args; set `cacheLife`; invalidate with tags |
| "`revalidateTag('posts')`" | `revalidateTag('posts', 'max')`; use `updateTag` in Server Actions for immediate consistency |
| "Enable `experimental.ppr`/`experimental_ppr`" | Removed; use `cacheComponents` |
| "`cacheLife`/`cacheTag` are experimental (unstable_)" | Stable in 16.0 |
| "Server Actions are experimental" | Stable since Next 14; `experimental.serverActions` config is still experimental |
| "`dynamic = 'force-static'` on a Cache Components route" | Unsupported with `cacheComponents`; use `use cache`/`ensureStatic` |
| "`images.domains`" | Deprecated; use `images.remotePatterns` |
| "Run `next lint`" | Removed; run ESLint/Biome directly |
| "Partial Prefetching arrived in 16.5" | Introduced in 16.3; 16.5 adds per-link `prefetch="navigation"` |
| "Cache Components is experimental" | Stable in 16.0; recommended since 16.4; default for new apps; default everywhere in Next 17 |

## Sources

- [Upgrading to version 16](https://nextjs.org/docs/app/guides/upgrading/version-16)
- [Codemods](https://nextjs.org/docs/app/guides/upgrading/codemods)
- [Next.js 16 release](https://nextjs.org/blog/next-16)
- [Next.js 16.3](https://nextjs.org/blog/next-16-3), [Next.js 16.4](https://nextjs.org/blog/next-16-4), [Next.js 16.5](https://nextjs.org/blog/next-16-5)
- [November 2026 security release](https://nextjs.org/blog/november-2026-security-release)
- [December 2026 security release](https://nextjs.org/blog/december-2026-security-release)
- [Upcoming December 2026 security release](https://nextjs.org/blog/upcoming-nextjs-security-release-december-2026)
- [v16.5.3 release](https://github.com/vercel/next.js/releases/tag/v16.5.3)
- [npm `next@16.5.3`](https://www.npmjs.com/package/next/v/16.5.3)
