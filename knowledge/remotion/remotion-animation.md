# Remotion animation: frames, timing and transitions

> Last verified: 2026-12-30 · Applies to: Remotion 4.0.552 (4.x) · Status: verified
> Sources: [Basics](https://www.remotion.dev/docs/basics), [Animating properties](https://www.remotion.dev/docs/animating-properties), [`useCurrentFrame()`](https://www.remotion.dev/docs/use-current-frame), [`useVideoConfig()`](https://www.remotion.dev/docs/use-video-config), [`interpolate()`](https://www.remotion.dev/docs/interpolate), [`spring()`](https://www.remotion.dev/docs/spring), [`Easing`](https://www.remotion.dev/docs/easing), [Timing and trimming](https://www.remotion.dev/docs/timing), [`<Sequence>`](https://www.remotion.dev/docs/sequence), [`<Series>`](https://www.remotion.dev/docs/series), [`<TransitionSeries>`](https://www.remotion.dev/docs/transitions/transitionseries), [`Interactive`](https://www.remotion.dev/docs/interactive), [`Interactive.create()`](https://www.remotion.dev/docs/interactive-create), [Flickering](https://www.remotion.dev/docs/flickering)

## Frames: the video model

A composition has four properties: `width`, `height`, `durationInFrames` and `fps`.
Frames are 0-indexed: the first frame is `0`, the last is `durationInFrames - 1`,
and the duration in seconds is `durationInFrames / fps`. A 30 fps, 90-frame
composition is 3 seconds long. ([basics](https://www.remotion.dev/docs/basics))

```tsx
import {useCurrentFrame, useVideoConfig} from 'remotion';

export const FrameInfo = () => {
  const frame = useCurrentFrame();
  const {fps, durationInFrames, width, height} = useVideoConfig();
  const seconds = frame / fps;

  return (
    <div>
      frame {frame} of {durationInFrames - 1} · {seconds.toFixed(2)}s · {width}x{height}
    </div>
  );
};
```

- `useCurrentFrame()` returns the frame **relative to the nearest enclosing timed
  parent**. Inside a `<Sequence from={30}>` (or `<AbsoluteFill from={30}>`), a child
  calling `useCurrentFrame()` gets `0` at composition frame 30. To animate against
  the absolute timeline, call `useCurrentFrame()` at the top and pass it down as a
  prop ([useCurrentFrame](https://www.remotion.dev/docs/use-current-frame)).
- `useVideoConfig()` returns `width`, `height`, `fps`, `durationInFrames`, `id`,
  `defaultProps`, `props` (4.0+), and per-composition defaults such as
  `defaultCodec`. `durationInFrames` is the duration of the **nearest enclosing
  finite sequence**, not necessarily the composition; a nested sequence with an
  explicit duration can report its own duration even if its parent ends sooner
  ([useVideoConfig](https://www.remotion.dev/docs/use-video-config)).
- A component should be a pure function of frame: the same frame must always
  produce the same pixels, and frames may be rendered out of order and in parallel.
  Animate from `useCurrentFrame()` only. CSS `transition`/`animation`, wall-clock
  time, unseeded randomness and module-level mutable state break rendering or
  produce flicker ([flickering](https://www.remotion.dev/docs/flickering)).

## `interpolate()`

`interpolate(value, inputRange, outputRange, options?)` maps a value from one
range to another; the classic use is mapping frames to opacity or position
([interpolate](https://www.remotion.dev/docs/interpolate)).

```tsx
import {Easing, interpolate, useCurrentFrame, useVideoConfig} from 'remotion';

const frame = useCurrentFrame();
const {fps, durationInFrames} = useVideoConfig();

const opacity = interpolate(
  frame,
  [0, 20, durationInFrames - 20, durationInFrames],
  [0, 1, 1, 0],
  {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'},
);

const translateY = interpolate(frame, [0, 2 * fps], ['0px 240px', '0px 0px'], {
  easing: Easing.bezier(0.42, 0, 0.58, 1),
  extrapolateLeft: 'clamp',
  extrapolateRight: 'clamp',
});
```

Rules and options:

- **Default extrapolation is `extend`.** After `[0, 20]`, `[0, 1]` returns `2` at
  frame 40. Pass `extrapolateLeft: 'clamp'` and `extrapolateRight: 'clamp'` unless
  you deliberately want unbounded growth. Other modes: `wrap`, `identity`.
- `inputRange` and `outputRange` must have the same length; with one keyframe the
  single output value is returned (4.0.469+). More than two keyframes let you
  define hold/fade segments in one call.
- `easing` applies **within each segment** between adjacent keyframes. Since
  4.0.462, pass an array of functions (length `inputRange.length - 1`) for
  per-segment easing: `easing: [Easing.out(Easing.cubic), Easing.in(Easing.cubic)]`.
- `output` option: for CSS `scale`, use
  `output: 'perceptual-scale'` (4.0.490) so visible area changes linearly; the
  default additive interpolation changes area quadratically.
- `outputRange` can contain CSS transform strings for `scale`, `translate`,
  `rotate` and `transformOrigin` (4.0.472); all values in one call must share a
  type and units. `outputType` (4.0.526) explicitly selects `'scale'`,
  `'translate'`, `'rotate'`, `'transform-origin'` or `'font-weight'`.
- `posterize: n` quantizes the input so an animation updates only every `n`
  frames (4.0.470).
- Discrete strings and booleans cannot be blended; switch them with
  `Easing.step1` and pass only discrete values (4.0.509/4.0.530). Every segment
  must use `Easing.step1`.
- **Keep the `interpolate()` call inline in the prop** (e.g.
  `opacity={interpolate(...)}` assigned in JSX) and use `scale`, `translate`,
  `rotate`, `opacity` rather than animated `top`/`left` or `transform` strings:
  Studio can then show keyframes and edit them interactively
  ([animating properties](https://www.remotion.dev/docs/animating-properties)).

`interpolateColors()` maps between colors; `Easing` is covered below.

## `spring()` and easing

`spring()` produces physics-based progress from `0` to `1` (by default) driven by
`frame` and `fps` ([spring](https://www.remotion.dev/docs/spring)):

```tsx
import {interpolate, spring, useCurrentFrame, useVideoConfig} from 'remotion';

const frame = useCurrentFrame();
const {fps} = useVideoConfig();

const progress = spring({
  frame,
  fps,
  config: {damping: 200, stiffness: 100, mass: 1},
  delay: 10,                // frames to wait before starting
  durationInFrames: 40,     // stretch the curve to exactly 40 frames
});

const scale = interpolate(progress, [0, 1], [0.8, 1]);
```

- Defaults: `from: 0`, `to: 1`, `mass: 1`, `damping: 10`, `stiffness: 100`,
  `overshootClamping: false`. The default damping bounces; `damping: 200` removes
  visible bounce (the official transitions example uses it).
- `frame` is the time value; the spring starts at frame 0. Delay via `delay` or
  by passing `frame - offset`; `reverse: true` runs it backwards.
- Order of operations: `durationInFrames` stretches the curve first, then
  `reverse`, then `delay`.
- `spring()` may overshoot `to`; clamp or interpolate the result. `measureSpring()`
  returns how many frames a configuration takes.
- `Easing` supplies curves for `interpolate()`: `Easing.bezier(x1, y1, x2, y2)`,
  `Easing.in/out/inOut`, and presets `linear`, `quad`, `cubic`, `poly`, `sin`,
  `exp`, `circle`, `back`, `bounce`, `elastic`, `ease`, `spring`, plus `step0` /
  `step1` ([Easing](https://www.remotion.dev/docs/easing)).

Use `interpolate()` for explicit keyframes and `spring()` for natural motion;
they compose (`interpolate(springProgress, [0, 1], [from, to])`).

## Timing props: `from`, `trimBefore`, `durationInFrames`, `playbackRate`, `loop`

Remotion's timed components share one set of timing props
([timing](https://www.remotion.dev/docs/timing)):

| Prop | Effect |
|---|---|
| `from` | Places the item on the parent timeline; children see frame 0 when it appears |
| `trimBefore` | Skips the first N frames of the child timeline (4.0.482+); starts at `from`, but children receive an advanced frame |
| `durationInFrames` | How many frames of the child range are shown; default infinite |
| `playbackRate` | Speeds up or slows children (including media); callback supported for speed ramps (4.0.528+); default `1` |
| `loop` | Repeats the selected range until the parent ends; requires a finite duration except media with intrinsic duration (4.0.530+) |
| `loopBehavior` | `"repeat"` (default) or `"extend"` for callbacks when looping (4.0.551+) |
| `freeze` | Freezes children at a frame without remounting (4.0.476+) |
| `layout` | `"absolute-fill"` (default on `<Sequence>`) or `"none"` |
| `premountFor` / `postmountFor` | Mount early/late to preload assets; Studio defaults to 2 s premount since 4.0.535; Player default is 0 s in v4 (2 s in v5) |
| `hidden`, `name`, `showInTimeline` | Studio visibility and labels |
| `cropLeft/Right/Top/Bottom` | Animated edge crops for `absolute-fill` layouts (4.0.500+) |

For constant speed, the child frame is
`trimBefore + (frame - from) * playbackRate`; with `loop`, it is
`trimBefore + ((frame - from) * playbackRate) % durationInFrames`. The props
apply in the order `from` → `trimBefore` → `durationInFrames` → `playbackRate` →
`loop`. `playbackRate` multiplies with parent sequences and a media component's
own rate ([timing](https://www.remotion.dev/docs/timing)).

### `<Sequence>` vs putting timing props on components

`<Sequence>` is the base timeline primitive and still works, but the current docs
say direct `<Sequence>` use "is not recommended anymore"
([`<Sequence>`](https://www.remotion.dev/docs/sequence)). Prefer setting timing
props on `Interactive` elements, `<AbsoluteFill>` (timing props inherited since
4.0.501), media, `<Img>`, shapes, or custom components wrapped with
`Interactive.create()`. This keeps the timeline flatter and makes Studio show the
item as one editable layer. `<Sequence>` remains valuable for cascading, arbitrary
wrapping, and `layout="none"` inside Three.js/Canvas trees.

```tsx
// Current style: timing props directly on a component
<AbsoluteFill from={30} durationInFrames={90} name="Intro">
  <Title />
</AbsoluteFill>

// Still supported; wraps children in an AbsoluteFill by default
<Sequence from={30} durationInFrames={90} layout="none">
  <Title />
</Sequence>
```

**Layout gotcha**: a `<Sequence>` (and `<Series.Sequence>`) defaults to
`layout="absolute-fill"`, so its children are positioned independently of the
parent flex container. Centering styles on an outer `<AbsoluteFill>` do not
center the contents of a child sequence; put `justifyContent`/`alignItems` on each
scene's own container (verified by rendering 4.0.552). Use `layout="none"` when
the parent should control layout.

### `<Series>`

`<Series>` plays `<Series.Sequence>` children one after another; since 4.0.443 it
is a `<Sequence>` under the hood with `layout` defaulting to `"none"`
([series](https://www.remotion.dev/docs/series)).

```tsx
import {Series} from 'remotion';

<Series>
  <Series.Sequence durationInFrames={40}>
    <SceneA />
  </Series.Sequence>
  <Series.Sequence durationInFrames={60}>
    <SceneB />
  </Series.Sequence>
</Series>
```

- Every `Series.Sequence` needs a positive integer duration; only the last may be
  `Infinity`.
- `offset` delays (positive) or pulls earlier (negative) a sequence and shifts the
  ones after it; a negative offset overlays the previous scene.
- `trimBefore`, `playbackRate`, `freeze` work like `<Sequence>`. To loop inside a
  scene, put a looping `<Sequence>` inside `<Series.Sequence>`.

### `<TransitionSeries>`

`@remotion/transitions` (4.0.53+) turns `<Series>` into a sequence with
transitions ([TransitionSeries](https://www.remotion.dev/docs/transitions/transitionseries)):

```tsx
import {linearTiming, springTiming, TransitionSeries} from '@remotion/transitions';
import {fade} from '@remotion/transitions/fade';
import {wipe} from '@remotion/transitions/wipe';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={60}>
    <SceneA />
  </TransitionSeries.Sequence>
  <TransitionSeries.Transition
    presentation={fade()}
    timing={springTiming({config: {damping: 200}})}
  />
  <TransitionSeries.Sequence durationInFrames={60}>
    <SceneB />
  </TransitionSeries.Sequence>
  <TransitionSeries.Transition
    presentation={wipe()}
    timing={linearTiming({durationInFrames: 30})}
  />
  <TransitionSeries.Sequence durationInFrames={60}>
    <SceneC />
  </TransitionSeries.Sequence>
</TransitionSeries>
```

- A `Transition` overlaps the two scenes, so it **shortens** the total duration by
  the transition length; `Overlay` (4.0.415+) renders on top of the cut without
  changing timing. Example: 40 + 60 frames with a 30-frame transition = 70 frames.
- Only `Sequence`, `Transition` and `Overlay` may be direct children. A
  `Transition` needs a sequence before or after it. `layout="none"` is deprecated
  and throws from 5.0; scenes must be absolutely positioned.
- `timing` is `linearTiming({durationInFrames})` or `springTiming({...})`; if
  `presentation` is omitted, `slide()` is used. Presentations include `fade`,
  `wipe`, `slide`, `flip`, `clockWipe`, `iris`, `cube`, `dissolve` and more;
  `TransitionSeries.Overlay` takes `durationInFrames` and `offset`.
- Transitions can also animate a scene's entrance/exit by placing a transition
  first or last.
- `useTransitionProgress()` gives the progress of the transition inside a scene;
  transitions can carry audio (`@remotion/transitions/audio-transitions`).
- Motion blur for transitions is available from 4.0.545 via
  `motionBlur={{shutterAngle, samples}}` on `TransitionSeries.Transition`; it
  requires an HTML-in-canvas presentation.

## Studio-editable layers

- `<Interactive>` (4.0.475+) exposes HTML/SVG elements (`Interactive.Div`,
  `Interactive.Span`, `Interactive.Svg`, ...) that are selectable and draggable in
  Studio; timing props work directly on them ([interactive](https://www.remotion.dev/docs/interactive)).
- `Interactive.create({Component, schema, layout})` (4.0.536+) wraps a custom
  component with timing/premount/crop props and Studio controls. Use it to make a
  scene or caption component a single timeline layer
  ([Interactive.create](https://www.remotion.dev/docs/interactive-create)).
- For keyframe editing, keep `interpolate()` keyframe arrays inline and animate
  `scale`, `translate`, `rotate`, `opacity`; avoid animated `top`/`left` and
  `transform` strings ([interactivity best practices](https://www.remotion.dev/docs/studio/interactivity-best-practices)).

## Sources

- [Basics](https://www.remotion.dev/docs/basics) · [Animating properties](https://www.remotion.dev/docs/animating-properties) · [`useCurrentFrame()`](https://www.remotion.dev/docs/use-current-frame) · [`useVideoConfig()`](https://www.remotion.dev/docs/use-video-config)
- [`interpolate()`](https://www.remotion.dev/docs/interpolate) · [`spring()`](https://www.remotion.dev/docs/spring) · [`Easing`](https://www.remotion.dev/docs/easing) · [Flickering](https://www.remotion.dev/docs/flickering)
- [Timing and trimming](https://www.remotion.dev/docs/timing) · [`<Sequence>`](https://www.remotion.dev/docs/sequence) · [`<Series>`](https://www.remotion.dev/docs/series) · [`<TransitionSeries>`](https://www.remotion.dev/docs/transitions/transitionseries) · [`<AbsoluteFill>`](https://www.remotion.dev/docs/absolute-fill)
- [`Interactive`](https://www.remotion.dev/docs/interactive) · [`Interactive.create()`](https://www.remotion.dev/docs/interactive-create) · [Interactivity best practices](https://www.remotion.dev/docs/studio/interactivity-best-practices)
