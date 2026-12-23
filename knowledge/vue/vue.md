# Vue

> Last verified: 2026-12-18 · Applies to: Vue 3.5 (3.5.48) · Status: verified
> Sources: [Vue.js Guide](https://vuejs.org/guide/introduction.html), [Quick Start](https://vuejs.org/guide/quick-start.html), [Tooling](https://vuejs.org/guide/scaling-up/tooling.html), [Ways of Using Vue](https://vuejs.org/guide/extras/ways-of-using-vue.html), [Releases](https://vuejs.org/about/releases.html), [Composition API FAQ](https://vuejs.org/guide/extras/composition-api-faq.html)

Vue 3 is a progressive JavaScript framework for building user interfaces. Its
two core ideas are **declarative rendering** (templates describe UI from state)
and **fine-grained reactivity** (Vue tracks state reads and updates dependent
work). Vue 2 support ended on 2023-12-31; new work should use Vue 3. The current
stable release at verification is **3.5.48** (npm snapshot 2026-12-18).

## Topic map

- [Vue reactivity](vue-reactivity.md) — refs, reactive proxies, computed,
  watchers, cleanup, unwrapping rules and reactivity performance.
- [Vue components](vue-components.md) — SFCs, templates, props, events,
  `v-model`, slots, fallthrough attributes, provide/inject, async and built-in
  components, lifecycle and template refs.
- [Vue composables, directives and plugins](vue-composables.md) — writing
  composables, reactive inputs, cleanup, DI, custom directives, plugins and
  testing composables.
- [Vue SSR and production](vue-ssr-production.md) — SPA/SSR/SSG choices,
  hydration, performance, accessibility, security and production deployment.
- [Vue Router](vue-router.md), [Pinia](pinia.md), [Nuxt](../nuxt/nuxt.md),
  [unit/component testing](../web/testing.md), [TypeScript](../typescript/typescript.md),
  [Vite](../vite/vite.md), [Nuxt UI](../nuxt-ui/nuxt-ui.md).

## Core shape

- Create an application with `createApp(App)` and call `app.mount('#app')`.
  All app configuration and global asset registration must happen **before**
  mount. Multiple independent app instances can coexist on one page. If the
  root component has no template, Vue uses the mount container's `innerHTML`.
- An SFC (`.vue`) groups `<template>`, `<script setup>` (or `<script>`) and
  optional `<style>` blocks. A build step is required for SFCs; it provides
  precompiled templates, scoped CSS, HMR, IDE and type support, and compile-time
  optimizations. Plain JavaScript component objects work without a build step.
- **Composition API** is the recommended style for full applications, normally
  combined with `<script setup>`. **Options API** remains fully supported and is
  not deprecated; both styles share the same underlying reactivity system.
  Composition API offers cleaner logic reuse through composables, more flexible
  organization, and generally better TypeScript inference. Options API can be a
  good fit for simple components and progressive enhancement.
- Vue's API surface is split into reactivity APIs, lifecycle hooks and
  dependency injection. Top-level bindings in `<script setup>` are automatically
  available to the template; `defineProps`, `defineEmits`, `defineModel`,
  `defineSlots`, `defineExpose` and `defineOptions` are compile-time macros.

## Ways to use Vue

Vue is designed to be incrementally adoptable: standalone script/CDN usage,
embedded Web Components, a client-rendered single-page application (SPA),
full-stack SSR, static-site generation (SSG), desktop/mobile apps, and even
custom renderers. Use [Vite](../vite/vite.md) for a client-only Vue app. Use a Vue
framework such as [Nuxt](../nuxt/nuxt.md), Vike, Astro or Quasar when you need SSR,
SSG, file-based routing or server routes; frameworks are optional when those
features are not needed. Without a build step, use a global or native ESM build
and remember that the in-browser compiler adds roughly 14 kB min+gzip. The old
`petite-vue` distribution is no longer actively maintained (last version
3.2.27), so avoid adopting it for new work.

## Project and tooling

- Official scaffolding is [`create-vue`](https://github.com/vuejs/create-vue):
  `npm create vue@latest` (also pnpm/yarn/bun). Current docs require Node
  `^22.18.0 || >=24.12.0`. Prompts can add TypeScript, JSX, Vue Router, Pinia,
  Vitest, an E2E runner, ESLint, Prettier and Vue DevTools.
- Vite is the default dev server/build tool, with `@vitejs/plugin-vue` for SFCs.
  `npm run dev` starts development; `npm run build` writes production assets to
  `dist/`. Vue CLI is in maintenance mode; prefer Vite for new projects.
- Recommended editor: VS Code with the **Vue - Official** extension (formerly
  Volar). WebStorm and LSP editors support the Vue language server too. Run
  `vue-tsc --noEmit` for SFC type checking; Vite transpiles but does not
  type-check. See [TypeScript](../typescript/typescript.md).
- Use `eslint-plugin-vue` for SFC-specific linting and Prettier or the Vue -
  Official formatter for formatting. Vue DevTools inspects the component tree,
  state and performance.
- Check package versions before acting on version-sensitive advice. Vue minor
  releases may change TypeScript definitions and compiler/runtime compatibility
  for precompiled component libraries; libraries may need to declare a minimum
  supported Vue minor. Pre-releases (`alpha`, `beta`, `rc`, `edge`) are for
  testing, not production, and should be pinned exactly.

## Recent Vue 3.5 features

- Reactive Props Destructure is stable.
- `useTemplateRef()` for typed template refs and `useId()` for SSR-stable IDs.
- `onWatcherCleanup()` for cleanup inside watcher callbacks/effects.
- Numeric `deep` watcher depth for bounded traversal.
- Lazy hydration strategies for async components.
- Deferred `<Teleport>` with `defer`.
- Reactivity memory and performance improvements.

Other recent additions include `defineModel()` (3.4), `defineOptions()` and
`defineSlots()` (3.3), `once` watchers (3.4), and computed value-change
notification (3.4). See the linked notes for the exact behavior and APIs.

## Production rules

- Prefer SSR or SSG when initial load/SEO matters, and use client-only SPA when
  interaction and app-like session depth dominate. See
  [SSR and production](vue-ssr-production.md) for hydration, performance,
  accessibility, security and deployment.
- Never use non-trusted content as a Vue template, and never mount Vue on
  server-rendered user content. `v-html` bypasses escaping; render only trusted,
  sanitized HTML. Sanitize user-supplied URLs on the backend.
- Use Pinia for shared application state crossing component boundaries, Vue
  Router for SPA routing, and Nuxt when its SSR/routing/data conventions are
  worth the framework. Keep local UI state in components.
- Type-check separately (`vue-tsc --noEmit` or `tsc --noEmit`), build with the
  production pipeline, and test behavior with Vitest/Vue Test Utils plus
  Playwright for critical journeys. Keep accessibility and asynchronous cleanup
  part of the design, not an afterthought.

## Sources

- [Vue.js Guide](https://vuejs.org/guide/introduction.html)
- [Quick Start](https://vuejs.org/guide/quick-start.html), [Tooling](https://vuejs.org/guide/scaling-up/tooling.html), [Ways of Using Vue](https://vuejs.org/guide/extras/ways-of-using-vue.html)
- [Releases](https://vuejs.org/about/releases.html), [Composition API FAQ](https://vuejs.org/guide/extras/composition-api-faq.html)
