# Nuxt UI layouts and navigation

> Last verified: 2026-12-20 · Applies to: Nuxt UI 4.13.3 (Nuxt 4, Vue 3.5, Tailwind CSS 4) · Status: verified
> Sources: [Dashboard layout](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/dashboard), [Docs layout](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/docs), [Landing layout](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/landing), [Navigation recipe](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/recipes/navigation), [DashboardGroup](https://ui.nuxt.com/docs/components/dashboard-group), [DashboardSidebar](https://ui.nuxt.com/docs/components/dashboard-sidebar), [Header](https://ui.nuxt.com/docs/components/header), [Footer](https://ui.nuxt.com/docs/components/footer), [Sidebar](https://ui.nuxt.com/docs/components/sidebar), [Page](https://ui.nuxt.com/docs/components/page), [NavigationMenu](https://ui.nuxt.com/docs/components/navigation-menu)

See [the Nuxt UI overview](nuxt-ui.md) for installation and theming.

## Choose the shell

- **Dashboard family** — admin/back-office, inbox, and any app with a persistent sidebar and scrollable panels: `UDashboardGroup` → `UDashboardSidebar` (+ page) → `UDashboardPanel` with `#header` (`UDashboardNavbar`, optional `UDashboardToolbar`) and `#body`.
- **Site shell** — public sites, landing pages, docs: `UApp` → `UHeader` → `UMain` → content → `UFooter`.
- **Page family** — content layout inside `UMain`: `UPage` with `#left`/default/`#right`, `UPageHeader`, `UPageBody`, `UPageAside`, `UPageHero`, `UPageSection`, `UPageCTA`, `UPageGrid`/`UPageCard`, `UContainer`.
- **USidebar** is a standalone fixed sidebar with `sidebar`/`floating`/`inset` variants; it is not part of `UDashboardGroup` (no drag-resize or group storage) — use `UDashboardSidebar` for dashboard shells, `USidebar` for simpler app panels.

## Dashboard shell

```text
UApp
└── NuxtLayout (dashboard)
    └── UDashboardGroup
        ├── UDashboardSidebar
        │   ├── #header (logo, search button)
        │   ├── #default (navigation) — receives { collapsed }
        │   └── #footer (user menu)
        └── NuxtPage
            └── UDashboardPanel
                ├── #header → UDashboardNavbar + UDashboardToolbar
                ├── #body (scrollable content)
                └── #footer (optional)
```

- `UDashboardGroup`: root wrapper; persists sidebar/panel sizes. Props `storage` (`'cookie'` default or `'local'`), `storageKey` (default `'dashboard'`), `persistent` (default true; false stops saving), `unit` (default `'%'`). Set explicit unique ids on panels/sidebars when several exist so stored state does not collide.
- `UDashboardSidebar`: `resizable` (default false), `collapsible` (default false), `side` (`left` default), `mode` for mobile (`slideover` default, `modal`, `drawer`), `v-model:open` (mobile), `v-model:collapsed`; layout slots receive `{ collapsed, collapse }`. `UDashboardSidebarCollapse` only works when `collapsible` is set; the navbar's mobile toggle is automatic.
- `UDashboardPanel`: `#header`, `#body` (scrollable, padded), `#footer`, `#default` (raw, no scroll). Put page content in `#body`; use `id` when multiple panels are on a page.
- `UDashboardNavbar`: `title`, `#leading`/`#left`/`#default`/`#right`; the title is an `h1` by default (use `:as="{ title: 'h2' }"` for lower-level headings). `UDashboardToolbar`: `#left`/`#default`/`#right` for filters/actions.

Minimal dashboard layout:

```vue
<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'

const items = computed<NavigationMenuItem[]>(() => [
  { label: 'Home', icon: 'i-lucide-house', to: '/dashboard' },
  { label: 'Inbox', icon: 'i-lucide-inbox', to: '/dashboard/inbox' }
])
</script>

<template>
  <UDashboardGroup>
    <UDashboardSidebar collapsible resizable>
      <template #default="{ collapsed }">
        <UNavigationMenu :collapsed="collapsed" :items="items" orientation="vertical" />
      </template>
    </UDashboardSidebar>
    <slot />
  </UDashboardGroup>
</template>
```

```vue
<script setup lang="ts">
definePageMeta({ layout: 'dashboard' })
</script>

<template>
  <UDashboardPanel>
    <template #header>
      <UDashboardNavbar title="Home">
        <template #leading><UDashboardSidebarCollapse /></template>
      </UDashboardNavbar>
    </template>
    <template #body>...</template>
  </UDashboardPanel>
</template>
```

Conventions: pass `:collapsed="collapsed"` to `UNavigationMenu` inside a collapsible sidebar; nested arrays (`NavigationMenuItem[][]`) group items; `UDashboardSearchButton` + `UDashboardSearch` provide the command palette. For a list-detail view, render two `UDashboardPanel`s with explicit ids in the same page.

## Site shell and pages

- `UHeader`: sticky header; default slot is desktop navigation, `#body` is the mobile menu (required for mobile nav), plus `#title`, `#left`, `#right`; `title` also sets the brand link's aria-label. Default `mode="modal"`; `autoClose` closes on route change. Add `UNavigationMenu` in the default slot and a vertical `UNavigationMenu` in `#body`.
- `UMain`: fills `min-h-[calc(100vh-var(--ui-header-height))]`.
- `UFooter`: `#top` (e.g. `UFooterColumns`), `#left`, default (center links), `#right`, `#bottom`.
- `UPage`: responsive grid for `#left` / default / `#right`; `UPageHeader` (h1, headline/description/links), `UPageBody`, `UPageAside` (sticky, hidden below `lg`), `UPageHero`, `UPageSection` (h2, features), `UPageCTA`, `UPageGrid`, `UPageCard`, `UContainer`.

Docs layout pattern: outer `UPage` in the layout with `#left` sidebar (`UPageAside` + `UContentNavigation`); inner `UPage` in the page with `#right` TOC (`UContentToc`); `UContentSurround` for prev/next. `@nuxt/content` must be registered after `@nuxt/ui` in `modules`; add `@source` for Markdown classes.

Landing page pattern: `UHeader` → `UMain` → `UPageHero` → `UPageSection`s → `UPageCTA`/`UPricingPlans` → `UFooter` with `UFooterColumns`.

Navigation wiring:

- `UNavigationMenu` items are `NavigationMenuItem[]`; fields include `label`, `icon`, `avatar`, `badge`, `chip`, `to`, `target`, `active`, `exact`, `children`, `disabled`, `onSelect`, `slot`, `ui`. `to` renders via `ULink` (NuxtLink wrapper in Nuxt) and gets router-link active detection; set `active` manually when section highlighting is needed (e.g. `route.path.startsWith('/docs')`).
- `orientation` `horizontal` (default) or `vertical`; vertical-only `collapsed`, `highlight`, `type` (`single`/`multiple`), `tooltip`/`popover` when collapsed.
- External links: `to: 'https://...'` + `target: '_blank'`; `ULink` adds `rel="noopener noreferrer"` and `UNavigationMenu` shows an external icon by default.
- Custom item content: item `slot: 'name'` plus `#name-content="{ item }"`.

## Responsive, persistence, pitfalls

- Breakpoints default to Tailwind `lg`; `USidebar` accepts `breakpoint` (4.12+, default `lg`) only with Tailwind default values (custom `--breakpoint-*` are ignored).
- Dashboard state is saved by `UDashboardGroup` (cookie `'dashboard'` by default, sizes in `%`); `USidebar` has no built-in persistence — use `v-model:open` with `useLocalStorage`/`useCookie`.
- `UHeader` without `#body` leaves mobile users without navigation.
- Forget `definePageMeta({ layout: 'dashboard' })` and the page won't use the layout; put content in `UDashboardPanel` `#body`, not the default slot.
- Two `UPage` components are intentional in the docs layout (sidebar vs TOC); don't remove one.
- `--ui-header-height` (default `4rem`) drives header height and main/aside offsets; change it consistently in CSS. `--ui-container` controls `UContainer`.
- Navbar/PageHeader/PageHero titles default to `h1`; avoid multiple `h1`s with `:as`.
- Prefer semantic tokens and icons, and the `ui` prop over ad-hoc overrides; check generated theme files for slot names.

## Sources

- [Dashboard layout (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/dashboard)
- [Docs layout (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/docs)
- [Landing layout (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/landing)
- [Navigation recipe (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/recipes/navigation)
- [DashboardGroup](https://ui.nuxt.com/docs/components/dashboard-group) and [DashboardSidebar](https://ui.nuxt.com/docs/components/dashboard-sidebar) and [DashboardPanel](https://ui.nuxt.com/docs/components/dashboard-panel)
- [DashboardNavbar](https://ui.nuxt.com/docs/components/dashboard-navbar) and [DashboardToolbar](https://ui.nuxt.com/docs/components/dashboard-toolbar)
- [Header](https://ui.nuxt.com/docs/components/header) and [Footer](https://ui.nuxt.com/docs/components/footer) and [Sidebar](https://ui.nuxt.com/docs/components/sidebar)
- [Page](https://ui.nuxt.com/docs/components/page) and [PageHeader](https://ui.nuxt.com/docs/components/page-header) and [PageHero](https://ui.nuxt.com/docs/components/page-hero) and [PageSection](https://ui.nuxt.com/docs/components/page-section)
- [NavigationMenu](https://ui.nuxt.com/docs/components/navigation-menu)
- [CSS variables](https://ui.nuxt.com/docs/getting-started/theme/css-variables)
