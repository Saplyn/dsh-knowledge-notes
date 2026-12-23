# Web development

> Last verified: 2026-12-17 · Applies to: Node 26 LTS, npm 12, Bun 1.4, Deno 2.9, Vue 3.5, Vue Router 5, Pinia 4, Nuxt 4.7, Tailwind CSS 4.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Vue Test Utils 2.6, Nuxt UI 4.13, Playwright 1.66, Puppeteer 26.2, Anime.js 5.1, Mermaid 13 · Status: verified
> Sources: [Vue](https://vuejs.org/), [Nuxt](https://nuxt.com/), [Node.js](https://nodejs.org/), [Tailwind CSS](https://tailwindcss.com/), [Playwright](https://playwright.dev/), [Mermaid](https://mermaid.js.org/)

Focused, project-agnostic reference for building web applications with the
JavaScript/TypeScript ecosystem. It is not a tutorial on HTML, CSS, JavaScript,
or TypeScript, and it does not cover every library. It records current choices,
patterns, and traps for the tools below. Each topic note starts from the
official documentation and links to it.

## Start here

- New to this stack: pick the runtime note, then Vite and TypeScript, then Vue
  or Nuxt, then the router and store notes if the app needs them.
- Building a Vue SPA: [vite.md](vite.md), [vue.md](vue.md),
  [vue-router.md](vue-router.md), [pinia.md](pinia.md),
  [tailwindcss.md](tailwindcss.md), [nuxt-ui.md](nuxt-ui.md).
- Building a full-stack app: [nuxt.md](nuxt.md), [typescript.md](typescript.md),
  [tailwindcss.md](tailwindcss.md), [nuxt-ui.md](nuxt-ui.md).
- Testing: [testing.md](testing.md) for unit/component tests and
  [browser-automation.md](browser-automation.md) for browser automation and E2E.
- Icons, animation, or diagrams: [icones.md](icones.md),
  [animejs.md](animejs.md), [mermaid.md](mermaid.md).
- SQLite from Node/Bun/Deno: [sqlite-javascript.md](../sql/sqlite-javascript.md).
- Packaging a frontend for desktop or mobile: [Tauri setup](../tauri/setup.md).

## Stack map

| Layer | Main choices | Choose when |
|---|---|---|
| Runtime | Node.js LTS, Bun, Deno | Node for default compatibility; Bun for an all-in-one toolchain; Deno for permissions and TypeScript-first work |
| Package manager / registry | npm, JSR | npm for the broadest ecosystem; JSR for TypeScript-first ESM packages; use one package manager per repo |
| Language | JavaScript, TypeScript | Use TypeScript for typed code; transpile and type-check are separate steps |
| Build/dev server | Vite | Default for Vue; Nuxt configures Vite internally |
| UI framework | Vue, Nuxt | Plain Vue for client SPAs; Nuxt for SSR, SEO, file routing, and server routes |
| UI components | Nuxt UI | Tailwind-based accessible components for Vue and Nuxt |
| Routing / state | Vue Router, Pinia | SPA routing and shared app state; Nuxt provides its own routing and can use Pinia |
| Styling | Tailwind CSS | Utility-first styling and design tokens |
| Unit/component tests | Vitest + Vue Test Utils | Fast feedback for logic and component contracts |
| Browser automation | Playwright, Puppeteer | Playwright for cross-browser E2E tests; Puppeteer for Chrome-centric automation, screenshots, or PDFs |
| Icons | Icones + Iconify | Finding and rendering icons |
| Animation | Anime.js | JavaScript-driven UI and SVG animation |
| Diagrams | Mermaid | Text-to-diagram documentation |

## Verified versions

Snapshot taken during verification. Versions move; check the current package
and documentation before acting on version-sensitive details. If a project's
version is materially newer than this snapshot (a new major or several minor
releases), check current official docs and refresh the relevant note before
relying on it.

| Tool | Version at verification |
|---|---|
| Vue | 3.5.47 |
| Vue Router | 5.7.2 |
| Pinia | 4.1.1 |
| Nuxt | 4.7.1 |
| Tailwind CSS | 4.3.5 |
| Node.js | 26.15.0 LTS |
| npm | 12.2.3 |
| Bun | 1.4.5 |
| Deno | 2.9.9 |
| Vite | 8.4.4 |
| TypeScript | 7.0.2 (6.0.3 for `vue-tsc` at verification) |
| Vitest | 5.1.2 |
| Vue Test Utils | 2.6.0 |
| Nuxt UI | 4.13.3 |
| Playwright | 1.66.0 |
| Puppeteer | 26.2.0 |
| Anime.js | 5.1.0 |
| Mermaid | 13.0.0 |

Local toolchain at verification: Node 26.13.1, npm 11.20.0, Bun 1.4.4, Deno
2.9.8. Node 27 was still in alpha; the Node 26 line was the current LTS.

## Local environment

- Node versions on this machine are managed with [fnm](https://github.com/Schniz/fnm) 1.39.0. The
  active/default version at verification was v26.13.1; `fnm list` also showed
  v26.15.0 (`lts-latest`) and v27 alpha builds.
- zsh loads `fnm env --use-on-cd --version-file-strategy=recursive`, so an
  interactive shell may auto-switch from `.node-version`/`.nvmrc` files.
  Agent and other non-interactive shells may not run that hook: check
  `fnm current`, then use `fnm use <version>` or
  `fnm exec --using=<version> -- <command>` for a project-specific version.
- Before installing packages or running project scripts, check which Node
  version is active. A project's `engines.node` and version files are cues.

## Topic index

| Topic | Use it for |
|---|---|
| [runtime-and-packages.md](runtime-and-packages.md) | Node/Bun/Deno, npm/JSR, module format, TypeScript execution |
| [vite.md](vite.md) | Vite 8 dev server, config, env, TypeScript, build, plugins |
| [typescript.md](typescript.md) | Type modelling, narrowing, tsconfig, TypeScript 7 and tooling compatibility |
| [vue.md](vue.md) | Vue overview, API styles, progressive usage, project tooling, current features and production rules |
| [vue-router.md](vue-router.md) | Vue Router 5, guards, file-based routing, data loaders |
| [pinia.md](pinia.md) | Stores, composition, SSR, testing |
| [nuxt.md](nuxt.md) | Nuxt app structure, data fetching, server routes, rendering |
| [tailwindcss.md](tailwindcss.md) | Tailwind v4 overview: Vite setup, CSS-first theme, class detection, variants, reusable components, performance; links to detailed notes |
| [nuxt-ui.md](nuxt-ui.md) | Nuxt UI overview, install (Nuxt/Vue/Vite), theming, CSS tokens, customization priority, icons, SSR, links to subsystem notes |
| [nuxt-ui-tooling.md](nuxt-ui-tooling.md) | Nuxt UI tooling: Theme Studio and export, official nuxt-ui skill, browser Ask, MCP tools, Markdown docs |
| [testing.md](testing.md) | Vitest, Vue Test Utils, Nuxt tests, test strategy |
| [browser-automation.md](browser-automation.md) | Playwright, Puppeteer, locators, fixtures, CI |
| [animejs.md](animejs.md) | Anime.js animation, timelines, stagger, scope |
| [icones.md](icones.md) | Icones/Iconify search, Vue/Nuxt/Tailwind usage, SSR and licensing |
| [mermaid.md](mermaid.md) | Mermaid syntax, v13 migration, Vue integration, security |
| [vue-ssr-production.md](vue-ssr-production.md) | SSR/SSG, hydration, performance, accessibility, security and production deployment |
| [vue-reactivity.md](vue-reactivity.md) | Reactive state, ref/reactive, computed, watchers, cleanup, unwrapping and reactivity performance |
| [vue-composables.md](vue-composables.md) | Composables, reactive inputs, cleanup, provide/inject, custom directives, plugins and testing |
| [vue-components.md](vue-components.md) | SFCs, templates, props, events, v-model, slots, attributes, provide/inject, async and built-in components, lifecycle |
| [nuxt-ui-forms.md](nuxt-ui-forms.md) | Nuxt UI forms: UForm/UFormField, schema and custom validation, errors, AuthForm, FileUpload |
| [nuxt-ui-tables.md](nuxt-ui-tables.md) | Nuxt UI tables: UTable/TanStack Table, sorting, filtering, pagination, selection, expansion, Listbox, Tree |
| [nuxt-ui-overlays.md](nuxt-ui-overlays.md) | Nuxt UI overlays and shortcuts: UApp, useOverlay, useToast, Modal/Slideover/Drawer, CommandPalette, defineShortcuts, useTour |
| [nuxt-ui-layouts.md](nuxt-ui-layouts.md) | Nuxt UI layouts and navigation: dashboard shell, Header/Footer/Sidebar, Page components, navigation wiring |
| [nuxt-ui-chat-editor-chart.md](nuxt-ui-chat-editor-chart.md) | Nuxt UI chat/editor/charts: Chat* with Vercel AI SDK, Editor* with TipTap 3, UChart with TanStack Charts |
| [javascript-naming.md](javascript-naming.md) | JavaScript/TypeScript naming conventions: identifiers, constants, files; Vue component, prop, event, composable, directive and Pinia store naming; React component, hook, state and event naming; TypeScript and lint enforcement |
| [tailwindcss-custom-styles.md](tailwindcss-custom-styles.md) | Custom styles: arbitrary values/properties, @layer, @utility (simple and functional), @custom-variant, @apply/@reference, functions and directives |
| [tailwindcss-variants.md](tailwindcss-variants.md) | Variants and states: hover/focus, group/peer/in, ARIA/data, dark mode, responsive breakpoints, container queries, arbitrary and custom variants |
| [tailwindcss-theme.md](tailwindcss-theme.md) | Theme variables and design tokens: @theme namespaces, extending/overriding, inline/static, keyframes, sharing, consuming tokens |
| [tailwindcss-upgrade.md](tailwindcss-upgrade.md) | Upgrading from v3: upgrade tool, PostCSS/Vite/CLI packages, renamed and removed utilities, default behavior changes, RTL and variant changes |

## High-frequency rules

1. Use plain Vue for a client SPA; choose Nuxt when SSR, SEO, file routing, or
   server routes are actually needed.
2. Prefer `<script setup>` and the Composition API in new Vue code. Reuse
   behavior through composables.
3. Do not destructure reactive objects or stores without `toRefs` /
   `storeToRefs`; in Vue 3.5 destructured props stay reactive, but watchers and
   composables still need getters for reactivity.
4. Use Pinia for shared application state. Keep component-local state local and
   use the framework's data-fetching layer for server data.
5. In Nuxt, use `useFetch` / `useAsyncData` for render-time data and `$fetch`
   for events and mutations. Avoid duplicate server and client fetches.
6. Default to Node LTS and npm; choose Bun for speed or an all-in-one toolchain,
   and Deno for permissions or TypeScript-first work, after checking
   compatibility. One package manager and one lockfile per repo.
7. Prefer ESM for new projects. Pinia 4, Mermaid 13, and JSR packages are
   ESM-only.
8. With Tailwind, use theme tokens and complete static class names. Do not
   build class strings dynamically.
9. Use Playwright for cross-browser E2E; use Puppeteer for Chrome-centric
   automation, screenshots, and PDFs. Prefer accessible locators and
   auto-waiting over sleeps.
10. Respect `prefers-reduced-motion` for animations, and guard browser APIs
    when code runs during SSR.
11. Use a current LTS runtime and a lockfile, and check versions before copying
    version-sensitive advice.
12. Vite is a dev/build tool, not a type checker. Run `vue-tsc --noEmit` or
    `tsc --noEmit` separately. At verification `vue-tsc` still requires
    TypeScript 6 even though TypeScript 7 is current.
13. Use Vitest + Vue Test Utils for unit/component tests; use Playwright for
    full browser E2E. Test behavior, not implementation details.
14. Nuxt UI builds on Tailwind v4 and requires `<UApp>` for toasts, tooltips,
    and programmatic overlays. Prefer theme tokens and `ui` props over
    forking component source.

## Starting resources

These are the resources supplied while the domain was created. The notes
distill them; use the links for current details.

**Frontend:** [Vue](https://vuejs.org/), [Vue Router](https://router.vuejs.org/),
[Pinia](https://pinia.vuejs.org/), [Nuxt](https://nuxt.com/),
[Tailwind CSS](https://tailwindcss.com/), [Anime.js](https://animejs.com/),
[Mermaid](https://mermaid.js.org/), [Icônes](https://icones.js.org/)

**Runtime and tooling:** [Node.js](https://nodejs.org/), [Bun](https://bun.sh/),
[Deno](https://deno.com/), [npm](https://www.npmjs.com/), [JSR](https://jsr.io/),
[Playwright](https://playwright.dev/), [Puppeteer](https://pptr.dev/)

**Discovery:** [Awesome JavaScript](https://github.com/sorrycc/awesome-javascript)
is a curated, category-organized list of libraries, tools, and learning
resources. It marks paid and archived entries. It is large; use its table of
contents or search, and check each candidate's activity, license, bundle cost,
and maintenance before adopting it.

Each topic note lists the additional sources it used, including official blogs
and release notes.

**Follow-up research:** [Vite](https://vite.dev/),
[TypeScript](https://www.typescriptlang.org/), [Vitest](https://vitest.dev/),
[Vue Test Utils](https://test-utils.vuejs.org/), and
[Nuxt UI](https://ui.nuxt.com/) were studied after the initial pass.
For Nuxt UI tooling, see the official [Theme Studio](https://ui.nuxt.com/theme),
[Skills guide](https://ui.nuxt.com/docs/getting-started/ai/skills), and
[MCP guide](https://ui.nuxt.com/docs/getting-started/ai/mcp).

## Adjacent topics not covered yet

These are deliberate follow-ups rather than hidden gaps:

- JavaScript language fundamentals and MDN/web-platform basics
- Browser platform: HTML/CSS, DOM, Web APIs, accessibility, security, performance
- Back-end frameworks, general databases beyond SQLite, authentication, and
  deployment (SQL/SQLite is covered in the [SQL domain](../sql/README.md))
- Advanced Vite plugin development and build/performance tuning
- Deeper coverage of Nuxt modules/layers, Nuxt UI component patterns, Anime.js,
  Mermaid, Icones, and browser automation APIs
