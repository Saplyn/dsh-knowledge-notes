# React 19: model, JSX, and project setup

> Last verified: 2026-12-30 · Applies to: React 19.3 (19.3.1), React Compiler 1.0.0, React Router 8.5.5, Next.js 16.5.3, Vite 8.4.6, TypeScript 7.1.2, Vitest 5.1.2 · Status: verified
> Sources: [React](https://react.dev/), [Thinking in React](https://react.dev/learn/thinking-in-react), [Render and Commit](https://react.dev/learn/render-and-commit), [Creating a React App](https://react.dev/learn/creating-a-react-app), [Build a React App from Scratch](https://react.dev/learn/build-a-react-app-from-scratch), [React Versions](https://react.dev/versions), [React 19](https://react.dev/blog/2024/12/05/react-19), [React 19.3](https://react.dev/blog/2026/09/09/react-19-3), [React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide), [React Compiler](https://react.dev/learn/react-compiler), [React Router modes](https://reactrouter.com/start/modes), [React Router v8](https://remix.run/blog/react-router-v8), [Next.js 16.5](https://nextjs.org/blog/next-16-5), [create-vite 9.4.2](https://github.com/vitejs/vite/tree/main/packages/create-vite)

React 19.3 is the current line (19.3.0 released 2026-09-09; 19.3.1 is the
current patch, 2026-10-14). React is a component library with a rendering
pipeline, state, and concurrent/server primitives. Routing, data loading, and
styling are deliberately left to frameworks and libraries.

## What React is in 2026

- **A library, not a framework.** `react` + `react-dom` render components;
  they do not include a router, data loader, or CSS system. The React team
  recommends starting with a framework: Next.js App Router (the most complete
  RSC implementation), React Router, or Expo for native apps
  ([Creating a React App](https://react.dev/learn/creating-a-react-app)).
- **Client-only SPAs are still first-class.** React Router 8 + Vite is the
  standard SPA/data-router stack; Vite also supports building your own setup
  ([Build from Scratch](https://react.dev/learn/build-a-react-app-from-scratch)).
- **Create React App is dead.** It was deprecated for new apps in February 2025
  and migrated users are pointed at frameworks or Vite/Parcel/Rsbuild
  ([Sunsetting CRA](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)).
- **Server Components are stable in React 19**, while the bundler/framework
  integration APIs around them are not semver-stable; rely on a framework
  rather than hand-rolling RSC ([Server Components](https://react.dev/reference/rsc/server-components)).
  See react-server-components.md.
- **React Compiler 1.0 is stable** (2025-10-07) and optional. It is enabled by
  a build plugin and automates memoization; it is not a runtime feature and
  does not change React semantics ([Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1)).
  See react-effects-and-performance.md.

## The rendering model

React’s central idea is **UI = f(state)**. A component is a function that
receives props and returns a description of the UI (JSX). A screen update has
three phases ([Render and Commit](https://react.dev/learn/render-and-commit)):

1. **Trigger** — initial `createRoot(...).render(...)`, or a state update from
   a component or an ancestor.
2. **Render** — React calls the component functions. Rendering must be a pure
   calculation: same inputs, same output; no mutation of existing values and no
   side effects. React may call components more than once, and will do so in
   development under StrictMode.
3. **Commit** — React compares the new element tree with the previous one and
   applies the minimal DOM changes. It does not touch DOM nodes whose output
   did not change. Then the browser paints.

Consequences that differ from Vue’s fine-grained reactivity:

- **Re-rendering is function invocation, not dependency tracking.** React has
  no proxy-based tracking of reads. By default, updating a component re-renders
  that component and its descendants; React Compiler, `memo`, and state
  placement are the tools that stop unnecessary work.
- **State is a snapshot.** Each render sees fixed values for props and state.
  Calling `setX` schedules the *next* render; it does not change the `x`
  visible to the current handler. React batches updates made during one event.
  See react-state-and-hooks.md.
- **Reconciliation uses identity.** React matches nodes by position and type
  (and by `key` in lists). Swapping component types or changing a `key`
  unmounts and remounts, resetting state and DOM
  ([Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)).
- **StrictMode is a development test harness.** With `<StrictMode>` at the app
  root, React double-invokes render, re-runs Effect setup → cleanup → setup,
  and re-runs ref callbacks. React 19.3 also double-invokes Effects during
  hydration. This is development-only and finds missing cleanup/impure render
  ([StrictMode](https://react.dev/reference/react/StrictMode)).
- **Render is the wrong place for side effects.** Network calls, subscriptions,
  DOM mutation, and logging belong in event handlers, Effects, or Actions. The
  boundary is enforced by review and `eslint-plugin-react-hooks`, not by the
  runtime.

Use `<StrictMode>` at the root of new apps, and fix what it surfaces instead of
disabling it.

## JSX vs Vue templates

JSX is JavaScript syntax for creating elements; it has no template compiler,
directives, filters, or scoped-style block. Anything that can be an expression
can be rendered with `{}`. Vue template features map as follows:

| Vue template | React JSX |
|---|---|
| `{{ msg }}` / `v-text` | `{msg}` |
| `v-if` / `v-else` | ternary, `&&`, early `return`, or a component |
| `v-for="item in items"` | `items.map(item => <li key={item.id}>...</li>)` |
| `:prop="value"` / `v-bind` | `prop={value}`; spread `{...props}` to forward |
| `@click="fn"` / `v-on` | `onClick={fn}`; event prop names are camelCase |
| `class` / `:class` | `className` (string or `clsx`-style helper) |
| `style="..."` | `style={{ display: 'none' }}` (object, camelCase keys) |
| `v-model="x"` | `value={x}` + `onChange={e => setX(e.target.value)}` (controlled), or `defaultValue` + `name` (uncontrolled) |
| `<slot>` / named slots | `children` / ordinary props (`header={<Header />}`) |
| `emit('save')` / `defineEmits` | callback props (`onSave={handleSave}`) |
| `provide` / `inject` | Context (`createContext` + `useContext`/`use`) or an external store |
| `v-html` | `dangerouslySetInnerHTML={{ __html: html }}`; sanitize untrusted HTML |
| `<Teleport>` | `createPortal(children, container)` from `react-dom` |
| `<Transition>` / `<KeepAlive>` | CSS transitions or `<ViewTransition>`; `<Activity>` for hidden state |
| custom directive | component, ref, or custom Hook; no directive lifecycle |
| `v-show` | CSS `display: none`, conditional render, or `<Activity mode="hidden">` |

Other JSX rules that catch Vue developers:

- Markup must have a **single root**; use `<>...</>` or `<Fragment>` when you
  need siblings. Fragments can take `key` (explicit `<Fragment key>`), and in
  React 19.3 also `ref` ([Fragment](https://react.dev/reference/react/Fragment)).
- Attribute names are **DOM/camelCase**: `className`, `htmlFor`, `tabIndex`,
  `onMouseEnter`; `data-*` and `aria-*` stay hyphenated. React DOM props follow
  the DOM API, not HTML string names.
- **No implicit attribute fallthrough.** Vue forwards unrecognized attributes to
  the root element; React does not. Accept and spread props (`...rest`) or pass
  them explicitly. You also do not get Vue’s automatic `class`/`style` merging.
- **There are no Emits.** Parent-to-child data is props; child-to-parent is a
  callback prop. Keep callback names `onX` and handler names `handleX`
  ([Responding to Events](https://react.dev/learn/responding-to-events)).
- **Conditional rendering has no `v-if` precedence rules.** `items.length && <List />`
  renders `0` when the array is empty; use `items.length > 0 && ...` or a
  ternary. Prefer early returns for whole-section conditions.
- **`key` is not a prop.** React consumes it for reconciliation; pass an `id`
  separately if the child needs it. Use stable data IDs; do not use indexes for
  mutable lists or `Math.random()` ([Rendering Lists](https://react.dev/learn/rendering-lists)).
- **JSX whitespace and style objects matter.** `style` values are numbers or
  strings with units where needed; CSS custom properties are allowed
  (`style={{ '--gap': '1rem' } as CSSProperties}`). Prefer CSS classes for
  static styling.

## Components, props, children, and slots

A function component is a plain function whose name starts with a capital
letter. Props are a single immutable object; destructure what you need and give
defaults with destructuring, not `defaultProps` (removed for function components
in React 19) ([Upgrade Guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)).

```tsx
import type { ReactNode } from 'react'

type PanelProps = {
  title: string
  children: ReactNode
  actions?: ReactNode
}

export function Panel({ title, children, actions }: PanelProps) {
  return (
    <section>
      <header>
        <h2>{title}</h2>
        {actions}
      </header>
      {children}
    </section>
  )
}

// Usage: children is the default slot; actions is a named slot.
<Panel title="Settings" actions={<button type="button">Save</button>}>
  <SettingsForm />
</Panel>
```

- **Composition is the extension mechanism.** Pass JSX as `children` or as
  named props instead of reaching into a child with `$attrs`/`$slots` or
  mutating its props. `children` can be a server-rendered subtree passed into a
  Client Component (a key RSC pattern).
- **Props are read-only snapshots.** Never mutate `props` or values from state;
  create new values. See react-state-and-hooks.md.
- **Defaults** live in destructuring: `function Badge({ tone = 'neutral' }: { tone?: 'neutral' | 'danger' })`.
- **`ref` is a normal prop in React 19.** Declare `ref?: Ref<HTMLInputElement>`
  and pass it to the DOM element; `forwardRef` is no longer required for new
  code and is slated for deprecation ([React 19: ref as a prop](https://react.dev/blog/2024/12/05/react-19#ref-as-a-prop),
  [forwardRef](https://react.dev/reference/react/forwardRef)).
- **Callbacks are props.** Type them explicitly, e.g.
  `onSelect: (id: string) => void`; parent handlers are `handleSelect`.
- **Component names are PascalCase**; lowercase JSX tags are intrinsic DOM
  elements. See JavaScript naming.
- **Pure components are the rule.** No writing to props, no mutating objects
  created outside the component, no side effects during render
  ([Rules of React: purity](https://react.dev/reference/rules/components-and-hooks-must-be-pure)).

## State, Effects, and Hooks at a glance

Full treatment is in the state and effects notes. The decision table below is
the fastest way to pick the right tool.

| Need | Use | Notes |
|---|---|---|
| Local UI state | `useState` | Snapshot; setter schedules a render |
| Multi-field / event-driven state | `useReducer` | Reducer must be pure; dispatch is stable |
| Value derived from props/state | Compute during render | Do not mirror it into state or an Effect |
| Value shared across a subtree | Lift state, then Context or a store | Context re-renders consumers on value change |
| High-frequency global state | External store (`useSyncExternalStore`) | Zustand, Redux Toolkit, Jotai, etc. |
| Data from a server | Framework loader / RSC / data library | Not a `useEffect` fetch in new code |
| Sync with browser or third-party API | `useEffect` | Always clean up; `useLayoutEffect` only for paint-blocking measurement |
| DOM node or mutable instance | `useRef` | No re-render; do not read/write during render |
| Non-urgent UI update | `startTransition` / `useTransition` | Keeps input responsive; pairs with Suspense |
| Mutation + pending/optimistic UI | Actions: `useActionState`, `useOptimistic`, `useFormStatus` | Forms and server mutations; see forms note |

## Starting a project in 2026

### Client-only SPA with Vite

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
npm run dev
```

The `create-vite` 9.4.2 React TypeScript template contains React 19.3.1,
`@vitejs/plugin-react` 6.x, Vite 8.4.x, TypeScript 7.1.x, and Oxlint; its
`build` script runs `tsc -b && vite build` so type errors fail the build. Vite
transpiles TSX but does **not** type-check, so keep `tsc --noEmit` (or
`tsc -b`) in CI. A `react-compiler-ts` template enables React Compiler with
`@rolldown/plugin-babel` and `reactCompilerPreset()`; the default `react-ts`
template leaves the Compiler off. See [create-vite](https://github.com/vitejs/vite/tree/main/packages/create-vite)
and the Vite note for Vite-specific details.

Add routing and data fetching yourself: React Router 8 (below) is the
React-team-linked choice, with TanStack Router as another option. For
client-side server data, TanStack Query or SWR is usually better than hand-rolled
Effect fetching ([Build from Scratch](https://react.dev/learn/build-a-react-app-from-scratch#data-fetching)).
The template ships with `main.tsx` wrapping `<App />` in `<StrictMode>`.

### Full-stack with Next.js

```bash
npx create-next-app@latest
```

Next.js 16.5 (currently 16.5.3; 16.5 released 2026-12-02) is the React team’s
reference full-stack framework and the most complete RSC implementation. Its
App Router defaults to Server Components and provides routing, data loading,
Server Functions, caching, metadata, and deployment conventions. React
Compiler support is stable but opt-in: install `babel-plugin-react-compiler`
and set `reactCompiler: true` in `next.config.ts`
([Next.js React Compiler docs](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler)).
Details live in the Next.js domain; this note only
covers the React boundary.

### React Router 8

```bash
npx create-react-router@latest
```

React Router v8.0.0 shipped 2026-06-17; npm `latest` is 8.5.5. v8 is a
non-breaking upgrade from v7 with a modern baseline: Node 22.22+, React 19.2.7+,
Vite 7+, ESM-only. `react-router-dom` is removed: import routers and hooks from
`react-router` and DOM-specific APIs (`RouterProvider`, `HydratedRouter`) from
`react-router/dom` ([React Router v8](https://remix.run/blog/react-router-v8),
[Upgrading from v7](https://reactrouter.com/upgrading/v7)). The React Router
docs still call it "React Router v7" on the react.dev framework page as of
2026-12-30; the installed package and the v8 announcement are authoritative.

### Other entry points

- **React Native:** use Expo (`npx create-expo-app@latest`); out of scope here.
- **Existing app:** add React with Vite or incrementally; there is no reason to
  start from CRA. For a server-rendered paginated site, prefer a framework over
  hand-wiring SSR.
- **Remotion (video):** start with `npx create-video@latest`; see the
  Remotion domain.

## Routing choices

Plain React has no router. The choice is architectural:

| Need | Choice | Notes |
|---|---|---|
| SPA with client routes | React Router 8 declarative mode (`BrowserRouter`) | Smallest API; `Link`, `NavLink`, `useNavigate`, `useLocation` |
| SPA/data app with loaders/actions | React Router 8 data mode (`createBrowserRouter` + `RouterProvider`) | Route objects with `loader`, `action`, `useFetcher` |
| File routes, SSR/SSG, loaders, RSC optional | React Router 8 framework mode (`create-react-router`) | Vite plugin; type-safe route modules; SPA/SSR/static strategies |
| Full-stack, RSC-first | Next.js 16.5 App Router | Server Components by default; Server Functions; caching |
| Full-stack alternative | TanStack Start (beta at verification) | Vite + TanStack Router; noted by React docs as emerging |

- React Router 8 has three modes (declarative, data, framework), all sharing
  `react-router`; pick based on how much router/data behavior you want
  ([Picking a Mode](https://reactrouter.com/start/modes)). The docs’ decision
  advice: framework mode for new full apps, data mode for loader/action control,
  declarative mode for simple routing.
- RSC support in React Router is opt-in and still unstable at verification;
  Next.js App Router is the complete RSC implementation
  ([React Router v8](https://remix.run/blog/react-router-v8)).
- React Router v6 and Remix v2 are EOL; v7 receives security fixes only as of
  v8. Nuxt’s file-based routing and loaders map to Next.js App Router or React
  Router framework mode, not to a React built-in.

## Styling

React does **not** prescribe how CSS is authored
([Quick Start: Adding styles](https://react.dev/learn#adding-styles)). Current
options, in rough order of preference for new React apps:

- **Plain CSS + `className`.** Vite/Next import CSS directly; simple and
  runtime-free.
- **CSS Modules.** `*.module.css`, locally scoped class names; built into Vite
  and Next.js. This is the closest replacement for Vue’s `<style scoped>`.
- **Tailwind CSS 4.** Utility classes; in Vite use `@tailwindcss/vite`, in
  Next.js the framework’s Tailwind setup. See the
  Tailwind CSS domain.
- **CSS-in-JS** (styled-components 6.x, Emotion, vanilla-extract, Panda CSS).
  Runtime CSS-in-JS adds a client runtime and requires extra care with Server
  Components; check the library’s RSC guidance before adopting. Next.js keeps a
  [CSS-in-JS guide](https://nextjs.org/docs/app/guides/css-in-js).
- **Inline `style={{...}}`** for dynamic values only; no pseudo-classes or
  media queries. `style` keys are camelCase.
- **Component libraries** (MUI, Mantine, shadcn/ui, etc.) are an ecosystem
  choice; check React 19/RSC compatibility rather than assuming it.

React 19 can also hoist `<link rel="stylesheet" precedence="...">` and
`<style href precedence>` rendered anywhere in the tree, deduplicate them, and
block Suspense reveal until they load
([React 19: stylesheets](https://react.dev/blog/2024/12/05/react-19#support-for-stylesheets)).
This is useful for component libraries; application CSS still typically uses
the bundler.

## TypeScript integration

- Every file with JSX uses `.tsx`; `tsconfig` needs `"jsx": "react-jsx"` and
  `@types/react` / `@types/react-dom`. The Vite template uses
  `moduleResolution: "bundler"`, `verbatimModuleSyntax: true`, `noEmit: true`,
  and `target: "es2023"` ([create-vite template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts)).
  With `verbatimModuleSyntax`, import types with `import type`.
- **Type props at the boundary**; let inference do the rest. React docs use
  plain functions with a typed props object, not `React.FC`
  ([Using TypeScript](https://react.dev/learn/typescript)). `React.FC` is still
  valid, but it adds little and historically hid `children`; explicit props are
  clearer.
- **Children:** `children: ReactNode`; `PropsWithChildren<Props>` when a
  wrapper adds nothing else. Avoid `JSX.Element` for anything that may be
  `null`, a string, or an array.
- **Events:** `React.ChangeEvent<HTMLInputElement>`,
  `React.FormEvent<HTMLFormElement>`, `React.MouseEvent<HTMLButtonElement>`;
  or derive from `ComponentProps<'button'>['onClick']`.
- **Generic/reusable components:** keep generics on the component or the props
  type; `ComponentProps<'input'>` composes intrinsic props without redeclaring
  them.
- **Discriminated unions** model mutually exclusive state and props; add an
  exhaustiveness `never` check where a missing branch would be a bug. TypeScript
  checks are compile-time only; validate runtime data (Zod 4.x, etc.) at
  network/server boundaries.
- **React 19 type changes to know:** `useRef` now requires an argument
  (`useRef<HTMLInputElement>(null)`); ref callbacks returning a value are
  treated as cleanup functions, so use a block body; `ReactElement` props
  default to `unknown`; the global `JSX` namespace moved to `React.JSX`
  ([Upgrade Guide: TypeScript changes](https://react.dev/blog/2024/04/25/react-19-upgrade-guide#typescript-changes)).
  `ref` is typed as a prop on function components.
- TypeScript 7.1.2 is current and is what create-vite pins; see the
  TypeScript domain. Vite does not type-check.

## Testing

Use two layers:

1. **Component/unit tests:** [Vitest](https://vitest.dev/guide/) 5.1.2 +
   jsdom 31.3.0 + [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
   16.3.3 + `@testing-library/user-event` 14.6.15 + `@testing-library/jest-dom`
   8.0.0. RTL 16 supports React 19; do not use the removed
   `react-dom/test-utils` helpers. `act` is exported from `react`.
2. **End-to-end tests:** [Playwright](https://playwright.dev/docs/intro)
   1.66.1 (`@playwright/test`) for real-browser journeys, auth, and
   server/client boundaries. See web/browser-automation.md
   for the store’s Playwright conventions.

```ts
// vite.config.ts (test section)
test: {
  environment: 'jsdom',
  globals: true, // RTL auto-cleanup hooks afterEach when globals exist
  setupFiles: ['./vitest.setup.ts'], // import '@testing-library/jest-dom/vitest'
}
```

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { expect, it } from 'vitest'
import { SaveButton } from './SaveButton'

it('submits the form', async () => {
  const user = userEvent.setup()
  render(<SaveButton />)
  await user.click(screen.getByRole('button', { name: 'Save' }))
  expect(await screen.findByRole('status')).toHaveTextContent('Saved')
})
```

- **Query the way users perceive the UI:** roles, labels, accessible names,
  visible text. Avoid `container.querySelector` and state internals. Test
  behavior and contracts, not component structure.
- **`user-event` over `fireEvent`** for realistic typing/clicking.
- **Async UI:** `findBy*`/`waitFor`; do not assert immediately after an Action
  or a Suspense reveal.
- **StrictMode:** the Vite template wraps the app in `<StrictMode>`, but RTL
  does not by default. Wrap a test tree in `<StrictMode>` when you specifically
  want double-effect coverage; otherwise test under the same provider setup the
  app uses (custom `render` wrapper).
- **Actions/Server Functions:** in component tests, call a client Action or a
  mocked Server Function directly; mock network at the boundary (MSW 3.x) or
  the module. Do not assert that a network request shape is an implementation
  detail unless it is the contract.
- Run `tsc --noEmit` (or `tsc -b`) in CI: Vite/Vitest do not type-check.
- See web/testing.md for Vitest/Playwright configuration
  shared with the Vue/Nuxt stack.

## Upgrading from React 18

React 19 removed or deprecated several long-standing APIs
([Upgrade Guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)):

- **Removed:** `propTypes` (silently ignored) and `defaultProps` for function
  components; legacy Context (`contextTypes`/`getChildContext`); string refs;
  `ReactDOM.render`, `ReactDOM.hydrate`, `unmountComponentAtNode`,
  `findDOMNode`; `react-dom/test-utils` (use `act` from `react`);
  `react-test-renderer/shallow`. The new JSX transform (`react-jsx`) is
  required.
- **Changed:** errors in render are not re-thrown; Suspense and hydration error
  reporting improved; ref callbacks may return cleanup functions; `useRef`
  requires an initial argument in TypeScript; `ReactElement` props default to
  `unknown`; JSX namespace is `React.JSX`.
- **`forwardRef`:** still works, but new function components should take
  `ref` as a prop; `forwardRef` is marked deprecated and will be removed in a
  future release ([forwardRef](https://react.dev/reference/react/forwardRef)).
- **`<Context>`:** render `<ThemeContext value={...}>` directly; `<Context.Provider>`
  still works but is on the path to deprecation
  ([React 19: Context as a provider](https://react.dev/blog/2024/12/05/react-19#context-as-a-provider)).
- Run the official `react-19` codemods where available, then the Compiler’s
  ESLint rules; do not mix a React 19 upgrade with a state-management rewrite.

## Release map

| Release | Date | Headline changes |
|---|---|---|
| React 19.0 | 2024-12-05 | Actions, `useActionState`, `useOptimistic`, `use`, form Actions, `useFormStatus`, ref as prop, `<Context>` provider, document metadata/stylesheets/preload, ref cleanup functions |
| React 19.1 | 2025 | Minor release and fixes (not covered in detail here) |
| React 19.2 | 2025-10-01 | `<Activity>`, `useEffectEvent`, `cacheSignal`, React Performance Tracks, partial pre-rendering, Suspense batching, `eslint-plugin-react-hooks` v6 |
| React Compiler 1.0 | 2025-10-07 | First stable Compiler; compiler-powered lint rules in `eslint-plugin-react-hooks`; incremental adoption |
| React 19.3 | 2026-09-09 | Stable `<ViewTransition>` + `addTransitionType`, Fragment Refs, `browser()`, Trusted Types, `<Context>` rendered directly in Server Components, independent Transition rendering, StrictMode Effect double-invocation during hydration |
| React 19.3.1 | 2026-10-14 | Patch: RSC transport protocol improvement |

[React Versions](https://react.dev/versions) is the canonical index; the
[CHANGELOG](https://github.com/react/react/blob/main/CHANGELOG.md) has every
patch.

## Sources

- [React documentation](https://react.dev/)
- [Thinking in React](https://react.dev/learn/thinking-in-react)
- [Render and Commit](https://react.dev/learn/render-and-commit)
- [Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [Creating a React App](https://react.dev/learn/creating-a-react-app)
- [Build a React App from Scratch](https://react.dev/learn/build-a-react-app-from-scratch)
- [React Versions](https://react.dev/versions)
- [React 19 release](https://react.dev/blog/2024/12/05/react-19)
- [React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)
- [React 19.2 release](https://react.dev/blog/2025/10/01/react-19-2)
- [React 19.3 release](https://react.dev/blog/2026/09/09/react-19-3)
- [Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)
- [React Compiler](https://react.dev/learn/react-compiler), [Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1)
- [React Server Components](https://react.dev/reference/rsc/server-components)
- [StrictMode](https://react.dev/reference/react/StrictMode)
- [Fragment](https://react.dev/reference/react/Fragment)
- [forwardRef](https://react.dev/reference/react/forwardRef)
- [React Router modes](https://reactrouter.com/start/modes), [React Router v8 announcement](https://remix.run/blog/react-router-v8), [v7→v8 upgrade guide](https://reactrouter.com/upgrading/v7)
- [Next.js 16.5](https://nextjs.org/blog/next-16-5), [Next.js React Compiler config](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler)
- [create-vite](https://github.com/vitejs/vite/tree/main/packages/create-vite)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/), [Setup](https://testing-library.com/docs/react-testing-library/setup), [Vitest](https://vitest.dev/guide/)
