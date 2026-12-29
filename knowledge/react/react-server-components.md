# React Server Components and server boundaries

> Last verified: 2026-12-30 · Applies to: React 19.3 (19.3.1), Next.js 16.5.3, React Router 8.5.5 · Status: verified
> Sources: [Server Components](https://react.dev/reference/rsc/server-components), [Server Functions](https://react.dev/reference/rsc/server-functions), ['use client'](https://react.dev/reference/rsc/use-client), ['use server'](https://react.dev/reference/rsc/use-server), [Directives](https://react.dev/reference/rsc/directives), [cache](https://react.dev/reference/react/cache), [cacheSignal](https://react.dev/reference/react/cacheSignal), [browser](https://react.dev/reference/react-dom/browser), [Server Functions security](https://react.dev/reference/rsc/use-server#security), [RSC RFC](https://github.com/reactjs/rfcs/blob/main/text/0188-server-components.md), [React 19.3](https://react.dev/blog/2026/09/09/react-19-3), [RSC advisory 2025-12-03](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components), [RSC advisory 2025-12-11](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components), [React Router v8](https://remix.run/blog/react-router-v8), [Next.js React Compiler config](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler)

React Server Components (RSC) split a React tree into components that run only on
the server/build and components that run in the browser. Server Components can
`await` data, read the filesystem, and use server-only dependencies without
shipping their code to the client. Client Components provide state, Effects,
event handlers, and browser APIs. The boundary between them is a **module
boundary** (`'use client'`) plus a **serialization boundary** for props.

RSC is stable in React 19, but the bundler/framework APIs used to implement it
do not follow semver between React 19 minors. Use a framework implementation
(Next.js App Router is the most complete; React Router 8 RSC support is opt-in
and unstable) rather than building the transport yourself
([Server Components](https://react.dev/reference/rsc/server-components),
[React Router v8](https://remix.run/blog/react-router-v8)).

## Server Components vs SSR

- **SSR** renders the same React tree to HTML on the server and then hydrates
  it in the browser; all component code is shipped to the client.
- **RSC** renders Server Components only in the server environment and sends a
  serialized description of their output to the client. Server Component code
  is not in the client bundle; Client Components are.
- A framework can combine both: RSC render → SSR HTML → stream → hydrate the
  Client Components. In Next.js App Router, this is the default path.
- A Server Component is not “a component that runs during SSR.” There is no
  directive for Server Components: **the absence of `'use client'` in the module
  graph means server**. `'use server'` is for Server Functions, not Server
  Components ([Directives](https://react.dev/reference/rsc/directives)).

## The `'use client'` boundary

`'use client'` at the top of a file (before imports) marks that module and its
**transitive dependencies** as client code ([use client](https://react.dev/reference/rsc/use-client)):

```tsx
// app/notes/note-composer.tsx
'use client'

import { useActionState } from 'react'
import { createNote } from './actions'

export function NoteComposer() {
  const [error, submitAction, isPending] = useActionState(createNote, null)
  return (
    <form action={submitAction}>
      <label htmlFor="title">Title</label>
      <input id="title" name="title" disabled={isPending} />
      <button type="submit" disabled={isPending}>
        {isPending ? 'Creating…' : 'Create note'}
      </button>
      {error ? <p role="alert">{error}</p> : null}
    </form>
  )
}
```

- The directive applies to the **module dependency tree**, not the render tree.
  A Server Component can import and render a Client Component; a Client
  Component can render a Server Component only if that Server Component was
  passed to it as JSX/props (usually `children`) by a Server Component.
- Components in a `'use client'` module may still be server-rendered for the
  initial HTML; “client” means they are bundled and hydrated, not “never runs on
  the server.”
- A component defined in a module without `'use client'` can be a Server
  Component in one place and a Client Component in another, depending on which
  module imports it. Treat Server/Client as a property of a *usage*, not a
  component definition.
- Client Components can use state, Effects, refs, event handlers, Context,
  `use`, `useId`, and browser APIs. Server Components cannot use state, Effects,
  event handlers, or most Hooks; they can `async`/`await` and read server data.
- A Client Component importing a server-only module pulls it into the client
  bundle or fails the build. Keep database/secrets code behind a server
  boundary; validate every value crossing into the client.

### Composition: pass Server Components as children

```tsx
// app/notes/page.tsx (Server Component; no directive)
import { db } from '@/lib/db'
import { Expander } from './expander'
import { NoteComposer } from './note-composer'

export default async function NotesPage() {
  const notes = await db.notes.list()
  return (
    <main>
      <NoteComposer />
      <ul>
        {notes.map((note) => (
          <li key={note.id}>
            <Expander>
              <p>{note.title}</p>
            </Expander>
          </li>
        ))}
      </ul>
    </main>
  )
}
```

```tsx
// app/notes/expander.tsx
'use client'

import { useState } from 'react'
import type { ReactNode } from 'react'

export function Expander({ children }: { children: ReactNode }) {
  const [open, setOpen] = useState(false)
  return (
    <div>
      <button type="button" onClick={() => setOpen((v) => !v)}>
        {open ? 'Hide' : 'Show'}
      </button>
      {open ? children : null}
    </div>
  )
}
```

This is the RSC equivalent of a Vue slot: the Server Component renders the
children and passes the finished elements through the Client Component. It lets
interactive wrappers surround server-rendered content without making the whole
subtree client-side.

## Props across the boundary

Props passed from a Server Component to a Client Component must be
**serializable** ([use client: serializable types](https://react.dev/reference/rsc/use-client#serializable-types)):

- **Supported:** primitives (including `bigint` and global `Symbol.for` symbols),
  `Date`, plain objects, arrays, `Map`, `Set`, `TypedArray`/`ArrayBuffer`,
  Promises, JSX elements, and Server Functions.
- **Not supported:** arbitrary functions (only Server Functions), class
  instances or objects with a non-Object prototype, non-global symbols, events,
  DOM nodes. Convert database rows/classes to plain data (DTOs) before passing.
- `children` is the main mechanism for passing server-rendered UI into a Client
  Component; named slots are ordinary props holding JSX.
- Do not pass secrets or access tokens as props to Client Components; they end
  up in the client payload. Fetch user-scoped data on the server or in a
  Client Component via your session endpoint.

## Context in an RSC app

- Server Components **cannot create** Context. They can render a Context
  provider imported from a `'use client'` module; client components below read
  it with `useContext`/`use` ([Server Components: context provider](https://react.dev/reference/rsc/server-components#rendering-a-context-provider-in-a-server-component)).
- Since 19.3, a Server Component can render `<Context value={...}>` directly
  from the client module instead of a wrapper Provider component
  ([React 19.3](https://react.dev/blog/2026/09/09/react-19-3#context-can-be-rendered-directly-in-server-components)).
- Reading context with `use`/`useContext` is not supported inside Server
  Components. For server-side dependency injection, pass data as props or call
  server utilities directly.
- Keep server data in Server Components and pass only what client interactivity
  needs. Do not serialize an entire data graph “just in case.”

## Async Server Components, Suspense, and Promises

- Server Components can be `async` and `await` data during render. Suspense
  streams the shell and reveals content as data resolves.
- Start slow promises early, pass them to Client Components, and resolve them
  with `use(promise)` inside a Suspense boundary; the resolved value must be
  serializable ([Async components](https://react.dev/reference/rsc/server-components#async-components-with-server-components)).

  ```tsx
  // Server Component
  const commentsPromise = db.comments.list(note.id)

  <Suspense fallback={<p>Loading comments…</p>}>
    <Comments commentsPromise={commentsPromise} />
  </Suspense>
  ```

  ```tsx
  // Client Component
  'use client'
  import { use } from 'react'

  function Comments({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
    const comments = use(commentsPromise)
    return <ul>{comments.map((c) => <li key={c.id}>{c.text}</li>)}</ul>
  }
  ```

- Put Suspense boundaries around the slow parts, not around the whole page, so
  fast content streams first. Avoid `await`ing independent data serially; start
  promises in parallel or in separate components.
- `cache(fn)` deduplicates calls by argument within a single server request;
  caches are invalidated per request and errors are cached too. `cacheSignal()`
  returns an `AbortSignal` that aborts when React finishes/aborts/fails the
  render, for cancelling in-flight work. Both are RSC-only
  ([cache](https://react.dev/reference/react/cache), [cacheSignal](https://react.dev/reference/react/cacheSignal)).
- In RSC apps, Suspense reveal is integrated with streaming and View
  Transitions; see react-forms-and-async.md and
  react-effects-and-performance.md.

## Server Functions (`'use server'`)

Server Functions let Client Components call async functions on the server. Put
`'use server'` at the top of an async function body, or at the top of a module
to mark all its exports ([use server](https://react.dev/reference/rsc/use-server)):

```ts
// app/notes/actions.ts
'use server'

export async function createNote(
  _previousState: string | null,
  formData: FormData,
): Promise<string | null> {
  const title = String(formData.get('title') ?? '').trim()
  if (title === '') return 'Title is required.'
  // Validate the session and authorize the caller here.
  await db.notes.create({ title })
  return null
}
```

- The directive must be at the very top of the function/module (quotes, not
  backticks); the function must be `async`. Client code must import from a
  module-level `'use server'` file (inline server functions can be passed as
  props from Server Components).
- **Server Functions are called over HTTP and are public endpoints.** Arguments
  are fully client-controlled, including bound arguments and hidden fields.
  Validate shape and authorize every call inside the function; never rely on
  the UI not calling it ([Security](https://react.dev/reference/rsc/use-server#security)).
- Arguments and return values must be serializable; React elements/JSX are not
  supported as Server Function arguments, and functions other than Server
  Functions are not supported.
- Call a Server Function from a `<form action>` or `formAction` for progressive
  enhancement; the form passes `FormData` as the first argument and React
  resets uncontrolled fields on success. With `useActionState`, the signature is
  `(previousState, formData)` and the return value becomes state; pass a
  `permalink` for pre-hydration submissions
  ([Server Functions in forms](https://react.dev/reference/rsc/server-functions#using-server-functions-with-form-actions)).
- Outside forms, call Server Functions inside a Transition (`useTransition` /
  `startTransition`) to get pending state and optimistic updates (see
  react-forms-and-async.md).
- Server Functions are designed for **mutations**, not data fetching; frameworks
  typically process one at a time and do not cache their return values. Fetch
  data in Server Components, loaders, or client data libraries.
- Do not throw for expected validation errors; return an error result so form
  state and progressive enhancement keep working. Unexpected failures can throw
  to an Error Boundary.

## `browser()`: opting out of server rendering (19.3)

For a Client Component that cannot render meaningful UI on the server
(`localStorage`, device time zone, browser-only APIs), use `browser()` with
`use` instead of a mounted-state Effect or `typeof window` branch
([browser](https://react.dev/reference/react-dom/browser), [React 19.3](https://react.dev/blog/2026/09/09/react-19-3#browser)):

```tsx
'use client'
import { use } from 'react'
import { browser } from 'react-dom'

function LocalTimeZone() {
  use(browser('Reads the local time zone from the browser.'))
  const zone = Intl.DateTimeFormat().resolvedOptions().timeZone
  return <p>{zone}</p>
}
```

- On the server, `use(browser())` suspends the component; the nearest Suspense
  fallback is emitted. In the browser it returns `undefined` and the component
  renders normally.
- It must be called from a Client Component (not a Server Component), and there
  must be a `<Suspense>` boundary above it for server rendering. You can call
  `use(browser())` conditionally (e.g., only when no `defaultValue` prop was
  provided).
- Server renderers can observe bailouts with the `onBrowserBailout` option.
  `browser()` is for SSR/RSC apps; a client-only SPA does not need it.
- It is not a data-fetching API and does not prevent client-only code from
  being bundled; it only changes server rendering.

## Trusted Types (19.3)

React 19.3 passes `TrustedHTML`, `TrustedScript`, and `TrustedScriptURL` values
through to DOM APIs without coercing them to strings, so sites enforcing
`Content-Security-Policy: require-trusted-types-for 'script'` can use React with
their sanitization policies ([React 19.3](https://react.dev/blog/2026/09/09/react-19-3#trusted-types-support)).
This complements, not replaces, normal output escaping: keep using React’s
default escaping, sanitize any HTML you deliberately inject
(`dangerouslySetInnerHTML`), and keep CSP/Trusted Types policies in place.

## RSC security: keep React patched

The RSC transport and Server Function endpoint have had critical
vulnerabilities, including an unauthenticated RCE in payload deserialization
([CVE-2025-55182](https://www.cve.org/CVERecord?id=CVE-2025-55182), fixed in
19.0.1/19.1.2/19.2.1), followed by DoS and source-exposure issues (fixed
through 19.0.4/19.1.5/19.2.4). Current patched lines at verification:
**19.3.1, 19.2.9, 19.1.10, 19.0.9** (all published 2026-10-14; the 19.3.1
release is an RSC transport-protocol improvement). If you use RSC or Server
Functions:

- Keep `react`, `react-dom`, and the framework/bundler's RSC packages on current
  patched releases; upgrade the framework too, not only React.
- Do not hardcode secrets in Server Function source: the source-exposure
  advisory showed source of Server Functions could leak (runtime `process.env`
  secrets were not affected). Use environment/secret storage.
- Treat every Server Function as an authenticated, authorized HTTP endpoint;
  validate and authorize inside the function, regardless of what the UI allows.
- If your app does not use a server, bundler, or framework with RSC, the RSC
  transport vulnerabilities do not apply; still keep React patched.

Authoritative advisories: [2025-12-03](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)
and [2025-12-11 (updated 2026-01-26)](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components).

## Framework support and Vue/Nuxt comparison

| | React RSC | Nuxt server components / islands | Nuxt SSR (default) |
|---|---|---|---|
| Status | Stable in React 19; bundler APIs not semver | Experimental in Nuxt 4; `.server.vue` and `<NuxtIsland>` | Stable default |
| Boundary | Module graph: `'use client'` marks client subtree | `.server.vue` / `islands/`; isolated from parent app | Whole app is one Vue app |
| Interactivity | Client Components compose with Server Components; pass JSX children | Islands are non-interactive server HTML; parent provide/inject does not cross | Full hydration |
| Data | `await` in Server Components; pass Promises to client | Server-side rendering of island | `useFetch` / `useAsyncData` payload |
| Framework | Next.js App Router (most complete); React Router 8 RSC opt-in/unstable | Nuxt Island | Nuxt |

For a Vue/Nuxt developer:

- RSC is not “SSR with a different name.” It changes what is shipped and where
  components execute, and it introduces a module/serialization boundary.
- RSC’s model is closer to Nuxt’s experimental `.server.vue`/islands than to
  Nuxt’s default SSR, but it is more composable: interactive Client Components
  wrap server-rendered children, and Promises/JSX can cross the boundary.
- Next.js App Router is the path of least resistance; React Router 8 supports
  RSC opt-in but marks it unstable. See the Next.js
  domain for App Router file conventions, caching, metadata, and deployment.
- Server Functions correspond loosely to Nuxt `server/api` handlers, but they
  are called through React’s action protocol and need the same auth/validation
  discipline.

## Sources

- [Server Components](https://react.dev/reference/rsc/server-components)
- [Server Functions](https://react.dev/reference/rsc/server-functions)
- ['use client'](https://react.dev/reference/rsc/use-client), ['use server'](https://react.dev/reference/rsc/use-server), [Directives](https://react.dev/reference/rsc/directives)
- [cache](https://react.dev/reference/react/cache), [cacheSignal](https://react.dev/reference/react/cacheSignal)
- [browser](https://react.dev/reference/react-dom/browser)
- [RSC RFC](https://github.com/reactjs/rfcs/blob/main/text/0188-server-components.md)
- [React 19.3](https://react.dev/blog/2026/09/09/react-19-3), [React 19.2](https://react.dev/blog/2025/10/01/react-19-2)
- [RSC advisory 2025-12-03](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components), [follow-up 2025-12-11](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components)
- [React Router v8](https://remix.run/blog/react-router-v8), [React Router modes](https://reactrouter.com/start/modes)
- [Next.js 16.5](https://nextjs.org/blog/next-16-5)
- [Nuxt Server Components](https://nuxt.com/docs/4.x/guide/concepts/server-components)
