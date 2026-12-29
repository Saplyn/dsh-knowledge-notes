# React effects, performance, and the Compiler

> Last verified: 2026-12-30 · Applies to: React 19.3 (19.3.1), React Compiler 1.0.0, eslint-plugin-react-hooks 7.1.1 · Status: verified
> Sources: [Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects), [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect), [Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects), [Separating Events from Effects](https://react.dev/learn/separating-events-from-effects), [useEffect](https://react.dev/reference/react/useEffect), [useLayoutEffect](https://react.dev/reference/react/useLayoutEffect), [useEffectEvent](https://react.dev/reference/react/useEffectEvent), [StrictMode](https://react.dev/reference/react/StrictMode), [React Compiler](https://react.dev/learn/react-compiler), [Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1), [Compiler installation](https://react.dev/learn/react-compiler/installation), [Directives](https://react.dev/reference/react-compiler/directives), [Performance Tracks](https://react.dev/reference/dev-tools/react-performance-tracks), [Activity](https://react.dev/reference/react/Activity), [ViewTransition](https://react.dev/reference/react/ViewTransition), [React 19.2](https://react.dev/blog/2025/10/01/react-19-2), [React 19.3](https://react.dev/blog/2026/09/09/react-19-3)

Effects are React’s escape hatch for synchronizing a component with something
outside React: a browser API, a third-party widget, a network connection, a
subscription. They are **not** a general “run code when data changes” hook and
not a replacement for derived data or event handlers. Most React performance
problems come from state/Effect structure, not from missing memoization; the
React Compiler now handles ordinary memoization at build time.

## Effects: the rules

- **Use an Effect to synchronize with an external system.** Subscriptions,
  WebSockets, timers, third-party widgets, analytics on mount, DOM measurement.
- **Do not use an Effect for:**
  - values derivable from props/state (`fullName = first + last`), compute during
    render;
  - logic triggered by a user action (POST on click, navigate on submit), handle
    it in the event handler or an Action;
  - chains of state updates that could be one event handler or one reducer;
  - initialising app-wide state, unless it truly is external;
  - fetching data in new code — use a framework loader, Server Component, or a
    data library (TanStack Query/SWR/RTK Query) unless you deliberately accept
    the tradeoffs ([You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)).
- **Dependencies are all reactive values read by the Effect.** Props, state, and
  everything declared in the component body are reactive. Do not suppress
  `exhaustive-deps`; restructure the code instead: move object/function creation
  into the Effect, use an updater, or use `useEffectEvent` for non-reactive
  event logic. The linter verifies dependencies
  ([Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects)).
- **Every Effect that acquires something must release it.** Return a cleanup
  function; React calls cleanup before re-running the Effect and on unmount.
  For a fetch, either abort (`AbortController`) or ignore stale results with a
  local `ignore` flag ([Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects#fetching-data)).
- **Effects do not run during server rendering**, and they run after paint
  (normally). If the Effect measures layout and would flicker, use
  `useLayoutEffect`, which runs after DOM mutation but before paint
  ([useLayoutEffect](https://react.dev/reference/react/useLayoutEffect)).
- **StrictMode double-invokes Effects in development** (setup → cleanup → setup).
  This is intentional. React 19.3 also double-invokes Effects during hydration
  ([React 19.3 changelog](https://react.dev/blog/2026/09/09/react-19-3#changelog)).
  If your Effect cannot survive that, it is not properly cleaned up.
- Effects are not an ordering mechanism for “after state X changes”; if code
  must react to a specific user event, run it in the handler. If it must react
  to a changed reactive value, include that value and accept a re-synchronisation.

### Effect Event: `useEffectEvent` (stable since 19.2)

When an Effect needs to call a function that reads the latest props/state but
should not re-run when those values change, extract an **Effect Event**
([useEffectEvent](https://react.dev/reference/react/useEffectEvent), [Separating Events from Effects](https://react.dev/learn/separating-events-from-effects)):

```tsx
import { useEffect, useEffectEvent } from 'react'

function ChatRoom({ roomId, theme }: { roomId: string; theme: 'light' | 'dark' }) {
  const onConnected = useEffectEvent(() => {
    showNotification(`Connected to ${roomId} (${theme})`)
  })

  useEffect(() => {
    const connection = createConnection(roomId)
    connection.on('connected', onConnected)
    connection.connect()
    return () => connection.disconnect()
  }, [roomId]) // roomId is a dependency; theme is read through the Effect Event

  return <p>Room: {roomId}</p>
}
```

- The returned function always sees the latest committed props/state.
- It is not a dependency, has no stable identity, and may only be called from
  Effects (or other Effect Events) in the same component — the linter enforces
  this. Do not use it to hide real dependencies; only for logic that is
  conceptually an event fired *by* the Effect.
- Effect Events were introduced as stable in React 19.2; upgrade
  `eslint-plugin-react-hooks` with the runtime.

### `useLayoutEffect` and `useInsertionEffect`

- Use `useLayoutEffect` for synchronous DOM measurement/repositioning that must
  happen before paint (tooltips, popovers, scroll restoration, focus management
  after mount). It blocks painting; prefer `useEffect` when measurement can
  wait. It warns during SSR because Effects do not run on the server.
- `useInsertionEffect` is for CSS-in-JS library authors injecting styles before
  layout Effects; application code should not use it.

## Data fetching

Fetching in a `useEffect` is the last resort; it has real costs: no data on the
server, network waterfalls, no caching/deduplication, and race conditions
([Synchronizing with Effects: fetching data](https://react.dev/learn/synchronizing-with-effects#fetching-data)).

Prefer, in order:

1. **Server Components / RSC**: `await` data in a Server Component (see
   react-server-components.md).
2. **Framework loaders**: React Router 8 `loader` (data/framework mode) or
   Next.js server data; route-level prefetching avoids waterfalls.
3. **Client data cache**: TanStack Query 5.109.0, SWR 2.5.1, RTK Query. They
   provide caching, deduplication, background refresh, and cancellation.
4. **A custom Hook around `fetch`** when the app is small and the tradeoffs are
   understood. A correct Effect fetch ignores stale responses and aborts on
   cleanup; it still does not deduplicate or cache across components.

Suspense integration: a data library or framework can expose a stable Promise
and call `use(promise)`; do not create a Promise inside render on every render
([use](https://react.dev/reference/react/use)). See
react-forms-and-async.md for the `use` rules and
Error Boundaries.

## Derived state and memoization

- **Compute derived values during render**; do not mirror them into state.
  `filtered = items.filter(...)` is cheap and always consistent. See
  react-state-and-hooks.md.
- **`useMemo` is a performance hint, not a semantic guarantee.** React may
  discard the cache (for example when a component suspends during initial
  mount, or after Fast Refresh). Only use it when a calculation is demonstrably
  expensive or when stable identity is required for an Effect dependency or a
  memoized child ([useMemo](https://react.dev/reference/react/useMemo)).
- **`useCallback`** stabilizes a function’s identity for the same reasons.
  A common pattern is passing `onClick={() => handleClick(item)}` to a memoized
  child; the inline arrow defeats `memo` unless `handleClick` and the child’s
  props are stable. React Compiler fixes this automatically.
- **`React.memo`** skips re-rendering when props are shallow-equal (`Object.is`
  per key). It helps when a parent re-renders often and the child is expensive;
  it does not stop context updates or internal state updates. Use it sparingly
  and measure.
- Typical performance order: move state down; lift content up via `children`;
  avoid unnecessary state/Effects; then memoize; then consider a virtualizer or
  worker. React docs warn against optimizing prematurely
  ([Render and Commit](https://react.dev/learn/render-and-commit#optimizing-performance)).
- Large lists: use stable IDs and keys; virtualise (TanStack Virtual, etc.) when
  the DOM size is the bottleneck. Avoid recreating component definitions inside
  render (compiler rule `static-components`).

## React Compiler 1.0

React Compiler is a **build-time** optimizing compiler. It analyzes components
and Hooks that follow the Rules of React and automatically inserts memoization
equivalent to (often better than) hand-written `memo`/`useMemo`/`useCallback`
([Introduction](https://react.dev/learn/react-compiler/introduction)). It is
stable (1.0.0, 2025-10-07), production-tested at Meta, and **optional**.

What it does:

- Skips cascading re-renders of subtrees when a parent’s state changes and the
  child’s inputs did not.
- Memoizes expensive calculations inside components/Hooks, including after
  early returns (which `useMemo` cannot do).
- Adds validation passes encoding the Rules of React; violations are surfaced
  by `eslint-plugin-react-hooks` and the Compiler skips the affected component.

What it does not do:

- It does not memoize arbitrary helper functions outside components/Hooks; if a
  truly expensive pure function is shared across components, memoize it at the
  data layer or outside React.
- It does not make impure code safe. Mutation, side effects in render, and
  breaking Hook rules remain bugs and are exactly what the Compiler’s lint
  rules catch.
- It is not a runtime; production output uses React 19’s built-in compiler
  runtime. React 17/18 targets need `react-compiler-runtime`.

### Installing it

- **Vite:** `npm create vite@latest my-app -- --template react-compiler-ts`, or
  add the Compiler to an existing Vite app. React’s installation guide documents
  `@rolldown/plugin-babel` + `reactCompilerPreset()` from
  `@vitejs/plugin-react` ([Installation](https://react.dev/learn/react-compiler/installation)):

  ```ts
  // vite.config.ts
  import babel from '@rolldown/plugin-babel'
  import react, { reactCompilerPreset } from '@vitejs/plugin-react'
  import { defineConfig } from 'vite'

  export default defineConfig({
    plugins: [react(), babel({ presets: [reactCompilerPreset()] })],
  })
  ```

  `@vitejs/plugin-react` 6.4.0 also exposes an **experimental** Rust Compiler
  path: `react({ compiler: true })` with `oxc-transform-react` installed. The
  Babel path is the documented stable route at verification; treat the Rust
  path as experimental.
- **Next.js 16.5:** install `babel-plugin-react-compiler` and set
  `reactCompiler: true` in `next.config.ts`; Next.js uses a custom SWC
  optimization to limit Babel work. Compiler support is stable since Next.js 16
  but not enabled by default
  ([Next.js docs](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler)).
- **React Router:** add `vite-plugin-babel` with `babel-plugin-react-compiler`
  as in React’s installation guide.
- **Incremental adoption:** directory-scoped Babel overrides, annotation mode
  (`compilationMode: 'annotation'` + `"use memo"`), or runtime `gating`; use
  `"use no memo"` to opt a single component out while debugging
  ([Incremental Adoption](https://react.dev/learn/react-compiler/incremental-adoption)).
  Keep directives rare and document why.
- **ESLint:** install `eslint-plugin-react-hooks@latest`; the flat `recommended`
  preset includes compiler diagnostics in 7.1.1. These rules are useful even if
  you have not enabled the Compiler.

### Should you use it?

React’s guidance: new apps should start with the Compiler; existing apps should
adopt it incrementally, keep existing memoization until tested, and fix Rules of
React violations at their own pace. A Compiler diagnostic means “this component
was skipped”, not “the app is broken”. Verify with React DevTools: optimized
components show a **Memo ✨** badge. `useMemo`/`useCallback` remain available as
escape hatches, especially when a stable value is an Effect dependency or a
third-party memoized input.

## `<Activity>` (stable since 19.2)

`<Activity mode="visible" | "hidden">` hides a subtree without unmounting it
([Activity](https://react.dev/reference/react/Activity)):

```tsx
<Activity mode={isShowingSidebar ? 'visible' : 'hidden'}>
  <Sidebar />
</Activity>
```

- Hidden content is kept in the tree, visually hidden (`display: none`), and
  renders at lower priority; Effects are **destroyed** while hidden and
  re-created when visible. State and DOM are restored.
- Use it to pre-render likely-next UI, keep form state across back/forward
  navigation, or pause expensive hidden tabs. It is not a replacement for
  conditional rendering when you want to discard state and free memory.
- An Activity inside a `<ViewTransition>` activates enter/exit animations when
  toggled by a Transition.
- Hidden text-only components render nothing (no DOM element to hide), and
  hidden content still runs render logic; it is not free.

## `<ViewTransition>` (stable since 19.3)

`<ViewTransition>` wires React updates to the browser View Transition API
([ViewTransition](https://react.dev/reference/react/ViewTransition), [React 19.3](https://react.dev/blog/2026/09/09/react-19-3)):

```tsx
import { ViewTransition, startTransition, useState } from 'react'

function CardSwitcher() {
  const [show, setShow] = useState(false)
  return (
    <>
      <button onClick={() => startTransition(() => setShow((s) => !s))}>
        Toggle
      </button>
      {show ? (
        <ViewTransition default="none" enter="fade-in" exit="fade-out">
          <article>Animated card</article>
        </ViewTransition>
      ) : null}
    </>
  )
}
```

- **Only Transition-driven updates animate:** state updates inside
  `startTransition`, a Suspense reveal, or `useDeferredValue`. Urgent updates
  (typing, immediate clicks) do not trigger animations.
- Kinds: `enter`, `exit`, `update`, `share` (shared element via `name`).
  Customize with View Transition Classes (`enter="slide-in"`, styled via
  `::view-transition-new(.slide-in)`) or event props (`onEnter`, `onExit`,
  `onUpdate`, `onShare`) using the Web Animations API.
- `default="none"` turns off all triggers unless explicitly listed; useful to
  avoid animating cached content or fallbacks.
- Only works in the DOM (not React Native). Always respect
  `prefers-reduced-motion`; React does not disable animations for you.
- Use `addTransitionType()` to distinguish causes (e.g., next/previous slide)
  and select classes by type.
- Do not coordinate `document.startViewTransition` yourself; React manages the
  transition and will interrupt a competing one.

## Measuring performance

- **React DevTools** Components and Profiler panels: inspect props/state,
  highlight re-renders, and see why a component rendered
  ([React Developer Tools](https://react.dev/learn/react-developer-tools)).
- **React Performance Tracks (19.2)** add Scheduler, Components, and Server
  tracks to Chrome DevTools Performance profiles. They show update priority
  (blocking, transition, suspense, idle), render/commit phases, and which
  components rendered. Tracks are development-only by default; production needs
  a profiling build (`react-dom/profiling`), and Server tracks are dev-only
  ([Performance Tracks](https://react.dev/reference/dev-tools/react-performance-tracks)).
- **React Compiler diagnostics** and `eslint-plugin-react-hooks` rule violations
  are the fastest signal that a component was not optimized.
- Measure before optimizing: look for actual slow interactions, large renders,
  layout thrash, or Suspense waterfalls. Do not add `memo`/`useMemo` everywhere
  by reflex.

## Vue/Nuxt comparison

- Vue’s `watch`/`watchEffect` trigger on tracked reads. React Effects trigger on
  dependency-array changes after commit; they are for external synchronization.
  If you find yourself writing “when X changes, set Y”, derive Y during render or
  restructure the event.
- Vue’s `computed` caches automatically; in React, compute during render and let
  the Compiler (or `useMemo` where needed) memoize. There is no dependency
  tracking to be “lost”.
- `onMounted`/`onUnmounted` map to Effect setup/cleanup, but every dependency
  change also re-runs the Effect; there is no “updated” hook, deliberately.
- `watch(..., { immediate: true })` has no direct analog; use initial state or an
  Effect that synchronizes on mount.
- `<KeepAlive>` maps to `<Activity>`; Vue’s `<Transition>` maps to CSS
  transitions, or `<ViewTransition>` for React-managed enter/exit/shared
  animations.
- Vue’s `v-memo` and manual memoization map to the React Compiler; React’s
  `memo` is a component-level optimization, not a directive.

## Sources

- [Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects)
- [Separating Events from Effects](https://react.dev/learn/separating-events-from-effects)
- [useEffect](https://react.dev/reference/react/useEffect), [useLayoutEffect](https://react.dev/reference/react/useLayoutEffect), [useEffectEvent](https://react.dev/reference/react/useEffectEvent), [useMemo](https://react.dev/reference/react/useMemo), [useCallback](https://react.dev/reference/react/useCallback)
- [StrictMode](https://react.dev/reference/react/StrictMode)
- [React Compiler introduction](https://react.dev/learn/react-compiler/introduction), [installation](https://react.dev/learn/react-compiler/installation), [incremental adoption](https://react.dev/learn/react-compiler/incremental-adoption), [directives](https://react.dev/reference/react-compiler/directives), [target](https://react.dev/reference/react-compiler/target)
- [React Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1)
- [React Performance Tracks](https://react.dev/reference/dev-tools/react-performance-tracks)
- [React Developer Tools](https://react.dev/learn/react-developer-tools)
- [Activity](https://react.dev/reference/react/Activity), [ViewTransition](https://react.dev/reference/react/ViewTransition)
- [React 19.2](https://react.dev/blog/2025/10/01/react-19-2), [React 19.3](https://react.dev/blog/2026/09/09/react-19-3)
- [Next.js React Compiler config](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler)
- [eslint-plugin-react-hooks](https://react.dev/reference/eslint-plugin-react-hooks)
