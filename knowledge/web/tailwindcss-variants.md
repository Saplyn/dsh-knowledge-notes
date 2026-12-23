# Tailwind CSS variants, states, and responsive design

> Last verified: 2026-12-23 · Applies to: Tailwind CSS 4.3 (4.3.5) · Status: verified
> Sources: [Hover, focus, and other states](https://tailwindcss.com/docs/hover-focus-and-other-states), [Responsive design](https://tailwindcss.com/docs/responsive-design), [Dark mode](https://tailwindcss.com/docs/dark-mode), [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles), [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide), [v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)

Every Tailwind utility can be made conditional with a variant prefix such as
`hover:` or `md:`. Variants stack: `dark:md:hover:bg-fuchsia-600`. In v4 stacked
variants are applied **left to right** (v3 applied them right to left), so
order-sensitive stacks such as old `first:*:pt-0` must be written
`*:first:pt-0`. The important modifier now goes at the end (`flex!`,
`hover:bg-red-600/50!`); the v3 prefix form is deprecated. For setup and
utilities see [tailwindcss.md](tailwindcss.md).

## State and structural variants

- Interactive state: `hover`, `focus`, `focus-visible`, `focus-within`,
  `active`, `visited`, `target`, `disabled`, `enabled`, `checked`,
  `indeterminate`, `required`, `optional`, `valid`, `invalid`, `user-valid`,
  `user-invalid`, `in-range`, `out-of-range`, `placeholder-shown`, `read-only`.
- Position in a list: `first`, `last`, `only`, `odd`, `even`, `first-of-type`,
  `last-of-type`, `only-of-type`, plus `nth-3`, `nth-last-3`, `nth-of-type-4`,
  `nth-last-of-type-6`, and arbitrary expressions such as
  `nth-[2n+1_of_li]`.
- `not-*` negates a condition: `hover:not-focus:bg-indigo-700`,
  `not-supports-[display:grid]:flex`.
- `has-*` styles an element from its descendants:
  `has-checked:bg-indigo-50`, `has-[img]:block`.
- `open` handles open `<details>`, `<dialog>`, and `:popover-open` popovers;
  `inert` styles elements with the `inert` attribute.
- Pseudo-elements: `before`, `after`, `placeholder`, `file`, `marker`,
  `selection`, `first-line`, `first-letter`, `backdrop`. Use `content-*`
  utilities for generated `before`/`after` content.
- Media and feature queries include `dark`, breakpoints, container queries,
  `prefers-reduced-motion`, `prefers-contrast`, `forced-colors`,
  `inverted-colors`, `pointer`/`any-pointer`, `orientation`, `scripting`,
  `print`, `supports-[...]`, and `starting` (for `@starting-style`
  transitions).

## Group, peer, and parent state

- Mark a parent with `group`; descendants use `group-hover:*`,
  `group-focus:*`, `group-has-checked:*`, and similar. Name groups to
  disambiguate nesting: `group/item` on the parent and
  `group-hover/item:*` on the child. One-off arbitrary groups use
  `group-[.is-published]:block`.
- `in-*` is an implicit group variant that reacts to a parent state without
  adding `group` to the parent: `in-focus:opacity-100`. Because it matches any
  parent, use `group` when a specific parent is required.
- Mark a sibling with `peer`; use `peer-checked:*`, `peer-has-checked:*`, and
  similar. Name peers with `peer/draft` and target them with
  `peer-checked/draft:*`. Arbitrary peer selectors use `peer-[.is-dirty]:*`.

## ARIA, data, and direction attributes

- `aria-*` maps common boolean ARIA attributes: `aria-checked:bg-sky-700`,
  `aria-disabled:*`, and the other documented boolean states.
- `data-*` matches the presence of an attribute (`data-active:border-purple-500`)
  or an arbitrary value (`data-[size=large]:p-8`). Register project-specific
  shortcuts with `@custom-variant data-checked (&[data-ui~="checked"]);` and use
  `data-checked:underline`.
- `rtl` and `ltr` style by writing direction. Prefer logical properties where
  possible.

## Dark mode

The default `dark` variant follows `prefers-color-scheme`. To toggle manually,
override it in CSS:

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

Then add the `dark` class to an ancestor (commonly `<html>`). For a data
attribute instead:

```css
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));
```

A light/dark/system toggle can store `localStorage.theme` and use
`window.matchMedia("(prefers-color-scheme: dark)")`; apply the class in an inline
head script to avoid a flash of the wrong theme. Keep theme decisions in theme
tokens rather than duplicating color values in the toggle logic.

## Responsive design and container queries

- Mobile-first: unprefixed utilities apply everywhere; `sm:`, `md:`, `lg:`,
  `xl:`, `2xl:` apply at that breakpoint and above. Do not use `sm:` to target
  phones. Add the viewport meta tag before relying on breakpoints.
- Default breakpoints: `sm` 40rem, `md` 48rem, `lg` 64rem, `xl` 80rem, `2xl`
  96rem. One-off breakpoints use `min-[320px]:` and `max-[600px]:`.
- Range variants: `md:max-xl:flex` applies from `md` up to (not including)
  `xl`; `md:max-lg:flex` targets a single breakpoint range. Each breakpoint
  also generates a `max-*` variant (`max-sm`, `max-md`, ...).
- Customize with `--breakpoint-*` theme variables. Use the same unit (defaults
  are `rem`) so ordering stays predictable. Remove one with `initial`, or reset
  the namespace with `--breakpoint-*: initial` and define your own.
- Container queries: mark an ancestor `@container` (inline-size by default),
  then use `@sm:*`, `@md:*`, and so on for the nearest container. Use
  `@max-md:*` for below a size, `@sm:@max-md:*` for a range, `@container/main`
  plus `@sm/main:*` for named containers, and `@min-[475px]:` / `@max-[960px]:`
  for one-off sizes.
- Use `@container-size` (v4.3) when length units depend on block size (`cqb`,
  `cqh`); inline units such as `cqw`/`cqi` work with `@container`. Custom
  container sizes come from `--container-*`.

## Arbitrary, custom, and CSS variants

- Arbitrary variants write a selector or at-rule in square brackets:
  `[&.is-dragging]:cursor-grabbing`, `[&_p]:mt-4`, and
  `[@supports(display:grid)]:grid`. Underscores represent spaces. Arbitrary
  variants stack with built-in variants.
- Register repeated selectors with `@custom-variant`:

```css
@custom-variant theme-midnight (&:where([data-theme="midnight"] *));
```

- In custom CSS, apply variants with `@variant`:
  `@variant dark { background: black; }`. v4.3 supports stacked
  (`@variant hover:focus`) and compound (`@variant hover, focus`) forms. See
  [tailwindcss-custom-styles.md](tailwindcss-custom-styles.md) for the full
  directive reference and functional variants.

## Version-sensitive behavior

- v4 changed stack order to left-to-right and made `hover` apply only under
  `@media (hover: hover)`. If touch devices must trigger hover, override with
  `@custom-variant hover (&:hover);` and treat hover as an enhancement.
- `starting`, `nth-*`, `in-*`, `not-*`, and `has-*` are part of the v4 variant
  set; check the docs when targeting older v4 minor versions.

## Sources

- [Hover, focus, and other states](https://tailwindcss.com/docs/hover-focus-and-other-states)
- [Responsive design](https://tailwindcss.com/docs/responsive-design)
- [Dark mode](https://tailwindcss.com/docs/dark-mode)
- [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)
- [Upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
- [Tailwind CSS v4.3 release](https://tailwindcss.com/blog/tailwindcss-v4-3)
