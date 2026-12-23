# Nuxt

> Last verified: 2026-12-17 · Applies to: Nuxt 4.7.1 · Status: verified
> Sources: [Nuxt documentation](https://nuxt.com/docs/getting-started/introduction), [Data fetching](https://nuxt.com/docs/getting-started/data-fetching), [Nuxt 4 release](https://nuxt.com/blog/v4), [Nuxt 4.7 release](https://nuxt.com/blog/v4-7)

Nuxt is a framework built on Vue that adds SSR, file-based routing, auto-imports,
data-fetching helpers, and a server runtime (Nitro). Choose Nuxt when you need
server-side rendering, SEO, server routes, file-based routing, or a production
full-stack setup. A simple client-only SPA is usually simpler with plain Vue and
Vite.

## Nuxt 4 layout

Nuxt 4 defaults application code in an `app/` directory:

```text
nuxt.config.ts
app/
  app.vue
  app.config.ts
  pages/
  components/
  composables/
  layouts/
  middleware/
  plugins/
  utils/
server/
shared/
public/
```

- `app/pages/` defines routes by file layout. `app.vue` is the root component;
  it is optional when `pages/` exists.
- `server/` holds Nitro server routes and utilities. `shared/` holds code used
  by both app and server. `public/` holds files served as-is.
- `nuxt.config.ts` is build/module configuration. Put deployment-specific
  runtime values in runtime config rather than baking them into the bundle.
- Generated build output and `.nuxt/` are not source files and are normally
  ignored by git.

## Routing and auto-imports

- `app/pages/` gives file-based routes; nested folders and dynamic segments
  follow Nuxt conventions. The `pages` directory is optional.
- Use `<NuxtLink>`, `<NuxtPage>`, and `<NuxtLayout>` for navigation, pages, and
  layouts.
- Route middleware in `app/middleware/` or inline middleware handles navigation
  checks. Keep them small; do not fetch all page data there.
- Vue APIs, Nuxt composables, and files from `components/`, `composables/`, and
  `utils/` are auto-imported by default. Explicit imports are also valid; use
  them when they make dependencies clearer.
- Auto-imports are build-time conveniences, not a substitute for organizing
  code. Avoid relying on globals in shared libraries.

## Data fetching

Nuxt provides three tools:

| Tool | Use |
|---|---|
| `$fetch` | Direct request, especially for mutations, event handlers, and client-only work |
| `useFetch` | `$fetch` wrapper with SSR-safe payload transfer and reactive fetching |
| `useAsyncData` | More control for any async data source; returns reactive state and refresh helpers |

- Do not call `$fetch` in setup for the initial page data: it runs on the
  server and can run again on the client, causing duplicate requests and
  hydration problems. Use `useFetch` or `useAsyncData` instead.
- `useFetch('/api/items')` fetches on the server and transfers the result to
  the client; `useAsyncData('items', () => $fetch('/api/items'))` gives the
  same SSR-safe pattern for arbitrary async work.
- Give comparable fetches the same key to share/deduplicate data. Nuxt 4
  improves key-based sharing; use a stable key for shared data and avoid
  accidental key collisions.
- Use `$fetch` for form submissions and other mutations, then refresh the
  relevant data with the returned refresh function or `refreshNuxtData()`.
- Use `server: false` for data that should only load in the browser. Use
  `lazy` when the page should render before data arrives, and handle
  `pending`/`error` explicitly.
- The SSR payload is serialized. Data returned by these composables should be
  serializable; do not return class instances, functions, or DOM objects.

```ts
const { data, pending, error, refresh } = await useFetch('/api/items', {
  key: 'items',
})
```

## State

- `useState` is Nuxt's SSR-friendly shared state. Use it for small app-wide
  values; it is request-scoped and serializable.
- Use Pinia (via `@pinia/nuxt`) for larger or structured stores. See
  [pinia.md](../vue/pinia.md).
- Do not use module-level `ref`/`reactive` as request-scoped state. In SSR it
  is shared across requests and can leak user data.
- Prefer server state in `useAsyncData`/`useFetch` and UI state in components
  or stores. Duplicating server state into a global store usually creates sync
  bugs.

## Server routes and runtime configuration

- `server/api/hello.ts` exports `defineEventHandler` and is served by Nitro as
  `/api/hello`.
- Use `readBody`, `getQuery`, and related helpers to parse requests. Validate
  input at the server boundary.
- `useRuntimeConfig()` supplies deployment-time configuration. Private config
  stays on the server; public config is exposed to the client. Never put
  secrets in public config.
- Keep server-only dependencies in server code. Importing server modules into
  client-shared code can pull secrets or heavy dependencies into the bundle.
- Nitro supports deployment presets. Choose a preset that matches the host
  (Node server, serverless, edge, static) and verify it in the target
  environment.

## Rendering and SEO

- Nuxt renders on the server by default. Configure SPA/SSR per app or route as
  needed; static generation and hybrid route rules are available.
- The server-rendered HTML and the client render must match. Avoid
  `Date.now()`, `Math.random()`, locale differences, or browser-only markup
  during the initial render unless you deliberately handle the mismatch.
- Use `onMounted` or client-only guards for browser-only APIs.
- Use `useHead` and `useSeoMeta` for title, description, Open Graph, and other
  metadata. Keep metadata derived from a single source when possible.
- Use `useRoute()` for route data; let Nuxt handle route inspection during SSR.

## Modules, configuration, and testing

- Prefer official or well-maintained Nuxt modules (for example Pinia, icons,
  image, fonts) over hand-wiring browser/build integrations. Read a module's
  version compatibility before adding it.
- Use `app.config.ts` for app-level defaults that are safe to expose on both
  sides; use `nuxt.config.ts` for build and module configuration.
- Nuxt uses Vite by default to build the app; prefer Nuxt's config/module hooks
  over adding an independent Vite pipeline. See [vite.md](../vite/vite.md).
- Nuxt 4 generates TypeScript configuration and types. It does not type-check
  by default; run `npx nuxt typecheck` or enable `typescript.typeCheck`. At
  verification, install `vue-tsc` with `typescript@6`: Nuxt's docs state that
  `vue-tsc` is not yet compatible with TypeScript 7. See the
  [Nuxt TypeScript guide](https://nuxt.com/docs/guide/concepts/typescript) and
  [typescript.md](../typescript/typescript.md).
- Nuxt UI is a Tailwind-based component library for Nuxt and Vue; see
  [nuxt-ui.md](../nuxt-ui/nuxt-ui.md).
- Use `@nuxt/test-utils` for unit/integration tests and Playwright for browser
  E2E. Keep test data isolated from the real API and database. See
  [testing.md](../web/testing.md).
- Nuxt 4.7 can opt into Nitro v3 by installing `nitro` as a dependency. It is
  highly experimental and intended as a preview of Nuxt 5; use a branch and do
  not ship it casually. Nuxt 4.7 also adds experimental WebMCP support, dev
  overlay problem reporting, and runtime-config validation.

## Nuxt vs plain Vue

- Use plain Vue + Vite for a small client-only SPA, a widget, or a demo with no
  server needs.
- Use Nuxt when SSR/SEO, file-based routing, server routes, API integration, or
  deployment conventions pay for the extra framework.
- Do not add Nuxt features ("just in case") to a client-only app. The build,
  server bundle, and hydration model are real costs.

## Sources

- [Nuxt documentation](https://nuxt.com/docs/getting-started/introduction)
- [Nuxt 4.0 release](https://nuxt.com/blog/v4)
- [Nuxt 4.7 release](https://nuxt.com/blog/v4-7)
- [Nuxt data fetching](https://nuxt.com/docs/getting-started/data-fetching)
- [Nuxt directory structure](https://nuxt.com/docs/guide/directory-structure/app)
- [Nuxt TypeScript guide](https://nuxt.com/docs/guide/concepts/typescript)
