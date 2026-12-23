# Vue SSR and production

> Last verified: 2026-12-18 · Applies to: Vue 3.5 (3.5.48) · Status: verified
> Sources: [Server-Side Rendering](https://vuejs.org/guide/scaling-up/ssr.html), [Performance](https://vuejs.org/guide/best-practices/performance.html), [Accessibility](https://vuejs.org/guide/best-practices/accessibility.html), [Security](https://vuejs.org/guide/best-practices/security.html), [Production Deployment](https://vuejs.org/guide/best-practices/production-deployment.html), [Ways of Using Vue](https://vuejs.org/guide/extras/ways-of-using-vue.html), [Rendering Mechanism](https://vuejs.org/guide/extras/rendering-mechanism.html), [Testing](https://vuejs.org/guide/scaling-up/testing.html)

## Choose the delivery architecture

- **Client-only SPA:** Vue plus Vite, Vue Router and optionally Pinia. Good for
  rich interaction and app-like session depth, but the browser receives little
  HTML until JavaScript loads. Do not choose this for SEO- or
  time-to-content-critical pages when server rendering can be used.
- **SSR:** render the same Vue components on the server into HTML, send that
  markup, then hydrate it into an interactive app on the client. It improves
  time-to-content and initial data fetching, but adds a Node server, two builds
  and code that must run on both server and client.
- **SSG:** pre-render at build time when the data is known at build time. This
  keeps SSR's time-to-content benefit with static hosting and simpler
  deployment, at the cost of a rebuild when content changes. Multi-page SSG can
  ship minimal JavaScript and hydrate interactive islands.
- **Frameworks:** for production SSR/SSG use a Vue framework such as Nuxt, Vike,
  Astro or Quasar. They coordinate server and client builds, routing, data and
  hydration. For a client-only app, plain Vue + Vite is simpler unless the
  framework's other features are needed. See [Nuxt](../nuxt/nuxt.md), [Vue
  Router](vue-router.md) and [Pinia](pinia.md).

Vue can also be embedded as standard Web Components, used as a standalone script
without a build step, and used for desktop/mobile apps through Electron, Wails,
Tauri, Ionic, Quasar or a custom renderer. A build step provides precompiled
templates, scoped CSS, HMR, compiler optimizations and type-checking support.

## Server rendering and hydration

A minimal SSR setup uses `createSSRApp` on the server and
`vue/server-renderer` (`renderToString` or streaming) to produce HTML. The same
app factory must run in the browser with `createSSRApp`, where `app.mount()` matches
the existing DOM and attaches event listeners instead of creating nodes from
scratch. Keep application, router and store creation in a shared factory, and
serve the client entry and its assets. Production SSR normally needs coordinated
client and server builds; frameworks handle that setup.

### Writing SSR-friendly code

- Reactivity is disabled on the server. `onMounted`, `onUpdated` and the
  corresponding Options hooks do not run there; only `beforeCreate`/`created`
  run on the server for Options API, while `<script setup>` setup code runs.
- Avoid timers, subscriptions and other side effects that need cleanup in the
  root scope of `<script setup>` or `created`: their unmount hooks will not run
  during SSR. Put browser-only work and cleanup in `onMounted`/`onUnmounted`.
- Do not assume `window`, `document` or other browser globals exist in universal
  code. Lazy-access them in client-only hooks or use universal libraries.
- In SSR, **create the app, router and stores per request**. Module-level
  singletons are shared across requests and can leak user data (cross-request
  state pollution). `app.provide()` and Pinia's SSR support are designed for
  per-request state.
- Hydration mismatches usually come from invalid HTML nesting (for example a
  `<div>` inside a `<p>`), random values, or server/client timezone differences.
  Render random or local-time-dependent UI client-only, or use a seeded generator
  so both runs agree. Vue recovers where it can, but mismatches waste work.
  Vue 3.5 adds selective `data-allow-mismatch` suppression for inevitable cases;
  use stable IDs from `useId()` instead of hard-coded duplicate IDs in reusable
  components.
- Custom directives are ignored during SSR unless they implement `getSSRProps`.
  Teleports are not part of the rendered app string: inject them using the SSR
  context's `teleports` map, or avoid them until mounted. Prefer a dedicated
  target container over `body`; Vue 3.5's deferred `<Teleport>` resolves targets
  later in the same mount/update tick.

## Performance

Measure before optimizing. PageSpeed Insights and WebPageTest measure production
load performance; Chrome DevTools' Performance panel and Vue DevTools inspect
runtime work. `app.config.performance` enables Vue performance markers in
Chrome DevTools.

### Load performance

