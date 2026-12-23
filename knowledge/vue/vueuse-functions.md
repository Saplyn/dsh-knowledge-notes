# VueUse common functions and pitfalls

> Last verified: 2026-12-23 · Applies to: VueUse 15.1.0 (@vueuse/core, @vueuse/nuxt), Vue 3.5+, Node 22+ · Status: verified
> Sources: [useStorage](https://vueuse.org/core/useStorage/), [useFetch](https://vueuse.org/core/useFetch/), [useWebSocket](https://vueuse.org/core/useWebSocket/), [useEventListener](https://vueuse.org/core/useEventListener/), [useMediaQuery](https://vueuse.org/core/useMediaQuery/), [useBreakpoints](https://vueuse.org/core/useBreakpoints/), [useDark](https://vueuse.org/core/useDark/), [useColorMode](https://vueuse.org/core/useColorMode/), [useClipboard](https://vueuse.org/core/useClipboard/), [useElementSize](https://vueuse.org/core/useElementSize/), [useIntersectionObserver](https://vueuse.org/core/useIntersectionObserver/), [useDebounceFn](https://vueuse.org/shared/useDebounceFn/), [watchDebounced](https://vueuse.org/shared/watchDebounced/), [useFetch source](https://github.com/vueuse/vueuse/blob/main/packages/core/useFetch/index.ts)

Practical catalogue of the VueUse functions most often reached for and the
traps around them. Package setup, reactive arguments, cleanup, event filters
and general SSR/Nuxt behavior are in [VueUse](vueuse.md).

## State and persistence

### useStorage, useLocalStorage and useSessionStorage

These expose Web Storage as a reactive ref. `useStorage` defaults to
`localStorage`; `useLocalStorage` and `useSessionStorage` are convenience
wrappers.

```ts
import { useLocalStorage } from '@vueuse/core'

const prefs = useLocalStorage('prefs', { theme: 'auto', pageSize: 20 })
```

- A stored value replaces the default; new default fields are not backfilled.
  Enable `mergeDefaults: true` for a shallow merge, or pass a merge function
  (for example a deep merge) to fill nested new defaults.
- Serialization is inferred from the default's type. When the default is
  `null`, pass a serializer explicitly with `StorageSerializers`, for example
  `StorageSerializers.object` or `StorageSerializers.map`.
- Relevant options include `deep` (default `true`), `listenToStorageChanges`
  (default `true`, syncs across tabs through storage events), `writeDefaults`
  (default `true`), `shallow` (default `false`), `initOnMounted` (default
  `false`), `onError`, and `flush`.
- The storage key can be a ref or getter; changing the key reads from the new
  location:

  ```ts
  const userId = ref('user-1')
  const userData = useStorage(() => `user-data-${userId.value}`, { name: '' })
  ```

- In Nuxt, VueUse's `useStorage` is **not** auto-imported because Nitro has its
  own `useStorage`; import it explicitly.
- Do not store secrets or credentials in Web Storage. Any script on the origin
  can read it.

`useRefHistory` and `useManualRefHistory` provide undo/redo history for refs;
they are separate from persistence.

## Theme, viewport and media

### useDark

```ts
import { useDark, useToggle } from '@vueuse/core'

const isDark = useDark()
const toggleDark = useToggle(isDark)
```

`useDark` combines `usePreferredDark` and storage. If no stored preference
exists, it follows the system preference; changing `isDark` updates storage
(default key `vueuse-color-scheme`). By default it applies the `dark` class to
the `html` element, which matches Tailwind's class-based dark mode. It only
manages DOM attributes and persistence, not CSS or theme styles. Customize with
`selector`, `attribute`, `valueDark`, `valueLight`, or `onChanged`.

### useColorMode

Use `useColorMode` when the theme needs more than a boolean, such as
`auto`/`light`/`dark` or custom modes:

```ts
const mode = useColorMode() // 'dark' | 'light'
mode.value = 'auto'
```

By default the ref reports the resolved mode; enable `emitAuto` to expose
`auto`. `attribute` and `modes` configure the DOM output and custom mode names.
`usePreferredDark` exposes only the reactive system preference.

### useMediaQuery and useBreakpoints

```ts
const isLarge = useMediaQuery('(min-width: 1024px)')
```

With SSR, pass the width the server should assume so the server and pre-hydration
client render the same result:

```ts
const isLarge = useMediaQuery('(min-width: 1024px)', { ssrWidth: 768 })
```

`useBreakpoints` offers comparison methods (`greaterOrEqual`, `greater`,
`smallerOrEqual`, `smaller`, `between`, `active`, `current`) and shortcut refs.
It defaults to a mobile-first `min-width` strategy and accepts `max-width`.
Presets such as `breakpointsTailwind` are deliberately not auto-imported:

```ts
import { breakpointsTailwind, useBreakpoints } from '@vueuse/core'

const breakpoints = useBreakpoints(breakpointsTailwind)
const lg = breakpoints.greaterOrEqual('lg')
```

It also accepts `ssrWidth`; see [VueUse](vueuse.md) for the app-wide
`provideSSRWidth`.

## DOM, events and observers

### useEventListener

```ts
useEventListener('resize', () => {})
```

With no target, it listens on `window`. The target can be a ref, an array of
targets, and the event argument can be an array. It returns a cleanup function
and also cleans up on scope disposal.

During SSR, do not evaluate `document` in setup:
`useEventListener(document, ...)` throws because `document` does not exist in
Node. Move the call into `onMounted`, or use a client-only target.

### Element measurements and visibility

```ts
const el = useTemplateRef('el')
const { width, height } = useElementSize(el)
```

`useElementSize` wraps `ResizeObserver`; `useElementBounding` also exposes
position and viewport-edge values. Both follow the automatic cleanup rules.

`useIntersectionObserver` reports entries and returns controls:

```ts
const visible = shallowRef(false)

const { stop, pause, resume, isActive, isSupported } = useIntersectionObserver(
  target,
  ([entry]) => {
    if (entry?.isIntersecting) {
      visible.value = true
      stop() // stop after the first hit
    }
  },
)
```

Use a `shallowRef` for the visibility flag; the observer is disconnected
automatically on scope disposal. Call `stop()` only when observing should end
early.

### useClipboard

```ts
const source = ref('Hello')
const { text, copy, copied, isSupported } = useClipboard({ source })
```

`copy()` writes the supplied text or the `source` value. `copied` resets after
1.5 seconds by default. Clipboard access is permission-gated; check
`isSupported` and handle a rejected `copy()`. `legacy: true` falls back to
`document.execCommand` where the Clipboard API is unavailable.

## Network

### useFetch (VueUse, not Nuxt's)

In Nuxt, VueUse's `useFetch` is not auto-imported because Nuxt ships its own
`useFetch`; import the VueUse one explicitly when you want it.

```ts
const { data, error, isFetching, abort, canAbort } = useFetch(url, {
  refetch: true,
})
```

- `immediate` defaults to `true`; `refetch` defaults to `false`. A reactive URL
  triggers a new request only when `refetch` is enabled. This is a common
  surprise when the URL changes but the request does not repeat.
- The returned shell is thenable; awaiting it requires a `<Suspense>` boundary
  around a component that uses it.
- `abort()` aborts the current request when `canAbort` is true; `timeout`
  auto-aborts after a number of milliseconds.
- `beforeFetch` can modify the URL or options and call `cancel()`;
  `afterFetch` and `onFetchError` transform the result or error.
- `createFetch` preconfigures a base URL, headers and fetch options for an API.
  Its `combination` option chooses whether per-call hooks overwrite or chain
  with the preconfigured hooks.
- It is a reactive Fetch wrapper with abort and interceptors, not a caching
  server-state layer. Add a dedicated data layer if caching, deduplication or
  mutations are required.

### useWebSocket and useEventSource

`useWebSocket` returns `status`, `data`, `send`, `open`, `close` and `ws`.
Connections start immediately and close automatically on scope disposal or
`beforeunload`; `autoReconnect` is disabled by default. Explicit `close()` does
not trigger auto reconnect.

```ts
const { status, data, send, close } = useWebSocket('ws://localhost:8080', {
  autoReconnect: {
    retries: 3,
    delay: retries => Math.min(1000 * 2 ** (retries - 1), 30000),
  },
  heartbeat: true,
})
```

`send` buffers data while the socket is not connected. `heartbeat` can be a
boolean or an object controlling the message, scheduler and pong timeout.
`useEventSource` is the Server-Sent Events counterpart; v15 changed its
`message` event handling.

## Timers, debouncing and watching

### Timers and clocks

`useIntervalFn`, `useTimeoutFn` and `useRafFn` wrap timer and frame loops and
return controls such as `pause`, `resume`, `isActive`, `start` or `stop`. They
are disposed with the owning scope. `useNow` and `useCountdown` expose reactive
time values; with `controls: true` they return `{ now, pause, resume }` or the
countdown equivalents. Time-sensitive composables accept the `scheduler`
option described in [VueUse](vueuse.md).

### Function versus ref versus watcher

- Wrap event handlers with `useDebounceFn` or `useThrottleFn`.
- Use `refDebounced` / `refThrottled` to delay updates to a ref.
- Watch a source with `watchDebounced` / `watchThrottled` to delay the watch
  callback itself.

`useDebounceFn` returns a promise, offers `cancel()`, `flush()` and an
`isPending` ref; `maxWait` forces a call under repeated input and
`rejectOnCancel` controls whether superseded calls reject. `useThrottleFn`'s
`trailing` option defaults to `true` since v15.

```ts
watchDebounced(source, () => { /* ... */ }, {
  debounce: 500,
  maxWait: 1000,
})
```

`watchDebounced` accepts a reactive `debounce` delay and the usual watch
options. `watchThrottled`, `whenever`, `watchOnce`, `watchArray` and
`watchIgnorable` cover the other common cases. `watchPausable` is deprecated by
its docs; Vue 3.5's `watch` already returns `{ stop, pause, resume }`.
