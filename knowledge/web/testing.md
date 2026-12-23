# Unit and component testing

> Last verified: 2026-12-17 · Applies to: Vitest 5.1.2, Vue Test Utils 2.6.0, @nuxt/test-utils 4.5.0 · Status: verified
> Sources: [Vitest guide](https://vitest.dev/guide/), [Vitest 5 migration](https://vitest.dev/guide/migration), [Vitest browser mode](https://vitest.dev/guide/browser/), [Vue Test Utils guide](https://test-utils.vuejs.org/guide/), [Vue Test Utils API](https://test-utils.vuejs.org/api/), [Pinia testing](https://pinia.vuejs.org/cookbook/testing.html), [Nuxt testing](https://nuxt.com/docs/getting-started/testing)

Use unit/component tests for fast feedback on logic and component contracts.
Use Playwright for the critical user journeys that need a real browser and
full application stack. They are complementary, not substitutes.

## Vitest

Vitest is the Vite-native test runner. It reuses the Vite config/plugins and
supports TypeScript, ESM, snapshots, mocking, coverage, and browser mode.

Vitest 5 requires Vite >=6.4 and Node >=22.12. `vite` is now a required peer
dependency rather than a direct dependency of Vitest; npm, pnpm, Bun, and Deno
install peer dependencies automatically, while Yarn users must add `vite`
explicitly. `clearMocks` is enabled by default in Vitest 5.

```bash
npm install -D vitest jsdom
```

```ts
import { defineConfig } from 'vitest/config'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  test: {
    environment: 'jsdom',
  },
})
```

- Put the `test` block in `vite.config.ts` or a dedicated `vitest.config.ts`.
  Vitest rereads the Vite configuration, so plugin behavior matches the app.
- Use `environment: 'jsdom'` or `'happy-dom'` for DOM code; install the chosen
  environment package. Use `node` for pure logic where possible.
- Test files commonly use explicit imports:

```ts
import { describe, expect, it } from 'vitest'

describe('add', () => {
  it('adds two numbers', () => {
    expect(1 + 1).toBe(2)
  })
})
```

- `vi.fn()`, `vi.spyOn()`, and `vi.mock()` cover spies, stubs, and module
  mocks. Mock at the dependency boundary; do not mock the thing under test.
- `vi.useFakeTimers()` makes time deterministic. For async tests, use
  `flushPromises()`/`vi.waitFor()` instead of arbitrary sleeps.
- Snapshots are useful for stable serialized output. Do not snapshot entire
  DOM trees or huge objects merely because the tool allows it.
- Coverage, UI mode, and browser mode are available. Browser mode runs
  component tests in a real browser (with Playwright as a provider) and is
  useful for layout/browser-only behavior, but it is slower than a DOM shim.
- Run `vitest --typecheck` (or configure typechecking) when type-level
  tests/compilation are part of the contract.

## Vue Test Utils

`@vue/test-utils` 2.x targets Vue 3. Use `mount` for the component and its
real children; use `shallowMount` when child components should be stubbed.

```ts
import { mount } from '@vue/test-utils'
import Counter from './Counter.vue'

it('increments', async () => {
  const wrapper = mount(Counter)
  await wrapper.get('button').trigger('click')
  expect(wrapper.text()).toContain('1')
})
```

Common API:

| Task | API |
|---|---|
| Mount/shallow mount | `mount(Component, options)` / `shallowMount(...)` |
| Props | `mount(Component, { props: { ... } })` or `wrapper.setProps(...)` |
| Slots | `slots: { default: '...', named: '...' }` or scoped slot functions |
| Global plugins | `global: { plugins: [...], provide: {...}, stubs: {...} }` |
| DOM lookup | `wrapper.get(selector)` / `wrapper.find(selector)` / `findAll` |
| Interaction | `trigger('click')`, `setValue()`, `setChecked()` |
| Events | `await wrapper.emitted('submit')` |
| Async settle | `await nextTick()`, `await flushPromises()` |

- Assert rendered text, attributes, accessible roles, and emitted events.
  Avoid reaching into internal component instance state unless testing a
  genuinely internal contract.
- Always await interaction/async settle steps. A click followed by an
  immediate assertion may run before Vue flushes updates.
- Use `global.stubs` to isolate a child component; use `shallowMount` for
  simple cases but mount real children when their interaction matters.
- For Vue Router, install a router with `createMemoryHistory()` in the test.
  For Pinia, create a fresh Pinia and use `setActivePinia`; `@pinia/testing`
  (2.0.3 at verification, requiring Pinia >=4.1.1) can stub actions.
- For `<Teleport>` targets, attach the test component to a container or stub
  Teleport. For transitions, assert the final DOM state rather than timing
  internals.
- For Nuxt components/pages, use `@nuxt/test-utils` (`mountSuspended`,
  `createPage`, etc.) so auto-imports, plugins, and routing behave like the
  app. Do not hand-mount Nuxt pages with plain Vue Test Utils unless you
  deliberately test the component in isolation.

## Choosing test levels

| Target | Tool | Notes |
|---|---|---|
| Pure functions, parsers, reducers | Vitest | Fast; no DOM |
| Composables and store logic | Vitest (+ Pinia/Vue Test Utils where needed) | Prefer testing observable behavior |
| Vue component contract | Vitest + Vue Test Utils (jsdom/happy-dom) | Props, slots, events, rendered states |
| Browser/layout behavior | Vitest browser mode or Playwright component tests | Real browser; slower |
| Full user journeys, auth, API integration | Playwright | See [browser-automation.md](browser-automation.md) |
| Nuxt pages/components | `@nuxt/test-utils` + Playwright | Run inside the Nuxt app context |

## Test design

- Test behavior and public contracts, not implementation details. Refactoring
  internals should not require rewriting behavior tests.
- Mock external services at the boundary; use real implementations for the
  code whose behavior you are verifying.
- Keep tests deterministic: fixed time, fixed random seed, isolated
  filesystem/database state. Clean up after each test.
- Use accessible queries and labels in component tests; this doubles as a
  smoke check for accessibility.
- Use one assertion theme per test and descriptive names.
- Use coverage to find untested branches, not as a target to maximize.
- The TypeScript tooling caveat still applies: `vue-tsc` type-checking of Vue
  projects at verification uses TypeScript 6, not TypeScript 7. See
  [typescript.md](../typescript/typescript.md).

## Sources

- [Vitest Guide](https://vitest.dev/guide/)
- [Migrating to Vitest 5](https://vitest.dev/guide/migration)
- [Vitest Browser Mode](https://vitest.dev/guide/browser/)
- [Vue Test Utils Guide](https://test-utils.vuejs.org/guide/)
- [Vue Test Utils API](https://test-utils.vuejs.org/api/)
- [Pinia testing](https://pinia.vuejs.org/cookbook/testing.html)
- [Nuxt testing](https://nuxt.com/docs/getting-started/testing)
