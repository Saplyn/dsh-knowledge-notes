# Next.js production: config, assets, testing, deployment, performance

> Last verified: 2026-12-30 · Applies to: Next.js 16.5.3 (App Router, Node.js runtime, Turbopack) · Status: verified
> Sources: [Self-hosting](https://nextjs.org/docs/app/guides/self-hosting), [Deploying](https://nextjs.org/docs/app/getting-started/deploying), [Deploying to platforms](https://nextjs.org/docs/app/guides/deploying-to-platforms), [Testing](https://nextjs.org/docs/app/guides/testing), [Images](https://nextjs.org/docs/app/getting-started/images), [CSS](https://nextjs.org/docs/app/getting-started/css), [Turbopack](https://nextjs.org/docs/app/api-reference/turbopack)

This note covers the operational surface around the App Router: configuration, environment variables, assets, tests, deployment targets, multi-instance cache requirements, build tooling, and security patching.

## Configuration

- `next.config.ts` is the single config file (`NextConfig` type from `next`). Prefer typed config and keep it minimal.
- Common stable options: `cacheComponents`, `partialPrefetching`, `turbopack`, `images`, `output`, `outputFileTracingRoot`, `cacheHandler`, `cacheHandlers`, `cacheMaxMemorySize`, `deploymentId`, `generateBuildId`, `adapterPath`, `typedRoutes`, `reactCompiler`, `serverExternalPackages`, `transpilePackages`, `redirects`/`rewrites`/`headers`, `basePath`, `assetPrefix`.
- Experimental flags remain under `experimental` (e.g. `goRoutes`, `requestInsights`, `imgOptSafeMode`, `turbopackRustReactCompiler`, `authInterrupts`, `taint`, `useOffline`, `serverActions` settings). Do not treat them as stable.
- `turbopack` moved out of `experimental` in 16; the codemod rewrites `experimental.turbopack` to top-level `turbopack` ([Next 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#turbopack-configuration-location)).

```ts title="next.config.ts"
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'images.example.com', pathname: '/products/**' },
    ],
    qualities: [75, 90],
  },
  turbopack: {
    rules: { '*.css': { loaders: ['@tailwindcss/turbopack'] } },
  },
}

export default nextConfig
```

## Environment variables

- `.env`, `.env.local`, `.env.development`, `.env.production` are loaded from the project root (not from `src/`). Use `@next/env`'s `loadEnvConfig` when a root config file or test runner needs the same values ([environment variables](https://nextjs.org/docs/app/guides/environment-variables)).
- Server-only values are read from `process.env` on the server. **`NEXT_PUBLIC_*` values are inlined at build time** into client JavaScript; changing them after build has no effect. Dynamic lookups (`process.env[name]`) are not inlined ([bundling](https://nextjs.org/docs/app/guides/environment-variables#bundling-environment-variables-for-the-browser)).
- Server env is read at runtime during dynamic rendering. To force runtime evaluation in a route that would otherwise be prerendered, call `await connection()` before reading it; this is how one Docker image can be promoted across environments ([self-hosting env](https://nextjs.org/docs/app/guides/self-hosting#environment-variables)).
- `serverRuntimeConfig` and `publicRuntimeConfig` were removed in 16; do not migrate to `next/config`. Use server env + `NEXT_PUBLIC_` instead ([upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#runtime-configuration)).
- Keep `process.env` reads out of client code and, where possible, out of cached functions except for static name reads. Dynamic `process.env[key]` reads inside `use cache` disable cross-deployment cache reuse ([cache keys](https://nextjs.org/docs/app/api-reference/directives/use-cache#cache-keys)).
- `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` must be identical across all server instances and stable across rolling deployments ([self-hosting](https://nextjs.org/docs/app/guides/self-hosting#server-functions-encryption-key)).

## Images

- Use `next/image` for local/remote images; it generates `srcset`, lazy-loads, and optimizes at request time. For Image Optimization, Next.js documents `sharp` as the only additional dependency; it works with zero config on `next start` ([platform requirements](https://nextjs.org/docs/app/guides/deploying-to-platforms#minimum-requirements), [self-hosting](https://nextjs.org/docs/app/guides/self-hosting#image-optimization)).
- External images require `images.remotePatterns`; `images.domains` is deprecated. Wildcards: `*` one segment/subdomain, `**` at the start/end of a pattern. Omitted fields imply `**`—set protocol, hostname, pathname, and `search` explicitly for untrusted sources ([remotePatterns](https://nextjs.org/docs/app/api-reference/components/image#remotepatterns)).
- Local images with query strings require `images.localPatterns` with a `search` value; omitting `search` allows any query string ([localPatterns](https://nextjs.org/docs/app/api-reference/components/image#localpatterns)).
- Provide `sizes` for responsive/fill images; without it the browser assumes 100vw and `srcset` is coarse ([sizes](https://nextjs.org/docs/app/api-reference/components/image#sizes)).
- **Next 16 changed image defaults**: `minimumCacheTTL` 60 s → **4 hours**; `qualities` allows only **`[75]`** by default (others are coerced, direct `/_next/image?q=` requests with unsupported values return 400); `16` removed from `imageSizes`; `maximumRedirects` now **3**; local-IP optimization blocked unless `dangerouslyAllowLocalIP: true`; `next/legacy/image` deprecated ([upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#nextimage-changes)).
- Remote `remotePatterns` redirects are followed without re-validating the redirect target; cap or disable redirects with `images.maximumRedirects` ([image reference](https://nextjs.org/docs/app/api-reference/components/image#remotepatterns)).
- **Security**: image optimization has been a DoS target when attacker-controlled bytes are allowed at a permitted source (crafted TIFF and extreme-aspect PNG in the December 2026 release). Restrict allowed sources, keep images patched, and consider a dedicated image service; `experimental.imgOptSafeMode` (16.5) adds sandboxing/memory-safe decoders but is experimental ([December 2026 security release](https://nextjs.org/blog/december-2026-security-release), [Next 16.5](https://nextjs.org/blog/next-16-5#safe-mode-for-image-optimization)).
- Static export cannot use the default image optimizer; configure a custom loader (`loader` prop or `images.loaderFile`) or `unoptimized` ([static exports: image optimization](https://nextjs.org/docs/app/guides/static-exports#image-optimization)).

## Fonts and CSS

- `next/font/google` and `next/font/local` download/self-host fonts at build time and generate an adjusted fallback font to reduce layout shift; apply the font's `className` in the root layout for app-wide fonts. Prefer variable fonts ([fonts](https://nextjs.org/docs/app/getting-started/fonts), [font reference](https://nextjs.org/docs/app/api-reference/components/font#adjustfontfallback)).
- Global CSS, CSS Modules, and Tailwind 4 are supported. Global stylesheets imported inside `app/` are not removed on navigation; keep them truly global ([CSS](https://nextjs.org/docs/app/getting-started/css)).
- **Tailwind 4 with Turbopack** (default): install `tailwindcss` and `@tailwindcss/turbopack`, add a `turbopack.rules` entry for `*.css`, and `@import 'tailwindcss'` in the global stylesheet. With `--webpack` or Rspack, use `@tailwindcss/postcss` and `postcss.config.mjs` instead ([Tailwind setup](https://nextjs.org/docs/app/getting-started/css#tailwind-css)). `create-next-app` generates the Turbopack setup by default.
- Sass: modern Sass API; tilde imports (`~bootstrap/...`) are not supported by Turbopack; use `turbopack.resolveAlias` only as a last resort ([upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#sass-node_modules-imports)).

## Testing

- **Vitest + React Testing Library** for logic, hooks, and synchronous Server/Client Components. `async` Server Components are not supported by Vitest's React testing setup; cover them with end-to-end tests instead ([testing](https://nextjs.org/docs/app/guides/testing#async-server-components), [Vitest guide](https://nextjs.org/docs/app/guides/testing/vitest)).
- The Vitest guide notes that Vitest 5 and jsdom 31 require Node.js 24.15+ (newer than Next's Node 20.9 minimum); match your Node version or pick compatible test dependency versions ([Vitest guide](https://nextjs.org/docs/app/guides/testing/vitest#manual-setup)).
- **Playwright** for E2E; run against a production build (`next build` + `next start`) or use `webServer` in `playwright.config` for CI. Test authentication, mutations, redirects, streaming UI, and cache behavior in the real runtime ([Playwright guide](https://nextjs.org/docs/app/guides/testing/playwright)).
- `@next/playwright`'s `instant(page, callback)` helper (experimental) asserts what is visible immediately after navigation before dynamic content streams in; it works in `next dev` with Cache Components and needs `experimental.exposeTestingApiInProductionBuild` only on a test server for production builds ([testing instant navigations](https://nextjs.org/docs/app/guides/testing/playwright#testing-instant-navigations)).
- Unit-test the DAL, authorization checks, and validation directly; E2E-test the security boundaries (direct POST to a Server Action, unauthenticated handler access) rather than only the happy path.

## Deployment

| Target | Support |
|---|---|
| Node.js server (`next build` + `next start`) | All features; recommended default |
| Docker/containers | All features; use `output: 'standalone'` for a minimal image |
| Static export (`output: 'export'`) | Limited; no server features |
| Platform adapters (`adapterPath`) | Varies; verified adapters are Vercel and Bun |

- **Node/Docker**: all features work, including Server Components, ISR, PPR/Cache Components, Server Actions, Proxy, and `after()`. A single `next start` process is the minimum requirement; streaming needs chunked/HTTP2 transport, and shared cache is recommended for multi-instance consistency ([deploying to platforms](https://nextjs.org/docs/app/guides/deploying-to-platforms#feature-support-matrix)).
- **`output: 'standalone'`** traces only required files into `.next/standalone` and emits a minimal `server.js`. Copy `public/` and `.next/static/` next to it (or serve them from a CDN). `.env`/`.env.production` are copied into standalone output as defaults; do not bake secrets there—set env at runtime and delete the copied files if needed ([output](https://nextjs.org/docs/app/api-reference/config/next-config-js/output)).
- **Reverse proxy**: put nginx/ALB/etc. in front for TLS, rate limiting, malformed-request handling, and body limits. Disable response buffering for streaming (`X-Accel-Buffering: no` for nginx) and ensure load balancers support chunked/HTTP2 streaming ([self-hosting](https://nextjs.org/docs/app/guides/self-hosting#streaming-and-suspense)).
- **Static export** (`output: 'export'`, output in `out/`) cannot support: dynamic routes without `generateStaticParams` or with `dynamicParams: true`, request-dependent Route Handlers, `cookies()`, rewrites/redirects/headers, Proxy, ISR, default image optimization, Draft Mode, Server Actions, intercepting routes, or Cache Components/Partial Prefetching. Disable `cacheComponents` and `partialPrefetching` for static export ([static exports](https://nextjs.org/docs/app/guides/static-exports#unsupported-features)).
- **Adapters**: `adapterPath` is stable since 16.2. Verified adapters (Vercel, Bun) are open source and run the compatibility test suite; Cloudflare and Netlify are building verified adapters, and other platforms have their own integrations that may lag ([deploying](https://nextjs.org/docs/app/getting-started/deploying#adapters), [verified adapters](https://nextjs.org/docs/app/guides/deploying-to-platforms#verified-adapters)). Check a platform's feature matrix before relying on PPR/CDN caching.

### Self-hosting cache and multi-instance requirements

Next.js uses two cache planes: `cacheHandler` (singular) covers ISR/server cache paths (`fetch`, route handlers, `unstable_cache`, image optimization); `cacheHandlers` (plural) configures `use cache` / `use cache: remote` backends ([caching interfaces](https://nextjs.org/docs/app/guides/deploying-to-platforms#adapters)).

- Default server cache: in-memory (50 MB default) + local disk. It is per instance; ephemeral compute loses it. For multi-instance deployments, configure a shared `cacheHandler` (Redis/S3/etc.) and typically `cacheMaxMemorySize: 0` ([configuring caching](https://nextjs.org/docs/app/guides/self-hosting#configuring-caching)).
- A production cache handler must: store where every instance can reach it; bound size; serialize entries (they can contain `Buffer` and `Map`, which plain JSON cannot restore); index tags so `revalidateTag` invalidates across instances; handle storage errors.
- For Cache Components across instances, implement `refreshTags()` (and tag coordination) in your `cacheHandlers` so tag invalidations propagate; otherwise an invalidation on one instance leaves others stale until they notice ([multi-instance cache coordination](https://nextjs.org/docs/app/guides/self-hosting#multi-instance-cache-coordination)).
- Multi-server setup: stable `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`; `deploymentId` for version-skew detection (mismatch triggers a hard navigation); consistent `generateBuildId` if rebuilding per environment; immutable static assets can be shared across deployments ([version skew](https://nextjs.org/docs/app/guides/self-hosting#version-skew)).
- `after()` requires graceful shutdown: send `SIGINT`/`SIGTERM` and wait; allow a 10–30 s drain period. Work still running when the drain ends is lost; use a queue/Workflow SDK for durable jobs ([self-hosting `after`](https://nextjs.org/docs/app/guides/self-hosting#after)).
- Cache Components works on a plain Node server/container, not only on CDNs; CDN edge stitching is a performance optimization ([self-hosting cache components](https://nextjs.org/docs/app/guides/self-hosting#cache-components)).

## Build, performance, and observability

- `next build` uses Turbopack by default. A custom `webpack` config in `next.config` makes `next build` fail unless you migrate or pass `--webpack` ([Turbopack by default](https://nextjs.org/docs/app/guides/upgrading/version-16#turbopack-by-default)).
- **Turbopack File System Cache** is enabled by default for `next dev` and `next build`; tune or disable via `turbopackFileSystemCache`. `next dev` writes to `.next/dev` (separate from build output, so dev and build can run concurrently); a lockfile prevents multiple `next dev` or multiple `next build` instances on the same project ([upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#concurrent-dev-and-build)).
- **16.5 build improvements**: faster cold and warm builds, lower peak memory, smaller disk cache; Turbopack's garbage collector is on by default (`turbopackGc`); `next build --analyze` emits a bundle report from the production build ([Next 16.5](https://nextjs.org/blog/next-16-5)).
- **Bundle analysis**: `next analyze` (Turbopack Bundle Analyzer, introduced experimentally in 16.1 and expanded in 16.4) shows route/client/server treemaps and import chains; `next build --analyze` (16.5) produces a report during the normal build; `@next/bundle-analyzer` remains the Webpack option ([package bundling](https://nextjs.org/docs/app/guides/package-bundling), [Next 16.1](https://nextjs.org/blog/next-16-1#nextjs-bundle-analyzer-experimental)).
- `next build` no longer prints `size`/`First Load JS`; measure with Lighthouse/Core Web Vitals or bundle analysis instead ([upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#performance-improvements)).
- **Type checking**: `next build` uses the project-local `tsc` CLI by default, which supports TypeScript 6 and TypeScript 7. TS 7 does not expose the JavaScript compiler API; `experimental.useTypeScriptCli: false` opts back into the API (and fails with TS 7). `next typegen` generates `PageProps`/`LayoutProps`/`RouteContext` without a full build; use `next typegen && tsc --noEmit` in CI ([TypeScript config](https://nextjs.org/docs/app/api-reference/config/typescript#using-typescript-7), [`next typegen`](https://nextjs.org/docs/app/api-reference/cli/next#next-typegen-options)).
- **Observability**: `instrumentation.ts` exports `register()` (runs once per server instance; use `@vercel/otel` or your OTel SDK); `instrumentation-client.ts` for browser instrumentation; `after()` for best-effort logs/analytics; `useReportWebVitals` reports LCP/CLS/INP ([instrumentation](https://nextjs.org/docs/app/guides/instrumentation), [OpenTelemetry](https://nextjs.org/docs/app/guides/open-telemetry)).
- `experimental.requestInsights` (16.5) keeps recent dev requests and shows where a slow App Router request spent time; `next build --debug-prerender` and `--debug-build-paths` help diagnose prerender errors ([Next 16.5](https://nextjs.org/blog/next-16-5#request-insights), [building](https://nextjs.org/docs/app/guides/building)).
- Production checklist highlights: static shell coverage, cache profiles/tags, Suspense boundaries, auth checks, metadata, image/font optimization, bundle size, and observability ([production checklist](https://nextjs.org/docs/app/guides/production-checklist)).

## Security operations

- **Patch discipline matters.** December 2026: **16.5.2 (Active LTS)** and **15.5.31 (Maintenance LTS)** fixed high-severity issues including platform credential disclosure via Server Action redirect chains, unsafe `distDir` exposing build artifacts/action keys, unauthenticated DoS via automatic HEAD handling of streaming GET handlers, and two image-optimization DoS issues; medium issues included cross-origin link-prefetch XSS and a duplicate-query-parameter Proxy authorization bypass. **16.5.3** is the current backport patch ([December 2026 release](https://nextjs.org/blog/december-2026-security-release), [v16.5.3](https://github.com/vercel/next.js/releases/tag/v16.5.3)).
- November 2026: 16.4.5 (Active LTS) / 15.5.29 (Maintenance LTS) fixed cross-tenant cache disclosure (root params + `unstable_cache`/nested `use cache`), binary-argument cache-key collisions, and shared-shell cache poisoning when Partial Prefetching was disabled ([November 2026 release](https://nextjs.org/blog/november-2026-security-release)).
- **Proxy is not an authorization boundary**; as of December 2026 Proxy bypasses are no longer classified as vulnerabilities. Enforce authn/authz in Server Components, Server Actions, Route Handlers, or a DAL ([December 2026 release](https://nextjs.org/blog/december-2026-security-release)).
- Harden deployment: keep `distDir` outside served static roots; restrict image sources and consider `imgOptSafeMode`; add explicit `HEAD` for streaming `GET` handlers; set CSP/security headers and rate limits at the edge ([CSP](https://nextjs.org/docs/app/guides/content-security-policy)).
- `next upgrade --agent` (16.4) and scheduled `next upgrade --ci` (16.5) can automate upgrades and open PRs. Use them as a convenience, review the diff, and never let an agent upgrade without running the app's tests ([Next 16.4](https://nextjs.org/blog/next-16-4#agent-upgrades), [Next 16.5](https://nextjs.org/blog/next-16-5#automatically-upgrade-your-app-in-ci)).

## Sources

- [Self-hosting](https://nextjs.org/docs/app/guides/self-hosting)
- [Deploying](https://nextjs.org/docs/app/getting-started/deploying)
- [Deploying to platforms](https://nextjs.org/docs/app/guides/deploying-to-platforms)
- [Static exports](https://nextjs.org/docs/app/guides/static-exports)
- [Environment variables](https://nextjs.org/docs/app/guides/environment-variables)
- [Images](https://nextjs.org/docs/app/getting-started/images), [Image component](https://nextjs.org/docs/app/api-reference/components/image)
- [Fonts](https://nextjs.org/docs/app/getting-started/fonts), [CSS](https://nextjs.org/docs/app/getting-started/css)
- [Testing](https://nextjs.org/docs/app/guides/testing), [Vitest](https://nextjs.org/docs/app/guides/testing/vitest), [Playwright](https://nextjs.org/docs/app/guides/testing/playwright)
- [Turbopack](https://nextjs.org/docs/app/api-reference/turbopack), [Package bundling](https://nextjs.org/docs/app/guides/package-bundling)
- [Instrumentation](https://nextjs.org/docs/app/guides/instrumentation), [OpenTelemetry](https://nextjs.org/docs/app/guides/open-telemetry)
- [Production checklist](https://nextjs.org/docs/app/guides/production-checklist)
- [Next.js 16.5](https://nextjs.org/blog/next-16-5)
- [December 2026 security release](https://nextjs.org/blog/december-2026-security-release), [November 2026 security release](https://nextjs.org/blog/november-2026-security-release)
- [Upgrading to version 16](https://nextjs.org/docs/app/guides/upgrading/version-16)