- Use SSR, SSG or server rendering for content users need immediately; do not
  ship an empty client-only shell when time-to-content or SEO is critical.
- Use a modern build for tree-shaking and precompiled templates. Shipping the
  runtime compiler adds roughly 14 kB min+gzip and runtime compilation cost.
  Prefer ESM/tree-shakable dependencies such as `lodash-es` over monolithic
  bundles, and check the actual build size.
- Split code with dynamic `import()` and lazy route components. Use
  `defineAsyncComponent` for component trees that are not needed initially;
  avoid making the first screen wait on nonessential chunks.
- Add a bundle analyzer or size check to catch heavy dependencies before they
  affect users.

### Update performance

- Keep props passed to child components stable. Computing `active` in the
  parent instead of passing a shared `activeId` to every item can prevent every
  item from updating when one changes.
- `v-once` skips future updates for a subtree whose content never changes;
  `v-memo` skips updates of large lists/subtrees when declared dependencies are
  unchanged. Use them only after measuring.
- In Vue 3.4+, computed values trigger effects only when their result changes.
  Avoid creating a new object on every compute if the relevant fields are
  unchanged; compare with the previous value and reuse it.
- Virtualize very large lists instead of rendering thousands of DOM nodes.
  `shallowRef`/`shallowReactive` avoid deep proxying for large immutable or
  external state; replace the root to trigger an update.
- Avoid unnecessary component wrappers and renderless components in large lists;
  component instances are more expensive than plain DOM nodes. Use composables
  for logic reuse when no extra layout instance is needed.

Vue's template compiler generates render functions and adds hints such as
cached static nodes, patch flags and tree-flattened blocks. This "compiler-informed
virtual DOM" lets the runtime skip static subtrees and update only dynamic parts;
the same hints speed up SSR hydration. Render functions/JSX remain available for
highly dynamic components.

## Accessibility

- Put a skip link at the top of each page and move focus to the top after route
  changes. Use real heading levels in order, landmark elements/roles, and
  semantic forms with explicit `label for`/`id` associations.
- Use `aria-label` or `aria-labelledby` when visible text does not label a
  control; link instructions with `aria-describedby`. Avoid placeholder-only
  labels, and use `useId()` for IDs in reusable label/input components to keep
  instances unique.
- Use `type="button"` for non-submit buttons. Decorative icons can be
  `aria-hidden="true"` when the accessible name is provided elsewhere; do not
  hide focusable content from assistive technology.
- Prefer native semantic elements over ARIA where possible. Follow WCAG POUR
  principles and WAI-ARIA authoring practices; test keyboard navigation, focus
  order and contrast, not just visual appearance.

## Security

- **Never use non-trusted content as a Vue template.** Templates are compiled
  into JavaScript and can execute arbitrary code, which is especially dangerous
  during SSR. Never mount Vue on nodes containing server-rendered, user-provided
  content.
- Vue escapes interpolation and dynamic attribute values. `v-html` deliberately
  bypasses that escape: only render trusted, sanitized HTML. URL values such as
  `:href` need backend sanitization against `javascript:` URLs; Vue cannot make
  an untrusted destination safe.
- Do not allow user-controlled JavaScript event attributes, `<script>` content
  or arbitrary style injection; CSS can still enable clickjacking. Avoid
  rendering raw user HTML, and use sandboxed iframes when arbitrary HTML is an
  intentional feature.
- Use Content Security Policy and HTTP security headers, handle CSRF and
  authentication on the backend, follow the [SSR-specific security practices](https://vuejs.org/guide/best-practices/security.html#server-side-rendering-ssr),
  and audit third-party dependencies.

## Production deployment

- Build with the production pipeline (`npm run build` for a `create-vue`/Vite
  project). Without a build step, load a `.prod.js` build (for example
  `vue.global.prod.js` or `vue.esm-browser.prod.js`), not the development build.
  A custom build must resolve `vue` to its runtime bundler build, configure
  compile-time feature flags and replace `process.env.NODE_ENV` with
  `"production"`.
- Production removes development warnings, prop/event validation and reactivity
  debugging overhead. Use `app.config.errorHandler` to report runtime errors to
  a service such as Sentry or Bugsnag; configure any such integration before
  mounting.
- Deploy the generated `dist/` (and server output for SSR) with correct cache
  headers and asset URLs. Verify the production build, not only the dev server,
  and run critical E2E journeys against a staging or production-like build.
- For testing strategy, see [unit and component testing](../web/testing.md): Vitest and
  Vue Test Utils for units/components, Playwright for browser journeys, and
  direct or host-component tests for composables. Vite does not type-check;
  run `vue-tsc --noEmit` separately (see [TypeScript](../typescript/typescript.md)).
