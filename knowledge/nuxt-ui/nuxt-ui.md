# Nuxt UI

> Last verified: 2026-12-20 · Applies to: Nuxt UI 4.13.3 (Nuxt 4, Vue 3.5, Tailwind CSS 4) · Status: verified
> Sources: [Nuxt UI documentation](https://ui.nuxt.com/), [llms.txt](https://ui.nuxt.com/llms.txt), [Installation: Nuxt](https://ui.nuxt.com/docs/getting-started/installation/nuxt), [Installation: Vue](https://ui.nuxt.com/docs/getting-started/installation/vue), [Design System](https://ui.nuxt.com/docs/getting-started/theme/design-system), [CSS Variables](https://ui.nuxt.com/docs/getting-started/theme/css-variables), [Customize components](https://ui.nuxt.com/docs/getting-started/theme/components), [Icons](https://ui.nuxt.com/docs/getting-started/integrations/icons/nuxt), [ESLint (Vue)](https://ui.nuxt.com/docs/getting-started/integrations/eslint/vue), [SSR](https://ui.nuxt.com/docs/getting-started/integrations/ssr), [Content](https://ui.nuxt.com/docs/getting-started/integrations/content)

Nuxt UI is a Vue component library that works in Nuxt, plain Vue/Vite, and Laravel/AdonisJS Inertia apps. It is built on Reka UI, Tailwind CSS, and Tailwind Variants, and ships 125+ accessible components plus theming, icons, color mode, i18n, forms, tables, overlays, layouts, chat, editor, and charts. MIT licensed.

## When to use it

It is a good fit when:

- the app is Vue or Nuxt (including Vite + Inertia) and already uses Tailwind CSS;
- you want accessible, prebuilt components rather than styling primitives;
- you need forms, data tables, dashboards, docs sites, landing pages, chat interfaces, rich text, color mode, i18n, or programmatic overlays;
- you want to theme by design tokens and component slots without forking components.

It is a poor fit when:

- the project uses React, Svelte, or Angular (Nuxt UI is Vue-only);
- the project does not want Tailwind CSS (PrimeVue, Element Plus);
- you want Material Design/Ant Design-specific patterns (Vuetify, ant-design-vue) or unstyled headless primitives (Reka UI, Headless UI);
- you want components copied into your repo to own and edit (shadcn-vue);
- you target web, mobile, and desktop from one codebase (Quasar) or need a minimal UI layer.

## Install

**Nuxt:** add the module and Tailwind:

```bash
npm install @nuxt/ui tailwindcss
```

```ts
export default defineNuxtConfig({
  modules: ['@nuxt/ui'],
  css: ['~/assets/css/main.css'],
})
```

```css
@import "tailwindcss";
@import "@nuxt/ui";
```

Wrap `app.vue` in `<UApp>`. Nuxt UI automatically registers `@nuxt/icon`, `@nuxt/fonts`, and `@nuxtjs/color-mode`; do not add those modules separately. Configure them via root-level `icon`, `fonts`, and `colorMode` keys (disable via `ui: { fonts: false }` / `ui: { colorMode: false }`). Nuxt layers get `@source` directives automatically. `@nuxt/content` must be registered after `@nuxt/ui` in `modules`.

**Plain Vue/Vite:** install `@nuxt/ui` and `tailwindcss`, add the `@nuxt/ui/vite` plugin, import both CSS files, and install the Vue plugin:

```ts
import { createApp } from 'vue'
import ui from '@nuxt/ui/vue-plugin'
import App from './App.vue'

createApp(App).use(ui).mount('#app')
```

Wrap the app in `<UApp>` and add `class="isolate"` to the root container (e.g. `<div id="app" class="isolate">`) to scope styles and avoid overlay/stacking-context issues. For Inertia use `ui({ router: 'inertia' })`; for custom navigation set `router: false` and pass a router function to `app.use(ui, { router })`.

For plain Vue, the Vite plugin generates `auto-imports.d.ts` and `components.d.ts` only when Vite runs. On a clean checkout, type-check after the build (not in parallel) so those declarations exist; add the generated files to the tsconfig scope and usually to `.gitignore`. Add the `#build/ui` type aliases (`./node_modules/.nuxt-ui/ui`) for theme type completion.

Vue/Vite plugin options (Nuxt uses the same names under the `ui` key in `nuxt.config.ts`):

- `prefix` (default `U`), `dts` (default true), `components`/`autoImport` (disable auto-imports), `prose`, `scanPackages`, `root` (4.9+, for monorepo/electron-vite roots).
- `theme.colors`: semantic aliases to generate, default `['primary', 'secondary', 'success', 'info', 'warning', 'error']`; each alias emits shades even if unused. Trim to used aliases and keep `error` for form validation styles.
- `theme.transitions` (default true), `theme.defaultVariants` (only defaults that are exactly `primary`/`md` are replaced), `theme.unstyled` (4.9+; removes all theme classes including structural ones), `theme.prefix` (4.2+; match Tailwind's `prefix()` import).
- `router` (4.3+; `true` for vue-router, `false` for plain links, `'inertia'`), `icon` (default icon props and `clientBundle`), `experimental.componentDetection` (Vue 4.11+ / Nuxt 4.1+; restart the dev server after adding a component; pass an array for dynamically used components).
- Nuxt also adds `ui.fonts`, `ui.colorMode`, `ui.prose`/`ui.content`, and `ui.eslint` (4.13+, requires `@nuxt/eslint` and `eslint-plugin-better-tailwindcss`).

## Theming and design system

- Configure design tokens in CSS with Tailwind v4 `@theme` (fonts via `--font-*`, colors via `--color-*`, breakpoints via `--breakpoint-*`, motion via `--ease-*`). Do not create a legacy JS Tailwind config for a new v4 setup.
- Semantic colors are `primary`, `secondary`, `success`, `info`, `warning`, `error`, and `neutral`. They default to green, blue, green, blue, yellow, red, and slate respectively.
- Set colors at runtime under `ui.colors` in `app/app.config.ts` (Nuxt) or in the `ui({ ui: { colors } })` Vite plugin option (Vue). Only colors that exist in the theme can be referenced. Custom colors must be defined with all 50–950 shades under `@theme`; do not map `primary` to a single color such as black/white.
- To add a semantic color (for example `tertiary`), register it under `ui.theme.colors` and then assign a palette in `ui.colors`. `black`/`white` have no shades: set `--ui-primary` directly in CSS per mode.
- Use semantic utilities (`text-default`, `text-muted`, `text-dimmed`, `text-toned`, `text-highlighted`, `text-inverted`, `bg-default`, `bg-muted`, `bg-elevated`, `bg-accented`, `bg-inverted`, `border-default`, `border-muted`, `border-accented`, `border-inverted`) and CSS variables such as `--ui-primary`, `--ui-bg`, and `--ui-border` for light/dark behavior. Prefer these over hard-coded palette shades.
- Each semantic color defaults to shade 500 in light mode and 400 in dark mode; override per mode with `--ui-primary: var(--ui-color-primary-700)` under `:root`/`.dark`.
- Other CSS variables: `--ui-radius` (drives Tailwind's `rounded-xs`…`rounded-3xl` and also affects your own markup), `--ui-container` (`UContainer` max width), `--ui-header-height` (`UHeader` and offsets), `--ui-chart-1`…`--ui-chart-6` (Chart series, 4.12+). Focus outlines (4.9+) follow the component's `color`; override globally with CSS rules outside any `@layer`.
- Components use Tailwind Variants slots and variants. Override priority (highest first): `ui` prop / `class` prop → `UTheme` subtree → global config (`app.config.ts` `ui` or Vite `ui`) → theme defaults. `class` targets the root/base slot; `ui` targets named slots. A slot value can be a function to replace rather than merge default classes: in global config the function replaces the slot's own classes (variants still apply on top); in the `ui` prop it runs after variants and replaces the resolved classes. In Nuxt layers, set a slot function in only one place (Nuxt merges layer config with `defuFn`).
- `Link` and `Icon` have no `ui` prop; use `class`. `UTheme` overrides a subtree without affecting the rest of the app. Read generated theme files for slot names: `.nuxt/ui/<component>.ts` (Nuxt) or `node_modules/.nuxt-ui/ui/<component>.ts` (Vue). Prefer tokens, `defaultVariants`, and global config over copying component source.
- The `UIcon` component and component `icon` props accept Iconify names such as `i-lucide-lightbulb` (`lucide` is the default collection). Install `@iconify-json/{collection}` locally for reliable SSR/offline use and bundle the icons you need. Default component icons are overridable via `appConfig.ui.icons`.
- Color mode components (`UColorModeButton`, `UColorModeSwitch`, `UColorModeSelect`, `UColorModeAvatar`, `UColorModeImage`) are available; Nuxt uses `@nuxtjs/color-mode` and Vue uses VueUse's `useColorMode`. For a custom toggle in Nuxt, wrap `useColorMode` in `<ClientOnly>` to avoid hydration mismatch. The Vue Vite integration enables color mode by default (`colorMode: false` disables it).
- Nuxt UI supports 50+ locales. Pass a locale from `@nuxt/ui/locale` to `<UApp :locale="...">`; use `defineLocale`/`extendLocale` for custom messages. With `@nuxtjs/i18n`, `UApp` follows the current locale and only bundles matching locales; use `useLocaleHead` to propagate `lang`/`dir`. Dynamic locale switching in plain Vue needs `vue-i18n` and a mapping to the locale object.
- ESLint: Vue ships a flat config from `@nuxt/ui/eslint` (requires `eslint-plugin-better-tailwindcss`, `eslint-plugin-vue`, `typescript-eslint`, and an `entryPoint` stylesheet); Nuxt 4.13+ adds it via `ui.eslint: true` with `@nuxt/eslint`. Rules: `no-palette-colors` (warn), `no-conflicting-classes` (warn), `no-unknown-classes` (off), `enforce-logical-properties` (off). It checks `class`, `:ui`, `UTheme`, and the Vite/app.config `ui` config.

## Components and behavior

Focused notes for the large component families:

- [Forms and validation](nuxt-ui-forms.md) — `UForm`/`UFormField`, schema validation, errors, `UAuthForm`, `UFileUpload`.
- [Data tables and lists](nuxt-ui-tables.md) — `UTable` on TanStack Table, sorting/filtering/pagination/selection/expansion, `UListbox`, `UTree`, `UPagination`.
- [Overlays, toasts, and shortcuts](nuxt-ui-overlays.md) — `UApp`, `useOverlay`, `useToast`, Modal/Slideover/Drawer, `UCommandPalette`, `defineShortcuts`, `useTour`.
- [Layouts and navigation](nuxt-ui-layouts.md) — Dashboard shell, `UHeader`/`UFooter`/`USidebar`, `UPage*`, `UNavigationMenu`, docs/landing patterns.
- [Chat, editor, and charts](nuxt-ui-chat-editor-chart.md) — `UChat*` with Vercel AI SDK, `UEditor*` with TipTap 3, `UChart` with TanStack Charts.

Other families: `UCommandPalette`, `UContentSearch`/`UContentNavigation`/`UContentToc`/`UContentSurround` (Nuxt Content sites), `UPricingPlans`/`UPricingTable`, `UCalendar`, `UTimeline`, `UStepper`, `UTabs`, `UAccordion`/`UCollapsible`, `UCarousel`, `UFileUpload`, and the Prose components for Markdown.

- **Overlays:** `useToast`, tooltips, modals, and programmatic overlays rely on the `UApp` wrapper being present. Without it, those features fail at runtime.
- **Accessibility:** components are built on Reka UI with WAI-ARIA patterns, but you still need labels, focus management, keyboard testing, and color-contrast checks in your app.
- **Content integration:** `@nuxt/content` must come after `@nuxt/ui`; add `@source "../../../content/**/*"` in CSS so Tailwind sees classes in Markdown/MDC; `mapContentNavigation` reshapes content navigation for `UBreadcrumb` etc.
- **SSR:** Nuxt SSR works out of the box. Plain Vue SSR needs the color variables injected into `<head>` (for example via `@unhead/vue/server` `createHead`/`renderSSRHead` and `app.head.push(payload.headTags)`) and an early color-scheme script reading `vueuse-color-scheme` to avoid theme flash. Install local icon collections so icons render on the server and offline. Guard browser-only component code as usual and avoid first-render nondeterminism.

## Version and integration notes

- 4.9+: `theme.unstyled`, focus-outline behavior; 4.11+ (Vue) / 4.1+ (Nuxt): `experimental.componentDetection`; 4.12+: `--ui-chart-*`; 4.13+: `ui.eslint` Nuxt option.
- The current Vue type-checking setup still uses `vue-tsc` with TypeScript 6 at verification because `vue-tsc` is not yet compatible with TypeScript 7. See [typescript.md](../typescript/typescript.md).
- `UTable` uses TanStack Table v8; `UEditor` uses TipTap 3; chat uses Vercel AI SDK `UIMessage` parts; `UChart` uses TanStack Charts v1. Each is a peer/optional dependency you install when using that family.
- For exact props, slots, and events, check the installed version's types and component docs. See [Nuxt UI tooling](nuxt-ui-tooling.md) for the official skill, Theme Studio, browser Ask, MCP, and raw Markdown docs.

## Sources

- [Nuxt UI documentation](https://ui.nuxt.com/)
- [Nuxt UI llms.txt](https://ui.nuxt.com/llms.txt)
- [Installation: Nuxt](https://ui.nuxt.com/docs/getting-started/installation/nuxt)
- [Installation: Vue](https://ui.nuxt.com/docs/getting-started/installation/vue)
- [Design System](https://ui.nuxt.com/docs/getting-started/theme/design-system)
- [CSS Variables](https://ui.nuxt.com/docs/getting-started/theme/css-variables)
- [Customize components](https://ui.nuxt.com/docs/getting-started/theme/components)
- [Icons](https://ui.nuxt.com/docs/getting-started/integrations/icons/nuxt)
- [ESLint (Nuxt)](https://ui.nuxt.com/docs/getting-started/integrations/eslint/nuxt) and [ESLint (Vue)](https://ui.nuxt.com/docs/getting-started/integrations/eslint/vue)
- [Color Mode (Nuxt)](https://ui.nuxt.com/docs/getting-started/integrations/color-mode/nuxt) and [Color Mode (Vue)](https://ui.nuxt.com/docs/getting-started/integrations/color-mode/vue)
- [i18n (Nuxt)](https://ui.nuxt.com/docs/getting-started/integrations/i18n/nuxt) and [i18n (Vue)](https://ui.nuxt.com/docs/getting-started/integrations/i18n/vue)
- [SSR](https://ui.nuxt.com/docs/getting-started/integrations/ssr)
- [Content](https://ui.nuxt.com/docs/getting-started/integrations/content)
