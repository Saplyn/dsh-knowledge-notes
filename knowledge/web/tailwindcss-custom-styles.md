# Tailwind CSS custom styles, utilities, and directives

> Last verified: 2026-12-23 · Applies to: Tailwind CSS 4.3 (4.3.5) · Status: verified
> Sources: [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles), [Functions and directives](https://tailwindcss.com/docs/functions-and-directives), [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files), [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide), [v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)

Start with built-in utilities and theme tokens. Use arbitrary values, custom CSS,
`@utility`, and `@custom-variant` as deliberate escape hatches. For v4 setup and
class detection see [tailwindcss.md](tailwindcss.md).

## Arbitrary values and properties

- Use square brackets for one-off values: `top-[117px]`, `bg-[#bada55]`,
  `text-[22px]`. Arbitrary values still combine with variants: `lg:top-[344px]`,
  `hover:bg-[#bada55]`.
- CSS-variable shorthand: `fill-(--my-brand-color)` is the short form of
  `fill-[var(--my-brand-color)]`.
- Arbitrary properties write a CSS property directly:
  `[mask-type:luminance]`, `hover:[mask-type:alpha]`, or variables such as
  `[--scroll-offset:56px] lg:[--scroll-offset:44px]`.
- Spaces in arbitrary values use underscores: `grid-cols-[1fr_500px_2fr]`.
  Underscores are preserved where spaces are invalid, such as inside
  `bg-[url('/what_a_rush.png')]`. To keep a literal underscore, escape it:
  `before:content-['hello\_world']` (in JSX use `String.raw` so the backslash
  survives).
- Type hints resolve ambiguous values: `text-[22px]` is a font size while
  `text-[#bada55]` is a color. With an ambiguous variable, write
  `text-(length:--my-var)` or `text-(color:--my-var)`.
- Treat repeated arbitrary values as a missing theme token; see the theme
  variables topic.

## CSS layers and plain CSS

- `@layer base` for element-level defaults (for example heading font sizes).
- `@layer components` for class-based components such as `.card` or `.btn`.
  Utilities still override these classes because the utilities layer comes
  later.
- Plain custom CSS is allowed; keep it small and do not fight the utility
  layer.
- In v4 do **not** register real utilities through `@layer utilities`. That
  layer no longer hijacks custom classes to make them variant-aware; use
  `@utility` instead. `@layer components` is for component classes, not for
  utilities that need `hover:` or responsive variants.

## Custom utilities with `@utility`

```css
@utility content-auto {
  content-visibility: auto;
}
```

- `@utility` registers the class in the utilities layer so it works with
  variants such as `hover:` and `lg:`.
- Complex utilities use nesting:

```css
@utility scrollbar-hidden {
  &::-webkit-scrollbar {
    display: none;
  }
}
```

- Functional utilities accept a value through `--value()`:

```css
@theme {
  --tab-size-4: 4;
  --tab-size-github: 8;
}

@utility tab-* {
  tab-size: --value(--tab-size-*, integer, [integer]);
}
```

`--value()` forms:

| Form | Matches |
|---|---|
| `--value(--tab-size-*)` | Theme values (here `tab-4`, `tab-github`) |
| `--value(integer)` | Bare values validated as a type: `number`, `integer`, `ratio`, `percentage` |
| `--value("inherit", "initial", "unset")` | Literal values |
| `--value([integer])` | Arbitrary values; bracket types include `length`, `color`, `percentage`, `ratio`, `url`, `image`, `angle`, `*`, and others |
| `--value(integer, --default(4))` | Value with a fallback when the bare utility (`tab`) is used; `--default()` is available since v4.3 |
| `--modifier(integer)` | Modifier after `/`, for example `tab-2/3`; `--default()` also works here |

- Multiple `--value()` declarations act as alternatives and unmatched ones are
  omitted. Negative utilities need separate positive and negative declarations
  (for example `@utility inset-*` and `@utility -inset-*`). Fractions such as
  `aspect-3/4` are handled through the `ratio` type.

## Custom variants and CSS variants

```css
@custom-variant theme-midnight (&:where([data-theme="midnight"] *));
```

- The shorthand form is enough when nesting is not required. The block form
  uses `@slot` to mark where the utility styles go:

```css
@custom-variant theme-midnight {
  &:where([data-theme="midnight"] *) {
    @slot;
  }
}
```

- Use `@variant` to apply an existing variant inside custom CSS:
  `@variant dark { background: black; }`.
- v4.3 supports stacked and compound variants in CSS: `@variant hover:focus`
  and `@variant hover, focus`. These generate nested selectors and shared rule
  blocks respectively. Markup variants are covered in the variants topic.

## Directives and functions reference

| Directive / function | Purpose |
|---|---|
| `@import "tailwindcss"` | Load Tailwind; replaces the v3 `@tailwind` directives |
| `@theme` | Define design tokens and their namespaces |
| `@source` | Explicitly register scan sources; `@source not` excludes paths; `@source inline()` safelists utilities |
| `@utility` | Register a custom utility, optionally functional |
| `@variant` | Apply a Tailwind variant within CSS |
| `@custom-variant` | Register a new variant |
| `@apply` | Inline existing utilities into custom CSS |
| `@reference` | Import theme variables, custom utilities, and variants for `@apply`/`@variant` without duplicating CSS |
| `@config` | Load a legacy JavaScript config file (no longer auto-detected) |
| `@plugin` | Load a legacy JavaScript plugin |
| `--alpha(color / 50%)` | Build-time color opacity helper; emits `color-mix()` |
| `--spacing(4)` | Build-time spacing helper; emits `calc(var(--spacing) * 4)` |
| `theme(...)` | Deprecated compatibility function; prefer CSS variables |

Notes on the compatibility directives:

- `@apply` is useful for third-party CSS or small shared styles, but components
  and token references are usually clearer. Do not use it to rebuild a
  component system in CSS.
- In Vue, Svelte, or Astro `<style>` blocks and in CSS modules, separately
  bundled stylesheets do not see theme variables, utilities, or variants defined
  in the main stylesheet. Add `@reference "../../app.css";` before using
  `@apply` or `@variant`. If only the default theme is needed, use
  `@reference "tailwindcss";`. `@reference` does not duplicate CSS in the
  bundle.
- `@config` and `@plugin` support incremental migration from v3. CSS definitions
  are merged where possible and otherwise take precedence. Legacy JS config does
  not support `corePlugins`, `safelist`, or `separator`; safelist with
  `@source inline()` instead.
- Avoid `!important` utilities for specificity battles; fix the component API,
  selector, or layer order instead.

## Sources

- [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)
- [Detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- [Tailwind CSS v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)
