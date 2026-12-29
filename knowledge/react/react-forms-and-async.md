# React forms, Actions, and async UI

> Last verified: 2026-12-30 · Applies to: React 19.3 (19.3.1) · Status: verified
> Sources: [Reacting to Input with State](https://react.dev/learn/reacting-to-input-with-state), [Responding to Events](https://react.dev/learn/responding-to-events), [&lt;form&gt;](https://react.dev/reference/react-dom/components/form), [useActionState](https://react.dev/reference/react/useActionState), [useOptimistic](https://react.dev/reference/react/useOptimistic), [useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus), [useTransition](https://react.dev/reference/react/useTransition), [useDeferredValue](https://react.dev/reference/react/useDeferredValue), [use](https://react.dev/reference/react/use), [Suspense](https://react.dev/reference/react/Suspense), [Error Boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary), [Server Functions](https://react.dev/reference/rsc/server-functions), [React 19](https://react.dev/blog/2024/12/05/react-19), [React 19.2](https://react.dev/blog/2025/10/01/react-19-2), [React 19.3](https://react.dev/blog/2026/09/09/react-19-3)

React 19 replaced most ad-hoc form/loading/error/optimistic plumbing with
**Actions**: functions called inside a Transition. Forms can pass an async
function to `action`; React tracks pending state, resets uncontrolled fields on
success, routes thrown errors to Error Boundaries, and integrates with
`useActionState`, `useOptimistic`, and `useFormStatus`. The same primitives work
with Server Functions, so progressive enhancement falls out when the function
is a Server Function.

## Controlled and uncontrolled inputs

- **Controlled:** `value` + `onChange`. The component owns the value; every
  keystroke re-renders. Use when the UI needs the value immediately (validation,
  dependent fields, formatting, enabling a button).

  ```tsx
  const [name, setName] = useState('')
  <input
    name="name"
    value={name}
    onChange={(event) => setName(event.target.value)}
  />
  ```

- **Uncontrolled:** `defaultValue` / `defaultChecked` + `name`. The DOM owns the
  value; read it from `FormData` on submit. Use for simple forms, file inputs
  (`<input type="file">` is uncontrolled-only), and forms that should work
  before hydration with a Server Function.
- `<textarea value={...} onChange={...} />` (React uses `value`, not children);
  `<select value={...} onChange={...}>`; checkboxes use `checked` and
  `onChange`. `onChange` fires on every input for text fields (like Vue’s
  `v-model` without `.lazy`); there is no `.lazy` modifier — use `onBlur` or an
  uncontrolled field.
- Never switch a field from controlled to uncontrolled (or back): passing
  `value={undefined}` after a string is a common source of warnings and lost
  input.
- Two-way binding (`v-model`) does not exist. For a reusable field, wrap
  `<input>` in a component with `value`/`onChange` or `defaultValue` props;
  avoid building a bespoke form framework before checking native
  `<form>` + Actions.

## Form submission: `onSubmit` vs `action`

- `onSubmit={(e) => { e.preventDefault(); ... }}` still works and gives you the
  native submit event. Use it when you need full manual control or the form is
  not a mutation.
- Passing a function to `<form action={fn}>` is the React 19 default for
  mutations ([&lt;form&gt;](https://react.dev/reference/react-dom/components/form)):

  ```tsx
  async function save(formData: FormData) {
    const title = String(formData.get('title') ?? '')
    await updateTitle(title)
  }

  export function TitleForm() {
    return (
      <form action={save}>
        <label htmlFor="title">Title</label>
        <input id="title" name="title" />
        <button type="submit">Save</button>
      </form>
    )
  }
  ```

  React runs the function in a Transition, passes it a `FormData` built from
  every `name`d field, provides pending state to `useFormStatus`, sends thrown
  errors to the nearest Error Boundary, and resets uncontrolled fields when it
  succeeds. The HTTP method is `POST` regardless of the `method` prop.
- `formAction` on a submit button overrides the form’s `action` for that
  button; this is how multiple submit intents are handled.
- If both `onSubmit` and a function `action` are present, `onSubmit` runs first
  and the action runs after unless `onSubmit` calls `preventDefault()`
  ([form docs](https://react.dev/reference/react-dom/components/form#handling-form-submission-with-an-event-handler)).
- To preserve values after a successful Action, pass controlled state or
  `defaultValue` values that the Action updates; React applies the new defaults
  before resetting. For custom reset behaviour on a manual handler, use
  `requestFormReset` ([Preserving form values](https://react.dev/reference/react-dom/components/form#preserve-form-values-after-an-action)).
- Validation can be native (`required`, `pattern`, `min`), client-side in the
  Action, or server-side. For non-JS/progressive enhancement, return validation
  errors from a Server Function and render state; do not throw for expected
  validation failures.

### `useActionState`: state + pending for an Action

```tsx
import { useActionState } from 'react'

type NameState = { error: string | null; savedName: string | null }

async function updateName(previous: NameState, formData: FormData): Promise<NameState> {
  const name = String(formData.get('name') ?? '').trim()
  if (name === '') return { ...previous, error: 'Name is required.' }
  await saveName(name)
  return { error: null, savedName: name }
}

export function NameForm() {
  const [state, submitAction, isPending] = useActionState(updateName, {
    error: null,
    savedName: null,
  })

  return (
    <form action={submitAction}>
      <label htmlFor="name">Name</label>
      <input id="name" name="name" disabled={isPending} />
      <button type="submit" disabled={isPending}>
        {isPending ? 'Saving…' : 'Save'}
      </button>
      {state.error ? <p role="alert">{state.error}</p> : null}
      {state.savedName ? <p role="status">Saved as {state.savedName}</p> : null}
    </form>
  )
}
```

- Returns `[state, dispatchAction, isPending]`. `reducerAction(previousState,
  payload)` may be sync or async and may perform side effects; it is not a pure
  reducer like `useReducer`’s ([useActionState](https://react.dev/reference/react/useActionState)).
- Multiple dispatches are queued and executed in order; each receives the
  previous return value. A thrown error cancels queued actions and reaches the
  nearest Error Boundary.
- `dispatchAction` must be called inside an Action (a `startTransition` or an
  action prop). `form action={submitAction}` and `startTransition` satisfy this;
  calling it in a plain event handler logs an error in development.
- With a Server Function, the signature is `(previousState, formData)`;
  `initialState` and the return value must be serializable. Pass a third
  `permalink` argument if the form should navigate to a URL when submitted
  before hydration.
- In StrictMode, the reducer action is **not** invoked twice (unlike
  `useReducer`), because it is allowed to have side effects.
- State updates after `await` inside an async Action/`startTransition` need a
  nested `startTransition` to count as Transition updates.

### `useFormStatus`: pending state in a child of the form

```tsx
import { useFormStatus } from 'react-dom'

export function SubmitButton({ label }: { label: string }) {
  const { pending } = useFormStatus()
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Saving…' : label}
    </button>
  )
}
```

- Returns `{ pending, data, method, action }` for the **parent** `<form>`; the
  component using it must be rendered inside that form. It does not see forms
  rendered by the same component or by children ([useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)).
- `useFormStatus` also reports pending state when the form has an `onSubmit`
  handler that runs a Transition; it is not limited to Server Functions.
- For multi-form pages, put the submit button in a child component inside the
  form; a single status hook cannot distinguish sibling forms.

### `useOptimistic`: immediate feedback

```tsx
import { useOptimistic } from 'react'

function LikeButton({ count, onLike }: { count: number; onLike: () => Promise<void> }) {
  const [optimisticCount, addOptimistic] = useOptimistic(
    count,
    (current, delta: number) => current + delta,
  )

  async function likeAction() {
    addOptimistic(1) // only valid inside an Action
    await onLike()
  }

  return (
    <form action={likeAction}>
      <button type="submit">Likes: {optimisticCount}</button>
    </form>
  )
}
```

- `useOptimistic(value, reducer?)` returns `[optimisticState, setOptimistic]`.
  The optimistic value is shown only while an Action is pending; when the Action
  finishes, the UI renders the real `value` (which the parent must update on
  success). If the Action throws, the optimistic state is discarded and the
  previous `value` shows ([useOptimistic](https://react.dev/reference/react/useOptimistic)).
- Call `setOptimistic` inside the Action (typically right before awaiting the
  server). Use the reducer form for optimistic additions/removals to lists.
- Optimistic UI is not a substitute for error handling: show an error or
  rollback using the returned/rejected result.

## Non-form async UI: Transitions and deferred values

### `useTransition` / `startTransition`

```tsx
import { useTransition } from 'react'

function Tabs({ tabs }: { tabs: string[] }) {
  const [isPending, startTransition] = useTransition()
  const [tab, setTab] = useState(tabs[0])
  return (
    <>
      {tabs.map((name) => (
        <button
          key={name}
          onClick={() => startTransition(() => setTab(name))}
          disabled={isPending}
        >
          {name}
        </button>
      ))}
      <TabPanel tab={tab} />
    </>
  )
}
```

- An Action is any function passed to `startTransition`; state updates made
  synchronously inside it are non-blocking Transitions. React keeps the current
  UI interactive and interrupts the background render if the user types/clicks
  ([useTransition](https://react.dev/reference/react/useTransition)).
- Transitions **cannot control text inputs**; the input value must update
  synchronously. Use `useDeferredValue` for the expensive part of the UI.
- Updates after `await` need another `startTransition` (known limitation at
  verification). `startTransition` is stable and can be used outside components
  (import from `react`); `useTransition` gives you `isPending` inside a
  component.
- Errors thrown inside a Transition (including an async Action) are caught by
  the nearest Error Boundary; use Error Boundaries rather than try/catch around
  rendered children.
- Multiple ongoing Transitions are currently batched together; do not rely on
  independent ordering.

### `useDeferredValue`

- `const deferred = useDeferredValue(value, initialValue?)` renders a stale
  version first, then a background re-render with the new value. It is ideal for
  filtering/rendering heavy lists while the input stays responsive
  ([useDeferredValue](https://react.dev/reference/react/useDeferredValue)).
- No fixed debounce delay; the background render starts as soon as React is
  idle and is interruptible. It does not prevent network requests; debounce the
  fetch separately if needed.
- Pass primitives or stable objects; creating a new object during render and
  passing it defeats the optimization.
- If the deferred update suspends, the existing UI stays visible; it does not
  show a fallback for that background update.
- `useDeferredValue` and `startTransition` overlap: use `useDeferredValue` when
  you cannot wrap the state update (e.g., a value comes from props or an
  external store); use `startTransition` when you control the setter.

```tsx
function SearchResults({ query, items }: { query: string; items: string[] }) {
  const deferredQuery = useDeferredValue(query)
  const visible = items.filter((item) =>
    item.toLowerCase().includes(deferredQuery.toLowerCase()),
  )
  return (
    <ul>
      {visible.map((item) => (
        <li key={item}>{item}</li>
      ))}
    </ul>
  )
}
```

## `use()`: reading Promises and context

`use` is a special API, not a Hook: it can be called inside loops/conditions
([use](https://react.dev/reference/react/use)).

```tsx
import { Suspense, use } from 'react'
import { ErrorBoundary } from 'react-error-boundary'

function Albums({ albumsPromise }: { albumsPromise: Promise<Album[]> }) {
  const albums = use(albumsPromise)
  return <ul>{albums.map((a) => <li key={a.id}>{a.title}</li>)}</ul>
}

<ErrorBoundary fallback={<p role="alert">Could not load albums.</p>}>
  <Suspense fallback={<p>Loading albums…</p>}>
    <Albums albumsPromise={albumsPromise} />
  </Suspense>
</ErrorBoundary>
```

- `use(promise)` suspends the component until the Promise resolves; the nearest
  Suspense fallback renders while pending and the nearest Error Boundary handles
  rejection. The Promise **must be cached/stable** across renders — create it
  outside render, in a framework, or in a data library; calling `fetch()` or an
  async function directly in render triggers the “uncached promise” warning and
  can loop ([Caching Promises](https://react.dev/reference/react/use#caching-promises-for-client-components)).
- `use` cannot be wrapped in `try/catch` (it throws internally for Suspense);
  use Error Boundaries. It can be called conditionally, unlike Hooks.
- `use(Context)` reads context and is allowed in conditions/loops; it is not
  supported in Server Components. `use(browser())` opts a Client Component out
  of server rendering; see react-server-components.md.
- Passing a Promise from a Server Component to a Client Component and resolving
  it with `use` is a supported streaming pattern, provided its resolved value is
  serializable ([Server Components](https://react.dev/reference/rsc/server-components#async-components-with-server-components)).
- Promises resolve once; they are not a cache. For refetching, invalidation,
  and background updates, use a data library or framework cache.

## Suspense and Error Boundaries

`<Suspense fallback={...}>` catches suspended children — from `lazy()`, `use()`,
Suspense-enabled frameworks, stylesheet/font/image loading, and (in 19.3) View
Transitions ([Suspense](https://react.dev/reference/react/Suspense)):

- **Fallback flash:** an already-visible boundary shows its fallback if an
  urgent update suspends. Wrap the update in `startTransition` (or
  `useDeferredValue`) so React keeps the old content until the new content is
  ready. Routers integrated with Suspense do this for navigation.
- Suspense does not detect data fetched in Effects or event handlers; those
  need explicit loading state.
- React 19.2 batches Suspense reveals for a short window (with heuristics tied
  to LCP) so boundaries revealed together do not animate one by one; 19.3
  integrates that with View Transitions.
- Nest fallbacks where you want independent loading regions; avoid a single
  full-page fallback for every route if the shell can render.

**Error Boundaries** catch errors thrown during rendering, in constructors, and
in lifecycle methods; they do **not** catch event-handler errors, SSR errors,
errors in the boundary itself, or arbitrary async callbacks
([Error Boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)).
There is still no Hook/function-component equivalent in React 19; use a class
boundary or `react-error-boundary` 6.1.7:

```tsx
import { ErrorBoundary } from 'react-error-boundary'

<ErrorBoundary
  fallback={<p role="alert">Something went wrong.</p>}
  onError={(error, info) => reportError(error, info)}
>
  <Profile />
</ErrorBoundary>
```

- Errors thrown in a Transition/Action *are* caught by Error Boundaries; use
  `startTransition` around async work so failures reach the boundary.
- For expected failures (validation, 404, permission), return a result and
  render state rather than throwing; reserve boundaries for unexpected errors.
- Framework apps add route-level error UI (Next.js `error.tsx`, React Router
  error elements); use those for page-level recovery and a boundary for
  component-level isolation.
- `react-error-boundary` supports `fallback`, `fallbackRender`,
  `FallbackComponent`, `resetErrorBoundary`, `onError`, and
  `useErrorBoundary` for event-handler errors.

## Data fetching choices

- **RSC/Next.js:** `await` in Server Components; stream slow regions with
  Suspense; use Server Functions for mutations. See
  react-server-components.md and the
  Next.js domain.
- **React Router 8:** route `loader` (and `action`) in data/framework mode; use
  `useLoaderData`/`useFetcher`; data is fetched before render and revalidated on
  navigation.
- **Client cache:** TanStack Query 5.109.0, SWR 2.5.1, RTK Query. Prefer for
  client-heavy apps that need caching, deduplication, retries, and background
  refresh; keep server state out of Zustand/Redux.
- **Effect fetch:** acceptable only for small apps that accept the tradeoffs;
  abort/ignore stale responses. In development, StrictMode makes the request
  appear twice — expected, and harmless if cleanup is correct.
- Avoid request waterfalls: fetch independent data in parallel at the route or
  server level; pass promises down rather than letting children each start a
  fetch after their parent resolves.

## Coming from Vue/Nuxt

| Vue/Nuxt | React 19 equivalent | Notes |
|---|---|---|
| `v-model="name"` | `value={name}` + `onChange` | No two-way binding; or uncontrolled + `FormData` |
| `@submit.prevent="submit"` | `<form onSubmit>` with `preventDefault`, or `<form action={fn}>` | `action` runs in a Transition and resets fields |
| `defineEmits`/`emit('save')` | `onSave` callback prop | Events are just props |
| Pinia action calling API + loading ref | `useActionState` / `useTransition` + `useOptimistic` | Pending/optimistic state built in; no store needed for local form state |
| Nuxt `useFetch` / `useAsyncData` | RSC `await`, route loader, or TanStack Query | SSR-safe data transfer is framework-level; no direct composable |
| `$fetch` in event handler | Server Function (or `fetch` in client code) | Server Functions are public endpoints; validate/authorize |
| `pending`/`error` refs | `isPending` from `useActionState`/`useTransition`; Error Boundary for thrown errors | Expected validation errors are returned state, not thrown |
| `<Suspense>` in Nuxt/Vue | `<Suspense>` + `use(promise)` / framework loading | Suspense alone does not fetch; a framework or stable Promise activates it |
| `useAsyncData` key dedupe | Data library cache / RSC `cache()` | `cache()` is RSC-only; TanStack Query/SWR for client |
| `onErrorCaptured` | Error Boundary | Does not catch event handlers or arbitrary async errors |

## Sources

- [&lt;form&gt;](https://react.dev/reference/react-dom/components/form), [&lt;input&gt;](https://react.dev/reference/react-dom/components/input)
- [useActionState](https://react.dev/reference/react/useActionState), [useOptimistic](https://react.dev/reference/react/useOptimistic), [useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [useTransition](https://react.dev/reference/react/useTransition), [useDeferredValue](https://react.dev/reference/react/useDeferredValue)
- [use](https://react.dev/reference/react/use), [Suspense](https://react.dev/reference/react/Suspense), [lazy](https://react.dev/reference/react/lazy)
- [Error Boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary), [react-error-boundary](https://github.com/bvaughn/react-error-boundary)
- [Server Functions](https://react.dev/reference/rsc/server-functions), [use server](https://react.dev/reference/rsc/use-server)
- [React 19 release](https://react.dev/blog/2024/12/05/react-19), [React 19.2](https://react.dev/blog/2025/10/01/react-19-2), [React 19.3](https://react.dev/blog/2026/09/09/react-19-3)
- [Synchronizing with Effects: fetching data](https://react.dev/learn/synchronizing-with-effects#fetching-data), [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
