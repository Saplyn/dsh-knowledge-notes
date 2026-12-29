# Remotion: project model, rendering CLI and licensing

> Last verified: 2026-12-30 · Applies to: Remotion 4.0.552 (latest stable 4.x; Remotion 5.0 not released) · Status: verified
> Sources: [Getting started](https://www.remotion.dev/docs/), [Compositions](https://www.remotion.dev/docs/compositions), [`<Composition>`](https://www.remotion.dev/docs/composition), [registerRoot()](https://www.remotion.dev/docs/register-root), [CLI reference](https://www.remotion.dev/docs/cli), [Render](https://www.remotion.dev/docs/render), [Encoding guide](https://www.remotion.dev/docs/encoding), [License & Pricing](https://www.remotion.dev/docs/license/pricing), [License FAQ](https://www.remotion.dev/docs/license/faq), [v4.0.552 release](https://github.com/remotion-dev/remotion/releases/tag/v4.0.552)

Remotion is a React framework for creating videos programmatically. You write a
React component, read the current frame with `useCurrentFrame()`, and render the
frame's UI; Remotion previews it in Remotion Studio, embeds it in a web app with
`@remotion/player`, or renders it in headless Chrome and encodes it with FFmpeg
(or, in the browser, WebCodecs). [Studio](https://www.remotion.dev/docs/studio)
edits are saved back to code, so the project remains the source of truth.

## Where it fits

Use Remotion when video should be **generated from code and data**:

- Personalized or batch videos (one template, many data inputs).
- Motion graphics built from React, HTML, CSS, SVG, canvas or WebGL.
- A video preview or editor embedded in a web application (`<Player>`).
- Repeated renders in CI or a serverless/container pipeline.

Use FFmpeg or a non-linear editor directly when the job is trimming, concatenating,
transcoding or color-grading existing footage, or when a human needs a freeform
timeline. Remotion uses FFmpeg for encoding and exposes FFmpeg/FFprobe through
`npx remotion ffmpeg`/`ffprobe`, but its authoring model is a React component per
frame, not a media timeline. For a timeline UI, Remotion offers the paid Editor
Starter and Timeline SDK rather than making Studio a general NLE.

## Setup

```bash
# Recommended first project; --blank renders an empty video until you add content
npx create-video@latest --hello-world my-video
cd my-video
npm run dev                 # Remotion Studio
npx remotion render HelloWorld out/video.mp4
```

`npx create-video@latest` opens a wizard for package manager, template and Agent
Skills; flags such as `--blank`, `--hello-world`, `--next` (Next.js template),
`--vercel` (Next.js + Vercel Sandbox) and `--render-server` select a template
directly. The default installation docs note that the **blank** template renders
an empty video, so **hello-world** is better for a first look
([installation](https://www.remotion.dev/docs/)).

Requirements (4.0.552): Node 16+ or Bun 1.0.3+, macOS 15+ (older versions
unsupported), Linux with glibc 2.35+ (Amazon Linux 2023 on ARM64 needs glibc
2.34; x64 is unsupported), plus Linux shared libraries. Alpine Linux and nixOS
are unsupported ([installation](https://www.remotion.dev/docs/)).

All `@remotion/*` packages must match the `remotion` version. Use
`npx remotion add <package>` to install a package at the matching version, and
`npx remotion versions` to list installed versions and verify that auxiliary
packages (Zod, Mediabunny, Transformers) match the recommended versions
([add](https://www.remotion.dev/docs/cli/add), [versions](https://www.remotion.dev/docs/cli/versions)).

## Project structure

```text
my-video/
├─ public/                 # assets addressed by staticFile()
├─ src/
│  ├─ index.ts             # registerRoot(RemotionRoot)
│  ├─ Root.tsx             # <Composition> definitions
│  ├─ MyComposition.tsx    # the video component
│  └─ ...
├─ remotion.config.ts      # optional Config defaults (CLI/Studio only)
├─ package.json
└─ out/                    # default render output
```

- `src/index.ts` must call `registerRoot()` **once** and should stay separate from
  the composition list: Fast Refresh re-executes the root file, and
  `registerRoot()` must run only once. Deferring it until after dynamic imports
  is supported without `delayRender()` ([registerRoot](https://www.remotion.dev/docs/register-root)).
- `src/Root.tsx` returns one or more `<Composition>` elements, usually inside a
  fragment; `<Folder>` groups them in the Studio sidebar.
- `public/` must sit next to the `package.json` that depends on `remotion`, even
  if the Remotion code lives in `src/remotion/` ([staticFile](https://www.remotion.dev/docs/staticfile)).
- A `remotion.config.ts` sets `Config` defaults for the Studio and CLI; explicit
  CLI flags take precedence. **It has no effect on the Node SSR APIs**
  ([config](https://www.remotion.dev/docs/config), [renderer](https://www.remotion.dev/docs/renderer)).

## Registering a video

```tsx title="src/Root.tsx"
import {Composition} from 'remotion';
import {MyComposition} from './MyComposition';

export const RemotionRoot: React.FC = () => (
  <>
    <Composition
      id="MyComposition"
      component={MyComposition}
      durationInFrames={150}
      fps={30}
      width={1920}
      height={1080}
      defaultProps={{title: 'Hello'}}
      calculateMetadata={({props}) => ({durationInFrames: props.title ? 150 : 90})}
    />
  </>
);
```

`<Composition>` props ([reference](https://www.remotion.dev/docs/composition)):

| Prop | Meaning |
|---|---|
| `id` | Unique composition ID used by the CLI, Studio and render APIs; only letters, numbers and `-` |
| `component` **or** `lazyComponent` | Component directly, or a function returning a dynamic import (default export required for `lazyComponent`) |
| `durationInFrames`, `fps`, `width`, `height` | Video properties; first frame is `0`, last is `durationInFrames - 1` |
| `defaultProps?` | Props used when no input props are supplied; must be JSON-serializable (also accepts `Date`, `Map`, `Set`, `staticFile()`); Studio infers basic controls from these since 4.0.516 |
| `schema?` | Optional top-level Zod object for validation and custom Studio controls; not required for editing ([schemas](https://www.remotion.dev/docs/schemas)) |
| `calculateMetadata?` | Async transform of props and/or `durationInFrames`/`width`/`height`/`fps`, plus per-composition defaults ([guide](https://www.remotion.dev/docs/calculate-metadata)) |

`<Still>` is a single-frame composition with the same API but no `durationInFrames`
or `fps`; use it for thumbnails and static images. For a full walkthrough of props
and metadata, see remotion-rendering-and-scaling.md.

## Studio and CLI

`npx remotion studio` (alias `preview`) starts the local Studio; templates wire it
to `npm run dev` ([studio](https://www.remotion.dev/docs/studio)). Studio previews
compositions, edits props/keyframes, adds effects/elements, transcribes captions,
and can render video, stills or render in the browser. The CLI is the automation
surface ([CLI reference](https://www.remotion.dev/docs/cli)):

| Command | Purpose |
|---|---|
| `npx remotion studio [entry]` | Preview/edit project |
| `npx remotion render [entry\|serve-url] [id] [out]` | Render video or audio; without an ID it shows a picker on a TTY |
| `npx remotion still [entry\|serve-url] [id] [out]` | Render one frame; `--frame` defaults to `0`, `-1` is last |
| `npx remotion compositions [entry]` | List available compositions |
| `npx remotion bundle [entry]` | Build a relocatable bundle (default `build/`) |
| `npx remotion benchmark [entry] [ids]` | Compare render times across compositions/concurrency values |
| `npx remotion add <pkg>` / `versions` / `upgrade` | Add matching packages, check versions, upgrade |
| `npx remotion lambda ...` / `cloudrun ...` | Manage and render on cloud providers |
| `npx remotion whisper ...` / `ffmpeg` / `ffprobe` | Local transcription, FFmpeg/FFprobe wrappers |

**Non-interactive renders fail rather than wait for a picker.** In CI, pass the
composition ID explicitly; the error lists the available IDs
([render](https://www.remotion.dev/docs/render)).

Frequently used `render` flags ([reference](https://www.remotion.dev/docs/cli/render)):

- `--props='{"k":"v"}'` or `--props=./props.json` — input props (file form is safer on Windows shells).
- `--codec=h264` (default), `h265`, `vp8`, `vp9`, `av1`, `prores`, `gif`, `h264-mkv`, `h264-ts`, `mp3`, `wav`, `aac`.
- `--concurrency=N` — browser tabs rendering frames in parallel; default is based on CPU threads; max is `os.cpus().length`; percentages allowed.
- `--crf=N` or `--video-bitrate=...` — quality control; mutually exclusive.
- `--image-format=jpeg` (default), `png`, `none`; `--pixel-format=yuva420p` etc.
- `--scale=1.5`, `--frames=0-59,90-`, `--frames=0,30,60` (individual frames become an image sequence), `--sequence`.
- `--muted`, `--separate-audio-to=/abs/path/audio.wav`, `--enforce-audio-track`.
- `--overwrite` (enabled by default; use `--overwrite=false`), `--timeout=30000` (ms per frame for `delayRender()`), `--log=verbose`.
- `--public-dir`, `--config`, `--env-file`, `--browser-executable`, `--chrome-mode=headless-shell|chrome-for-testing`.

The `--props` flag accepts inline JSON or a JSON file; Windows shells strip
quotes from inline JSON, so use a file there.

## Render pipeline

```text
src/index.ts ──bundle()──▶ bundle (Webpack; Rspack optional)
                              │
                     headless Chrome tabs (--concurrency)
                              │  frame screenshots (JPEG/PNG/shared memory)
                              ▼
                     FFmpeg encode ──▶ MP4/WebM/ProRes/GIF/audio/image sequence
```

- `npx remotion render` bundles the entry point, opens headless Chrome, renders
  frames across tabs, then encodes with FFmpeg. `renderMedia()` in
  `@remotion/renderer` combines frame rendering and stitching; prefer it over
  `renderFrames()` + `stitchFramesToVideo()` ([renderer](https://www.remotion.dev/docs/renderer)).
- Bundle once and reuse it for many parameterized renders; a `bundle()` output
  or deployed site is a *serve URL* that `renderMedia()`/`selectComposition()` can
  use ([SSR](https://www.remotion.dev/docs/ssr-node)).
- **Concurrency is per-browser-tab, not per-FFmpeg-thread.** More tabs render
  more frames in parallel but compete for CPU and memory. Use
  `npx remotion benchmark --concurrencies=2,4,8` to find the best value
  ([performance](https://www.remotion.dev/docs/performance)).
- `--log=verbose` reports the slowest frames; use it before optimizing.
- Frame capture defaults to JPEG (quality 80) for speed; `--image-format=png` is
  required for transparency and is slower. Shared-memory capture bypasses JPEG
  compression on supported platforms ([quality](https://www.remotion.dev/docs/quality)).

## Codecs, quality and output formats

Default codec is `h264` ([encoding](https://www.remotion.dev/docs/encoding),
[`setCodec`](https://www.remotion.dev/docs/config#setcodec)):

| Codec | Container | Size | Speed | Browser support | Notes |
|---|---|---|---|---|---|
| `h264` | `.mp4`, `.mov`, `.mkv` | medium | very fast | very good | Default; hardware acceleration possible |
| `h265` | `.mp4`, `.mkv`, `.hevc` | medium | fast | very poor | HEVC; hardware acceleration possible |
| `vp8` | `.webm`, `.mkv` | small | slow | okay | Used for transparent WebM |
| `vp9` | `.webm`, `.mkv` | very small | very slow | okay | No hardware acceleration |
| `av1` | `.mp4`, `.webm`, `.mkv` | very small | very slow | okay | **Not available on Lambda or Linux ARM64 GNU** |
| `prores` | `.mov`, `.mkv`, `.mxf` | large | fast | none | For editing/alpha; ProRes profile, not CRF |
| `gif` | `.gif` | — | — | — | `--every-nth-frame`, `--number-of-gif-loops`; no audio |
| `mp3`, `wav`, `aac` | audio | — | — | — | Audio-only export; quality flags ignored |

CRF defaults and ranges: H.264 `18` (1–51), H.265 `23` (0–51), VP8 `9` (4–63),
VP9 `28` (0–63), AV1 `30` (0–63); lower means better quality and larger files.
`--crf` cannot be combined with `--video-bitrate`. With hardware acceleration
`crf` fails when `required` and falls back to software when `if-possible`; use
`--video-bitrate` to keep hardware encoding
([encoding](https://www.remotion.dev/docs/encoding), [quality](https://www.remotion.dev/docs/quality)).

Frequently needed output forms:

```bash
# Audio only (mp3, wav or aac)
npx remotion render src/index.ts MyComp out/audio.mp3
npx remotion render src/index.ts MyComp --codec=mp3

# Image sequence instead of video
npx remotion render src/index.ts MyComp out/frames --sequence --image-format=png

# Single frame (png default; jpeg, webp, pdf also supported)
npx remotion still src/index.ts MyComp out/cover.png --frame=30

# Transparent WebM: PNG frames + alpha pixel format + VP8/VP9
npx remotion render src/index.ts MyComp out/overlay.webm \
  --codec=vp8 --image-format=png --pixel-format=yuva420p
```

- **Transparent video**: WebM with alpha needs PNG frames, `yuva420p` and
  `vp8`/`vp9`; ProRes alpha needs `prores` with profile `4444` or `4444-xq` and
  `yuva444p10le` ([transparent videos](https://www.remotion.dev/docs/transparent-videos)).
  Transparent WebM rendered on Lambda can flicker at chunk boundaries because
  alpha encoding depends on previous frames; prefer ProRes alpha or render WebM in
  one pass locally.
- **Audio-only detection** can use the file extension or `--codec`; if you want a
  silent audio track in a video, use `--enforce-audio-track`. `--separate-audio-to`
  writes audio separately and excludes it from the video output.
- **File extension chooses a default codec**, overridable with `--codec` when the
  container/codec combination is supported.
- **GIFs** use a 256-color palette; reduce frame rate with `--every-nth-frame=N`
  and set loops with `--number-of-gif-loops` (`null` = infinite, `0` = no loop).

## Licensing

Remotion is **source-available under the Remotion License**, not an OSI
open-source license: the code is public and modifiable for your own use, but you
may not copy or modify Remotion to sell, rent, license or sublicense a derivative
([LICENSE.md](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)).

| Plan | Cost | Who / what |
|---|---|---|
| Free License | $0 | Individuals (personal or commercial), non-profit organizations, and for-profit teams/organizations of **up to 3 people**; unlimited commercial use and automation; no account needed |
| Remotion for Automators | **$0.01 per render**, billed in 1,000-render increments ($10), **$100/month minimum** | Companies above the free threshold building automated video products: batch rendering, video editors, prompt-to-video apps, **embedding the Player**; developers building the automation don't need a Creators seat |
| Remotion for Creators | **$25/month per seat** | Companies above the free threshold doing low-volume manual video production in Studio / with agents; one seat per person who makes videos |
| Enterprise | **from $500/month** | Everything in Company License plus private support channel, consulting, custom terms, prioritized requests, Editor Starter |

Source: [License & Pricing](https://www.remotion.dev/docs/license/pricing),
[License FAQ](https://www.remotion.dev/docs/license/faq). Both Automators and
Creators can be combined (combined $100/month minimum).

Key details ([FAQ](https://www.remotion.dev/docs/license/faq), [LICENSE](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)):

- **What counts as a render**: successful generation of a video, audio file, GIF
  or image sequence. An image sequence is one render regardless of frame count.
  **Still renders don't count** (changed November 2026). Studio previews and
  Player playback are not renders.
- **Headcount is company-wide**, even if only one person uses Remotion. Under
  4.x the threshold is "up to 3 employees"; the upcoming 5.0 license makes explicit
  that contractors, freelancers and founders count toward the 4-person threshold
  ([5.0 license changes](https://www.remotion.dev/docs/license/5-0-changes)).
- **Free License has no feature limits** — the difference is price and
  prioritized support, not functionality.
- **Player**: for a company above the free threshold, using the Player in a
  product falls under Remotion for Automators; a Player play is not a billable
  render.
- **License keys**: server-side APIs and the CLI take a **private** key
  (`rm_sec_...`) via `licenseKey` / `--license-key`; client-side rendering takes a
  **public** key (`rm_pub_...`) or `"free-license"`. `Config.setPublicLicenseKey()`
  / `--public-license-key` set the public key
  ([licensing](https://www.remotion.dev/docs/licensing), [cli render](https://www.remotion.dev/docs/cli/render#--license-key)).
- **Telemetry**: in 4.x, sending usage events is voluntary (passing no
  `licenseKey` opts out) — except `renderMediaOnWeb()`, which **always** sends an
  event (IP/host included for browser renders). From 5.0, usage reporting becomes
  mandatory for Remotion for Automators. Enterprise can report monthly instead
  ([telemetry](https://www.remotion.dev/docs/telemetry), [licensing](https://www.remotion.dev/docs/licensing)).
- CLI renders are classified as development (non-billable) by default; pass
  `--is-production` with a license key to report production usage.
- If you are unsure, the [license quiz](https://www.remotion.dev/license/quiz)
  walks through eligibility; contact Remotion for edge cases (agencies, client
  ownership, contractors).

## Sources

- [Remotion documentation](https://www.remotion.dev/docs/) — installation, system requirements
- [Compositions](https://www.remotion.dev/docs/compositions) · [`<Composition>`](https://www.remotion.dev/docs/composition) · [`registerRoot()`](https://www.remotion.dev/docs/register-root) · [`staticFile()`](https://www.remotion.dev/docs/staticfile)
- [Command line reference](https://www.remotion.dev/docs/cli) · [`npx remotion render`](https://www.remotion.dev/docs/cli/render) · [`npx remotion still`](https://www.remotion.dev/docs/cli/still) · [`npx remotion bundle`](https://www.remotion.dev/docs/cli/bundle) · [`npx remotion benchmark`](https://www.remotion.dev/docs/cli/benchmark) · [`npx remotion add`](https://www.remotion.dev/docs/cli/add) · [`npx remotion versions`](https://www.remotion.dev/docs/cli/versions)
- [Render your video](https://www.remotion.dev/docs/render) · [Encoding guide](https://www.remotion.dev/docs/encoding) · [Quality guide](https://www.remotion.dev/docs/quality) · [Transparent videos](https://www.remotion.dev/docs/transparent-videos) · [GIFs](https://www.remotion.dev/docs/render-as-gif) · [Still images](https://www.remotion.dev/docs/stills)
- [Configuration file](https://www.remotion.dev/docs/config) · [`@remotion/renderer`](https://www.remotion.dev/docs/renderer) · [Performance](https://www.remotion.dev/docs/performance)
- [License & Pricing](https://www.remotion.dev/docs/license/pricing) · [License FAQ](https://www.remotion.dev/docs/license/faq) · [LICENSE.md](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md) · [5.0 license changes](https://www.remotion.dev/docs/license/5-0-changes) · [Telemetry](https://www.remotion.dev/docs/telemetry)
- [v4.0.552 release notes](https://github.com/remotion-dev/remotion/releases/tag/v4.0.552)
