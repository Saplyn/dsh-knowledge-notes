# Nuxt UI overlays, toasts, and shortcuts

> Last verified: 2026-12-20 · Applies to: Nuxt UI 4.13.3 (Nuxt 4, Vue 3.5, Tailwind CSS 4) · Status: verified
> Sources: [Overlays recipe](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/recipes/overlays), [App](https://ui.nuxt.com/docs/components/app), [useOverlay](https://ui.nuxt.com/docs/composables/use-overlay), [useToast](https://ui.nuxt.com/docs/composables/use-toast), [defineShortcuts](https://ui.nuxt.com/docs/composables/define-shortcuts), [useTour](https://ui.nuxt.com/docs/composables/use-tour), [Modal](https://ui.nuxt.com/docs/components/modal), [Slideover](https://ui.nuxt.com/docs/components/slideover), [Drawer](https://ui.nuxt.com/docs/components/drawer), [CommandPalette](https://ui.nuxt.com/docs/components/command-palette), [Tooltip](https://ui.nuxt.com/docs/components/tooltip)

See [the Nuxt UI overview](nuxt-ui.md) for installation and theming.

## UApp is the provider

`UApp` sets up the toast container, tooltip provider, programmatic overlay renderer, and locale. Without it, `useToast`, `UTooltip`, and `useOverlay` fail at runtime. Nuxt: wrap `app.vue` in `<UApp>`. Vue: install `@nuxt/ui/vue-plugin` and wrap the root; also add `class="isolate"` to the root container.

Key `UApp` props: `locale` (e.g. an object from `@nuxt/ui/locale`), `toaster` (global toast config such as `position`, `duration`, `max`), `tooltip`, `portal`, `dir`, `scrollBody`.

## Pick an overlay

- **UModal** — destructive confirmations, focused tasks/forms, anything that should block the page.
- **USlideover** — detail panels/settings that slide from an edge without fully blocking.
- **UDrawer** — mobile bottom sheet; swipe/drag to dismiss.
- **UPopover** — non-modal contextual content attached to a trigger.
- **UTooltip** — short hover/focus hint; never put interactive content inside.
- **UDropdownMenu** — action menu (contextual or on a button).
- **UCommandPalette** — search/navigation driven by keyboard.
- Use `UDashboardSidebar` `mode="drawer"` for a mobile drawer nav; Modal/Slideover don't have a `mode` prop.

## Declarative overlays

`UModal` and `USlideover` share props: `v-model:open` (or `default-open`), `title`, `description`, `close` (`true` or Button props; `false` hides), `close-icon`, `dismissible` (default true; emits `close:prevent` when a close is attempted), `overlay`, `modal` (false lets the page stay interactive), `transition`, `portal` (default true), `unmount-on-hide` (4.10+, default true).

- `UModal`: `scrollable` (4.2+), `fullscreen`.
- `USlideover`: `side` (`right` default, `top`/`bottom`/`left`), `inset` (4.3+).
- `UDrawer`: `direction` (`bottom` default), `handle`, `handle-only`, `close` (default false in 4.10+), `overlay`, `modal`, `dismissible`, `inset`, `nested`, `snap-points`.
- Common slots: default trigger, `#header`, `#title`, `#description`, `#actions`, `#close`, `#body`, `#footer`, `#content`. `#content` replaces the built-in header and hides the close button. `#footer="{ close }"` exposes `close`.

Minimal modal:

```vue
<script setup lang="ts">
const open = ref(false)
</script>

<template>
  <UModal
    v-model:open="open"
    title="Delete item"
    description="This cannot be undone."
    :ui="{ footer: 'justify-end' }"
  >
    <UButton label="Delete" color="error" @click="open = true" />
    <template #footer="{ close }">
      <UButton label="Cancel" color="neutral" variant="outline" @click="close" />
      <UButton label="Delete" color="error" @click="open = false" />
    </template>
  </UModal>
</template>
```

## Programmatic overlays with useOverlay

`useOverlay()` is a shared composable: one overlay manager for the app. Typical flow:

```vue
<script setup lang="ts">
import { LazyConfirmDialog } from '#components'

const overlay = useOverlay()
const modal = overlay.create(LazyConfirmDialog, { destroyOnClose: true })

async function confirm() {
  const instance = modal.open({ title: 'Delete item?' })
  if (await instance.result) { /* confirmed */ }
}
</script>
```

`modal.open()` returns a thenable `OpenedOverlay`; `await modal.open()` and `await instance.result` both resolve with the value from the component's `close` event.

API:

- `overlay.create(Component, { defaultOpen?, props?, destroyOnClose? })` → instance. `destroyOnClose` defaults to false; created overlays stay in memory unless removed.
- Instance: `open(props?)`, `close(value?)`, `patch(props)`.
- Global: `overlay.open(id, props?)`, `overlay.close(id, value?)`, `overlay.closeAll()`, `overlay.patch(id, props)`, `overlay.unmount(id)`, `overlay.isOpen(id)`, `overlay.overlays`.
- There is no slots option on `create`; pass data as props.
- The overlay component must emit a `close` event for awaiting `open()` to resolve. A wrapper component:

```vue
<script setup lang="ts">
defineProps<{ title?: string }>()
const emits = defineEmits<{ close: [value: boolean] }>()
</script>

<template>
  <UModal :title="title" :dismissible="false" :ui="{ footer: 'justify-end' }">
    <template #footer>
      <UButton label="Cancel" color="neutral" variant="outline" @click="emits('close', false)" />
      <UButton label="Confirm" @click="emits('close', true)" />
    </template>
  </UModal>
</template>
```

If `dismissible` is true, forward the header close button too via `:close="{ onClick: () => emits('close', false) }"` so dismissal also resolves the promise.

- Provide/inject caveat: programmatic overlays mount outside the page context (through `UApp`), so values provided in pages are not visible. Inject in the caller and pass them as props.
- SSR/teleport: `portal` defaults true; `portal: false` renders content during SSR. Programmatic-overlay SSR behavior is not explicitly documented; test it.

## Toasts with useToast

`useToast()` gives `add`, `update`, `remove`, `clear`, `promise` (4.13+), and a reactive `toasts` ref.

- `add(partialToast)` returns the toast. Fields: `id`, `title`, `description` (string, VNode, render fn), `icon`, `avatar`, `color` (default `primary`), `orientation` (`vertical` default / `horizontal`), `close` (`true` or Button props, `false` hides), `actions` (Button props + `closeOnClick`), `progress` (`false` hides), `duration` (default 5000; `0` keeps it open), `onClick`, `type` (`foreground` default / `background` for non-user-initiated messages).
- Reusing an existing `id` merges into that toast; `update(id, toast)` reopens it and resets duration unless you pass `duration` again.
- Default max 5 toasts at once; the oldest is dropped. Change it with `<UApp :toaster="{ max }">`.
- `remove(id)` waits about 200 ms for the exit animation; `clear()` empties immediately.
- `toast.promise(promise, { loading, success, error })` shows a loading toast, updates it on settle, closes when success/error is omitted, and returns the original promise.
- Action clicks bubble to the toast `onClick`; call `e.stopPropagation()` in action handlers when needed.
- Use inline `UAlert` for persistent or actionable information; toasts are ephemeral.

```ts
const toast = useToast()

toast.add({
  title: 'Saved',
  description: 'Your changes were stored.',
  icon: 'i-lucide-check',
  color: 'success',
  actions: [{ label: 'Undo', onClick: () => undo() }]
})
```

## defineShortcuts

`defineShortcuts(config, options?)` returns a function that removes the listener. Keys are case-insensitive.

- Syntax: single key (`'a'`, `'?'`, `'1'`), combinations with `_` (`meta_k`, `ctrl_shift_f`), sequences with `-` (`g-d`).
- Modifiers: `meta`/`command` (auto-mapped to Ctrl on non-macOS), `ctrl`, `shift`, `alt`/`option`. Special names: `escape`, `enter`, `arrowleft`/`arrowright`/`arrowup`/`arrowdown`, `tab`, `backspace`, `delete`, and `space` (needs `layoutIndependent` unless combined with `alt`).
- A value is either a handler or `{ handler(e), usingInput }`. `usingInput`: `false` (default, only when no input is focused), `true` (fires even while typing), or a string matching the focused input's `name`.
- Conditional shortcuts: set the value to `false`, `null`, or `undefined` (or pass a ref for a reactive config). There is no `when`/`whenever` predicate in the official API; gate in the handler or via `usingInput`.
- Options: `chainDelay` (default 800 ms) and `layoutIndependent` (match by physical key, default false).
- `extractShortcuts(items)` builds a config from menu items' `kbds` and `onSelect`/`onClick` (recursively); default separator `_`, use `'-'` for sequences.

```ts
const commandOpen = ref(false)

defineShortcuts({
  meta_k: () => { commandOpen.value = !commandOpen.value },
  escape: { usingInput: true, handler: () => { commandOpen.value = false } },
  'g-d': () => navigateTo('/dashboard'),
  enter: { usingInput: 'search', handler: () => search() }
})
```

## Command palette and tour

- `UCommandPalette`: `v-model` selected value (array with `multiple`), `groups` (each group needs an `id`; items with `label`, `icon`, `suffix`, `kbds`, `to`, `onSelect`, `children`), `v-model:search-term`, `fuse` options, and `ignore-filter` + `loading` for server-side search. Typically mounted in a Modal/Drawer with `#content` and opened by a `meta_k` shortcut.
- `useTour(steps, { initialStep?, loop?, scrollIntoView? })` returns `open`, `index`, `current`, `reference`, `total`, `hasNext`, `hasPrev`, `start`, `next`, `prev`, `goTo`, and `finish`. A step's `target` can be an id/CSS selector, Element, virtual element, ref, or null (centered). It renders no popover: bind `<UPopover :open="tour.open.value" :reference="tour.reference.value" :dismissible="false">` and supply the content.

## Pitfalls

- Missing `UApp` is the cause of silent toast, tooltip, and `useOverlay` failures.
- Awaiting `modal.open()` hangs if the overlay component never emits `close`; ensure dismiss/close paths emit it.
- Without `destroyOnClose`, created overlays stay in memory; reuse them or call `unmount`/`closeAll`.
- Pass data to programmatic overlays as props, not via page-level `provide`.
- `defineShortcuts` ignores keystrokes while typing unless `usingInput` is configured.
- `#content` replaces the built-in header and close button; add your own controls.
- For a `UModal` inside `useOverlay`, set `:dismissible="false"` if you want only explicit footer buttons, or forward the header close to the wrapper's `close` event.

## Sources

- [Overlays recipe (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/recipes/overlays)
- [App](https://ui.nuxt.com/docs/components/app)
- [useOverlay](https://ui.nuxt.com/docs/composables/use-overlay)
- [useToast](https://ui.nuxt.com/docs/composables/use-toast)
- [defineShortcuts](https://ui.nuxt.com/docs/composables/define-shortcuts)
- [extractShortcuts](https://ui.nuxt.com/docs/composables/extract-shortcuts)
- [useTour](https://ui.nuxt.com/docs/composables/use-tour)
- [Modal](https://ui.nuxt.com/docs/components/modal) and [Slideover](https://ui.nuxt.com/docs/components/slideover) and [Drawer](https://ui.nuxt.com/docs/components/drawer)
- [CommandPalette](https://ui.nuxt.com/docs/components/command-palette)
- [Tooltip](https://ui.nuxt.com/docs/components/tooltip)
- [Vue installation (isolate, UApp)](https://ui.nuxt.com/docs/getting-started/installation/vue)
