# React state, Hooks, and shared state

> Last verified: 2026-12-30 · Applies to: React 19.3 (19.3.1) · Status: verified
> Sources: [State as a Snapshot](https://react.dev/learn/state-as-a-snapshot), [Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates), [Updating Objects in State](https://react.dev/learn/updating-objects-in-state), [Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state), [Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure), [Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state), [Extracting State Logic into a Reducer](https://react.dev/learn/extracting-state-logic-into-a-reducer), [Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context), [Scaling Up with Reducer and Context](https://react.dev/learn/scaling-up-with-reducer-and-context), [Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks), [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks), [useState](https://react.dev/reference/react/useState), [useReducer](https://react.dev/reference/react/useReducer), [useContext](https://react.dev/reference/react/useContext), [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore), [useRef](https://react.dev/reference/react/useRef), [useId](https://react.dev/reference/react/useId), [StrictMode](https://react.dev/reference/react/StrictMode)

React state is a snapshot stored inside React, not a mutable variable owned by
the component. That one difference explains batching, immutable updates, why
`setX` does not change `x` in the current handler, and why Vue’s `ref`/`reactive`
intuitions do not transfer directly.

## State as a snapshot

- A render captures fixed values for props and state. Event handlers close over
  the values from the render in which they were created.
- Calling a setter schedules the *next* render; the current handler keeps seeing
  the old value. To compute from the latest pending state, use an updater:
  `setCount(c => c + 1)` ([State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)).
- React batches updates made during one event/handler and renders once after the
  handler finishes. Three `setNumber(number + 1)` calls therefore increment once;
  three `setNumber(n => n + 1)` calls increment three times
  ([Queueing State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)).
- If the next value is `Object.is`-equal to the current one, React may skip the
  re-render and its children.
- State is tied to a **position in the render tree** (component type + key +
  position), not to a variable name. Conditionally rendering a different
  component in the same slot resets that slot’s state; changing a `key` resets
  state too ([Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)).
- Use a `key` when you *want* a reset (e.g., a form per record:
  `<ProfileForm key={userId} />`); use stable IDs in lists.

Keep state minimal ([Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)):

- Do not store values that can be derived from props/state. Compute them during
  render.
- Do not store the same data in two places (e.g., a list and a “selected item”
  copy). Store the ID, derive the object.
- Avoid contradictory flags (`isLoading` + `isError` + `data`); model a single
  status union or derive flags.
- Avoid deeply nested objects; flatten or normalise by ID when updates become
  painful (Immer can also make nested updates concise, but it is optional).
- Group state that always changes together; separate state that changes
  independently.

## Updating objects and arrays

Props and state are immutable. Create new containers and reuse unchanged parts
(structural sharing) ([Updating Objects](https://react.dev/learn/updating-objects-in-state), [Updating Arrays](https://react.dev/learn/updating-arrays-in-state)):

```tsx
type Todo = { id: string; title: string; done: boolean; tags: string[] }
const [todos, setTodos] = useState<Todo[]>([])

// add
setTodos((prev) => [...prev, { id: crypto.randomUUID(), title, done: false, tags: [] }])

// update one item (copy item, copy list)
setTodos((prev) =>
  prev.map((todo) => (todo.id === id ? { ...todo, done: !todo.done } : todo)),
)

// remove
setTodos((prev) => prev.filter((todo) => todo.id !== id))

// update a nested array
setTodos((prev) =>
  prev.map((todo) =>
    todo.id === id ? { ...todo, tags: [...todo.tags, tag] } : todo,
  ),
)
```

- Never `push`/`splice`/assign into state; a mutated object keeps the same
  identity, so React sees no change and the UI goes stale.
- For deeply nested data, prefer normalising; if you keep the shape, use Immer
  (`useImmer`) or a reducer so the update logic lives in one place
  ([Immer example](https://react.dev/learn/updating-objects-in-state#write-concise-update-logic-with-immer)).
- `structuredClone` copies a whole object; spread/map copies only what changes.
  Do not clone class instances or functions blindly.
- Setter functions are stable; they can be omitted from Effect dependencies.
- In StrictMode, initializers, updaters, and reducers run twice in development
  to expose impurity. They must be pure.

## Reducers and complex transitions

Use `useReducer` when the next state depends on the previous state in several
ways, when events have names, or when you want to test state logic without
rendering. The reducer is a pure `(state, action) => state` function
([Extracting State Logic into a Reducer](https://react.dev/learn/extracting-state-logic-into-a-reducer)):

```tsx
type TodoAction =
  | { type: 'add'; id: string; title: string }
  | { type: 'toggle'; id: string }
  | { type: 'remove'; id: string }

function todosReducer(todos: Todo[], action: TodoAction): Todo[] {
  switch (action.type) {
    case 'add':
      return [...todos, { id: action.id, title: action.title, done: false, tags: [] }]
    case 'toggle':
      return todos.map((todo) =>
        todo.id === action.id ? { ...todo, done: !todo.done } : todo,
      )
    case 'remove':
      return todos.filter((todo) => todo.id !== action.id)
    default: {
      const exhaustive: never = action // compile-time exhaustiveness check
      return exhaustive
    }
  }
}

const [todos, dispatch] = useReducer(todosReducer, [])
```

- `dispatch` is stable; `useReducer` accepts an optional lazy initializer as the
  third argument.
- A reducer models state transitions like an enum + `match`; the `never` check
  makes a missing action a TypeScript error.
- Do not put side effects (fetching, timers) in the reducer. Reducers are run
  during render and may be called twice in StrictMode.
- For “reducer + context” apps, split state and dispatch into two contexts so
  components that only dispatch do not re-render on state changes
  ([Scaling Up with Reducer and Context](https://react.dev/learn/scaling-up-with-reducer-and-context)).

## Context: sharing values without prop drilling

`createContext` + a provider makes a value available to descendants
([Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)):

```tsx
import { createContext, useContext } from 'react'
import type { ReactNode } from 'react'

type Theme = 'light' | 'dark'
const ThemeContext = createContext<Theme>('light')

export function ThemeProvider({
  theme,
  children,
}: {
  theme: Theme
  children: ReactNode
}) {
  return <ThemeContext value={theme}>{children}</ThemeContext>
}

export function useTheme() {
  return useContext(ThemeContext)
}
```

- React 19 lets you render `<ThemeContext value={...}>` directly;
  `<ThemeContext.Provider>` still works ([React 19: Context as a provider](https://react.dev/blog/2024/12/05/react-19#context-as-a-provider)).
- `useContext` is unconditional; `use(ThemeContext)` from `react` is the
  conditional/loop-friendly form ([use](https://react.dev/reference/react/use)).
  Reading context in Server Components is not supported; see the RSC note.
- **All consumers re-render when the context value changes** (`Object.is`
  comparison). Non-consumers are unaffected unless their parent re-renders and
  their elements are recreated. Keep the value stable: pass primitives, or
  memoize objects/functions (for example with `useMemo`/`useCallback`, or let
  React Compiler do it). When React Compiler is enabled it can memoize provider
  values, but explicit memoization is still reasonable for Effect dependencies. See
  [useContext: optimizing re-renders](https://react.dev/reference/react/useContext#optimizing-re-renders-when-passing-objects-and-functions).
- Split contexts by change frequency: `ThemeContext` (rare) and
  `AuthContext` (occasional) are better than one `AppContext` object that
  changes whenever anything does.
- **Pass `children` through providers.** A provider that re-renders because its
  parent re-rendered will not re-render children whose element identity did not
  change. Move providers above the components that do not need the value.
- Context is dependency injection, not a store: there is no selector, no
  subscription, and no way to update only one slice. It is a good fit for
  theme, locale, authenticated user, feature flags, and a dispatch function.
  Rapidly changing state (typing, pointer position, drag, live counters) belongs
  in local state or an external store.
- Avoid provider pyramids by composing providers in one module
  (`<AuthProvider><ThemeProvider>...</ThemeProvider></AuthProvider>`) and
  exporting a single `AppProviders`.

## External stores and server state

For state that lives outside React, subscribe through
`useSyncExternalStore` ([useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)):

```tsx
function subscribeToOnlineStatus(onChange: () => void) {
  window.addEventListener('online', onChange)
  window.addEventListener('offline', onChange)
  return () => {
    window.removeEventListener('online', onChange)
    window.removeEventListener('offline', onChange)
  }
}

const getSnapshot = () => navigator.onLine
const getServerSnapshot = () => true

export function useOnlineStatus() {
  return useSyncExternalStore(subscribeToOnlineStatus, getSnapshot, getServerSnapshot)
}
```

- `getSnapshot` must return a cached, immutable value while the store is
  unchanged; returning a fresh object each call causes infinite re-renders.
- `getServerSnapshot` is required for SSR/hydration; it must match the first
  client snapshot.
- Store mutations during a Transition force React to redo that update as
  blocking, so all components see the same store version.
- Do not suspend on a store value returned by `useSyncExternalStore`; store
  mutations cannot be marked as Transitions.

Common choices (ecosystem, not official prescriptions):

| Need | Options (verified versions) | Notes |
|---|---|---|
| Small global client state, selectors | Zustand 5.1.1, Jotai 3.1.1 | Minimal APIs; components subscribe to slices |
| Structured app state, DevTools, events | Redux Toolkit 2.17.0 | Reducer/action model; React bindings and RTK Query for server data |
| Server cache, background refetching | TanStack Query 5.109.0, SWR 2.5.1, RTK Query | Server state is a cache with staleness; keep it out of client-state stores |
| Server data in an RSC framework | Server Components + framework cache | Do not duplicate into a client store unless the UI needs it |

- **Server state is not client state.** Use a query cache (TanStack Query/SWR),
  framework loaders, or RSC instead of copying fetched rows into Zustand/Redux.
- For a Vue/Nuxt comparison: Pinia `useStore()` maps conceptually to a Zustand
  store or Redux slice; Nuxt’s `useFetch`/`useAsyncData` map to RSC, route
  loaders, or TanStack Query. There is no `defineStore`-with-getters equivalent
  in React; selectors and derived values fill that role.
- Do not add a global store for state used by one component or one small
  subtree. Lift it to the nearest common parent first.

## Refs: values that do not trigger renders

`useRef` returns a stable object with a mutable `.current`
([useRef](https://react.dev/reference/react/useRef)):

```tsx
const inputRef = useRef<HTMLInputElement>(null)
const timerRef = useRef<number | undefined>(undefined)

useEffect(() => {
  timerRef.current = window.setTimeout(() => setStatus('idle'), 1000)
  return () => window.clearTimeout(timerRef.current)
}, [])
```

- Refs persist for the component’s lifetime, but changing `.current` does **not**
  re-render. Never use a ref as hidden state that the UI reads during render.
- Do not read or write `ref.current` during render, except for lazy
  initialization; the Compiler’s `refs` lint rule enforces this.
- Use refs for DOM nodes, timer/connection IDs, previous-value tracking, and
  imperative library instances.
- **DOM refs:** pass the ref to the element; in React 19 `ref` is an ordinary
  prop for function components, so no `forwardRef`
  ([Manipulating the DOM with Refs](https://react.dev/learn/manipulating-the-dom-with-refs)).
  To expose a custom imperative API, use `useImperativeHandle`
  ([useImperativeHandle](https://react.dev/reference/react/useImperativeHandle)):
  `function FancyInput({ ref, label }: { ref?: Ref<FocusHandle>; label: string })`.
- Ref callbacks may return a cleanup function; returning anything else is a
  TypeScript error in React 19 because it is interpreted as cleanup. Use a block
  body (`ref={(node) => { ... }}`) when you need a statement body.
- Refs are the React equivalent of an escape hatch, not the default place for
  data flow. If a value affects rendering, it is state or props.
- `useId` generates a stable, SSR-safe ID for accessibility attributes
  (`aria-labelledby`, `htmlFor`). Do not use it for list keys or cache keys; it
  cannot be used in async Server Components
  ([useId](https://react.dev/reference/react/useId)).

## Rules of Hooks

Hooks are how function components get state, Effects, context, and other React
features. They are positional: React matches Hook calls by order across renders.

- Call Hooks **only at the top level** of a function component or custom Hook,
  before any early return. Never in conditions, loops, nested functions, event
  handlers, `try/catch/finally`, or class components
  ([Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)).
- Call them only from React functions (components or `use*` custom Hooks).
- Custom Hooks must start with `use` followed by a capital letter; the linter
  enforces the naming and call rules.
- `use` is the exception: it is not a Hook, can be called conditionally, and is
  used for Promises and context. It still must be called inside a component or
  Hook, and a Promise passed to `use` cannot be wrapped in `try/catch` (use an
  Error Boundary). See react-forms-and-async.md.
- `eslint-plugin-react-hooks` 7.1.1 is required infrastructure: use the flat
  `recommended` preset. It includes `rules-of-hooks`, `exhaustive-deps`, and
  compiler-powered checks for purity, immutability, refs, and setState during
  render/Effects ([eslint-plugin-react-hooks](https://react.dev/reference/eslint-plugin-react-hooks)).
  The rules also matter for React Compiler: violating them makes the Compiler
  skip optimization and can cause real bugs.

The Vue comparison: Vue’s `setup()` runs once per component instance and tracks
reactive reads; React calls the component function on every render, so the
“setup” body re-executes. That is why Hooks must be unconditional and why
closures capture the snapshot from the render that created them.

## Custom Hooks

A custom Hook is a function starting with `use` that calls other Hooks. It is
the primary way to share stateful logic ([Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)):

```tsx
export function useOnlineStatus() {
  return useSyncExternalStore(
    subscribeToOnlineStatus,
    () => navigator.onLine,
    () => true,
  )
}

export function useDebouncedValue<T>(value: T, delayMs = 300): T {
  const [debounced, setDebounced] = useState(value)
  useEffect(() => {
    const id = window.setTimeout(() => setDebounced(value), delayMs)
    return () => window.clearTimeout(id)
  }, [value, delayMs])
  return debounced
}
```

- Extract a Hook when logic is reused **and** involves React state/Effects; do
  not wrap stateless helpers in `use`-prefixed names.
- A custom Hook returns plain values/functions; there is no `this`, no
  `defineExpose`, and no automatic attribute merging. If it returns an object
  used in Effect dependencies, keep identity stable (or destructure the
  individual values).
- Custom Hooks are a composition mechanism, not a type system: two components
  calling the same Hook get independent state.
- Share *behavior* with Hooks; share *rendering* with components/children.
- Test custom Hooks through a component or `renderHook` from RTL; test the
  behavior, not the Hook internals.

## TypeScript patterns

- `useState<T>(initial)` when `T` is not inferable from the initial value
  (`useState<Item[]>([])`); the setter accepts `T | ((prev: T) => T)`.
- `useReducer(reducer, initialState)` infers state and action types from the
  reducer; annotate the action union explicitly.
- `createContext<T>(defaultValue)` needs a sensible default or `T | null` with a
  `useX` wrapper that throws when the provider is missing. Prefer the wrapper
  for app contexts.
- `useRef<HTMLInputElement>(null)` (argument required since React 19);
  `useRef<number | undefined>(undefined)` for mutable non-null values.
- `useRef` types: `RefObject<T>` is mutable in React 19; `MutableRefObject` is
  deprecated ([Upgrade Guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide#useref-requires-an-argument)).
- `useSyncExternalStore` needs both `getSnapshot` and `getServerSnapshot` for
  SSR; type the snapshot so it is not recreated on every call.
- For component props, use `ComponentProps<'button'>` to extend intrinsic props
  and `ReactNode` for children. Avoid `any`; use `unknown` plus validation at
  network boundaries.

## Coming from Vue

| Vue 3 | React 19 equivalent | Key difference |
|---|---|---|
| `ref()` / `reactive()` | `useState` / `useReducer` | React state is replaced, not proxied; no automatic deep tracking |
| `computed()` | Compute during render; `useMemo` when profiling says so | Derived values are not state |
| `watch` / `watchEffect` | `useEffect` (dependencies) or `useEffectEvent` for non-reactive event logic | Effects synchronize with external systems, not with “data changes” in general |
| `onMounted` / `onUnmounted` | `useEffect` body / cleanup | Setup and cleanup are paired per synchronization |
| `nextTick` | `flushSync` only as a last resort; usually restructure | Avoid synchronously forcing DOM updates |
| template ref / `useTemplateRef` | `useRef` + `ref` prop | No `forwardRef` needed in React 19 |
| `defineExpose` | `useImperativeHandle` | Prefer props/callbacks; imperative handles are an escape hatch |
| `<slot>` / `$slots` | `children` / node props | Composition via JSX, no slot fallback logic |
| `emit` / `defineEmits` | callback props | No event bus; parent passes `onX` |
| `provide` / `inject` | Context | Context has no reactivity/selection; value identity matters |
| Pinia store | Zustand/Redux/Jotai; server state via TanStack Query/RSC | No store singleton with getters; use selectors and derived values |
| `v-model` | controlled `value` + `onChange`, or uncontrolled + `FormData` | React has no two-way binding; see forms note |
| `v-memo` | React Compiler; `memo`/`useMemo` as needed | Compiler is build-time and automatic |
| `<KeepAlive>` | `<Activity>` | Hidden content keeps state but loses Effects |
| `<Transition>` | CSS transitions; `<ViewTransition>` (19.3) | React View Transitions need a Transition/Suspense/deferred update |

## Sources

- [State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)
- [Updating Objects in State](https://react.dev/learn/updating-objects-in-state)
- [Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)
- [Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [Extracting State Logic into a Reducer](https://react.dev/learn/extracting-state-logic-into-a-reducer)
- [Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [Scaling Up with Reducer and Context](https://react.dev/learn/scaling-up-with-reducer-and-context)
- [Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [useState](https://react.dev/reference/react/useState), [useReducer](https://react.dev/reference/react/useReducer), [useRef](https://react.dev/reference/react/useRef), [useContext](https://react.dev/reference/react/useContext), [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore), [useId](https://react.dev/reference/react/useId), [useImperativeHandle](https://react.dev/reference/react/useImperativeHandle)
- [Manipulating the DOM with Refs](https://react.dev/learn/manipulating-the-dom-with-refs)
- [StrictMode](https://react.dev/reference/react/StrictMode)
- [React 19: ref as a prop](https://react.dev/blog/2024/12/05/react-19#ref-as-a-prop), [React 19: Context as a provider](https://react.dev/blog/2024/12/05/react-19#context-as-a-provider)
- [eslint-plugin-react-hooks](https://react.dev/reference/eslint-plugin-react-hooks)
