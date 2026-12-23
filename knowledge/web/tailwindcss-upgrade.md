# Upgrading Tailwind CSS projects from v3 to v4

> Last verified: 2026-12-23 · Applies to: Tailwind CSS 4.3 (4.3.5) · Status: verified
> Sources: [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide), [Theme variables](https://tailwindcss.com/docs/theme), [Functions and directives](https://tailwindcss.com/docs/functions-and-directives), [v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)

Tailwind CSS v4.0 is a major release with a CSS-first configuration, new build
packages, and several breaking changes. The official upgrade guide covers all of
them; this note groups the ones that most often affect real projects.

## Browser and tooling requirements

- v4 targets Safari 16.4+, Chrome 111+, and Firefox 128+. It relies on modern
  CSS such as `@property` and `color-mix()`. If older browsers must be
  supported, stay on v3.4 for now.
- The upgrade tool requires Node.js 20 or newer.

## Upgrade tool

```sh
npx @tailwindcss/upgrade
```

For most projects it updates dependencies, migrates the JavaScript config to
CSS, and rewrites template classes. Run it on a new branch, review the diff, and
test the UI in a browser; complex projects may still need manual edits.

## Build setup and CSS entry point

- Replace the v3 entry directives with a single import:

```css
/* before */
@tailwind base;
@tailwind components;
@tailwind utilities;
/* after */
@import "tailwindcss";
```

- PostCSS: the PostCSS plugin moved to `@tailwindcss/postcss`. Remove
  `postcss-import` and `autoprefixer`; v4 handles imports and vendor prefixing.
- Vite: prefer the dedicated `@tailwindcss/vite` plugin over PostCSS.
- CLI: use the dedicated `@tailwindcss/cli` package instead of `tailwindcss`.
- A JavaScript config is no longer detected automatically; load it explicitly
  with `@config "../../tailwind.config.js"`. Its `corePlugins`, `safelist`, and
  `separator` options are unsupported. Safelist with `@source inline()` instead.
- `resolveConfig` was removed. Read generated CSS variables (or
  `getComputedStyle`) instead of importing theme values from JavaScript.
- `theme()` is deprecated; use CSS variables such as `var(--color-red-500)`.
  Where a build-time value is needed, such as in a media query, pass the CSS
  variable name: `theme(--breakpoint-xl)`.
- Sass, Less, and Stylus are not supported with v4. Tailwind is the
  preprocessor.
- `@apply` inside Vue/Svelte/Astro `<style>` blocks or CSS modules needs
  `@reference "../../app.css";` because those stylesheets are bundled separately
  and do not see the main theme definitions.

## Removed and renamed utilities

Removed utilities and their replacements:

| Removed | Replacement |
|---|---|
| `bg-opacity-*`, `text-opacity-*`, `border-opacity-*`, `divide-opacity-*`, `ring-opacity-*`, `placeholder-opacity-*` | Opacity modifiers such as `bg-black/50` |
| `flex-shrink-*`, `flex-grow-*` | `shrink-*`, `grow-*` |
| `overflow-ellipsis` | `text-ellipsis` |
| `decoration-slice`, `decoration-clone` | `box-decoration-slice`, `box-decoration-clone` |

Renamed scale utilities (the `-sm` scale shifted; update them):

| v3 | v4 |
|---|---|
| `shadow-sm` | `shadow-xs` |
| `shadow` | `shadow-sm` |
| `drop-shadow-sm` | `drop-shadow-xs` |
| `drop-shadow` | `drop-shadow-sm` |
| `blur-sm` | `blur-xs` |
| `blur` | `blur-sm` |
| `backdrop-blur-sm` | `backdrop-blur-xs` |
| `backdrop-blur` | `backdrop-blur-sm` |
| `rounded-sm` | `rounded-xs` |
| `rounded` | `rounded-sm` |
| `outline-none` | `outline-hidden` |
| `ring` | `ring-3` |

Bare utilities still work for backward compatibility, but the named `-sm`
values now render smaller than in v3; migrate them explicitly. `outline` now
sets `outline-width: 1px`, `outline-<number>` implies a solid style, and the new
`outline-none` truly sets `outline-style: none`. The old invisible-outline
behavior is `outline-hidden`.

## Defaults and behavior changes

- **Default ring:** `ring` is 1px (was 3px) and its default color is
  `currentColor` (was `blue-500`). Use `ring-3` and specify a color to preserve
  v3 output. `--default-ring-width` and `--default-ring-color` theme variables
  exist only for compatibility.
- **Default border color:** `border-*` and `divide-*` now default to
  `currentColor` instead of `gray-200`. Set a color explicitly or add a base
  rule with the old default.
- **Space and divide selectors:** `space-*` now applies margin-bottom to
  `> :not(:last-child)` and `divide-*` applies border-bottom to the same shape,
  replacing the sibling selector. Inline children or extra margins can behave
  differently; prefer `gap` with flex/grid.
- **Gradients with variants:** variant changes no longer reset the whole
  gradient. Use `via-none` to unset a middle stop.
- **Container utility:** v3's `center`/`padding` options are gone. Extend it in
  CSS with `@utility container { margin-inline: auto; ... }`.
- **Preflight:** placeholders use the current text color at 50% opacity;
  buttons use `cursor: default`; `<dialog>` margins are reset; the `hidden`
  attribute now beats display utilities. Add base CSS if the old defaults are
  required.
- **Transitions:** `transition` and `transition-colors` now include
  `outline-color`; set the outline color unconditionally to avoid an unwanted
  transition.
- **Individual transforms:** `rotate-*`, `scale-*`, and `translate-*` use the
  individual CSS properties. `transform-none` no longer resets them; use
  `scale-none`, `rotate-none`, or `translate-none`. Custom transition lists must
  name the individual properties (`transition-[opacity,scale]`).
- **Hover:** the `hover` variant is limited to devices that support hover. Keep
  hover as an enhancement; override with `@custom-variant hover (&:hover);` only
  if touch must trigger it.
- **Arbitrary values:** CSS-variable shorthand changed from
  `bg-[--brand-color]` to `bg-(--brand-color)`. In `grid-cols-*`,
  `grid-rows-*`, and `object-*` arbitrary values, commas are no longer converted
  to spaces; use underscores (`grid-cols-[max-content_auto]`).
- **Important modifier:** put `!` at the end (`flex!`,
  `hover:bg-red-600/50!`). The prefix form is deprecated.
- **Variant order:** stacked variants now apply left to right. Reverse
  order-sensitive stacks, for example `first:*:pt-0` → `*:first:pt-0`.
- **Prefixes:** prefixes now look like variants and go first:
  `tw:flex tw:bg-red-500`. Configure with `@import "tailwindcss" prefix(tw);`.
- **Custom utilities:** use `@utility` instead of `@layer utilities` or
  `@layer components` to register variant-aware utilities. Component classes
  belong in `@layer components` and are overridable by utilities. See
  [tailwindcss-custom-styles.md](tailwindcss-custom-styles.md).
- **`corePlugins`** is no longer supported.

## After v4.0

Later v4 minors are additive: v4.2 added `mauve`/`olive`/`mist`/`taupe`
palettes, the `@tailwindcss/webpack` plugin, logical property utilities, and
`font-features-*`; v4.3 added scrollbar utilities, `@container-size`, `zoom-*`,
`tab-*`, stacked/compound `@variant`, and `--default()` for functional
utilities. See [tailwindcss-theme.md](tailwindcss-theme.md),
[tailwindcss-variants.md](tailwindcss-variants.md), and the
[upgrade guide](https://tailwindcss.com/docs/upgrade-guide).

## Upgrade checklist

1. Run `npx @tailwindcss/upgrade` on a new branch and review the diff.
2. Update renamed scales, the important modifier, variable shorthand, and
   variant stacks.
3. Check border/ring/placeholder/button/dialog defaults and add base overrides
   only where the v3 behavior is required.
4. Add `@reference` where `@apply` lives in separately bundled stylesheets.
5. Test hover, focus, dark mode, reduced-motion, and responsive layouts in the
   browser, then verify the supported-browser baseline.

## Sources

- [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- [Theme variables](https://tailwindcss.com/docs/theme)
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)
- [Tailwind CSS v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)
