# Remotion rendering and scaling: props, Player, SSR and the cloud

> Last verified: 2026-12-30 · Applies to: Remotion 4.0.552 (4.x) · Status: verified
> Sources: [Passing props](https://www.remotion.dev/docs/passing-props), [Schemas](https://www.remotion.dev/docs/schemas), [`calculateMetadata()`](https://www.remotion.dev/docs/calculate-metadata), [Data fetching](https://www.remotion.dev/docs/data-fetching), [Flickering](https://www.remotion.dev/docs/flickering), [`delayRender()`](https://www.remotion.dev/docs/delay-render), [`useDelayRender()`](https://www.remotion.dev/docs/use-delay-render), [`<Player>`](https://www.remotion.dev/docs/player/player), [Client-side rendering](https://www.remotion.dev/docs/client-side-rendering), [`@remotion/web-renderer`](https://www.remotion.dev/docs/web-renderer/), [SSR](https://www.remotion.dev/docs/ssr), [SSR Node example](https://www.remotion.dev/docs/ssr-node), [Lambda](https://www.remotion.dev/docs/lambda), [Vercel Sandbox](https://www.remotion.dev/docs/vercel-sandbox), [Cloud Run](https://www.remotion.dev/docs/cloudrun), [SSR comparison](https://www.remotion.dev/docs/compare-ssr), [Next.js in Remotion](https://www.remotion.dev/docs/miscellaneous/nextjs), [Performance](https://www.remotion.dev/docs/performance)

## Props, schemas and `calculateMetadata()`

Props are the data interface of a composition. The resolution order is
([props resolution](https://www.remotion.dev/docs/props-resolution)):

```text
defaultProps  →  inputProps (shallow merge, input wins)  →  calculateMetadata()  →  component props
```

- Define props with a **`type`**, not an `interface` (`interface` does not satisfy
  `Record<string, unknown>` in Remotion 4) and annotate the component as
  `React.FC<Props>` so `<Composition defaultProps>` is type-checked
  ([4.0 migration](https://www.remotion.dev/docs/4-0-migration)).
- `defaultProps` is required when the component takes props. It must be
  JSON-serializable; `Date`, `Map`, `Set` and `staticFile()` are additionally
  supported. Functions and class instances do not survive rendering (the
  `<Player>` is the exception: it allows function props).
- Input props are JSON-serializable objects. `defaultProps` and input props are
  merged **shallowly**: a top-level key in input props replaces the entire value
  from `defaultProps`, including nested objects.
- `getInputProps()` reads input props in the root component, but prefer typed
  component props or `calculateMetadata()`; `getInputProps()` is a no-op in the
  Player and client-side rendering.

Optional Zod schema ([schemas](https://www.remotion.dev/docs/schemas)):

```tsx
import {z} from 'zod';
import {Composition} from 'remotion';

export const mySchema = z.object({title: z.string(), accent: z.string()});
// install with: npx remotion add zod

<Composition
  id="MyComp"
  component={MyComp}
  durationInFrames={150}
  fps={30}
  width={1920}
  height={1080}
  schema={mySchema}
  defaultProps={{title: 'Hello', accent: '#0b84ff'}}
/>
```

- The top-level schema must be `z.object()`; `defaultProps` must satisfy it;
  Studio uses it for validation and controls (overriding controls inferred from
  `defaultProps` since 4.0.516). `@remotion/zod-types` adds `zColor()`,
  `zTextarea()`, `zMatrix()`.
- **Validation during rendering (4.0.544+)**: CLI, SSR APIs and Lambda validate
  merged props against the schema before `calculateMetadata()`. In 4.x invalid
  props log a warning and the render proceeds; **in 5.0 the render fails**.
- `<Player schema={...}>` only infers the TypeScript type of `inputProps`; the
  Player does **not** validate.

`calculateMetadata()` ([reference](https://www.remotion.dev/docs/calculate-metadata))
runs once before a render (in a separate tab) and may transform props and video
metadata:

```tsx
import {CalculateMetadataFunction} from 'remotion';

type Props = {url: string; title: string; frames: number | null};

const calc: CalculateMetadataFunction<Props> = async ({props, abortSignal, isRendering}) => {
  const res = await fetch(props.url, {signal: abortSignal});
  const data = await res.json();
  return {
    props: {...props, frames: data.frames},
    durationInFrames: data.frames,
    defaultCodec: 'h264',
    defaultVideoImageFormat: 'png',
    defaultPixelFormat: 'yuv420p',
    defaultSampleRate: 48000,
  };
};
```

- Callback arguments: `props` (input merged over defaults), `defaultProps`,
  `abortSignal`, `compositionId` (4.0.98+), `isRendering` (4.0.342+).
- Returnable fields: `props`, `durationInFrames`, `width`, `height`, `fps`,
  `defaultCodec`, `defaultOutName` (4.0.268+), `defaultVideoImageFormat`,
  `defaultPixelFormat`, `defaultProResProfile` (4.0.367+), `defaultSampleRate`
  (4.0.448+). Returned metadata takes precedence over props passed to
  `<Composition>`; `defaultCodec` outranks config but loses to an explicit
  `renderMedia()` option.
- It may be `async`, runs once per render, runs again whenever Studio props
  change, and must resolve within the `delayRender` timeout (default 30 s; raise
  with `--timeout` or `Config.setDelayRenderTimeoutInMilliseconds()`).
- Use it for async data fetching and dynamic duration/size/fps; for media
  metadata, Mediabunny is the current direction (v5 removes
  `getVideoMetadata()` from `@remotion/renderer`; in 4.x it is available from
  `@remotion/media-utils`).

## Determinism and waiting for assets

Remotion renders frames in parallel across browser tabs and can split a video
across cloud functions. A composition is therefore a **pure function of frame
number**: the same frame must render identically regardless of which tab/worker
renders it and in what order ([flickering](https://www.remotion.dev/docs/flickering)).

Rules:

- Animate from `useCurrentFrame()` only. No CSS transitions/animations, no
  `Date.now()`/timers, no `Math.random()`, no unseeded randomness, no state that
  assumes frames are rendered in order. Use `random(seed)` (deterministic for a
  given number/string seed); `random(null)` deliberately returns true randomness
  ([random](https://www.remotion.dev/docs/random)).
- Media, images, fonts, and async data must be ready before the frame is
  captured. `<Img>`, `<Video>`, `<Audio>`, `<Gif>`, `<IFrame>` wait automatically;
  your own async work needs `delayRender()`/`continueRender()`.
- `--concurrency=1` can hide non-determinism, but it is much slower, does not
  guarantee timing, and disables Lambda's parallel rendering. Fix the animation
  instead ([flickering](https://www.remotion.dev/docs/flickering)).

**Prefer `useDelayRender()` over the global `delayRender()`** (4.0.342+): it
scopes the delay to the component/render, which is the browser-render-friendly
API ([useDelayRender](https://www.remotion.dev/docs/use-delay-render)):

```tsx
import {useCallback, useEffect, useState} from 'react';
import {useDelayRender} from 'remotion';

export const MyComp = () => {
  const [data, setData] = useState<{title: string} | null>(null);
  const {delayRender, continueRender, cancelRender} = useDelayRender();
  const [handle] = useState(() => delayRender('Fetching data'));

  useEffect(() => {
    fetch('https://example.com/api')
      .then((r) => r.json())
      .then((json) => {
        setData(json);
        continueRender(handle);
      })
      .catch((err) => cancelRender(err));
  }, [continueRender, cancelRender, handle]);

  return <div>{data?.title ?? null}</div>;
};
```

- Default timeout is 30 s per frame; label handles (`delayRender('...')`) so a
  timeout names the blocker. Multiple handles all must be cleared.
- Call `delayRender()` inside a component, not at module top level (it would
  block other compositions and even listing compositions). Create the handle
  once (e.g. `useState(() => delayRender())`), not on every React render.
- On failure, `cancelRender(err)` aborts the render; the scoped version also
  notifies the Player/Thumbnail.
- Prefer fetching data in `calculateMetadata()` so it happens once, not per frame
  or per parallel tab; use `useDelayRender()` for data needed only by one
  component. Memoize/cache; never fetch in the render function on every frame.

## Choose a render path

| Path | Runs in | Best for | Main constraints |
|---|---|---|---|
| Studio render | Local machine | Previewing, one-off exports, interactive editing | Manual; not an automation API |
| `<Player>` | Browser | Embedding previews/editors in a React app | Playback only, no file unless you add a renderer |
| `@remotion/web-renderer` | Browser | Serverless/client-side export, privacy-preserving local renders, short clips | WebCodecs browser; subset of CSS/tags; always telemetry; still newer |
| `@remotion/renderer` | Node/Bun server, container, CI, Render Server | Full control, self-hosting, long/large renders | You own queueing, scaling, progress, logging, cleanup; single machine unless you build distribution |
| `@remotion/lambda` | AWS Lambda + S3 | Fastest/most scalable cloud renders; the recommended default | 15 min/function, 10 GB disk/RAM, AWS concurrency, AWS setup, cost |
| Vercel Sandbox (`@remotion/vercel`) | Ephemeral Vercel VM + Blob | Simplest path for Vercel users | Single machine; 45 min (Hobby) / 5 h (Pro) sandbox timeout; newer |
| `@remotion/cloudrun` | GCP Cloud Run | Existing GCP users only | **Alpha, not actively developed**; no distributed rendering; 60 min/8 vCPU/32 GB limits |
| Cloudflare Containers demo | Cloudflare | Experimentation | Proof of concept; not production-ready |

See the official [SSR comparison](https://www.remotion.dev/docs/compare-ssr).
Cloud Run's [status page](https://www.remotion.dev/docs/cloudrun/status) says it
is not actively developed, lacks many Lambda features, and may be replaced by a
Lambda-runtime port; don't choose it for a new project.

## `<Player>`: embedding in React

`@remotion/player` renders a Remotion component in a normal React app with
controls and audio. Install with `npx remotion add @remotion/player`
([installation](https://www.remotion.dev/docs/player/installation)).

```tsx title="app/player-demo.tsx (Next.js Client Component)"
'use client';

import {Player} from '@remotion/player';
import {useMemo, useState} from 'react';
import {MyComp} from '../remotion/MyComp';

export const PlayerDemo = () => {
  const [title, setTitle] = useState('Hello');
  const inputProps = useMemo(() => ({title}), [title]);

  return (
    <>
      <Player
        component={MyComp}            // the component, not a <Composition>
        inputProps={inputProps}
        durationInFrames={150}
        fps={30}
        compositionWidth={1920}
        compositionHeight={1080}
        style={{width: '100%'}}
        controls
        autoPlay
        loop
        initiallyMuted
      />
      <input value={title} onChange={(e) => setTitle(e.target.value)} />
    </>
  );
};
```

- Required props: `component` (or `lazyComponent`), `durationInFrames`, `fps`,
  `compositionWidth`, `compositionHeight`. `inputProps` is required if the
  component takes props. Pass `schema` only for TypeScript inference — it does not
  validate.
- Useful props: `controls`, `autoPlay`, `loop`, `initiallyMuted`, `style`,
  `initialFrame`, `inFrame`/`outFrame`, `playbackRate`, `preservePitch`,
  `renderLoading`, `renderPoster`, `errorFallback`, `acknowledgeRemotionLicense`,
  `numberOfSharedAudioTags` (0 in v5), `defaultPremountInSeconds`, `audioContextMode`
  (4.0.549, replacing the experimental audio keep-alive flag).
  `compositionWidth`/`compositionHeight` are the output dimensions; set `style`
  to size the embedded player.
- `PlayerRef` gives imperative control: `play(event?)`, `pause()`, `toggle(event?)`,
  `seekTo(frame)`, `getCurrentFrame()`, `isPlaying()`, `mute()`/`unmute()`,
  `setVolume()`, `requestFullscreen()`, `addEventListener('timeupdate' | ...)`,
  `getContainerNode()` ([Player API](https://www.remotion.dev/docs/player/player)).
  Pass the click event to `play()`/`toggle()` to avoid autoplay blocking.
- **Performance**: don't re-render `<Player>` on every `timeupdate`. Put controls
  in a sibling component that receives the ref; memoize `inputProps` with
  `useMemo`; avoid putting frequently changing state above the Player
  ([best practices](https://www.remotion.dev/docs/player/best-practices)).
- **Code sharing**: use the same component in the Player and in a `<Composition>`
  for rendering. The Player and Studio/SSR use different bundler configs; if you
  override bundling, override both. The official Next.js/React Router templates
  wire Player + cloud rendering together ([code sharing](https://www.remotion.dev/docs/player/integration)).
- **Next.js**: the Player must live in a Client Component (`'use client'`); see
  [Next.js integration](#nextjs-integration).
- **Licensing**: embedding the Player in a product for a company above the free
  threshold falls under Remotion for Automators. Playback is not a billable
  render; `acknowledgeRemotionLicense` only suppresses the console notice.

## Client-side rendering: `@remotion/web-renderer`

`@remotion/web-renderer` renders video, audio, stills or image sequences directly
in the browser using WebCodecs + Mediabunny — no Node server, no FFmpeg, no
bundling step. It is **stable from 4.0.491**
([client-side rendering](https://www.remotion.dev/docs/client-side-rendering)).

```tsx
import {renderMediaOnWeb} from '@remotion/web-renderer';

const {getBlob} = await renderMediaOnWeb({
  composition: {
    id: 'my-composition',
    component: MyComp,
    durationInFrames: 150,
    fps: 30,
    width: 1920,
    height: 1080,
  },
  inputProps: {title: 'Hello'},
  licenseKey: 'free-license', // or rm_pub_... for a company license
});

const blob = await getBlob();
```

- APIs: `renderMediaOnWeb()`, `renderStillOnWeb()`, `renderFramesOnWeb()`,
  `webRendererController()` (4.0.552+, pause/resume/cancel),
  `canRenderMediaOnWeb()`, `getEncodableVideoCodecs()`/`AudioCodecs()`.
- Browser support is limited by WebCodecs: Chrome 94+, Firefox 130+, Safari 26+.
- **Limitations**: no bundling, and the browser DOM renderer supports only a
  subset of HTML/CSS (layout, transforms, gradients, borders, text, SVG, shadows
  and masks are largely covered, but there are differences from headless Chrome;
  fonts inside SVG and some mask/filter cases are limited). HTML-in-canvas capture
  can improve fidelity and can fall back to the DOM renderer per frame
  ([limitations](https://www.remotion.dev/docs/client-side-rendering/limitations)).
- `getInputProps()` is a no-op; pass `inputProps` directly. `renderMediaOnWeb()`
  always sends a telemetry event, even without a key; pass a real public key or
  `"free-license"` so usage is classified correctly.
- Studio always enables "Render in browser" from 4.0.491. Choose web rendering for
  short clips, local/privacy-sensitive export, or apps with no server; use
  server/Lambda for long videos, full CSS fidelity, or heavy media workloads.

## Server-side rendering with `@remotion/renderer`

`@remotion/renderer` provides Node.js/Bun APIs; the CLI and Lambda are built on
it ([SSR](https://www.remotion.dev/docs/ssr), [Node example](https://www.remotion.dev/docs/ssr-node)):

```ts
// render.mjs
import path from 'node:path';
import {bundle} from '@remotion/bundler';
import {renderMedia, selectComposition} from '@remotion/renderer';

const compositionId = 'HelloWorld';
const inputProps = {title: 'Hello'};

// Bundle once; reuse for many renders.
const serveUrl = await bundle({entryPoint: path.resolve('./src/index.ts')});

// Calculate metadata (duration, dimensions) for this input.
const composition = await selectComposition({serveUrl, id: compositionId, inputProps});

await renderMedia({
  composition,
  serveUrl,
  codec: 'h264',
  outputLocation: `out/${compositionId}.mp4`,
  inputProps,
});
```

- Three steps: `bundle()` → `selectComposition()` (or `getCompositions()`) →
  `renderMedia()`/`renderStill()`/`renderFrames()`. Pass the same `inputProps` to
  `selectComposition()` and `renderMedia()`; in 5.0 `inputProps` becomes required
  (pass `{}`).
- Reuse the bundle and a browser (`openBrowser()`) across renders where possible;
  `renderMedia()` is faster and simpler than `renderFrames()` + `stitchFramesToVideo()`.
- **`remotion.config.ts` has no effect on these APIs** — pass codec, concurrency,
  image format, etc. explicitly; pass bundler overrides to `bundle()` as well
  ([renderer](https://www.remotion.dev/docs/renderer)).
- `bundle()` output can be served as a URL or deployed to S3; `serveUrl` can also
  be a deployed site or a Vercel deployment ([Vercel](https://www.remotion.dev/docs/vercel)).
- Other APIs: `renderStill`, `renderFrames`, `stitchFramesToVideo`, `combineChunks`,
  `makeCancelSignal`, `openBrowser`, `ensureBrowser`, `extractAudio`,
  `getSilentParts`; `getVideoMetadata` is removed in 5.0 in favor of Mediabunny.
- Self-hosting means owning queueing, concurrency, progress, error handling,
  logging, and provisioning. The free [Render Server template](https://www.remotion.dev/templates/render-server)
  (`npx create-video@latest --render-server`) is an Express server that starts,
  tracks and cancels renders. GitHub Actions is a simple option for scheduled or
  manual renders ([SSR](https://www.remotion.dev/docs/ssr)).
- On Linux, install Chrome Headless Shell dependencies; the browser is downloaded
  automatically by default (`npx remotion browser ensure`).
- SIGINT closes browsers and exits; SIGTERM/SIGHUP close browsers and, from
  4.0.544, terminate the process unless you registered your own handler.
- **Next.js**: `@remotion/bundler` cannot run inside an API route (Webpack inside
  Webpack), and `@remotion/renderer` is not officially supported in Next.js. Use a
  prebuilt bundle and Lambda/Vercel Sandbox, or a separate worker service.

## AWS Lambda (`@remotion/lambda`)

The fastest and most scalable cloud option; the recommended default for most
teams ([Lambda](https://www.remotion.dev/docs/lambda), [setup](https://www.remotion.dev/docs/lambda/setup)):

```bash
npx remotion add @remotion/lambda
# 1. Create AWS IAM policy named remotion-lambda-policy from: npx remotion lambda policies role
# 2. Create IAM role named remotion-lambda-role using that policy
# 3. Create an IAM user with the inline policy from: npx remotion lambda policies user
# 4. Add REMOTION_AWS_ACCESS_KEY_ID / REMOTION_AWS_SECRET_ACCESS_KEY to .env
npx remotion lambda functions deploy
npx remotion lambda sites create src/index.ts --site-name=my-video
npx remotion lambda render <serve-url> <composition-id>
```

- A Lambda function (Chromium layer + Remotion runtime) and an S3 bucket are
  deployed. A render splits frames into chunks across many Lambda invocations,
  then stitches them and uploads the result to S3. Functions are bound to the
  Remotion version: redeploy after upgrading ([how it works](https://www.remotion.dev/docs/lambda/how-lambda-works)).
- **Limits**: AWS defaults — 1,000 concurrent executions per region (new accounts
  can be as low as 10; contact AWS to raise; one render can use up to ~200
  functions), 10 GB disk, 10 GB RAM, 15-minute execution limit. AV1 output is not
  available. The pre-5.0 default disk is 2,048 MB; 5.0 raises it to 10,240 MB
  (roughly 32 min vs 2 h 40 min of Full HD at the two sizes)
  ([limits](https://www.remotion.dev/docs/lambda/limits), [disk size](https://www.remotion.dev/docs/lambda/disk-size)).
- **Cost**: you pay AWS per invocation/compute/S3; Remotion estimates cost per
  render and displays it. Published examples (us-east-1, 2048 MB RAM, 10240 MB
  disk, Remotion 4.0.381): Hello World ≈ $0.001; a 1-minute video ≈ $0.017–0.021;
  embedding a video inside a video raised cost significantly. Most users render
  multiple minutes for a few pennies; measure your own composition
  ([cost example](https://www.remotion.dev/docs/lambda/cost-example)). Lower
  memory, lower concurrency (less warm-up overhead), cheaper regions,
  `@remotion/media` partial downloads, and precomputed input data reduce cost
  ([optimizing cost](https://www.remotion.dev/docs/lambda/optimizing-cost)).
- Concurrency is `frameCount / framesPerLambda`; the default targets roughly
  75–150 concurrent functions for up to 10 minutes of 30 fps video, always at
  least 20 frames per function. Set `framesPerLambda` or `concurrency` to tune;
  from 4.0.517, `concurrency: 1` renders on the main function
  ([Lambda concurrency](https://www.remotion.dev/docs/lambda/concurrency)).
- APIs: `renderMediaOnLambda()`, `renderStillOnLambda()`,
  `renderFramesOnLambda()`, `renderMediaOnLambdaAndStream()` (4.0.542+; streams
  progress and waits), `getRenderProgress()`, `getFunctions()`, `presignUrl()`,
  `deploySiteFromBundle()`. Import client-side helpers from
  **`@remotion/lambda/client`**; Remotion 5 removes the main render, progress and
  presign helpers from the root package (the official template already imports
  from `/client`). `speculateFunctionName({memorySizeInMb, diskSizeInMb, timeoutInSeconds})`
  derives the deployed function name.
- Licensing: companies needing a license and using cloud rendering need Remotion
  for Automators; pass `licenseKey` to report renders.

## Vercel Sandbox (`@remotion/vercel`)

The easiest setup if you already use Vercel: each render spawns an ephemeral
Linux VM with Chrome/FFmpeg; output goes to Vercel Blob
([Vercel Sandbox](https://www.remotion.dev/docs/vercel-sandbox), [template](https://www.remotion.dev/docs/vercel)):

```bash
npx create-video@latest --template vercel
```

- Template: `Next.js` + `@remotion/vercel` + Vercel Blob. Create a Blob store,
  connect it, and redeploy; the template restores a sandbox snapshot with system
  dependencies and the browser preinstalled.
- Package APIs: `createSandbox()`, `addBundleToSandbox()`, `renderMediaOnVercel()`,
  `getRenderProgress()`, `renderStillOnVercel()`, `uploadToVercelBlob()`.
- Rendering happens on one machine, so it is slower than Lambda. Timeouts: 45 min
  (Hobby), 5 h (Pro/Enterprise); concurrency: 10 (Hobby), 2,000 (Pro/Enterprise).
  Vercel functions run up to 800 s — for longer renders use
  `renderMediaOnVercel({detached: true})` and poll `getRenderProgress()`, then
  stop the sandbox ([limits](https://www.remotion.dev/docs/vercel-sandbox#limits)).
- The template does not include rate limiting or caching; add them, configure
  Vercel Spend Management, and delete Blob artifacts/snapshots when no longer
  needed. It is newer than Lambda and actively being improved.

## GCP Cloud Run (`@remotion/cloudrun`)

Alpha and **not actively developed**; only critical bugs are fixed
([status](https://www.remotion.dev/docs/cloudrun/status)). It has no distributed
rendering, no webhooks/emoji/cost estimation/Renders-with-expiration, and no
PHP/Go/Python/Ruby clients compared to Lambda; the plan is to port Lambda's
runtime in a future package. Limits: 8 vCPU, 32 GB RAM, 60 min timeout, 32 GB
in-memory filesystem. Cheaper compute than Lambda because there is no
distribution overhead and you don't pay while idle, but a long-running server is
cheaper still at high volume. Use only if you are already on GCP and accept the
feature gap.

## Performance

- **Use `<Video>`/`<Audio>` from `@remotion/media`** — it is the optimized media
  path and can start decoding before the asset is fully downloaded; legacy
  `<Html5Video>`/`<OffthreadVideo>` are not optimized
  ([performance](https://www.remotion.dev/docs/performance)).
- **Measure before tuning**: `npx remotion benchmark src/index.ts --concurrencies=2,4,8 --runs=3`
  compares concurrency; `--log=verbose` lists the slowest frames; use
  `console.time` for custom code.
- **Concurrency**: up to `os.cpus().length` browser tabs; too many can thrash
  memory/CPU. Lambda distributes across functions instead.
- **GPU effects are expensive in the cloud**: WebGL/Three.js/Skia/P5, 2D canvas,
  and CSS `box-shadow`, `text-shadow`, gradients, `filter: blur()`/`drop-shadow()`
  are GPU-accelerated locally but CPU/software in cloud renders. Precompute images
  where possible; see the [GPU guide](https://www.remotion.dev/docs/gpu).
- **Encoding**: JPEG frames are faster than PNG; PNG is required for
  transparency; VP8/VP9/AV1 are much slower than H.264/H.265. Use `--scale` or a
  lower resolution when acceptable ([quality](https://www.remotion.dev/docs/quality)).
- **Code**: memoize expensive React work (`useMemo`/`useCallback`), avoid
  per-frame data fetching, reuse bundles/browsers, and precompute data in
  `calculateMetadata()` or outside the render.
- **Lambda**: memory, concurrency, region, asset size and frame count all affect
  cost/time; fewer/smaller assets and `@remotion/media` partial downloads help
  ([optimizing cost](https://www.remotion.dev/docs/lambda/optimizing-cost)).

## Next.js integration

The official Next.js template is the reference implementation
([template](https://www.remotion.dev/docs/player/integration), [source](https://github.com/remotion-dev/remotion/tree/main/packages/template-next-app-tailwind)):

```bash
npx create-video@latest --next      # Next.js + Player + Lambda template
npm run dev                         # Next.js dev server
npx remotion studio                 # Remotion Studio in a second terminal
```

In that template:

- `src/app/page.tsx` is a **Client Component** (`'use client'`) that renders
  `<Player component={Main} ... />` and `RenderControls`. The Player is not
  imported into Server Components.
- `RenderControls` calls a `/api/lambda/render` Route Handler; the handler uses
  `renderMediaOnLambdaAndStream()` from `@remotion/lambda/client` and streams JSON
  progress events. A separate progress endpoint lets the browser recover if the
  stream closes. The render itself runs on AWS Lambda, not in the Next.js request.
- `node deploy.mjs` deploys the Lambda function and the Remotion bundle; configure
  it in `config.mjs`. AWS credentials live in server-side env vars, never in
  `NEXT_PUBLIC_*`.

Rules for a Next.js app:

1. **Player in a Client Component.** Add `'use client'` to the module that imports
   `@remotion/player`; keep Remotion/Player out of Server Component imports.
   Dynamically import the editor if it is not needed for first paint.
2. **Never render video inside a request.** A Route Handler, Server Action,
   `after()` callback or cached scope runs in the web request's process and is
   bounded by platform timeouts; CPU/memory-heavy rendering risks timeouts and
   blocked capacity ([nextjs/misc](https://www.remotion.dev/docs/miscellaneous/nextjs)).
   Trigger Lambda, Vercel Sandbox, a Render Server, or a queue-backed worker and
   return a render/job ID.
3. **Do not call `@remotion/bundler` in a Next.js API route.** Webpack cannot be
   bundled by Webpack. Build the bundle outside the request (`npx remotion bundle`
   / `deploySiteFromBundle()`), deploy it as a serve URL, or let Lambda deploy it.
4. **`@remotion/renderer` in Next.js is not officially supported.** If you
   self-host and are sure about function-size limits, `serverExternalPackages:
   ['@remotion/renderer']` may help and platform binaries must be included, but
   the recommended paths are Lambda or Vercel Sandbox.
5. **Media serving**: build-time assets go in `public/` and are bundled into the
   serve URL. Runtime/user media should be served from object storage/CDN with
   CORS enabled; `@remotion/media` requires CORS for remote files. Don't proxy
   large videos through a Next.js Route Handler.
6. **Outputs**: write to S3/Vercel Blob/object storage and serve via CDN or
   signed URLs; stream only small progress JSON through Route Handlers.
7. **Protect and validate the render trigger**: authenticate, rate-limit, validate
   input props with the same schema, and keep render credentials server-side.
8. **Vercel deploy**: use the Vercel Sandbox template (`--template vercel`) for
   in-Vercel rendering; or the Lambda template above. Next.js own request limits
   (e.g. 800 s Vercel functions) still apply to progress endpoints.

The Next.js domain covers the App Router side in depth; see
../nextjs/README.md and its
Remotion crossover.

## Sources

- [Passing props](https://www.remotion.dev/docs/passing-props) · [Schemas](https://www.remotion.dev/docs/schemas) · [`calculateMetadata()`](https://www.remotion.dev/docs/calculate-metadata) · [Data fetching](https://www.remotion.dev/docs/data-fetching) · [Props resolution](https://www.remotion.dev/docs/props-resolution) · [4.0 migration](https://www.remotion.dev/docs/4-0-migration)
- [Flickering](https://www.remotion.dev/docs/flickering) · [`delayRender()`](https://www.remotion.dev/docs/delay-render) · [`useDelayRender()`](https://www.remotion.dev/docs/use-delay-render) · [`random()`](https://www.remotion.dev/docs/random)
- [`<Player>`](https://www.remotion.dev/docs/player/player) · [Player best practices](https://www.remotion.dev/docs/player/best-practices) · [Player code sharing](https://www.remotion.dev/docs/player/integration)
- [Client-side rendering](https://www.remotion.dev/docs/client-side-rendering) · [`@remotion/web-renderer`](https://www.remotion.dev/docs/web-renderer/) · [`renderMediaOnWeb()`](https://www.remotion.dev/docs/web-renderer/render-media-on-web)
- [Server-side rendering](https://www.remotion.dev/docs/ssr) · [SSR Node example](https://www.remotion.dev/docs/ssr-node) · [`@remotion/renderer`](https://www.remotion.dev/docs/renderer) · [Next.js FAQ](https://www.remotion.dev/docs/miscellaneous/nextjs) · [Using Remotion in Next.js](https://www.remotion.dev/docs/vercel)
- [Lambda](https://www.remotion.dev/docs/lambda) · [Lambda setup](https://www.remotion.dev/docs/lambda/setup) · [Limits](https://www.remotion.dev/docs/lambda/limits) · [Cost example](https://www.remotion.dev/docs/lambda/cost-example) · [Concurrency](https://www.remotion.dev/docs/lambda/concurrency)
- [Vercel Sandbox](https://www.remotion.dev/docs/vercel-sandbox) · [Cloud Run](https://www.remotion.dev/docs/cloudrun) · [Cloud Run status](https://www.remotion.dev/docs/cloudrun/status) · [Comparison of SSR options](https://www.remotion.dev/docs/compare-ssr)
- [Performance](https://www.remotion.dev/docs/performance) · [GPU](https://www.remotion.dev/docs/gpu) · [Next.js template](https://github.com/remotion-dev/remotion/tree/main/packages/template-next-app-tailwind)
