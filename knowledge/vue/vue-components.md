# Vue components

> Last verified: 2026-12-18 · Applies to: Vue 3.5 (3.5.48) · Status: verified
> Sources: [Components Basics](https://vuejs.org/guide/essentials/component-basics.html), [Registration](https://vuejs.org/guide/components/registration.html), [Props](https://vuejs.org/guide/components/props.html), [Events](https://vuejs.org/guide/components/events.html), [Component v-model](https://vuejs.org/guide/components/v-model.html), [Fallthrough Attributes](https://vuejs.org/guide/components/attrs.html), [Slots](https://vuejs.org/guide/components/slots.html), [Provide / Inject](https://vuejs.org/guide/components/provide-inject.html), [Async Components](https://vuejs.org/guide/components/async.html), [Lifecycle Hooks](https://vuejs.org/guide/essentials/lifecycle.html), [Template Syntax](https://vuejs.org/guide/essentials/template-syntax.html), [Conditional Rendering](https://vuejs.org/guide/essentials/conditional.html), [List Rendering](https://vuejs.org/guide/essentials/list.html), [Event Handling](https://vuejs.org/guide/essentials/event-handling.html), [Form Input Bindings](https://vuejs.org/guide/essentials/forms.html), [Built-in Components](https://vuejs.org/api/built-in-components.html)

Components are reusable units with their own state, props, events, slots and
lifecycle. They may be `.vue` Single-File Components (SFCs) or plain JavaScript
objects; SFCs are recommended when a build step is available. New applications
should generally use the Composition API with `<script setup>`; the Options API
is fully supported and is not deprecated.

## Template and DOM essentials

- `{{ expression }}` interpolates plain text and escapes HTML. Use `v-html` only
  for trusted, sanitized content; it replaces the element's inner HTML and
  bypasses Vue's escaping.
- `v-bind` / `:` binds attributes and properties. A `null` or `undefined` value
  removes the attribute; boolean attributes follow HTML truthiness rules.
  `v-bind="object"` spreads multiple attributes; `:id` is shorthand for
  `:id="id"` in Vue 3.4+.
- `v-if`/`v-else-if`/`v-else` conditionally create/destroy nodes and listeners;
  `v-show` always renders the element and toggles `display`. `v-show` does not
  support `<template>` or `v-else`, and frequent toggles usually favor `v-show`.
- `v-for` renders arrays, objects, ranges and template blocks. Use a primitive
  `:key` (normally an ID), not the array index when items can reorder. Do not
  put `v-if` and `v-for` on the same element; compute a filtered list or move
  `v-if` to a wrapper. A component inside `v-for` needs its own props and key.
- `v-on` / `@` binds DOM events and component events. Modifiers include
  `.stop`, `.prevent`, `.self`, `.capture`, `.once`, `.passive`, key modifiers
  and system modifiers; modifier order matters. Do not combine `.passive` with
  `.prevent`. Use `$event` or an inline arrow to pass the native event.
- Native form inputs use `v-model` with text/textarea, checkbox, radio and select
  bindings; `.lazy` syncs on `change`, `.number` parses numbers, and `.trim`
  trims whitespace. Initial values come from JavaScript state, not HTML
  attributes. `v-model` waits for IME composition to finish; use an explicit
  input listener if you need intermediate composition events.
- `:class` and `:style` accept strings, objects or arrays and merge with static
  class/style attributes. `:style` auto-prefixes supported properties; arrays
  can provide fallback values.

## SFCs and `<script setup>`

A Vue SFC groups `<template>`, `<script setup>` (or `<script>`) and optional
`<style>` blocks in one `.vue` file. It requires a build step and is compiled by
`@vue/compiler-sfc`; benefits include precompiled templates (no runtime compiler
payload), scoped CSS, HMR, IDE/type support, and compiler-informed performance
optimizations. A `.vue` file is normally compiled into an ES module.

- Top-level imports, variables and functions in `<script setup>` are available
  directly in the template. `defineProps`, `defineEmits`, `defineModel`,
  `defineSlots` and `defineExpose` are compiler macros that do not need imports.
- `defineOptions({ name, inheritAttrs })` sets component options such as a name
  or disables automatic attribute inheritance (Vue 3.3+).
- `<script setup>` components are private by default. A parent using a template
  ref sees only what the child exposes with `defineExpose`; call it before any
  `await`. Use `defineSlots` to declare a typed slot contract when inferred slot
  types are insufficient.
- `lang="ts"` enables TypeScript in script and template expressions; generic
  components use `<script setup generic="T extends ...">`. Run `vue-tsc` for SFC
  type checking; Vite only transpiles. See [TypeScript](../typescript/typescript.md).
- `<style scoped>` scopes CSS to the component, with `:deep()` for intentional
  descendant styling. Slot content is authored in the parent's render scope, so
  the child's scoped styles do not apply to it.

## Registration and naming

With `<script setup>`, imported components are available in the template without
explicit registration. Elsewhere use the `components` option, or register
globally with `app.component('MyComponent', MyComponent)`. Global registration
is convenient but harms tree-shaking and makes dependencies less explicit;
local registration is the default choice. Use PascalCase component names in
SFCs and kebab-case tags for in-DOM templates. Component names should be
multi-word or otherwise namespaced to avoid collisions with native elements.

## Props

- Declare props with `defineProps([...])`, `defineProps({...})`, or TypeScript
  type-based `defineProps<{...}>()`. Type-based props support imported types in
  Vue 3.3+; runtime declaration gives built-in type checks and validators.
- Props are one-way down and read-only in the child. Emit an event for changes;
  use a local copy for an initial value or a computed value for a transformed
  prop. Mutating nested properties of object/array props is technically possible
  but makes data flow unclear; prefer emitting or a composable.
- All props are optional unless `required: true`. Object/array defaults use a
  factory function. Boolean props are cast using HTML attribute rules; include
  `null` in the type array for a required-but-nullable prop. Custom class or
  constructor runtime types use `instanceof`.
- In Vue 3.5+, destructuring props is reactive through the compiler:
  `const { foo } = defineProps<{ foo?: string }>()`. Pass a getter when giving a
  destructured prop to an external watcher/composable (`watch(() => foo, ...)`),
  not the bare value. On 3.4 and below use `withDefaults` for type-based defaults
  or avoid destructuring.
- `v-bind="post"` spreads props. Regular props use last-value-wins semantics
  according to binding order; handlers for the same event accumulate, and
  `class`/`style` follow merge rules. Keep a clear prop shape instead of a giant
  options bag.

## Events and component `v-model`

- Declare events with `defineEmits([...])`, `defineEmits({...})` for validation,
  or TypeScript call signatures/typed event maps. `emit()` is returned in
  `<script setup>`; `$emit()` works in templates. Component events do not bubble
  like DOM events; declare them so Vue does not treat them as fallthrough
  listeners. `.once` works on component listeners.
- Events carry arbitrary arguments; prefer a small, documented payload and
  validate runtime data from untrusted callers.
- `defineModel()` (Vue 3.4+) is the recommended way to implement `v-model`. It
  returns a ref synchronized with a `modelValue` prop and an
  `update:modelValue` event. `defineModel('title')` creates a named model; the
  parent uses `v-model:title`. It accepts prop options such as `required` and
  `default`.
- Destructure `const [model, modifiers] = defineModel()` to read modifiers, and
  pass `get`/`set` options to transform reads/writes. Multiple models use
  separate `defineModel('firstName')`, `defineModel('lastName')` calls.
- Before 3.4, declare `modelValue` and `update:modelValue` manually (or the
  named equivalent). On native elements, `v-model` has `.lazy`, `.number` and
  `.trim`; on components, implement custom modifiers deliberately.

## Slots and fallthrough attributes

- A `<slot>` is a slot outlet; the parent provides slot content, named slots
  with `<template #name>`, and scoped slots receive child data through
  `v-slot="slotProps"` / `#default="{ item }"`. Fallback content renders when no
  corresponding slot content exists. `$slots.header` can conditionally render
  wrappers.
- Slot content has the parent's data scope, not the child's. Child scoped styles
  do not style slotted content; style it from the parent or use `:deep()`. When
  mixing named slots with a scoped default slot, use an explicit
  `<template #default>`.
- Scoped slots are useful when a child owns logic and the parent customizes
  markup. Renderless components can share logic, but composables avoid their
  extra component instances; use composables for logic reuse and components for
  layout plus logic. See [composables](vue-composables.md).
- Undeclared attributes and listeners fall through to a single root element;
  `class`/`style` merge and all matching native listeners run. Nested component
  roots forward them further. Set `inheritAttrs: false` and bind `$attrs` to
  control placement, for example `v-bind="$attrs"` on an inner element.
  Multi-root components have no automatic fallthrough; bind `$attrs` explicitly
  or Vue warns. `useAttrs()`/`$attrs` is not reactive; use a prop when reactivity
  is needed.

## Provide / inject

Use `provide(key, value)` in an ancestor and `inject(key)` in descendants to
avoid prop drilling. Reactive values stay reactive across injection; provider
components should own mutations and can expose an update function or provide a
`readonly()` view. Use exported Symbol/`InjectionKey<T>` keys for reliable
typing and collision avoidance. App-level `app.provide()` is intended mainly for
plugins. See [composables and directives](vue-composables.md#provide-inject-for-dependency-injection)
for patterns, defaults and typed keys.

## Dynamic, async and built-in components

- `<component :is="current">` switches between a registered name or imported
  component object and plain HTML elements. `<KeepAlive>` caches inactive
  instances (optionally with `include`/`exclude` by component name and `max` LRU);
  cached components fire `onActivated`/`onDeactivated` in addition to normal
  lifecycle hooks.
- `defineAsyncComponent(() => import('./Comp.vue'))` lazy-loads and splits a
  component; props and slots pass through. Advanced options configure
  `loadingComponent`, `delay` (default 200 ms), `errorComponent`, `timeout` and
  `suspensible`. Vue 3.5 adds hydration strategies such as `hydrateOnIdle`,
  `hydrateOnVisible`, `hydrateOnMediaQuery` and `hydrateOnInteraction`; they
  only matter for SSR.
- `<Transition>` animates a single element/component or a single-root component
  entering/leaving. It supports the six CSS transition classes, CSS animations,
  JS hooks, `appear`, `mode="out-in"`/`"in-out"`, explicit `duration`,
  `:css="false"` for JS-only animations, and `key` changes. `<TransitionGroup>`
  animates a `v-for` list, requires unique keys and a `tag` wrapper if one is
  desired, and has no transition modes.
- `<Teleport to="...">` renders DOM elsewhere while preserving component
  parentage, props, events and injections. Use `disabled` to toggle teleporting
  and `<Teleport defer>` (3.5) when the target appears later in the same tick.
  Prefer a dedicated target over `body`, especially for SSR.
- `<Suspense>` is **experimental**. It waits for async `setup()`/top-level
  `await` components and async components, shows `#fallback` while pending and
  emits `pending`, `resolve` and `fallback`. Both slots allow one immediate
  child. Handle errors with `onErrorCaptured` in a parent rather than expecting
  Suspense itself to catch them. Route-level lazy imports are distinct from
  async components and do not trigger Suspense. Standard nesting is
  `Transition → KeepAlive → Suspense → component`; use nested `<Suspense
  suspensible>` when needed for nested async content.

## Lifecycle and template refs

- Lifecycle hooks registered in Composition API must be called synchronously
  during setup (or from a synchronous call stack originating there). Common
  hooks are `onMounted`, `onUpdated`, `onBeforeUnmount` and `onUnmounted`;
  `onActivated`/`onDeactivated` handle cached `<KeepAlive>` trees. Clean up
  listeners, timers and subscriptions in unmount hooks.
- During SSR, `onMounted`/`onUpdated` do not run and setup runs without dynamic
  reactivity; keep browser-only side effects out of the setup root. See
  [SSR and production](vue-ssr-production.md#server-rendering-and-hydration).
- Template refs point to DOM elements or child components only after mount.
  Vue 3.5 provides `useTemplateRef('name')` (typed inference in SFCs); before
  that, declare a matching `ref` variable. Component refs expose the child
  instance, but `<script setup>` children are private unless they call
  `defineExpose`. Refs inside `v-for` produce an array and do not guarantee
  source order. A function `:ref` runs on mount/update and receives `null` on
  unmount.

## Component design rules

- Give each component one clear responsibility and a small, explicit public
  contract: props in, events out, slots for composition. Do not mutate props or
  rely on a child's private internals.
- Extract stateful logic into [composables](vue-composables.md); extract repeated
  markup into components. Use `defineExpose` only for a deliberate imperative
  API, not as a general communication channel.
- Prefer local registration, stable props and `v-for` keys; avoid unnecessary
  wrapper components in large lists. Keep accessibility and server rendering in
  mind when choosing template structures, browser APIs and built-in components.
