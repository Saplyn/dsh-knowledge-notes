# VueUse

> Last verified: 2026-12-23 · Applies to: VueUse 15.1.0 (@vueuse/core, @vueuse/nuxt), Vue 3.5+, Node 22+ · Status: verified
> Sources: [Get Started](https://vueuse.org/guide/), [Best Practice](https://vueuse.org/guide/best-practice), [Configurations](https://vueuse.org/guide/config), [Functions](https://vueuse.org/functions), [Components](https://vueuse.org/guide/components), [Add-ons](https://vueuse.org/add-ons), [Work with AI](https://vueuse.org/guide/work-with-ai), [v15.0.0 release](https://github.com/vueuse/vueuse/releases/tag/v15.0.0), [core package.json](https://github.com/vueuse/vueuse/blob/main/packages/core/package.json)

VueUse is a collection of 200+ Composition API utilities for Vue 3. It is a
set of focused composables, not an application framework: state and
persistence, DOM and browser integration, sensors, network, animation and
timing, watch/reflection helpers, arrays, and component utilities. The core
package stays lightweight; optional packages add Nuxt auto-import, renderless
components and wrappers around external libraries.

Use individual functions, keep local UI behavior beside the component that
owns it, and use [Pinia](pinia.md) for shared application state. The build-up
of a composable itself is covered in [Vue composables](vue-composables.md), and
common recipes and traps are in
[VueUse common functions and pitfalls](vueuse-functions.md).

## Version baseline

- At verification the current release was **15.1.0** (published 2026-11-23).
- `@vueuse/core` declares Vue `^3.5.0` as a peer dependency and Node `>=22` in
  `engines`; packages are ESM. Vue 2 support ended in v12; use v11.x for Vue 2.
- Documentation is versioned per major. Check the current docs before relying
  on version-sensitive behavior.

### Upgrading to v15

From the v15.0.0 release notes:

- `templateRef` was removed. Use Vue's built-in `useTemplateRef` instead;
  `useTemplateRefsList` remains available for `v-for` refs.
- Deprecated timer options were removed in favor of the v14.1+ `scheduler`
  option.
- `useThrottleFn` now defaults `trailing` to `true` (it was `false`).
- `useEventSource` handles SSE `message` events and triggers both `onmessage`
  and `addEventListener` listeners.
- `useIDBKeyval` syncs changes across tabs.
- Node.js 20 support was dropped.

The `watchPausable` docs mark the function for future removal because Vue 3.5
watchers now expose `pause` and `resume` directly.

## Packages

| Package | Role |
|---|---|
| `@vueuse/core` | Main collection. Depends on `@vueuse/shared`; install this for ordinary use. |
| `@vueuse/shared` | Shared utilities and types used by the other packages. |
| `@vueuse/components` | Renderless component and directive versions of composables (`OnClickOutside`, `UseMouse`, `UseDark`, `vElementSize`, `vIntersectionObserver`, …), available since v5. |
| `@vueuse/nuxt` | Nuxt module that auto-imports `use*` functions. Its peer range covers Nuxt 3, 4 and 5 pre-releases. |
| `@vueuse/router` | Vue Router refs: `useRouteHash`, `useRouteParams`, `useRouteQuery`. |
| `@vueuse/integrations` | Wrappers for Axios, Fuse, focus-trap, Sortable, QRCode, JWT, cookies, IndexedDB and more. Their underlying libraries are optional peer dependencies; install only what is used. |
| Other add-ons | `@vueuse/math`, `@vueuse/rxjs`, `@vueuse/head`, `@vueuse/motion`, `@vueuse/gesture`, `@vueuse/sound`, `@vueuse/schema-org`, `@vueuse/firebase`, `@vueuse/electron`. |

### Install and import

```bash
npm i @vueuse/core
```

```ts
import { useDark, useLocalStorage, useMouse, useToggle } from '@vueuse/core'

const { x, y } = useMouse()
const isDark = useDark()
const toggleDark = useToggle(isDark)
const prefs = useLocalStorage('my-app-prefs', { theme: 'auto' })
```

For Nuxt, the module is the convenient path:

```bash
npx nuxt@latest module add vueuse
# or
npm i -D @vueuse/nuxt @vueuse/core
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@vueuse/nuxt'],
})
```

The Nuxt module auto-imports VueUse functions, with documented exceptions for
name collisions: VueUse's `useFetch` is not auto-imported because Nuxt has its
own `useFetch`, and VueUse's `useStorage` is not auto-imported because Nitro
has a built-in `useStorage`. Import the VueUse versions explicitly when needed.

Without a bundler, load the shared bundle before core; the API is exposed as
`window.VueUse`:

```html
<script src="https://unpkg.com/@vueuse/shared"></script>
<script src="https://unpkg.com/@vueuse/core"></script>
```

## Core conventions

### Reactive arguments

Most functions accept a value, a ref, or a getter (`MaybeRef` /
`MaybeRefOrGetter`). Pass a getter when reading from another reactive object so
later changes are tracked:

```ts
const isDark = useDark()

useTitle(() => isDark.value ? '🌙 Good evening' : '☀️ Good morning')
```

Passing a ref (for example a `computed`) works too. Passing `state.foo`
snapshots the current value; pass `() => state.foo` if it should stay reactive.

### Return shape and destructuring

Most functions return a plain object of refs and control functions, intended to
be destructured:

```ts
const { x, y } = useMouse()
```

For property-style access, unwrap the refs with `reactive()`:

```ts
const mouse = reactive(useMouse())
console.log(mouse.x) // auto-unwrapped
```

Avoid destructuring the `reactive()` wrapper: that reads the current value and
loses reactivity.

### Cleanup and ownership

VueUse functions register watchers, listeners, observers and timers and clean
their side effects up automatically when the owning component or effect scope
is disposed. Many also return a stop/cleanup function for earlier disposal:

```ts
const stop = useEventListener('mousemove', () => {})
stop()
```

For effects that outlive a component, or to dispose a group together, create an
`effectScope`:

```ts
import { effectScope } from 'vue'

const scope = effectScope()
scope.run(() => {
  useEventListener('mousemove', () => {})
  useIntersectionObserver(target, () => {})
})
scope.stop()
```

Call composables synchronously inside setup (or the active scope) so ownership
is captured. Work created later in an async callback needs explicit cleanup.

### Event filters, timing and schedulers

Composables that consume events can accept an `eventFilter`:

```ts
import { debounceFilter, useMouse } from '@vueuse/core'

const { x, y } = useMouse({ eventFilter: debounceFilter(100) })
```

`debounceFilter`, `throttleFilter` and `pausableFilter` let the caller hold back
or pause updates. Use `useDebounceFn` for callbacks and `watchDebounced` for
watched sources; `eventFilter` is for composables that expose that option.

Watch-like composables default to `flush: 'pre'`; computed-like composables
default to `flush: 'sync'` when configurable. Both follow Vue's semantics.
Time-based composables accept a custom `scheduler` (v14.1+) that receives the
callback to schedule:

```ts
import { useNow, useRafFn } from '@vueuse/core'

const { now, pause, resume } = useNow({
  controls: true,
  scheduler: cb => useRafFn(cb),
})
```

### Browser globals and testing

Browser-facing functions allow injecting globals (for example `window`,
`document`, `navigator`) through options, which is useful for iframes and
tests:

```ts
const { x, y } = useMouse({ window: iframe.contentWindow })
```

Usually the default globals are sufficient.

## SSR and Nuxt

VueUse advertises SSR friendliness, but SSR safety is per function and browser
APIs still need care. Do not touch `window` or `document` during setup on the
server. In particular, evaluating `document` inside `useEventListener(document,
...)` in setup fails during SSR; move it into `onMounted` or use a client-only
target.

Viewport-dependent functions must pick one width for the server render:

```ts
const isLarge = useMediaQuery('(min-width: 1024px)', {
  ssrWidth: 768,
})
```

For an app-wide value:

```ts
import { createApp } from 'vue'
import { provideSSRWidth } from '@vueuse/core'

const app = createApp(App)
provideSSRWidth(768, app)
```

Without a chosen SSR width, `useMediaQuery` and `useBreakpoints` can produce a
server/client mismatch and hydration warnings.

`createSharedComposable` automatically falls back to a fresh instance per call
during SSR to avoid cross-request state pollution. For shared application
state, prefer [Pinia](pinia.md). See [Nuxt](../nuxt/nuxt.md) for
framework-specific data and rendering behavior.

## Components and directives

`@vueuse/components` provides renderless components for composables. They bind
the DOM target for you and expose return values through slots:

```vue
<script setup lang="ts">
import { OnClickOutside, UseMouse } from '@vueuse/components'
</script>

<template>
  <OnClickOutside @trigger="close">
    <UseMouse v-slot="{ x, y }">
      {{ x }}, {{ y }}
    </UseMouse>
  </OnClickOutside>
</template>
```

The package also exports directives such as `v-element-size` and
`v-intersection-observer`. Use the component/directive form when a template
binding is clearer than holding a target ref; otherwise the composable is the
simpler default.

## Add-ons and agent tooling

Core utilities stay focused. Add-ons wrap popular packages behind the same
VueUse API style; for example `@vueuse/router` turns route hash, params and
query into refs, and `@vueuse/integrations` wraps Axios, Fuse, focus-trap,
Sortable and similar libraries. Install the wrapper and the library it wraps.

The official, currently experimental VueUse Skills package teaches AI agents
the function set:

```bash
npx skills add vueuse/skills
```

## Related

- [VueUse common functions and pitfalls](vueuse-functions.md)
- [Vue composables, directives and plugins](vue-composables.md)
- [Pinia](pinia.md)
- [Nuxt](../nuxt/nuxt.md)
