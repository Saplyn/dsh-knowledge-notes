# Tailwind CSS

> Last verified: 2026-12-23 · Applies to: Tailwind CSS 4.3 (4.3.5) · Status: verified
> Sources: [Tailwind CSS docs](https://tailwindcss.com/docs), [Installation with Vite](https://tailwindcss.com/docs/installation/using-vite), [Theme variables](https://tailwindcss.com/docs/theme), [Detecting classes](https://tailwindcss.com/docs/detecting-classes-in-source-files), [Dark mode](https://tailwindcss.com/docs/dark-mode), [v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)

Tailwind is a utility-first CSS framework. Use it when you want styles composed
in markup and a token-driven design system. It is not automatically the right
choice for every app; large stores of bespoke CSS can be simpler without it.
Nuxt UI provides a Vue/Nuxt component system built on Tailwind; see
[nuxt-ui.md](../nuxt-ui/nuxt-ui.md).

## Vite setup (v4)

```bash
npm install tailwindcss @tailwindcss/vite
```

```ts
import { defineConfig } from 'vite'
import tailwindcss from '@tailwindcss/vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue(), tailwindcss()],
})
```

In the app's global CSS:

```css
@import "tailwindcss";
```

Import that CSS once from the app entry point. Vite is the common integration
for Vue; use the framework-specific setup in Nuxt if you use a Nuxt Tailwind
module instead of adding the Vite plugin manually.

## CSS-first configuration

Tailwind v4 uses CSS as the configuration source. Define theme tokens with
`@theme`; do not start a new project with a `tailwind.config.js` by default.

```css
@import "tailwindcss";

@theme {
  --color-brand-500: oklch(0.72 0.19 250);
  --font-display: "Satoshi", sans-serif;
}
```

This creates utilities such as `bg-brand-500` and `font-display`, and CSS
variables that components can reuse. Prefer semantic tokens over hard-coded
palette values so themes and dark mode can change in one place.

## Class detection

- Tailwind scans source files for complete class names. It does not evaluate
  runtime expressions or string interpolation.
- Do not build names like `` `bg-${color}-500` ``. Map values to complete
  class names in code.
- Add extra scan roots with `@source "../shared"` or
  `@import "tailwindcss" source("../src")`.
- Safelist specific utilities with `@source inline("underline")`. Use it
  sparingly; generating large sets of unused classes costs CSS size and build
  time.
- Third-party component libraries need their templates scanned too. Add their
  source paths with `@source` or use the integration supplied by the library.

## Variants and responsive design

- Tailwind is mobile-first: unprefixed utilities apply at all widths, and
  `sm:`, `md:`, `lg:` add styles from that breakpoint upward.
- Use `group`, `peer`, `aria-*`, and `data-*` variants for state driven by
  markup or accessibility attributes.
- Dark mode follows `prefers-color-scheme` by default. For a class or data
  attribute strategy, override the variant:

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```

- Custom variants should be defined in CSS and named for intent. Prefer a few
  well-named variants over long arbitrary-selector chains in markup.
- The 4.3 release adds first-party scrollbar utilities, `zoom-*`, `tab-*`,
  `@container-size`, stacked/compound `@variant` support, and more logical
  property utilities. Check the docs for the exact utility names before using
  them.

## Reusable components and design system

- Prefer Vue components (or framework components) for repeated UI and keep
  class strings near the markup. Use `@apply` only for small shared base
  styles; overusing it recreates CSS with the utility layer bypassed.
- Conditional classes are easier to reason about with object syntax or a
  helper such as `clsx`; use `tailwind-merge` when two class sets can conflict
  (for example, a component's default `p-4` and a caller's `p-2`).
- Keep spacing, color, radius, and typography decisions in the theme. Arbitrary
  values are useful for one-offs; repeated arbitrary values are a signal to add
  a token.
- Avoid rebuilding the entire utility set as strings in a composable. Build a
  small set of explicit variants (for example a `size` prop mapped to complete
  class names) and test them.
- Do not use `!important` utilities to win specificity battles. Fix the
  component API or layer order.

## Performance and correctness

- Tailwind generates only classes it finds, so correct source scanning is the
  main performance/correctness input.
- Prefer CSS variables and transforms for animation. Avoid animating many
  layout-affecting properties.
- Keep global CSS small; heavy custom CSS can coexist with Tailwind but is not
  automatically part of the utility pipeline.
- Avoid forcing every style into a single `class` attribute with thousands of
  utilities for complex components; split the component or use scoped CSS for
  genuinely local styles.
- Verify dark mode and focus-visible states explicitly. Color contrast is a
  design-system concern, not just a class-name concern.
- Tailwind v4.3 is the version verified here. v4.2 added a webpack plugin and
  new neutral palettes; v4.3 added the features listed above.

## Related topics

- [tailwindcss-theme.md](tailwindcss-theme.md): theme variables and design
  tokens in depth.
- [tailwindcss-variants.md](tailwindcss-variants.md): states, dark mode,
  responsive and container queries, arbitrary and custom variants.
- [tailwindcss-custom-styles.md](tailwindcss-custom-styles.md): arbitrary
  values, `@utility`, `@custom-variant`, functions and directives.
- [tailwindcss-upgrade.md](tailwindcss-upgrade.md): upgrading a project from
  v3 to v4.

## Sources

- [Tailwind CSS documentation](https://tailwindcss.com/docs)
- [Installation with Vite](https://tailwindcss.com/docs/installation/using-vite)
- [Theme variables](https://tailwindcss.com/docs/theme)
- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Dark mode](https://tailwindcss.com/docs/dark-mode)
- [Tailwind CSS v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)
