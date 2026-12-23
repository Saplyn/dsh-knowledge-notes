# Tailwind CSS theme variables and design tokens

> Last verified: 2026-12-23 · Applies to: Tailwind CSS 4.3 (4.3.5) · Status: verified
> Sources: [Theme variables](https://tailwindcss.com/docs/theme), [Functions and directives](https://tailwindcss.com/docs/functions-and-directives), [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide), [v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)

Tailwind v4 stores design tokens as **theme variables** declared with `@theme`.
A theme variable does more than a normal CSS variable: it determines which
utilities or variants exist. Use `@theme` when a token should map to a utility
class, and `:root` for ordinary CSS variables that should not. `@theme` must be
top-level, not nested inside selectors or media queries. For installation and
the basic CSS entry point see [tailwindcss.md](tailwindcss.md).

## Theme variable namespaces

Defining a variable in a namespace adds the corresponding utilities or
variants:

| Namespace | Controls |
|---|---|
| `--color-*` | Color utilities such as `bg-red-500`, `text-sky-300`, `fill-*` |
| `--font-*` | Font-family utilities such as `font-sans` |
| `--text-*` | Font-size utilities such as `text-xl` |
| `--font-weight-*` | Font-weight utilities such as `font-bold` |
| `--tracking-*`, `--leading-*` | Letter spacing and line height |
| `--tab-size-*` | Tab-size utilities such as `tab-2` |
| `--breakpoint-*` | Responsive variants such as `sm:*` |
| `--container-*` | Container-query variants (`@sm:*`) and size utilities (`max-w-md`) |
| `--spacing-*` | Spacing and sizing utilities such as `px-4`, `max-h-16` |
| `--radius-*` | Border-radius utilities |
| `--shadow-*`, `--inset-shadow-*`, `--drop-shadow-*` | Shadow utilities |
| `--blur-*` | Blur filter utilities |
| `--perspective-*`, `--zoom-*` | Perspective and CSS `zoom` utilities |
| `--aspect-*` | Aspect-ratio utilities |
| `--ease-*`, `--animate-*` | Transition timing functions and animations |

The default theme ships neutral palettes `gray`, `zinc`, `neutral`, `stone`,
and `slate`; v4.2 added `mauve`, `olive`, `mist`, and `taupe`. Adding a new
variable such as `--font-poppins: Poppins, sans-serif;` creates the matching
`font-poppins` utility automatically. Breakpoints and container sizes from
these namespaces feed the variants covered in
[tailwindcss-variants.md](tailwindcss-variants.md).

## Customizing the theme

- **Extend:** add new variables inside `@theme`.
- **Override a default:** redefine the variable, for example
  `--breakpoint-sm: 30rem;` changes the `sm:*` variant.
- **Remove a namespace:** set it to `initial` (`--color-*: initial;`), then
  define only the values you want. `--*: initial;` disables the entire default
  theme and leaves only your custom tokens.
- **Reference another variable:** use `@theme inline` when a token's value is
  itself a CSS variable, such as `--font-sans: var(--font-inter);`. Without
  `inline`, utilities reference the theme variable and the referenced value is
  resolved where the theme variable is defined, which can produce unexpected
  fallbacks in nested scopes.
- **Emit every variable:** by default only theme variables that are used are
  generated. `@theme static` always emits all CSS variables, useful when JS or
  external CSS reads them.
- **Animations:** define `@keyframes` inside `@theme` next to its
  `--animate-*` variable to include them in the output. To always include
  keyframes independent of an `--animate-*` token, define them outside
  `@theme`.
- **Share tokens:** put them in a standalone CSS file and `@import` it from
  each project or package.

## Consuming tokens

- Theme variables compile to regular CSS variables on `:root`. Use them in
  custom CSS as `var(--color-gray-700)`, and use paired variables such as
  `var(--text-2xl--line-height)` for line heights.
- In markup, combine tokens with arbitrary values:
  `rounded-[calc(var(--radius-xl)-1px)]`, or use the variable shorthand
  `bg-(--brand-color)`.
- Build-time helpers: `--spacing(4)` becomes `calc(var(--spacing) * 4)`, and
  `--alpha(var(--color-lime-300) / 50%)` becomes a `color-mix()` value. These
  are documented in [tailwindcss-custom-styles.md](tailwindcss-custom-styles.md).
- In JavaScript, use the CSS variable directly or read a resolved value with
  `getComputedStyle(document.documentElement).getPropertyValue("--shadow-xl")`.
  v4 removed the JavaScript `resolveConfig` export; CSS variables replace it.
- `theme()` is deprecated in v4. Prefer `var(--color-red-500)`. Use the CSS
  variable name inside `theme()` only where build-time values are required,
  such as media queries: `@media (width >= theme(--breakpoint-xl))`.

## Pitfalls

- Do not define theme tokens as ordinary `:root` variables and expect new
  utilities to appear; only `@theme` drives utility generation.
- Use semantic tokens for colors and surfaces when a theme or dark mode must
  change them in one place; repeated arbitrary values usually mean a token is
  missing.
- Because only used variables are emitted by default, a token that is read only
  from JS may be missing unless the theme is `static` or the variable is used
  in compiled CSS.
- Keeping a second copy of the palette in a JS theme object drifts from the
  CSS source of truth; read CSS variables instead.

## Sources

- [Theme variables](https://tailwindcss.com/docs/theme)
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives)
- [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- [Tailwind CSS v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)
