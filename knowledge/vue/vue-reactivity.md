# Vue reactivity

> Last verified: 2026-12-18 · Applies to: Vue 3.5 (3.5.48) · Status: verified
> Sources: [Reactivity Fundamentals](https://vuejs.org/guide/essentials/reactivity-fundamentals.html), [Computed Properties](https://vuejs.org/guide/essentials/computed.html), [Watchers](https://vuejs.org/guide/essentials/watchers.html), [Reactivity in Depth](https://vuejs.org/guide/extras/reactivity-in-depth.html), [Reactivity API](https://vuejs.org/api/reactivity-core.html)

Vue tracks reads of reactive state and reruns the effects that used it when the
state changes. The core primitives are `ref`, `reactive`, `computed`, `watch`
and `watchEffect`; components also use a reactive render effect.

## State containers

- **`ref(value)`** is the recommended primary API for declaring component state
  and state returned from composables. It works for primitives, objects, arrays
  and collections, holds `.value`, and is deeply reactive by default. In
  templates a top-level ref is unwrapped automatically; in script code use
  `.value`.
- **`reactive(object)`** returns a Proxy of an object, array, `Map` or `Set`.
  It cannot hold primitives, cannot replace the whole object without losing the
  reactive binding, and is not destructuring-friendly for primitive properties.
  Keep and access the proxy consistently; `reactive(raw) === raw` is false.
- **`shallowRef` / `shallowReactive`** track only the root value. Use them for
  large immutable structures, external state owners, or when deep proxying is
  unnecessary; replace the root value to update. `shallowReactive` also does not
  unwrap refs stored as its properties.
- **`readonly`** creates a read-only view for state passed to descendants.
  Prefer refs for state returned from composables so destructuring keeps the
  reactive link.
- **`toRef` / `toRefs`** preserve reactivity when it is useful to destructure a
  reactive object or props. **`toValue`** normalizes a ref, getter or plain
  value inside a composable; call it inside a computed/watcher to preserve
  dependency tracking. **`unref`** returns a ref's value or the value unchanged.

## Ref unwrapping details

A ref is unwrapped when it is a property of a deep reactive object, but not
inside a reactive array, `Map` or `Set` (use `.value`), nor for a plain object's
property in a template expression. Template ref unwrapping applies only to
top-level render-context properties; a ref that is the final value of a text
interpolation is unwrapped as a convenience. When accessing `object.id` that
holds a ref inside an expression, use destructuring or `.value` explicitly.

In Vue 3.5+, **reactive props destructure** is stable: destructuring
`defineProps` compiles accesses to `props.<name>`, so watchers and computed
expressions stay reactive. Passing a destructured prop to an external function
still requires a getter for reactivity, for example `watch(() => foo, ...)` or
`useComposable(() => foo)`; on 3.4 and below destructured props are constants.
With type-based props, defaults can use native destructuring syntax, or
`withDefaults` on older versions.

## Computed and methods

- `computed(getter)` returns a cached computed ref. It tracks its reactive
  dependencies and recomputes when one changes; methods called in a template run
  on every re-render because they are not cached.
- Computed getters must be pure: no mutations, requests, timers or DOM writes.
  Derived values should be treated as read-only; update the source state instead.
- Writable computed uses `{ get, set }`; the setter updates source state. Vue 3.4+
  provides the previous computed value as the getter's first argument (for a
  writable computed, the getter's first argument; Options API uses the getter's
  second argument).
- In Vue 3.4+, computed effects trigger only when the computed value actually
  changes. A computed that returns a new object every run defeats that check;
  compare fields with the old value and return the old object when unchanged if
  this matters.
- Put side effects in event handlers, watchers or actions, not in computed
  getters.

## Watchers

- `watch(source, callback, options)` is lazy and explicit about its source:
  a ref, reactive object, getter or array of sources. A getter is required to
  watch a property of a reactive object; `watch(obj.count, ...)` passes a plain
  value and does not work.
- Watching a reactive object directly is implicitly **deep** and fires on
  nested mutations; watching a getter that returns a reactive object is shallow
  unless `deep: true` (or a numeric depth in Vue 3.5+). Avoid deep watchers on
  large structures.
- Options include `immediate`, `once` (3.4+), `deep`, `flush: 'pre' | 'post' |
  'sync'` and debugging callbacks (`onTrack`, `onTrigger`). `flush: 'post'` or
  `watchPostEffect` runs after Vue updates the owner DOM; `flush: 'sync'` runs
  immediately without batching and is easy to misuse on arrays.
- `watchEffect(effect)` runs immediately and automatically tracks reactive
  dependencies read during its **synchronous** execution. Property reads after
  the first `await` are not tracked. Use `watch` when dependency changes should
  be explicit; use `watchEffect` when the effect naturally reads the state it
  depends on.
- Watchers created synchronously inside `setup()`/`<script setup>` stop when the
  owner unmounts. A watcher created later in an async callback is not bound to
  the component; keep the returned unwatch handle and stop it. Creating
  watchers synchronously is preferred.
- Clean up stale async work. `onWatcherCleanup()` (3.5+) registers cleanup only
  during the synchronous execution of a watcher callback or effect. The
  `onCleanup` argument to a watcher callback/effect has no such constraint and
  is useful after an `await`. Abort controllers are a common way to cancel stale
  requests.
- DOM updates are batched. After changing state, `await nextTick()` before
  reading or focusing the updated DOM. Inside a watcher, use `flush: 'post'` when
  the owner component's DOM must already be updated.

## Reactivity internals and performance

Vue 3 uses Proxies for reactive objects and getter/setters for refs. Reads record
a subscriber effect in a `WeakMap`-backed dependency structure; writes notify
those effects. Component rendering is itself an effect. This explains why
replacing or destructuring a reactive object can disconnect reactivity, why
nested object mutations can still be reactive, and why deep proxying has a cost.

- Prefer `ref` for component and composable state; use `reactive` where an
  object-shaped proxy is natural.
- Use `shallowRef`/`shallowReactive` for large immutable data or external state
  that already manages updates; replace the root rather than mutating nested
  properties.
- Watch or compute over the smallest reactive value needed. Keep props passed to
  child components stable when possible.
- `v-once` skips future updates for a subtree; `v-memo` memoizes list items or
  subtrees; virtualize very large lists. Those are covered in
  [Vue SSR and production](vue-ssr-production.md).

For debugging, development-only `onRenderTracked`/`onRenderTriggered` component
hooks and the `onTrack`/`onTrigger` options on computed and watchers show which
dependencies are tracked or triggered. Vue did not ship Reactivity Transform in
Vue 3; use explicit refs, `toRefs` and getters rather than relying on compiler
transforms.
