# Next.js App Router: structure, routing, navigation, metadata, errors

> Last verified: 2026-12-30 · Applies to: Next.js 16.5.3 (App Router) · Status: verified
> Sources: [Next.js documentation](https://nextjs.org/docs), [Project structure](https://nextjs.org/docs/app/getting-started/project-structure), [Layouts and pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages), [Next.js 16.5](https://nextjs.org/blog/next-16-5), [Next 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16)

Next.js 16.5 is a React framework whose **App Router** (`app/`) renders React Server Components on the server, streams HTML and an RSC payload, and adds file-system routing, Server Functions, Route Handlers, Proxy, metadata, caching, and building conventions. This domain covers the App Router. The Pages Router still exists but is legacy; do not mix its data APIs (`getServerSideProps`, `getStaticProps`) into new code.

## Current release facts

| Fact | Value at verification | Evidence |
|---|---|---|
| Docs version | 16.5.3 | [`llms.txt`](https://nextjs.org/docs/llms.txt) header `@doc-version: 16.5.3` |
| Current npm release | 16.5.3, published 2026-12-17 | [npm `next`](https://www.npmjs.com/package/next/v/16.5.3) |
| 16.5 minor release | 2026-12-02 | [Next.js 16.5](https://nextjs.org/blog/next-16-5) |
| Security patch | 16.5.2, 2026-12-15, labeled **Active LTS** | [December 2026 security release](https://nextjs.org/blog/december-2026-security-release) |
| Maintenance LTS | 15.5.31, 2026-12-15 | [December 2026 security release](https://nextjs.org/blog/december-2026-security-release) |
| 16.5.3 content | Backport patch (MCP package, docs, test fixes); not a new feature release | [v16.5.3 release](https://github.com/vercel/next.js/releases/tag/v16.5.3) |
| Runtime/compiler floor | Node.js >= 20.9.0, TypeScript >= 5.1.0, Chrome/Edge/Firefox 111+, Safari 16.4+ | [Next 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#nodejs-runtime-and-browser-support) |
| React runtime | React 19.3 canary bundled; Next 16.4 announced React 19.3 features | [Next 16.4](https://nextjs.org/blog/next-16-4#react-193); Next 16.5.3 bundles `19.3.0-canary-89d7b2b4-20261123` ([package](https://www.npmjs.com/package/next/v/16.5.3)) |

Cache Components are stable in 16.0, recommended for every app since 16.4, and enabled by default for new App Router apps; both Cache Components and Partial Prefetching are announced to become defaults in the next major release (Next 17). See the data and caching note for details.

## Project layout

```text
next.config.ts          # build/runtime configuration
proxy.ts                # request-time proxy (formerly middleware.ts)
instrumentation.ts      # server startup instrumentation (OpenTelemetry, etc.)
app/                    # App Router
  layout.tsx            # required root layout (<html>, <body>)
  page.tsx              # route /
  globals.css
  (marketing)/          # route group: no URL segment
    about/page.tsx      # /about
  blog/
    layout.tsx          # wraps /blog and children
    page.tsx            # /blog
    [slug]/page.tsx     # /blog/:slug
    loading.tsx         # segment loading UI
    error.tsx           # segment error boundary
    not-found.tsx       # segment 404 UI
  api/posts/route.ts    # Route Handler (/api/posts)
  _components/          # private folder; colocated, not routable
public/                 # static files served as-is
```

- Only a `page` or `route` file makes a segment publicly routable; colocated components, data modules, and `_private` folders are safe to keep inside `app/`.
- The root layout is required and must render `<html>` and `<body>`. Do not hand-write `<head>` tags there; use the Metadata API ([layout reference](https://nextjs.org/docs/app/api-reference/file-conventions/layout#root-layout)).
- `template.tsx` sits between a layout and its children and gets a fresh key per navigation, so Client Component state resets; `layout.tsx` preserves state and does not re-render on navigation. Use templates for enter animations or "reset on navigate" forms, layouts for persistent chrome ([template reference](https://nextjs.org/docs/app/api-reference/file-conventions/template)).
- Multiple root layouts are possible (e.g. `app/(shop)/layout.tsx` and `app/(admin)/layout.tsx`). Navigating between them causes a full page load.

### Special files and hierarchy

| File | Role |
|---|---|
| `layout` | Shared UI; persists across navigation; nested by folder |
| `page` | Public UI for a route |
| `loading` | Suspense fallback for the segment; prefetched |
| `error` | Error boundary; must be a Client Component; receives `{ error, retry }` |
| `global-error` | Replaces the root layout; must render its own `<html>`/`<body>` |
| `not-found` | UI for `notFound()` |
| `template` | Like layout but remounts on navigation |
| `route` | Route Handler (Web `Request` → `Response`); cannot coexist with `page` in the same segment |
| `default` | Fallback for a parallel route slot; **required in every slot since 16** |

Rendering order: `layout` → `template` → `error` → `loading` → `not-found` → `page` (or nested layout) ([project structure](https://nextjs.org/docs/app/getting-started/project-structure#component-hierarchy)).

## Routing

- **Dynamic segments**: `[slug]`, catch-all `[...slug]`, optional catch-all `[[...slug]]` ([dynamic routes](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)).
- **Route groups** `(marketing)` group files and layouts without adding a URL segment; **private folders** `_components` opt out of routing.
- **Parallel routes** `@modal`, `@analytics` pass slots as props to the parent layout. Every slot needs an explicit `default.tsx` in Next 16 or the build fails ([parallel routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes)).
- **Intercepting routes** `(.)`, `(..)`, `(..)(..)`, `(...)` render another route inside the current layout while masking the URL, typically for shareable modals paired with a parallel slot ([intercepting routes](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes)).
- `params` and `searchParams` are **Promises**. Next 15's temporary synchronous access is removed in 16 ([upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#async-request-apis-breaking-change)). Type them with the generated `PageProps<'/blog/[slug]'>` / `LayoutProps` helpers (globally available after `next dev`, `next build`, or `next typegen`):

  ```tsx
  export default async function Page(props: PageProps<'/blog/[slug]'>) {
    const { slug } = await props.params
    const { q } = await props.searchParams
    return <h1>{slug}</h1>
  }
  ```

- A Client Component page can read `searchParams` with React's `use(props.searchParams)`; in Client Components elsewhere use `useSearchParams()`.
- `searchParams` is request data, so it defers the page to request-time rendering. With Cache Components, put the access behind `<Suspense>` (see the data and caching note).
- `generateStaticParams()` lists param values to prerender. With Cache Components, listed URLs get a full prerender; unlisted URLs get the reusable **App Shell** first, then upgrade in the background and are cached for later visits ([ISR with Cache Components](https://nextjs.org/docs/app/guides/incremental-static-regeneration-cache-components)).

## Layouts and navigation

- Layouts preserve state and remain interactive across navigations. Layouts **do not** re-render on navigation, so they cannot read live search params and are a poor place for session checks; check auth near the data or in the page/action ([auth guide](https://nextjs.org/docs/app/guides/authentication#layouts-and-auth-checks)).
- A layout does **not** control whether its children render. Hiding a link in a layout is not authorization.
- Use `<Link>` from `next/link` for client-side navigation. `prefetch` accepts `false`, `"auto"`/`"shell"`/`null` (default), `true`/`"prefetch"`, or `"navigation"` ([Link reference](https://nextjs.org/docs/app/api-reference/components/link#prefetch)). Prefetching runs in production only.
- With **Partial Prefetching** (`partialPrefetching: true`, requires `cacheComponents`), the default prefetch is the route's App Shell, and URL-dependent cached content is added by `<Link prefetch={true}>`; `prefetch="navigation"` also includes content deferred with `await navigation()` ([Adopting Partial Prefetching](https://nextjs.org/docs/app/guides/adopting-partial-prefetching)). Partial Prefetching was introduced in 16.3; 16.5 adds the per-link `"navigation"` mode.
- `loading.tsx` streams the whole segment and is prefetched. It cannot cover work done in the layout above it; put `<Suspense>` close to the uncached access instead ([loading reference](https://nextjs.org/docs/app/api-reference/file-conventions/loading)).
- Hooks for Client Components: `useRouter()` (`push`, `replace`, `back`, `refresh`, `prefetch`), `usePathname()`, `useSearchParams()`, `useParams()`. `useSearchParams()` in a prerendered route forces the nearest `<Suspense>` boundary to client-render on first load, so wrap the consumer in `<Suspense>` ([useSearchParams](https://nextjs.org/docs/app/api-reference/functions/use-search-params)).
- `useLinkStatus()` (from `next/link`) exposes `pending` for slow navigations. `<Link onNavigate>` can cancel a navigation, and `transitionTypes` feeds React view transitions ([Link reference](https://nextjs.org/docs/app/api-reference/components/link)).
- `router.refresh()` refetches the current route's RSC payload without invalidating server caches; `refresh()` from `next/cache` is the Server Action equivalent ([useRouter](https://nextjs.org/docs/app/api-reference/functions/use-router#routerrefresh)).

## Metadata and OG images

- Export a static `metadata` object or an async `generateMetadata(props, parent)` from a layout or page. Both are **Server Component only**, and you cannot export both from the same segment ([metadata and OG images](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)).
- Next always emits `charset` and `viewport` meta tags; everything else comes from the Metadata API. Set `metadataBase` in the root layout so relative `openGraph.images`, `alternates.canonical`, etc. resolve to absolute URLs ([generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata#metadatabase)).
- Dynamic metadata can stream after the initial UI for dynamic pages; bots that cannot handle streamed metadata are detected and served a blocking render ([streaming metadata](https://nextjs.org/docs/app/getting-started/metadata-and-og-images#streaming-metadata)).
- `fetch` calls inside `generateMetadata` are memoized across the page, layout, `generateStaticParams`, and other metadata calls.
- File conventions: `opengraph-image.tsx`, `twitter-image.tsx`, `icon.tsx`, `apple-icon.tsx`, `sitemap.ts`, `robots.ts`, `manifest.ts`. Dynamic OG images use `ImageResponse` from `next/og` and get `params` as a Promise in 16 ([OG image reference](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/opengraph-image)). See the official metadata and OG-image references linked above for complete examples.
- If `generateMetadata` uses `'use cache'`, its return value must be serializable: return `metadataBase` as a string, not a `URL` ([generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata#metadatabase)).

## Errors, not-found, and redirects

- Model **expected** failures (validation, missing rows, permission denied) as returned values; reserve thrown errors for unexpected bugs ([error handling](https://nextjs.org/docs/app/getting-started/error-handling)).
- `notFound()` throws `NEXT_HTTP_ERROR_FALLBACK;404`, renders the nearest `not-found.tsx`, and injects a `noindex` robots tag. It works in Server Components, Server Functions, and Route Handlers ([notFound](https://nextjs.org/docs/app/api-reference/functions/not-found)).
- `redirect()` / `permanentRedirect()` throw `NEXT_REDIRECT`; call them **outside** `try/catch` (or rethrow with `unstable_rethrow`). `redirect` uses 307 by default, 303 for progressive-enhancement form submissions, and client-side navigation when JS is available ([redirect](https://nextjs.org/docs/app/api-reference/functions/redirect)).
- `error.tsx` must be a Client Component. It receives `{ error, retry }`; `retry()` (stable in 16.3) re-fetches and re-renders the boundary's children, while `reset()` only clears error state ([error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error)). Error boundaries catch render errors, not event-handler errors.
- `catchError()` from `next/error` creates a component-level boundary that is aware of `redirect()`/`notFound()` and supports `retry()`; stable in 16.3 ([catchError](https://nextjs.org/docs/app/api-reference/functions/catchError)).
- `global-error.tsx` replaces the root layout and must render its own `<html>`/`<body>`.
- `forbidden()` / `unauthorized()` and `forbidden.tsx` / `unauthorized.tsx` are available with the experimental `authInterrupts` flag; they are not the default authorization pattern.

## Styling, assets, and deployment at a glance

- Global CSS, CSS Modules, and Tailwind CSS 4 are built in. With Turbopack, Tailwind uses the `@tailwindcss/turbopack` loader in `turbopack.rules` and `@import 'tailwindcss'`; Webpack/Rspack use `@tailwindcss/postcss` instead ([CSS](https://nextjs.org/docs/app/getting-started/css)). Details: the production note.
- `next/image` requires `images.remotePatterns` for external images (query strings for local images need `localPatterns.search`). Next 16 changed several image defaults; see the production note.
- `next/font/google` and `next/font/local` self-host fonts and remove runtime requests; apply in the root layout for app-wide fonts.
- Node.js and Docker deployments support all features; static export supports a limited subset; platform adapters are stable since 16.2. See the production note's deployment section.

## Coming from Nuxt 4

The mental model changes more than the syntax: **components are server-first, data is fetched by awaiting in a Server Component, caching is opt-in, and there is no Nitro layer or auto-import system**. The table below summarizes the main differences.

| Nuxt 4.7 | Next.js 16.5 | Key difference |
|---|---|---|
| `app/app.vue`, `app/layouts/*.vue` | `app/layout.tsx`, nested `layout.tsx` | Root layout is required and owns `<html>`/`<body>`; children via `{children}` |
| `app/pages/**/*.vue` | `app/**/page.tsx` | `[slug]` works like Nuxt; add route groups, parallel routes, intercepting routes |
| `app/middleware/*.ts` | `proxy.ts` for request-level redirects + checks in pages/DAL/actions | No route middleware; Proxy is not an authorization boundary |
| `server/api/*.ts` (Nitro) | `app/api/**/route.ts` (Route Handlers) | Web `Request`/`Response`; POST-only Server Actions are the usual mutation path |
| `useFetch`/`useAsyncData` | `await` in async Server Components; `use cache`; `<Suspense>` | No `{ data, pending, error }` tuple; stream with Suspense, cache with `use cache` |
| `useHead`/`useSeoMeta` | `metadata` / `generateMetadata`; metadata files | Server-only exports; file-based OG/sitemap; streamed metadata |
| `runtimeConfig`/`useRuntimeConfig` | `process.env` + `NEXT_PUBLIC_`; `connection()` for runtime reads | No runtime config object; public env is inlined at build time |
| `useState`/Pinia | Client Component state / context or an external store | No request-scoped global store; module-level state is shared across requests |

**When not to use Next.js.** Choose something else when the app is a client-only SPA or widget (Vite + React is lighter), a mostly static content site with no server needs, or a CPU-heavy/long-running backend (queues, WebSockets, render farms, media processing) that belongs in a separate service. Also skip it when the team is standardized on Nuxt/Vue and no React/RSC requirement exists, or when a strict edge-runtime deployment is mandatory (Cache Components require the Node.js runtime). Next can do static export and SPA patterns, but those modes give up the features that justify the framework.

## Sources

- [Next.js documentation](https://nextjs.org/docs)
- [Next.js docs index (`llms.txt`)](https://nextjs.org/docs/llms.txt)
- [Project structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [Layouts and pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Linking and navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Metadata and OG images](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)
- [Error handling](https://nextjs.org/docs/app/getting-started/error-handling)
- [Next.js 16.5 release](https://nextjs.org/blog/next-16-5)
- [Next.js 16.4 release](https://nextjs.org/blog/next-16-4)
- [December 2026 security release](https://nextjs.org/blog/december-2026-security-release)
- [Upgrading to version 16](https://nextjs.org/docs/app/guides/upgrading/version-16)
