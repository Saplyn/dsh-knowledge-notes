# Vue Router

> Last verified: 2026-12-17 · Applies to: Vue Router 5.7.2 (Vue 3.5) · Status: verified
> Sources: [Vue Router Guide](https://router.vuejs.org/guide/), [Migrating to v5](https://router.vuejs.org/guide/migration/v4-to-v5), [File-based routing](https://router.vuejs.org/file-based-routing/), [Data loaders](https://router.vuejs.org/data-loaders/)

Vue Router is the official router for Vue. Use it for a Vue SPA. In a Nuxt app,
Nuxt owns routing through the pages directory; do not add a separate Vue Router
configuration unless you have a specific integration need.

## Basic setup

```ts
import { createApp } from 'vue'
import { createRouter, createWebHistory } from 'vue-router'
import App from './App.vue'
import Home from './pages/Home.vue'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', component: Home },
    { path: '/users/:id', component: () => import('./pages/User.vue') },
  ],
})

createApp(App).use(router).mount('#app')
```

- `<RouterView>` renders the matched component; `<RouterLink>` navigates without
  a full page reload.
- Use `useRouter()` for imperative navigation and `useRoute()` for the current
  route in `<script setup>`.
- `createWebHistory()` needs the server to serve the SPA fallback for unknown
  URLs. `createWebHashHistory()` avoids that server requirement but puts a
  `#` in URLs; use it only when pretty URLs cannot be supported.
- Route components can be lazily loaded with
  `component: () => import('./Page.vue')`. This is the normal way to split code
  by route.

## Route features

- Dynamic segments (`/users/:id`) deliver strings in `route.params`. Parse and
  validate them before use.
- Nested routes render a child `<RouterView>` inside a parent layout.
- Use named routes for navigation that should survive path changes:
  `router.push({ name: 'user', params: { id } })`.
- `meta` stores route-level flags such as `requiresAuth`; type or validate the
  flags you rely on.
- `redirect` and `alias` handle compatibility and URL changes.
- `props: true` passes route params as component props and makes the component
  less coupled to the router.
- Use `scrollBehavior` for scroll restoration. Return `savedPosition` when
  available.

## Navigation guards

```ts
router.beforeEach((to) => {
  if (to.meta.requiresAuth && !isLoggedIn()) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})
```

- Guards can be global (`beforeEach`, `beforeResolve`, `afterEach`),
  per-route (`beforeEnter`), or in-component. Use the narrowest scope that
  works.
- A guard may return `false` to cancel, a route location to redirect, or
  `undefined` / `true` to continue. Async guards are allowed.
- Avoid infinite redirects. Ensure the login route does not itself require
  authentication, and clear a redirect loop when a guard rejects the target.
- Do not fetch component data in guards unless the data is genuinely required
  to decide navigation. Use the component, a data loader, or the framework's
  data layer for rendering data.
- In SSR setups, wait for `router.isReady()` before mounting the app.
- Clean up global guards when using HMR, or guard registrations can accumulate
  during development.

## Vue Router 5

Vue Router 5 is a transition release. It merges `unplugin-vue-router`
(file-based routing) into the core package and prepares for Vue Router 6.

- If you use Vue Router 4 without `unplugin-vue-router`, there are no breaking
  code changes; upgrade the dependency.
- If you used `unplugin-vue-router`, move imports to the core package:
  - Vite plugin: `vue-router/vite`
  - other bundlers: `vue-router/unplugin/...`
  - data loaders: `vue-router/experimental`
  - utility and type imports: `vue-router/unplugin`
  - Volar plugins: `vue-router/volar/...`
- Vue Router 6 will be ESM-only and will remove deprecated APIs. Prepare for
  ESM and avoid deprecated APIs now.
- The IIFE build no longer bundles `@vue/devtools-api`; use the module builds
  for normal applications.

## File-based routing

The plugin generates routes and types from the page files and integrates with
Vite (or `vue-router/unplugin/<bundler>` for other bundlers).

```ts
import VueRouter from 'vue-router/vite'

export default defineConfig({
  plugins: [
    VueRouter(),
    // Vue must be after VueRouter.
    Vue(),
  ],
})
```

Conventions (defaults):

- Pages live under `src/pages`.
- `index.vue` maps to the directory's path.
- `[id].vue` creates a dynamic parameter.
- `_parent.vue` is the layout/parent component for its folder; it stays
  anonymous. A `users.vue` next to `users/` creates a named parent route.
- A dot in a file name (`users.create.vue`) creates a slash in the URL without
  nesting the UI.
- Routes and types are generated. Add the generated `typed-router.d.ts` to
  `tsconfig.json`, use `"moduleResolution": "Bundler"`, and commit the
  generated file when the build normally writes it.
- The file-based route plugin order matters: place `VueRouter()` before the Vue
  plugin.
- `definePage()` configures the generated route record (for example, meta),
  but prefer ordinary route configuration where it is simpler.

This syntax closely mirrors Nuxt, but the two are separate systems. Do not use
Vue Router file-based routing inside a Nuxt app.

## Data loaders

Vue Router 5 ships experimental data loaders, imported from
`vue-router/experimental`. They load data outside component setup and let a
navigation guard wait for it before rendering.

- `DataLoaderPlugin` is registered before the router.
- Basic and Pinia Colada loader implementations are available; the basic one is
  the dependency-free starting point.
- They provide parallel loading, deduplication, loading states, error handling,
  SSR support, and prefetching.
- The API is experimental and may change. Use it only when its benefits matter
  and you can absorb upgrade changes.

## Common pitfalls

- Calling `useRouter()`/`useRoute()` outside setup or outside an app context.
- Treating route params as numbers without parsing and validating them.
- Building paths with string concatenation instead of named routes and params.
- Putting initial data loading in a global guard; it delays navigation and
  duplicates data work.
- Forgetting the SPA fallback when using history mode.
- Creating a catch-all route after specific routes or relying on an unintended
  route order. Add an explicit 404 route.
- Depending on route order for path precedence; be explicit with named routes
  and route ordering.

## Sources

- [Vue Router Guide](https://router.vuejs.org/guide/)
- [Migrating to Vue Router 5](https://router.vuejs.org/guide/migration/v4-to-v5)
- [File-based routing](https://router.vuejs.org/file-based-routing/) and [File conventions](https://router.vuejs.org/file-based-routing/file-based-routing)
- [Data loaders](https://router.vuejs.org/data-loaders/)
- [Typed routes](https://router.vuejs.org/guide/advanced/typed-routes)
