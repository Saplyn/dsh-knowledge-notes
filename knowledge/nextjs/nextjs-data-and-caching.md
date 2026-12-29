# Next.js data fetching, RSC boundaries, and caching

> Last verified: 2026-12-30 · Applies to: Next.js 16.5.3 (App Router; Cache Components and the previous caching model) · Status: verified
> Sources: [Fetching data](https://nextjs.org/docs/app/getting-started/fetching-data), [Caching](https://nextjs.org/docs/app/getting-started/caching), [Revalidating](https://nextjs.org/docs/app/getting-started/revalidating), [Server and Client Boundary](https://nextjs.org/docs/app/guides/server-and-client-boundary), [`use cache`](https://nextjs.org/docs/app/api-reference/directives/use-cache), [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)

Two mental models are required in Next.js 16.5: **where code runs** (Server vs Client Components and the RSC serialization boundary) and **what is cached** (Cache Components are opt-in and default to dynamic; the older fetch/segment-config model still works for apps that have not enabled `cacheComponents`). Read the caching section against the app's actual config: `cacheComponents: true` changes the rules.

## Server and Client Components

- Layouts and pages are Server Components by default. They can be `async`, query databases directly, read secrets, and ship no component JavaScript to the browser.
- Add `'use client'` at the top of a module to make it a Client Component: needed for state, event handlers, effects, custom hooks, and browser APIs (`window`, `localStorage`, etc.) ([when to use which](https://nextjs.org/docs/app/getting-started/server-and-client-components#when-to-use-server-and-client-components)).
- `'use client'` is a **module-graph boundary**, not a file-level label for one component: everything that module imports and directly renders joins the client bundle. Server Components passed as `children` or other props are *not* pulled into the client graph; they are rendered on the server and passed as React elements ([boundary rules](https://nextjs.org/docs/app/guides/server-and-client-boundary#crossing-the-boundary)).
- React context is not available in Server Components. Put a `'use client'` provider as deep as possible in the layout and wrap `{children}`; the server-rendered children still pass through.
- Third-party components that use client-only features need a thin `'use client'` wrapper module. Library authors should add `'use client'` to client entry points.
- A Client Component runs on the server during the initial render (to produce HTML) **and** in the browser during hydration. "Client" does not mean "browser-only".

### What can cross the Server → Client boundary

| Value | Crosses as a prop? |
|---|---|
| Primitives (including `bigint`), plain objects/arrays, `Date`, `Map`, `Set`, typed arrays, `ArrayBuffer` | Yes |
| React elements (including `children`) | Yes |
| Server Function (`'use server'`) | Yes — as a reference, not as code |
| Plain function or event handler (`onClick`) | No |
| Class instance, unregistered `Symbol`, `WeakMap`/`WeakSet`, `URL` | No |
| `Promise` | Yes (read with `use()` in a Client Component) |

- Props are serialized into the RSC payload, which is inlined in the initial HTML and fetched on client navigations. Pass only the fields the client needs; an entire database row passed to a Client Component is exposed to the browser even if it is not rendered ([data security](https://nextjs.org/docs/app/guides/data-security#passing-data-from-server-to-client)).
- The TypeScript plugin treats a function prop as a Server Action when it is named `action` or ends in `Action`; other function props are flagged.
- `import 'server-only'` makes a module build-fail if it is imported into the client graph. It is a guardrail, not a substitute for authorization.
- React Taint (`experimental.taint: true`; `experimental_taintObjectReference` / `experimental_taintUniqueValue`) can block specific objects or values from being passed to the client. It is an additional layer; still return DTOs from a data access layer ([data security](https://nextjs.org/docs/app/guides/data-security#tainting)).

## Fetching data

- In a Server Component, `await` the data source directly: `fetch`, an ORM, or a database client. There is no `useFetch` equivalent and no `{ data, pending, error }` tuple ([fetching data](https://nextjs.org/docs/app/getting-started/fetching-data)).
- `fetch` is **not cached by default** in Next 15/16. Identical `fetch` calls in one render tree are memoized, so fetch where the data is needed instead of prop-drilling.
- For non-`fetch` data access, wrap the query function in React `cache()` so multiple components in the same request share one result. `React.cache` is request-scoped ([reusing data](https://nextjs.org/docs/app/getting-started/fetching-data#reusing-data-with-reactcache)).
- Requests in one component are sequential if you `await` one after another; start independent work first and `await Promise.all([...])`. Layouts and pages render in parallel, so segment-level fetching is already concurrent ([parallel data fetching](https://nextjs.org/docs/app/getting-started/fetching-data#parallel-data-fetching)).
- **Streaming**: wrap slow subtrees in `<Suspense fallback={...}>`. A `loading.tsx` wraps the whole page segment in a Suspense boundary and is prefetched; it cannot cover an uncached read in the layout above it. Put `<Suspense>` close to the slow access ([streaming](https://nextjs.org/docs/app/guides/streaming)).
- Start a request early with the preloading pattern: call the cached fetcher without `await`, pass the promise to a child, and `await` it there ([preloading data](https://nextjs.org/docs/app/getting-started/fetching-data#preloading-data)).
- In Client Components, prefer starting the fetch on the server and passing the promise down, then reading it with React's `use(promise)` under Suspense. Use SWR or TanStack Query when the client needs focus revalidation, polling, mutations, or request deduplication ([client-side data fetching](https://nextjs.org/docs/app/guides/client-side-data-fetching)).
- Bots and crawlers do not receive streamed output: Next.js waits for the data and sends a complete page, so avoid rendering content that only resolves on the client for SEO-critical text ([bots and crawlers](https://nextjs.org/docs/app/guides/streaming#bots-and-crawlers)).

## Cache Components: the current model

Enable it with `cacheComponents: true`. New App Router apps created with `create-next-app`'s recommended defaults already have **Cache Components and Partial Prefetching** enabled; since 16.4 the Next team recommends Cache Components for every app, and both options are announced to become defaults in the next major release (Next 17) ([caching](https://nextjs.org/docs/app/getting-started/caching), [Next 16.4](https://nextjs.org/blog/next-16-4#what-are-cache-components)).

```ts title="next.config.ts"
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true, // set explicitly; unset logs a warning with cacheComponents
}

export default nextConfig
```

What changes with `cacheComponents`:

- **Dynamic by default, cache by opt-in.** Uncached async work and request-time APIs run per request. `use cache` is the way to cache data or UI.
- **Partial Prerendering (PPR) is the default.** Each route produces a static shell (static + cached content + Suspense fallbacks) that streams request-time content into holes.
- **Route segment configs are reduced.** `dynamic`, `dynamicParams`, `revalidate`, and `fetchCache` are removed/unsupported with Cache Components; `runtime` is unsupported (Cache Components require the Node.js runtime). `maxDuration`, `ensureStatic`, and `instant` remain ([route segment config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)).
- **Route Handlers follow the prerender model.** `GET` handlers run at request time by default, can be prerendered when they access no uncached/runtime data, and use a `use cache` helper for cached data (`use cache` cannot be called directly in the handler body) ([route handlers](https://nextjs.org/docs/app/getting-started/route-handlers#with-cache-components)).
- **Prefetching is scoped.** See [Prefetching, Partial Prefetching, and instant navigation](#prefetching-partial-prefetching-and-instant-navigation).

### `use cache`

Place `'use cache'` at the top of an async function, component/page body, or file (all exported functions in a file become cached and must be async) ([`use cache`](https://nextjs.org/docs/app/api-reference/directives/use-cache)).

```ts title="app/lib/posts.ts"
import { cacheLife, cacheTag } from 'next/cache'

export async function getPosts() {
  'use cache'
  cacheLife('hours')
  cacheTag('posts')
  return db.post.findMany({ orderBy: { createdAt: 'desc' } })
}
```

- **Cache key**: function identity + serializable arguments + values captured from outer scopes + implementation hash (the function and the modules it imports, plus Next.js version) + runtime environment values the cached code reads. In production Turbopack builds the implementation hash replaces the build ID; with Webpack, or with dynamic `process.env[key]` reads, the build/deployment ID is part of the key ([cache keys](https://nextjs.org/docs/app/api-reference/directives/use-cache#cache-keys)).
- **Runtime APIs cannot be read inside a cached scope.** `cookies()`, `headers()`, and `searchParams` are rejected (also through helpers on the call stack); read them outside and pass serializable values as arguments. The error is `next-request-in-use-cache`; it can pass a build and fail at runtime on a dynamic route ([constraints](https://nextjs.org/docs/app/api-reference/directives/use-cache#request-time-apis)).
- **Arguments and return values must be serializable** (React Server Components serialization for arguments, Client Component serialization for results). JSX can be returned; non-serializable values such as `children` or Server Actions can only be *passed through* untouched. Class instances, functions, `Symbol`, `WeakMap`, and `URL` are unsupported ([serialization](https://nextjs.org/docs/app/api-reference/directives/use-cache#serialization)).
- **Errors cross a serialization boundary.** Custom error classes and extra properties (`code`, `status`) are not preserved; return a serializable result such as `{ ok: false, code: 'NOT_FOUND' }` for expected failures.
- `React.cache` is isolated inside `use cache`; pass data as arguments instead.
- Draft Mode makes cached functions re-execute on every request; only `draftMode().isEnabled` may be read inside a cache scope ([draft mode](https://nextjs.org/docs/app/api-reference/directives/use-cache#draft-mode)).
- `use cache` has no effect in `proxy.ts` (Proxy does not apply directive transforms) and `cacheLife`/`cacheTag` throw there.
- A route can be cached segment-by-segment (file-level directive in `page`/`layout`) or by caching the data/component it calls. The cached `layout` does not cache its `children` slot.

**Variants** ([comparison](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote#how-use-cache-remote-differs-from-use-cache-and-use-cache-private)):

| Directive | Use when | Trade-off |
|---|---|---|
| `use cache` | Shared data/UI that can be in the static shell | In-memory LRU by default; on serverless, runtime entries often do not survive requests |
| `use cache: private` | The function must read `cookies()`, `headers()`, or `searchParams` | Per-request; excluded from the static shell; not stored in a server cache across requests; result can live in the client cache for its `stale` window; custom handlers are not configurable |
| `use cache: remote` | Durable cache shared across instances (rate-limited APIs, slow backends, expensive queries) | Requires a cache handler (platform-provided or self-hosted); network round trip and cost; best at high hit rates |

- `use cache: remote` does not make sense when your data layer already has a shared cache, when operations are fast (< 50 ms), when keys are near-unique per request (filters, user-specific values), or when data changes every few seconds ([when to avoid remote caching](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote#when-to-avoid-remote-caching)).
- **Persistence across deploys (16.5)**: with a durable handler and a production Turbopack build, the cache key is derived from the cached function's code and dependency modules, the Next.js version, and statically analyzed environment reads. A new deploy reuses entries when those inputs are unchanged. It falls back to a deployment-specific key when the cached code reads `process.env` dynamically or when built with Webpack ([persistence across deploys](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote#persistence-across-deploys), [Next 16.5](https://nextjs.org/blog/next-16-5#cross-deployment-caching)).

### `cacheLife`

`cacheLife` sets three timings inside a `use cache` scope. Call it once per invocation and in the cached function itself ([`cacheLife`](https://nextjs.org/docs/app/api-reference/functions/cacheLife)).

| Profile | `stale` (client) | `revalidate` (server background refresh) | `expire` (hard max) |
|---|---|---|---|
| `default` | 5 min | 15 min | never |
| `seconds` | 30 s | 1 s | 1 min |
| `minutes` | 5 min | 1 min | 1 hour |
| `hours` | 5 min | 1 hour | 1 day |
| `days` | 5 min | 1 day | 1 week |
| `weeks` | 5 min | 1 week | 30 days |
| `max` | 5 min | 30 days | 1 year |

- `stale`: how long the client router uses cached content without asking the server (minimum 30 s enforced; `x-nextjs-stale-time` header).
- `revalidate`: after this, a request serves the cached value and refreshes it in the background.
- `expire`: after this idle period, the next request waits for fresh content. `expire` must be longer than `revalidate`.
- **Prerender thresholds**: `revalidate: 0` or `expire` under 5 minutes is excluded from prerenders (a dynamic hole); `stale` under 30 seconds is excluded from prerenders; `stale` of 30 s to under 5 minutes is prerendered but excluded from the App Shell. Of the presets, only `seconds` is short-lived ([prerendering behavior](https://nextjs.org/docs/app/api-reference/functions/cacheLife#prerendering-behavior)).
- **Nesting**: an explicit outer `cacheLife` always wins. Without one, an inner shorter lifetime can shorten the outer `default`; a short-lived inner cache nested in a `use cache` without an explicit outer `cacheLife` fails the build during prerendering. Set an explicit `cacheLife` on the outer scope.
- Define project profiles in `next.config.ts` under `cacheLife`, or pass an inline object; omitted properties inherit from `default`.

### `cacheTag` and on-demand revalidation

`cacheTag('posts')` tags cached output; tags are case-sensitive, at most 256 characters, and may be passed multiple values ([`cacheTag`](https://nextjs.org/docs/app/api-reference/functions/cacheTag)). Revalidation APIs:

| API | Where it runs | Semantics |
|---|---|---|
| `revalidateTag(tag, profile)` | Server Actions, Route Handlers | Stale-while-revalidate. `'max'` (recommended) serves stale content while refreshing; `{ expire: 0 }` makes the next read wait. The **second argument is required** in 16; the single-argument form is deprecated and behaves like `{ expire: 0 }` |
| `updateTag(tag)` | **Server Actions only** | Immediate expiry + read-your-own-writes: the action response re-renders the current route with fresh data and clears client cache entries |
| `refresh()` | Server Actions only | Re-runs dynamic work for the current route without invalidating server caches |
| `revalidatePath(path, type?)` | Server Actions, Route Handlers | Invalidate by URL or by route file (`type: 'page' \| 'layout'`); prefer tags when possible |
| `router.refresh()` | Client Components | Refetch the current RSC payload; does not invalidate server caches |

- `revalidateTag` marks data stale; revalidation happens when a request arrives, not at the call. Tag invalidation requires a shared store for multi-instance deployments ([how revalidation works](https://nextjs.org/docs/app/guides/how-revalidation-works)).
- Client cache effects in a Server Action: `updateTag`, `revalidatePath`, and `revalidateTag` with a profile resolving to `expire: 0` re-render the current route in the response and clear prefetched/back-forward entries. `revalidateTag(tag, 'max')` does **not** re-render or clear client cache; `refresh()` clears back/forward entries but keeps other prefetched routes ([client cache behavior](https://nextjs.org/docs/app/api-reference/functions/cacheLife#client-cache-behavior)).
- `revalidatePath` in a Server Action refreshes the current UI; in a Route Handler it only marks the path for the next visit ([revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)).
- `updateTag` and `revalidateTag` are not interchangeable: use `updateTag` for forms/read-your-own-writes, `revalidateTag(tag, 'max')` for slightly delayed background freshness, and `{ expire: 0 }` from webhooks/Route Handlers.

### Where cached output lives

- **Prerendered output**: HTML + RSC payload on disk (self-hosted) or platform storage behind a CDN; controlled by `revalidate`/`expire` and ISR upgrades.
- **In-memory server cache**: the default for `use cache`; per instance, ephemeral on serverless, bounded on self-hosted with `cacheMaxMemorySize`.
- **Shared store**: `use cache: remote` (or `use cache` with a durable handler) via `cacheHandlers`; needs a shared backend and distributed tag coordination for multi-instance correctness.
- **Browser**: RSC payloads for client navigation/prefetch are kept for their `stale` window; `use cache: private` lives only here (plus per-request reuse) ([where cached content is stored](https://nextjs.org/docs/app/getting-started/caching#where-cached-content-is-stored)).

### Prefetching, Partial Prefetching, and instant navigation

- With Partial Prefetching, a default `<Link>` fetches the route's **App Shell**: static content, cached content that does not depend on URL data, and Suspense fallbacks. Session content read via `cookies()`/`headers()` is included in a per-session shell cached on the client. URL-dependent data (`params`, `searchParams`) resolves after navigation by default ([adopting Partial Prefetching](https://nextjs.org/docs/app/guides/adopting-partial-prefetching)).
- `<Link prefetch={true}>` performs a per-link render that resolves URL data and cached content behind it; this costs one server invocation per prefetchable link. `prefetch="navigation"` additionally renders content deferred with `await navigation()`. `await prefetch()` keeps expensive content out of the App Shell (it can still run in a per-link prefetch or on navigation), while `await navigation()` also keeps it out of per-link prefetches ([`prefetch`](https://nextjs.org/docs/app/api-reference/functions/prefetch), [`navigation`](https://nextjs.org/docs/app/api-reference/functions/navigation)).
- `ensureStatic` (`'shell' | 'prefetch' | 'navigation'`) enforces that a navigation stage stays static; `instant` configures validation that navigations render instantly. Both require Cache Components ([`ensureStatic`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/ensureStatic), [`instant`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/instant)).
- The overall goal is **instant navigations**: static/cached/fallback content paints immediately and the server streams the rest. Cache warmness is assumed; the first visit to a cold cached route still computes it ([instant navigation](https://nextjs.org/docs/app/guides/instant-navigation)).

### ISR with Cache Components

`generateStaticParams` prerenders the listed URLs. Unlisted URLs get the App Shell immediately, then upgrade in the background with their real params and are served from cache on later visits. With Partial Prefetching, `params` may be awaited inside `<Suspense>`; without it, await `params` outside Suspense so Next.js creates a URL-specific ISR entry ([ISR with Cache Components](https://nextjs.org/docs/app/guides/incremental-static-regeneration-cache-components)).

## The previous caching model (no `cacheComponents`)

Apps that have not enabled Cache Components keep the older model. It is still supported; do not apply Cache Components guidance to it, and do not teach it as the default for new apps.

- `fetch` is uncached by default; opt in per request with `cache: 'force-cache'` or `next: { revalidate, tags }` ([fetch](https://nextjs.org/docs/app/api-reference/functions/fetch)).
- Non-`fetch` caching uses `unstable_cache(fn, keyParts, { tags, revalidate })`.
- Route segment configs `dynamic`, `revalidate`, `fetchCache`, `dynamicParams` apply; `export const dynamic = 'force-static'` is the documented way to cache a `GET` Route Handler.
- On-demand invalidation uses `revalidatePath` / `revalidateTag`; route-level `revalidate` does time-based regeneration.
- Legacy advice to avoid: `fetch` being cached by default (Next 14 and earlier); `experimental.ppr`, `experimental.dynamicIO`, `experimental.useCache`, and `experimental_ppr` (removed in 16); synchronous `params`/`searchParams`/`cookies()`/`headers()` (removed in 16); single-argument `revalidateTag(tag)`.

## Caching traps and recent security fixes

- **Passing a Promise or unresolved runtime value into `use cache`** makes the build hang until the 54-second cache timeout. Resolve `params`/`cookies()` first and pass plain values ([build hangs](https://nextjs.org/docs/app/api-reference/directives/use-cache#build-hangs-cache-timeout)).
- **Serverless + in-memory `use cache`**: runtime entries usually do not persist across requests; build-time entries still work. Use `use cache: remote` or a durable handler when runtime hits matter.
- **Stale data**: `revalidateTag` is stale-while-revalidate; use `updateTag` for read-your-own-writes. `router.refresh()` does not invalidate server caches.
- **Security**: the November 2026 release fixed cache-disclosure issues involving `use cache` root parameters, nested `use cache`, binary arguments collapsing to the same cache identity, and shared shell cache poisoning in self-hosted apps when Partial Prefetching was disabled. Do not use binary arguments to distinguish users/tenants in cache keys; keep Partial Prefetching enabled; stay on a patched release ([November 2026 security release](https://nextjs.org/blog/november-2026-security-release)). The December 2026 release fixed further high-severity issues; see the production note's security section.
- **Debugging**: `NEXT_PRIVATE_DEBUG_CACHE=1` logs cache behavior; `next build --debug-prerender` gives clearer prerender errors ([`use cache` troubleshooting](https://nextjs.org/docs/app/api-reference/directives/use-cache#debugging-cache-behavior), [building](https://nextjs.org/docs/app/guides/building)).

## Sources

- [Fetching data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Caching](https://nextjs.org/docs/app/getting-started/caching)
- [Revalidating](https://nextjs.org/docs/app/getting-started/revalidating)
- [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [The Server and Client Boundary](https://nextjs.org/docs/app/guides/server-and-client-boundary)
- [`use cache`](https://nextjs.org/docs/app/api-reference/directives/use-cache)
- [`use cache: private`](https://nextjs.org/docs/app/api-reference/directives/use-cache-private)
- [`use cache: remote`](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote)
- [`cacheLife`](https://nextjs.org/docs/app/api-reference/functions/cacheLife)
- [`cacheTag`](https://nextjs.org/docs/app/api-reference/functions/cacheTag)
- [`revalidateTag`](https://nextjs.org/docs/app/api-reference/functions/revalidateTag), [`updateTag`](https://nextjs.org/docs/app/api-reference/functions/updateTag), [`refresh`](https://nextjs.org/docs/app/api-reference/functions/refresh), [`revalidatePath`](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)
- [Caching and Revalidating (Previous Model)](https://nextjs.org/docs/app/guides/caching-without-cache-components)
- [ISR with Cache Components](https://nextjs.org/docs/app/guides/incremental-static-regeneration-cache-components)
- [Adopting Partial Prefetching](https://nextjs.org/docs/app/guides/adopting-partial-prefetching), [Instant navigation](https://nextjs.org/docs/app/guides/instant-navigation)
- [Next.js 16.4](https://nextjs.org/blog/next-16-4), [Next.js 16.5](https://nextjs.org/blog/next-16-5)
- [November 2026 security release](https://nextjs.org/blog/november-2026-security-release)
