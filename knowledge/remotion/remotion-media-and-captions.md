# Remotion media, assets, fonts and captions

> Last verified: 2026-12-30 · Applies to: Remotion 4.0.552 (4.x) · Status: verified
> Sources: [`@remotion/media`](https://www.remotion.dev/docs/media), [`<Video>`](https://www.remotion.dev/docs/media/video), [`<Audio>`](https://www.remotion.dev/docs/media/audio), [Video tags](https://www.remotion.dev/docs/video-tags), [Adding video and audio](https://www.remotion.dev/docs/videos), [`staticFile()`](https://www.remotion.dev/docs/staticfile), [`<Img>`](https://www.remotion.dev/docs/img), [Fonts](https://www.remotion.dev/docs/fonts), [Exporting audio](https://www.remotion.dev/docs/audio/exporting), [`@remotion/media-utils`](https://www.remotion.dev/docs/get-audio-data), [Captions](https://www.remotion.dev/docs/captions/), [`@remotion/captions`](https://www.remotion.dev/docs/captions/api), [Effects](https://www.remotion.dev/docs/effects)

## Video and audio: use `@remotion/media`

For new projects, use `<Video>` and `<Audio>` from **`@remotion/media`**
([media overview](https://www.remotion.dev/docs/media)). During rendering,
`<Video>` extracts the exact frame with Mediabunny and draws it to a `<canvas>`;
`<Audio>` extracts audio with Mediabunny instead of FFmpeg. Both are
frame-accurate and are the fastest and most feature-complete tags
([video tags](https://www.remotion.dev/docs/video-tags)).

```tsx
import {Audio, Video} from '@remotion/media';
import {AbsoluteFill, staticFile} from 'remotion';

export const MyComp = () => (
  <AbsoluteFill>
    <Video src={staticFile('clip.mp4')} objectFit="cover" />
    <Audio src={staticFile('music.mp3')} volume={0.2} loop />
  </AbsoluteFill>
);
```

- Place assets in `public/` and pass `staticFile('clip.mp4')`; remote URLs are
  allowed but must send CORS headers. Without CORS, server-side rendering falls
  back from `@remotion/media` to `<OffthreadVideo>` / `<Html5Audio>` (and preview
  to `<Html5Video>`); handle this with `onError` or configure CORS.
- A `<Video>`'s own audio is included by default. Add `muted` to silence the
  video and keep background audio; `volume` also affects a video's audio.
- Both components accept `from`, `durationInFrames`, `trimBefore`, `loop`,
  `playbackRate`, `volume`, `muted` and `toneFrequency`; timing props are the
  same as `<Sequence>` ([timing](https://www.remotion.dev/docs/timing)).
- `volume` is `0..1`; pass an `interpolate(frame, ...)` result to fade. The
  callback form `volume={(frame) => number}` still exists but is no longer
  recommended — inline `interpolate()` lets Studio display/edit the curve.
- `playbackRate` changes speed; **for `@remotion/media` it changes pitch by
  default**. Pass `preservePitch` (4.0.538+) to keep pitch, or `toneFrequency` as
  an independent pitch multiplier. (`<OffthreadVideo>`/`<Html5Video>` preserve
  pitch by default.) Reverse playback is not supported.
- `loop` repeats; `loopBehavior` (4.0.551+) controls whether callbacks see a
  reset (`"repeat"`, default) or increasing (`"extend"`) frame. A media clip that
  ends without `loop` keeps its last frame visible.
- `onError` can return `'fallback'` (default) or `'fail'`. Set
  `disallowFallbackToOffthreadVideo` if a silent fallback is unacceptable.
- `pauseWhenBuffering` (default `true`, 4.0.548+) makes the Player/Studio pause
  while the current frame cannot be shown; it does not affect rendering.
- **Supported containers** (with fallback for unsupported): `.aac`, `.flac`,
  `.m3u8` (HLS), `.m4a`, `.mkv`, `.mov`, `.mp3`, `.mp4`, `.ogg`, `.wav`, `.webm`.
  Codecs: AAC, FLAC, H.264, MP3, Opus, VP8, VP9, Vorbis; ProRes preview/rendering
  needs the ProRes decoder enabled.
- **Frame capture**: `@remotion/media` is a canvas; style it like a canvas and use
  `objectFit` (`contain`/`cover`/`fill`) for the video itself. Native HTML video
  props such as `ref` are not available in the same way as `<Html5Video>`.

The older tags remain available from `remotion`:

| Tag | Technology | Frame-perfect | Preview | Client-side render | When to use |
|---|---|---|---|---|---|
| `<Video>`/`<Audio>` (`@remotion/media`) | Mediabunny + WebCodecs | Yes | WebCodecs | Yes | Default for new code; fastest; supports HLS, looping, `preservePitch` |
| `<OffthreadVideo>` | Rust + FFmpeg extractor | Yes | HTML5 video | No | Fallback; FFmpeg-only codecs/containers (AV1, H.265, AC3, PCM, AVI/FLV); no CORS requirement |
| `<Html5Video>` / `<Html5Audio>` | Native HTML5 element | No | HTML5 | No | Legacy browser-native behavior; not recommended for frame-perfect rendering |

`<Html5Video>` and `<OffthreadVideo>` are explicitly described as "not optimized"
for rendering; migrate existing code when feasible
([performance](https://www.remotion.dev/docs/performance)).

## Assets: `public/`, `staticFile()`, `<Img>`

`staticFile('name.ext')` turns a file in `public/` into a URL that works in
Studio, the Player, SSR and Lambda. Use it instead of hardcoding `/name.ext`; it
keeps assets relocatable and avoids collisions with composition IDs
([staticFile](https://www.remotion.dev/docs/staticfile)).

- `public/` must be next to the `package.json` that depends on `remotion`. Use
  `--public-dir` / `Config.setPublicDir()` only when needed.
- Since v4, `staticFile()` URI-encodes the filename; don't pre-encode paths.
- `getStaticFiles()` lists the public folder; `watchStaticFile()` watches changes.
- Remote images can be passed to `<Img src="https://...">` directly; remote media
  needs CORS.

`<Img>` is the image equivalent of `<Video>`: Remotion waits for it to load before
capturing a frame, avoiding flicker ([Img](https://www.remotion.dev/docs/img)).
It accepts `src`, `onError`, effects, crops, timing props and `pauseWhenLoading`
(Player/Studio). A plain `<img>` may yield a loading-state screenshot; use `<Img>`
for remote or slow images. When `effects` is non-empty, `<Img>` renders a
`<canvas>` and drops image-only props such as `srcSet` and `alt`.

For CSS backgrounds and masks, prefer `<Img>`/`<Video>` layers: `background-image`
and `mask-image` are known sources of flicker/loading problems
([flickering](https://www.remotion.dev/docs/flickering)).

## Fonts

Three supported approaches ([fonts](https://www.remotion.dev/docs/fonts)):

```tsx
// 1. Google Fonts via @remotion/google-fonts (type-safe; no CSS file)
import {loadFont} from '@remotion/google-fonts/TitanOne';
const {fontFamily} = loadFont('normal', {weights: ['400'], subsets: ['latin']});

// 2. Local fonts via @remotion/fonts (4.0.164+)
import {loadFont as loadLocalFont} from '@remotion/fonts';
import {staticFile} from 'remotion';
const family = 'Inter';
loadLocalFont({family, url: staticFile('Inter-Regular.woff2'), weight: '500'});

// 3. Manual FontFace() + delayRender(), or an imported CSS @font-face
```

- Remotion automatically waits for fonts loaded via CSS/import since v2.2; still
  call `delayRender()`/`useDelayRender()` when loading a font manually with
  `FontFace` and using it in the same render.
- Load fonts once in a shared module; only then call `measureText()`, `fitText()`
  or `fillTextBox()` from `@remotion/layout-utils` (they validate font loading by
  default in v5).
- Remotion 5 requires explicit `weights` and `subsets` in `@remotion/google-fonts`
  `loadFont()`; specifying them already is forward-compatible.
- `@remotion/web-renderer` has known SVG-font limitations; `@remotion/fonts` and
  `@remotion/google-fonts` mitigate SVG `<text>` fonts since 4.0.525.

## Audio-only output and audio visualization

Audio is included automatically in video renders. For audio-only output, use an
audio codec or an audio extension ([exporting audio](https://www.remotion.dev/docs/audio/exporting)):

```bash
npx remotion render src/index.ts MyComp out/audio.mp3
npx remotion render src/index.ts MyComp --codec=wav
```

- Audio codecs: `mp3`, `wav`, `aac`; quality settings are ignored for audio-only
  output. `aac` writes raw ADTS AAC for `.aac`; use `.m4a` for an MPEG-4 container.
- Exclude audio from a video with `--muted` / `muted: true` on every media tag;
  force a silent track with `--enforce-audio-track` (useful for chunks that will
  be concatenated); write audio separately with
  `--separate-audio-to=/abs/path/audio.wav` (excluded from the main output).
- `@remotion/media` audio and `<Video>` audio both obey `volume`, `muted` and
  `loop`.

For waveforms, spectrum bars and audio-reactive visuals, use
`@remotion/media-utils` ([getAudioData](https://www.remotion.dev/docs/get-audio-data),
[useAudioData](https://www.remotion.dev/docs/use-audio-data),
[visualizeAudio](https://www.remotion.dev/docs/visualize-audio)):

- `useAudioData(src)` loads and caches audio; `getAudioData(src)` is the async
  version. A `sampleRate` option exists (default 48000 since 4.0.121); set it
  explicitly for cross-machine determinism.
- `visualizeAudio({audioData, frame, fps, numberOfSamples, smoothing?})` returns
  an array of sample amplitudes; `numberOfSamples` must be a power of two.
  `frame` refers to the **audio track's** frame — offset it when the audio is
  trimmed or delayed. `optimizeFor: 'speed'` is faster and will become the default
  in v5.
- `useWindowedAudioData()` loads a sliding window for long tracks;
  `visualizeAudioWaveform()` and `getWaveformPortion()` render waveforms.
- `getVideoMetadata()`/`getAudioDurationInSeconds()` are in `@remotion/media-utils`
  in 4.x. Remotion 5 removes `getVideoMetadata()` from `@remotion/renderer` and
  points to [Mediabunny](https://www.remotion.dev/docs/mediabunny/metadata).

## Captions

`@remotion/captions` handles caption data; rendering is ordinary React/HTML/CSS
([captions overview](https://www.remotion.dev/docs/captions/)). A `Caption` is
`{text, startMs, endMs, timestampMs, confidence}`; tokens may be word-level.

- **Import**: `parseSrt({input})` and `parseVtt({input})` (VTT from 4.0.537) return
  `{captions: Caption[]}`. Fetch the subtitle file with `staticFile()` and parse
  it; wrap the async work in `useDelayRender()`.
- **Display**: convert the current frame to milliseconds
  (`(frame / fps) * 1000`) and render the captions/tokens whose range contains it.
  Word highlighting is a function of the captured token.
- **Editable captions**: wrap the captions component with `Interactive.create()`
  and `schema: Interactive.captionsSchema` (4.0.536+) so Studio shows an orange
  caption layer, lets you edit/retime the transcript, and keeps the caption track
  alongside the media. Put the captions adjacent to the video/audio and apply
  trims/speed changes on the outer component so captions stay in sync.
- **TikTok-style pages**: `createTikTokStyleCaptions({captions,
  combineTokensWithinMilliseconds})` groups tokens into pages with token
  `fromMs`/`toMs` for word-by-word highlighting (4.0.216+).
- **Export**: burn in by rendering normally; emit a sidecar using `<Artifact>`
  plus `serializeSrt()`/`serializeVtt()` (WebVTT export 4.0.550+). `--captions-to`
  (JSON `Caption[]` export) is documented as **4.0.553** and is not in 4.0.552.
- **Transcription**: Studio can generate captions locally; programmatically,
  `@remotion/whisper-webgpu` is the recommended modern option (browser/Node/Bun,
  offline, WebGPU). Alternatives: `@remotion/install-whisper-cpp`,
  `@remotion/openai-whisper` (paid API), `@remotion/elevenlabs` (paid API)
  ([transcribing](https://www.remotion.dev/docs/captions/transcribing)).
- Captions can be shown only in previews by checking `useRemotionEnvironment().isRendering`.

## Effects (overview)

`@remotion/effects` (4.0.464+) applies pixel effects to elements via an `effects`
array ([effects](https://www.remotion.dev/docs/effects)):

```tsx
import {Video} from '@remotion/media';
import {blur} from '@remotion/effects/blur';

<Video src="https://remotion.media/video.mp4" effects={[blur({radius: 40})]} />;
```

- Supported directly: `<Solid>`, `<Video>`, `<Img>`, `<CanvasImage>`,
  `<AnimatedImage>`, `<Gif>`, `<RemotionRiveCanvas>`, `@remotion/shapes`
  components. Arbitrary HTML can be wrapped in `<HtmlInCanvas>` to accept
  effects.
- Effects apply in array order; they can be created with `createEffect()`;
  `effectsOutputSize` sets their processing resolution.
- Backends: WebGPU → WebGL2 → 2D selected automatically; Lambda uses WebGL2/2D.
  `Config.setPreferredEffectBackend()` / `--preferred-effect-backend` pins one.
  Rendering fails if no implementation is available for an effect.
- Motion blur is supported from 4.0.545 (`@remotion/motion-blur` and transition
  `motionBlur`). Effects and GPU-heavy CSS are costly in cloud renders; see
  remotion-rendering-and-scaling.md.

## Sources

- [`@remotion/media`](https://www.remotion.dev/docs/media) · [`<Video>`](https://www.remotion.dev/docs/media/video) · [`<Audio>`](https://www.remotion.dev/docs/media/audio) · [Video tags](https://www.remotion.dev/docs/video-tags) · [Adding video and audio](https://www.remotion.dev/docs/videos)
- [Audio: volume](https://www.remotion.dev/docs/audio/volume) · [Trimming](https://www.remotion.dev/docs/audio/trimming) · [Speed](https://www.remotion.dev/docs/audio/speed) · [Exporting audio](https://www.remotion.dev/docs/audio/exporting)
- [`staticFile()`](https://www.remotion.dev/docs/staticfile) · [`<Img>`](https://www.remotion.dev/docs/img) · [Fonts](https://www.remotion.dev/docs/fonts)
- [`getAudioData()`](https://www.remotion.dev/docs/get-audio-data) · [`useAudioData()`](https://www.remotion.dev/docs/use-audio-data) · [`visualizeAudio()`](https://www.remotion.dev/docs/visualize-audio)
- [Captions](https://www.remotion.dev/docs/captions/) · [Importing](https://www.remotion.dev/docs/captions/importing) · [Displaying](https://www.remotion.dev/docs/captions/displaying) · [Exporting](https://www.remotion.dev/docs/captions/exporting) · [Transcribing](https://www.remotion.dev/docs/captions/transcribing) · [`createTikTokStyleCaptions()`](https://www.remotion.dev/docs/captions/create-tiktok-style-captions)
- [Effects](https://www.remotion.dev/docs/effects) · [v4.0.552 release notes](https://github.com/remotion-dev/remotion/releases/tag/v4.0.552)
