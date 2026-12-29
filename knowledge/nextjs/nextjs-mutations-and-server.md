# Next.js mutations, Route Handlers, Proxy, and security

> Last verified: 2026-12-30 · Applies to: Next.js 16.5.3 (App Router) · Status: verified
> Sources: [Mutating data](https://nextjs.org/docs/app/getting-started/mutating-data), [Server Actions guide](https://nextjs.org/docs/app/guides/server-actions), [Forms](https://nextjs.org/docs/app/guides/forms), [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers), [Proxy](https://nextjs.org/docs/app/getting-started/proxy), [Data security](https://nextjs.org/docs/app/guides/data-security), [December 2026 security release](https://nextjs.org/blog/december-2026-security-release)

Next.js has two server entry points besides rendering: **Server Functions** (used as Server Actions for mutations/forms, and callable from Client Components) and **Route Handlers** (`route.ts` HTTP endpoints). **Proxy** (`proxy.ts`) runs before routing. All three are reachable by untrusted clients; authorization belongs close to the data, not in Proxy or a page-level UI check.

## Server Functions and Server Actions

- A **Server Function** is an async function marked with `'use server'`: put the directive at the top of the function body or at the top of a module to mark all its exports. A **Server Action** is a Server Function used in a mutation context (form `action`, `formAction`, or a transition) ([mutating data](https://nextjs.org/docs/app/getting-started/mutating-data)).
- Server Functions are invoked over `POST` only. They can be called from forms, event handlers, and `useEffect` in Client Components (the latter wrapped in `startTransition`), and passed as props from Server Components.
- You **cannot define** a Server Function inside a Client Component; import it from a `'use server'` module or pass it down as a prop. The TypeScript plugin treats a function prop as an action when its name is `action` or ends in `Action`.
- Inline actions capture outer variables as closures. Captured values are encrypted before being sent to the client; in multi-instance deployments set a shared `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` (base64, 16/24/32-byte AES key) ([closures and encryption](https://nextjs.org/docs/app/guides/data-security#closures-and-encryption)).
- **One response can carry data and UI.** After an action, Next.js re-renders the current route and returns the action result plus a new RSC payload in the same Flight stream when the action calls `updateTag`, `revalidatePath`, `revalidateTag` with `expire: 0`, `refresh`, `redirect`, or mutates cookies. `revalidateTag(tag, 'max')` skips the immediate re-render ([single response](https://nextjs.org/docs/app/guides/server-actions#a-single-response-carries-data-and-ui)).
- **Actions dispatch sequentially per client**; `Promise.all` over actions does not parallelize them. Do parallel work inside one action, in a Server Component, or in a Route Handler ([sequential dispatch](https://nextjs.org/docs/app/guides/server-actions#sequential-dispatch-on-the-client)).

### Forms: the current pattern

- Pass the action to `<form action={...}>`; it receives `FormData`. Forms using Server Actions in Server Components support progressive enhancement (they submit even if JavaScript has not loaded or is disabled); Client Component forms queue submissions until hydration. After hydration there is no full-page refresh ([mutating data](https://nextjs.org/docs/app/getting-started/mutating-data#forms)).
- `useActionState(action, initialState)` (from `react`) returns `[state, formAction, pending]` and is the standard way to show validation errors and pending state. It requires a Client Component, so the form is usually a small client island.
- `useFormStatus()` (from `react-dom`) gives `pending` to a child component inside the form; `useOptimistic` renders an optimistic result while the action runs. See the [forms guide](https://nextjs.org/docs/app/guides/forms#optimistic-updates).
- Keep a distinct return shape for expected failures (e.g. `{ error?: string }`) and show it via `state`; do not throw for validation errors ([error handling](https://nextjs.org/docs/app/getting-started/error-handling#handling-expected-errors)).
- Call `redirect()` outside `try/catch` and after any revalidation; `redirect` throws a control-flow exception, so code after it does not run. `refresh()` and `revalidate*` do not throw.
- `cookies().set`/`delete` only work in a Server Function or Route Handler; setting a cookie in an action re-renders the current page so the UI reflects it ([cookies](https://nextjs.org/docs/app/api-reference/functions/cookies#understanding-cookie-behavior-in-server-functions)).
- With the experimental `useOffline` flag, an action interrupted by a network drop stays pending and completes on reconnect ([offline support](https://nextjs.org/docs/app/guides/offline-support)).

Minimal client form pattern; the action is described above:

```tsx title="app/ui/post-form.tsx"
'use client'
import { useActionState } from 'react'
import { createPost, type PostState } from '@/app/actions'

const initialState: PostState = {}

export function PostForm() {
  const [state, formAction, pending] = useActionState(createPost, initialState)
  return (
    <form action={formAction}>
      <input name="title" required maxLength={200} aria-label="Title" />
      {state.error && <p role="alert">{state.error}</p>}
      <button disabled={pending}>{pending ? 'Saving…' : 'Create post'}</button>
    </form>
  )
}
```

## Route Handlers

- Define `app/**/route.ts` exported functions `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`, using the Web `Request`/`Response` APIs (extended by `NextRequest`/`NextResponse`). Unsupported methods return 405 ([route handlers](https://nextjs.org/docs/app/getting-started/route-handlers)).
- A `route.ts` **cannot** share a segment with `page.tsx`; it takes over all HTTP verbs for that path. Route Handlers do not participate in layouts or client navigation — link with a plain `<a>`.
- Dynamic params are a Promise; type the context with the generated `RouteContext<'/api/posts/[id]'>` helper:

  ```ts
  export async function GET(_req: NextRequest, ctx: RouteContext<'/api/posts/[id]'>) {
    const { id } = await ctx.params
    return Response.json({ id })
  }
  ```

- **Caching**: Route Handlers are not cached by default. Without Cache Components, opt a `GET` into caching with `export const dynamic = 'force-static'`; without that, `fetch` defaults still apply. With Cache Components, `GET` follows the prerender model (static unless it reads request/random/uncached data; use a `use cache` helper for cached data; `dynamic` is unsupported in that mode) ([caching](https://nextjs.org/docs/app/getting-started/route-handlers#caching)).
- `revalidateTag`/`revalidatePath` are allowed in Route Handlers. `updateTag` and `refresh` are Server-Action-only.
- **Streaming**: return a `ReadableStream` (or an async iterable wrapped in one), e.g. with `pull` or `start`, and set the appropriate `Content-Type` ([route reference](https://nextjs.org/docs/app/api-reference/file-conventions/route#streaming)). A client disconnect ends the work; streamed responses are bounded by the route's `maxDuration`.
- `after()` schedules best-effort work after the response (logging, analytics) in the same process. Work that must survive failures, retries, or long durations belongs on a queue/Workflow SDK, not in `after()` or a request ([background jobs](https://nextjs.org/docs/app/guides/background-jobs)).
- **Security**: treat every handler as a public endpoint: authenticate, authorize, validate input, rate limit expensive operations, and return minimal fields. A streaming `GET` without an explicit bodyless `HEAD` handler was one of the high-severity December 2026 fixes (automatic HEAD handling could allocate unbounded memory); add an explicit `HEAD` or stay patched ([December 2026 security release](https://nextjs.org/blog/december-2026-security-release)).
- Route Handlers are the right tool for webhooks, third-party callbacks, non-UI clients, and BFF endpoints; for UI mutations prefer Server Actions so the re-render and promise return come along ([BFF guide](https://nextjs.org/docs/app/guides/backend-for-frontend)).

## Proxy (`proxy.ts`, formerly `middleware.ts`)

- `proxy.ts` (project root or `src/`) exports `proxy` (named or default) plus an optional `config.matcher`. It runs before routes are rendered and can rewrite, redirect, modify request/response headers, or respond directly ([proxy](https://nextjs.org/docs/app/getting-started/proxy)).
- **Runtime**: Proxy runs on the **Node.js runtime** and the `runtime` config option is not allowed (setting it throws). Edge-runtime use cases must keep the deprecated `middleware.ts`; middleware is deprecated and will be removed in a future version ([proxy runtime](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#runtime), [Next 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16#middleware-to-proxy)).
- Migrate with `npx @next/codemod@canary middleware-to-proxy .`; config flags renamed (`skipMiddlewareUrlNormalize` → `skipProxyUrlNormalize`, etc.).
- `matcher` is optional; **without it Proxy runs on every request**, including `_next/static`, `_next/image`, and `public/` files. Target or exclude paths carefully ([matcher](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#matcher)).
- **Execution order**: `headers` → `redirects` → Proxy → `beforeFiles` rewrites → filesystem routes → `afterFiles` rewrites → dynamic routes → `fallback` rewrites ([execution order](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#execution-order)).
- **Limitations**: do not do slow data fetching or DB calls in Proxy; it is not a session store or authorization layer. `use cache` and `use server` have no effect in Proxy (it does not apply directive transforms), `cacheLife`/`cacheTag` throw there, and `fetch` cache options do not cache. Use Proxy only for optimistic cookie/session checks, redirects, rewrites, and headers ([limitations](https://nextjs.org/docs/app/getting-started/proxy#limitations), [`use cache` in Proxy](https://nextjs.org/docs/app/api-reference/directives/use-cache#examples)).
- **Not an authorization boundary.** Server Functions are `POST` requests to the page route that uses them, not separate routes; a matcher that excludes a path also skips Proxy for its actions. Starting with the December 2026 release, Proxy bypasses are no longer classified as vulnerabilities; authorization must be enforced in Server Components, Server Actions, Route Handlers, or a data access layer ([December 2026 security release](https://nextjs.org/blog/december-2026-security-release), [execution order note](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#execution-order)).
- Proxy runs on every matching request, including prefetches. Keep it cheap: read/verify a cookie, redirect, set headers ([optimistic checks](https://nextjs.org/docs/app/guides/authentication#optimistic-checks-with-proxy-optional)).

```ts title="proxy.ts"
import { NextResponse, type NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  if (request.nextUrl.pathname.startsWith('/dashboard') && !request.cookies.has('session')) {
    const login = new URL('/login', request.url)
    login.searchParams.set('next', request.nextUrl.pathname)
    return NextResponse.redirect(login)
  }
  return NextResponse.next()
}

export const config = { matcher: ['/dashboard/:path*'] }
```

### Experimental native endpoints (16.5)

- `route.go` (Go Route Handlers) and `proxy.go` (Go Proxy) are **experimental** in 16.5, enabled with `experimental.goRoutes: true` and a local Go 1.24+ toolchain. They compile to native binaries alongside the TypeScript app; `proxy.go` uses the bundled `nextjs.org/go/proxy` package ([Go Route Handlers](https://nextjs.org/blog/next-16-5#go-route-handlers), [Native Languages](https://nextjs.org/blog/native-languages-in-nextjs)). Do not treat these as production defaults; verify the Go toolchain on every builder and check deployment support.

## Authentication and security patterns

### Recommended layering

1. **Session**: stateless encrypted cookie/JWT or database session; use an established auth library rather than hand-rolling token handling ([authentication](https://nextjs.org/docs/app/guides/authentication)).
2. **Optimistic gate in Proxy (optional)**: redirect unauthenticated users based on cookie presence; do not hit the database. This improves UX, not security.
3. **Data Access Layer (DAL)**: server-only module that validates the session, performs authorization (including ownership checks), and returns minimal DTOs. Every page/action/handler goes through it ([DAL](https://nextjs.org/docs/app/guides/data-security#data-access-layer)).
4. **Server Function / Route Handler checks**: re-authenticate and re-authorize inside each action/handler; a page-level redirect does not protect an action. Validate `FormData`, params, headers, and query values; derive identity from the session, not from client-supplied ownership fields ([data security](https://nextjs.org/docs/app/guides/data-security#authentication-and-authorization)).
5. **Layouts are not checks**: layouts do not re-render on navigation and do not prevent route segments or parallel slots from rendering. Verify near the data or the component that renders it ([layouts and auth checks](https://nextjs.org/docs/app/guides/authentication#layouts-and-auth-checks)).

### Framework protections (not a substitute for app checks)

- **CSRF**: action requests compare `Origin` with `Host`/`X-Forwarded-Host`; configure `experimental.serverActions.allowedOrigins` for proxies/CDNs.
- **Body size**: 1 MB default; configure `experimental.serverActions.bodySizeLimit`.
- **Encrypted action IDs and dead-code elimination**: action references are encrypted, rotated at most every 14 days, and unused actions are stripped from client bundles.
- **Closure encryption**: `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` must be shared across instances; keep it stable across rolling deploys.
- **Return minimal data**: action results and props are serialized to the client; do not return raw DB rows or secrets. Tainting is an extra guard, not a replacement for DTOs.
- **Destructive operations**: consider re-authentication or elevated checks for deletes/role changes; rate-limit expensive endpoints ([data security](https://nextjs.org/docs/app/guides/data-security#rate-limiting)).
- **Version skew**: new builds rotate action IDs, so a client on an old build can hit "Failed to find Server Action". Prefer rolling deployments and surface a retry path in the UI ([server actions deployment](https://nextjs.org/docs/app/guides/server-actions#deployment-considerations)).

### `server-only` and taint

- `import 'server-only'` in DAL/secret-using modules fails the build if the module enters the client graph. Next handles the package internally; install it only if lint/rules require it.
- `experimental.taint` enables React's taint APIs to block specific objects/values from being passed to the client. It is experimental and additional—not a substitute for filtering ([tainting](https://nextjs.org/docs/app/guides/data-security#tainting)).

## Sources

- [Mutating data](https://nextjs.org/docs/app/getting-started/mutating-data)
- [Server Actions and Mutations](https://nextjs.org/docs/app/guides/server-actions)
- [Forms](https://nextjs.org/docs/app/guides/forms)
- [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
- [Route file convention](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [Proxy](https://nextjs.org/docs/app/getting-started/proxy)
- [Proxy file convention](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
- [Data security](https://nextjs.org/docs/app/guides/data-security)
- [Authentication](https://nextjs.org/docs/app/guides/authentication)
- [Backend for Frontend](https://nextjs.org/docs/app/guides/backend-for-frontend)
- [Background jobs](https://nextjs.org/docs/app/guides/background-jobs)
- [December 2026 security release](https://nextjs.org/blog/december-2026-security-release)
- [Next.js 16.5](https://nextjs.org/blog/next-16-5), [Native Languages in Next.js](https://nextjs.org/blog/native-languages-in-nextjs)
- [React Server Functions](https://react.dev/reference/rsc/server-functions)
