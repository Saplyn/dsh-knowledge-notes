# Vue composables, directives and plugins

> Last verified: 2026-12-18 · Applies to: Vue 3.5 (3.5.48) · Status: verified
> Sources: [Composables](https://vuejs.org/guide/reusability/composables.html), [Provide / Inject](https://vuejs.org/guide/components/provide-inject.html), [Custom Directives](https://vuejs.org/guide/reusability/custom-directives.html), [Plugins](https://vuejs.org/guide/reusability/plugins.html), [Reactivity in Depth](https://vuejs.org/guide/extras/reactivity-in-depth.html), [Testing](https://vuejs.org/guide/scaling-up/testing.html)

A **composable** is a function that uses Vue's Composition API to encapsulate and
reuse stateful logic: state that changes over time, plus the effects and cleanup
that accompany it. Stateless helpers (date formatting, validation, parsing) are
plain utility functions, not composables.

## Writing a composable

- Name the function with a camelCase `use` prefix, such as `useMouse` or
  `useFetch`. A composable can call other composables to build larger behavior.
- Each component call should create its own state unless a shared singleton is
  deliberately intended. Module-level mutable state is a common source of leaks
  and SSR cross-request pollution; use [Pinia](pinia.md), `provide`/`inject`, or
  an app-level store for shared application state.
- Accept refs or getters when an input should stay reactive. Normalize it with
  `toValue()` inside a computed or watcher, or explicitly watch the source. Use
  a getter when passing a destructured prop: `useFeature(() => props.id)`.
- Return a plain, non-reactive object containing refs and functions. Callers can
  destructure it and preserve reactivity: `const { x, y } = useMouse()`. Returning
  a `reactive()` object loses reactivity when its properties are destructured.
  If an object-shaped result is desired, the caller can wrap the returned refs
  with `reactive(useMouse())`.
- Keep inputs and outputs explicit. Expose state, derived values and actions the
  caller needs; avoid a giant hidden bag of internals. Give actions clear names
  and keep mutation rules inside the composable.

```js
import { ref, watchEffect, toValue } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const error = ref(null)

  function load() {
    data.value = null
    error.value = null
    return fetch(toValue(url))
      .then((res) => res.json())
      .then((json) => { data.value = json })
      .catch((err) => { error.value = err })
  }

  watchEffect(() => { load() })
  return { data, error, reload: load }
}
```

`watchEffect` runs immediately and tracks the ref or getter read by `toValue`
inside its synchronous callback. A plain string URL is read once; changing a
reactive URL or getter triggers another load. For stale requests, add an
`AbortController` and abort the previous request in a cleanup or before starting
the next load.

## Lifecycle, side effects and SSR

- DOM listeners, timers and other browser-only effects belong in `onMounted`,
  with cleanup in `onUnmounted` or `onBeforeUnmount`. For SSR, `onMounted` runs
  only in the browser; do not access `window` or `document` at module scope or
  in the root of `setup` if the composable can run on the server.
- Clean up external subscriptions, timers, event listeners and in-flight
  requests. Watcher cleanup can use `onWatcherCleanup()` (3.5+, synchronous only)
  or the `onCleanup` argument; cleanup should run when the watcher is invalidated
  and when the owner unmounts. See [Vue reactivity](vue-reactivity.md).
- Call composables synchronously inside `<script setup>` or `setup()`; some
  composables can also be invoked in lifecycle hooks such as `onMounted()`. This
  gives Vue the active component instance needed to bind lifecycle hooks,
  watchers and injection. Top-level `await` inside `<script setup>` is the
  special case where the compiler restores the active instance after the await.
  A watcher created later in an async callback (for example `setTimeout` or a
  promise handler) is not automatically bound and must be stopped manually.
  Avoid creating long-lived effects inside async callbacks.
- A composable can be used for code organization even when it is not reused. It
  behaves like a component-scoped service: several composables can cooperate by
  passing returned values into one another.

## Provide / inject for dependency injection

Use `provide`/`inject` to avoid prop drilling from ancestors to deeply nested
descendants, or to give a composable/plugin a typed dependency:

- `provide(key, value)` and `inject(key, defaultValue?)` are called synchronously
  in setup. `app.provide()` makes a value available to the whole application,
  which is useful in plugins.
- Use a `Symbol` key or a typed `InjectionKey<T>` for reusable components and
  libraries, and export the key from a dedicated file. String keys are
  collision-prone; untyped `inject` returns `unknown`.
- If the provided value is a ref, it arrives as a ref and is not unwrapped. Keep
  mutations in the provider and provide an update function; wrap the value with
  `readonly()` when injectors must not mutate it. The closest ancestor with the
  key wins.
- `inject` warns when no provider exists unless a default is supplied. A default
  factory with the third argument `true` avoids creating an expensive value when
  it is unused. Use `provide`/`inject` for ancestor-scoped dependencies, not as a
  substitute for global state management.

## Composables vs other reuse patterns

- **Mixins:** no longer recommended in Vue 3. Property sources are unclear,
  names can collide, and mixins communicate through hidden shared keys.
  Composables make inputs and returned values explicit.
- **Renderless components:** use scoped slots to share logic without markup, but
  they add component instances and overhead. Use composables for pure logic
  reuse; use components when reuse includes visual layout and slots.
- **React hooks:** Vue `setup` runs once per component instance, not on every
  render. Vue's runtime reactivity tracks dependencies automatically, so there
  are no dependency arrays, no call-order restriction (composable calls can be
  conditional), and no general need for `useMemo`/`useCallback`-style caching.
  Composition API is still mutable/fine-grained reactivity, not functional
  programming.

VueUse is a large collection of Vue composables and a useful reference for
integration patterns (portable APIs, event listeners, browser utilities, RxJS,
state machines and immutable data). Prefer its focused composables or small
local composables over introducing a large abstraction.

## Using composables from the Options API

Call the composable inside `setup()` and return its bindings so the template and
`this` can use them:

```js
import { useMouse } from './mouse.js'

export default {
  setup() {
    const { x, y } = useMouse()
    return { x, y }
  },
  mounted() {
    console.log(this.x)
  },
}
```

## Custom directives

Components and composables are the primary reuse tools. Use a **custom
directive** only for low-level DOM manipulation on a plain element, such as
`v-focus` or applying a class/attribute that has no declarative equivalent.

- A directive is an object of optional hooks: `created`, `beforeMount`,
  `mounted`, `beforeUpdate`, `updated`, `beforeUnmount`, `unmounted`. The
  hook receives the element and a binding object with `value`, `oldValue`, `arg`,
  `modifiers`, `instance` and `dir`. Treat all fields except `el` as read-only.
- Function shorthand runs on `mounted` and `updated`:
  `app.directive('color', (el, binding) => { el.style.color = binding.value })`.
- In `<script setup>`, an imported/declared camelCase variable named `vFocus`
  can be used as `v-focus`; otherwise register with the `directives` option or
  globally with `app.directive('focus', ...)`.
- Directives apply to a component's root node, but using them on components is
  discouraged and ignored with a warning on multi-root components. Directives
  are ignored during SSR unless they define `getSSRProps(binding)` to return
  rendered attributes.

## Plugins

A plugin is an object with `install(app, options)` or a function used as the
install function, registered with `app.use(plugin, options)`. Plugins commonly:

- register global components or directives with `app.component()` /
  `app.directive()`;
- provide values with `app.provide()` for injection;
- add properties/methods via `app.config.globalProperties`, sparingly (global
  properties can obscure dependencies);
- configure app-wide behavior or integrations.

Keep plugin options and install logic explicit; provide values rather than
reaching into component internals. For reusable plugins, build a library with
Vite's library mode and publish the install function and any exported
composables/components.

## Testing composables

- A composable that uses only reactivity APIs can be invoked directly and its
  returned refs/actions asserted. See [testing](../web/testing.md).
- A composable that uses lifecycle hooks or `provide`/`inject` needs a host
  component instance. The official testing guide uses a small `withSetup` helper
  that creates an app/component, calls the composable in `setup()`, and returns
  the result plus the app for providing or unmounting.
- Test state transitions, cleanup and error paths rather than private internal
  variables. For composables that affect rendering, a component test with real
  child interactions is often clearer.
