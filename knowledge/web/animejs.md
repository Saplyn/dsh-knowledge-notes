# Anime.js

> Last verified: 2027-01-02 · Applies to: Anime.js 5.1.0 (engine); Anime.js Editor 1.2.0 · Status: verified
> Sources: [Anime.js documentation](https://animejs.com/documentation/), [Anime.js changelog](https://animejs.com/changelog), [Anime.js Editor](https://animejs.com/editor), [Anime.js homepage](https://animejs.com/), [Anime.js npm package](https://www.npmjs.com/package/animejs), [Anime.js repository](https://github.com/juliangarnier/anime)

Anime.js is a lightweight JavaScript animation engine for CSS, SVG, HTML,
WebGL, WebGPU, and Canvas2D. It is a good fit for orchestrated UI motion,
staggered reveals, DOM/SVG transitions, and animation timelines. Do not use it
where a CSS transition or Web Animations API is sufficient.

Since engine 5.0.0 (Dec 2026) the project also ships a browser-based visual
editor as a separate package, `@animatorkit/editor`; see
[the editor note](animejs-editor.md).

## Install and import

```bash
npm install animejs
```

```js
import { animate, createTimeline, stagger } from 'animejs'
```

- The current API uses ESM named imports. Do not copy v3 examples that call a
  global `anime({ ... })`.
- For smaller bundles, import from subpaths such as `animejs/animation`,
  `animejs/timeline`, `animejs/utils`, and `animejs/adapters/three`.
- In Vue/Nuxt, call animations after the component is mounted and clean up on
  unmount. During SSR, there is no DOM to animate.

## Animation basics

- Targets can be a CSS selector, DOM elements, a JavaScript object, or an
  array of targets.
- Animatable properties include CSS properties and transforms (`x`, `y`,
  `scale`, `rotate`, ...), opacity, colors, CSS variables, object properties,
  HTML attributes, and SVG attributes.
- Values can be numbers, units, relative values, colors, function-based values,
  booleans (5.1+), or keyframes. Arrays can express a sequence.
- Playback settings include `duration`, `delay`, `ease`, `loop`, `loopDelay`,
  `alternate`, `reversed`, and `muted`; methods include `play()`, `pause()`,
  `reverse()`, `restart()`, `seek()`, `cancel()`, `revert()`, and `stretch()`.

```js
import { animate, stagger } from 'animejs'

animate('.card', {
  x: ['-2rem', '0rem'],
  opacity: [0, 1],
  delay: stagger(80),
  duration: 500,
  ease: 'out(3)',
})
```

## Timelines and stagger

```js
import { createTimeline } from 'animejs'

const tl = createTimeline({ id: 'Hero intro', defaults: { duration: 750 } })

tl.label('start')
  .add('.square', { id: 'Square in', x: '15rem' }, 500)
  .add('.circle', { id: 'Circle in', x: '15rem' }, 'start')
  .add('.triangle', { id: 'Triangle in', x: '15rem', rotate: '1turn' }, '<-=500')
```

- Timelines sequence animations and let positions be absolute times, labels,
  or relative offsets. Use labels and modest offsets rather than huge arrays
  of millisecond constants.
- `stagger()` produces time or value offsets for a group of targets. It can
  stagger delays, durations, values, and timeline positions; grid staggering
  is available for two-dimensional and 3D layouts.
- Use `await`/`then()` for sequence joins only when you need JS sequencing.
  Let one timeline own the choreography when possible.

## Larger features

- **Editor** (separate package): add `id` to animation calls, edit them
  visually in the browser, and save back into source files. See
  [the editor note](animejs-editor.md).
- **Scroll observer**: trigger or synchronize animations with scroll position.
- **Layout API**: animate layout changes, including CSS display changes and
  enter/leave transitions.
- **Draggable**: pointer-driven drag interactions with release/inertia options.
- **SVG**: shape morphing, line drawing, and motion paths.
- **Text**: splitting text into lines/words/chars and text scramble effects.
- **Scope**: keep animations scoped to a root and respond to media queries;
  useful in component-based apps.
- **Three.js adapter**: animate 3D objects and materials through an adapter
  (`animejs/adapters/three`, added in 4.5); `registerAdapter()` extends
  `animate()` and `utils.set()` to other non-DOM targets.

Use these when they replace hand-written animation state; do not import the
entire toolkit for one simple fade.

## Upgrading from 4.x to 5.x

- `muted` is now a playback parameter (also per property). A target property
  literally named `muted` can no longer be animated or set.
- `revert(false)` is a soft revert: cancel and restore original values without
  seeking back to the start. The package also exports `version`.
- Timer `duration` and `iterationDuration` are read-only: use `stretch()` to
  retime. `deltaTime` is read-only and `computeDeltaTime()` is removed;
  `engine.update(time)` accepts a frame timestamp.
- `.then()` resolves with the callback's return value, waits for a returned
  promise or animation, and rejects when the callback throws.
- A new animation now replaces scheduled animations of the same property.
  Individual transform properties (`x`, `rotate`, ...) win over `transform`
  regardless of order.
- Timeline children apply their `from` values when added if no earlier child
  animates the same property. A child takes a property over at its start
  (after `delay`), not at its timeline position.
- Ease string factories (`'steps(4)'`, `'linear(...)'`, `'irregular(...)'`,
  `'cubicBezier(...)'`) play as linear since 5.0. Import and call the factory
  instead. 5.1 adds `parseEaseString('out(3)')`, which returns `eases.none`
  for strings that name no built-in ease.
- 5.1: boolean values stay booleans on objects, Three.js targets, and DOM
  properties; HTML attributes get `'true'`/`'false'`, CSS properties and
  variables get `1`/`0`. An animated boolean flips at half its tween, and
  booleans skip animation/default `modifier` values.
- 5.1: `utils.set()` and `timeline.set()` values may carry editor metadata,
  `{ to: 80, min: 1, max: 200, step: 5 }` or
  `{ to: 'high', options: ['low', 'high'] }`; runtime applies only `to`.
- `utils.get()` returns colors as `rgba(...)`; `irregular()` changed its
  randomness distribution in 5.0.

## Vue and Nuxt integration

- Start animations in `onMounted` / after the DOM exists; avoid calling them
  during setup or on the server.
- Keep animation instances and timelines in component scope. Revert or cancel
  them in `onBeforeUnmount` if the component may unmount mid-animation.
- Use `createScope` when animations should be limited to a component root and
  cleaned up together.
- Prefer `transform` and `opacity` for performance. Animating layout properties
  can trigger reflow on every frame.
- Respect `prefers-reduced-motion`: skip or reduce non-essential motion. A
  motion-safe default is better than making users find a setting.
- Avoid creating an animation per item for very large lists. Use CSS or a
  targeted timeline; measure before adding more animation work.

## Sources

- [Anime.js documentation](https://animejs.com/documentation/)
- [Getting started](https://animejs.com/documentation/getting-started)
- [Timeline documentation](https://animejs.com/documentation/timeline)
- [Stagger utility](https://animejs.com/documentation/utilities/stagger)
- [Anime.js changelog](https://animejs.com/changelog)
- [Anime.js Editor](https://animejs.com/editor)
- [Editor manual](https://animejs.com/documentation/editor)
- [Anime.js npm package](https://www.npmjs.com/package/animejs)
- [Anime.js repository](https://github.com/juliangarnier/anime)
