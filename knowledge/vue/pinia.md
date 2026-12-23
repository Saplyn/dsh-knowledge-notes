# Pinia

> Last verified: 2026-12-17 · Applies to: Pinia 4.1.1 · Status: verified
> Sources: [Pinia documentation](https://pinia.vuejs.org/introduction.html), [Pinia SSR](https://pinia.vuejs.org/ssr/), [Pinia testing](https://pinia.vuejs.org/cookbook/testing.html), [Pinia 4 release](https://github.com/vuejs/pinia/releases/tag/v4.0.0)

Pinia is Vue's official state-management library. Use it for shared application
state that crosses component boundaries or survives navigation. Keep local UI
state in components; keep server/cache data in the framework's data-fetching
layer.

## Install and register

```bash
npm install pinia @vue/devtools-api
```

```ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

createApp(App).use(createPinia()).mount('#app')
```

- Pinia 4 is ESM-only and requires `@vue/devtools-api` to be installed
  alongside it. This is a deliberate supply-chain and bundle-size change.
- Nuxt projects use the official `@pinia/nuxt` module; it installs and
  configures Pinia and handles SSR. Follow its current docs rather than
  wiring Pinia by hand.
- Register Pinia before accessing stores. Stores called in a component setup
  or after Pinia is installed work; calling a store at module scope before
  installation does not.

## Defining a store

Setup store:

```ts
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const double = computed(() => count.value * 2)

  function increment() {
    count.value++
  }

  return { count, double, increment }
})
```

Option store:

```ts
export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0 }),
  getters: {
    double: (state) => state.count * 2,
  },
  actions: {
    increment() {
      this.count++
    },
  },
})
```

Both styles are supported. Prefer the setup store when the store naturally
uses composables or when you want plain TypeScript inference. Prefer the option
store when its state/getter/action grouping is clearer.

## State, getters, actions

- `state` is reactive data. It should be serializable plain data for SSR and
  persistence. Functions, DOM nodes, and class instances with behavior do not
  belong in shared state.
- Getters are computed values derived from state. Keep them free of side
  effects.
- Actions are the place for mutating shared state and coordinating async work.
  Direct mutation works in Pinia, but actions give a clearer audit trail and
  are easier to test.
- Actions can be async and can call other stores. Keep cross-store calls in
  actions or getters, not at module top level, and avoid circular dependencies.
- Return only the state and methods that consumers need. Do not expose a
  giant mutable store as a generic global object.

## Reactivity in components

```ts
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const store = useCounterStore()
const { count, double } = storeToRefs(store) // reactive refs
const { increment } = store // actions can be destructured
```

- Destructuring `store.count` as a plain value loses reactivity. Use
  `storeToRefs` for state and getters, or read through `store`.
- `storeToRefs` skips nullish values safely and reports invalid properties in
  Pinia 4. Do not destructure getters without it.
- Do not replace the whole store object in a component. Mutate through actions
  or store APIs.

## Stores and SSR

- Pinia state is per app instance. In SSR, create a fresh Pinia instance per
  request; never reuse one across requests.
- Do not create store instances at module top level. Define the store factory
  at module scope, but call `useXStore()` in setup or a request-scoped function.
- Avoid leaking request data through module-scoped variables, caches, or
  singletons. Use `useState` (Nuxt) or Pinia per request plus serializable
  state.
- In Nuxt, `@pinia/nuxt` handles per-request Pinia and state serialization.
  Payloads still need to be serializable; do not put non-serializable values in
  state.
- For custom Vue SSR, follow Pinia's SSR guide: create Pinia, create the app,
  install it, render, and serialize the state for hydration.

## Testing

- Create a fresh Pinia per test:

```ts
import { createPinia, setActivePinia } from 'pinia'

beforeEach(() => {
  setActivePinia(createPinia())
})
```

- Test actions and getters directly through the store instance. Mock network
  or dependencies at the boundary rather than mocking Pinia internals.
- Tests for stores that use SSR should verify both server-created state and
  client hydration behavior.
- For Vitest configuration and component-mounting patterns, see
  [testing.md](../web/testing.md).

## Plugins, persistence, and reset

- Plugins can add shared behavior such as persistence, logging, or extra
  properties. Prefer them for cross-cutting store concerns; do not use a plugin
  to hide application logic.
- Pinia does not provide persistence by default. A persistence plugin or manual
  serialization must handle schema changes, SSR, and storage failures.
- Option stores support `$reset()`. Setup stores need an explicit reset action
  if you want the same behavior.
- On logout, explicitly clear the stores that contain user or tenant data.
  Relying on page reload is not a security boundary.

## Pinia 4 notes

- ESM-only; install `@vue/devtools-api` separately.
- Richer development diagnostics based on Nostics, including invalid
  `storeToRefs` properties and invalid plugin values.
- `getStores()` was added in 4.1 for inspecting store instances.

## Sources

- [Pinia documentation](https://pinia.vuejs.org/introduction.html)
- [Pinia 4 release notes](https://github.com/vuejs/pinia/releases/tag/v4.0.0)
- [Pinia SSR](https://pinia.vuejs.org/ssr/) and [Nuxt SSR](https://pinia.vuejs.org/ssr/nuxt.html)
- [Testing stores](https://pinia.vuejs.org/cookbook/testing.html)
