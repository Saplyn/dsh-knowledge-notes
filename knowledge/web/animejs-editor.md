# Anime.js Editor

> Last verified: 2027-01-02 · Applies to: Editor 1.2.0 (`@animatorkit/editor`) with Anime.js 5.1.0 · Status: verified
> Sources: [Anime.js Editor](https://animejs.com/editor), [Editor manual](https://animejs.com/documentation/editor), [Installation](https://animejs.com/documentation/editor/getting-started/installation), [Workflow](https://animejs.com/documentation/editor/getting-started/workflow), [What you can edit](https://animejs.com/documentation/editor/getting-started/what-you-can-edit), [Saving](https://animejs.com/documentation/editor/saving/save-and-the-save-server), [Versions and undo](https://animejs.com/documentation/editor/saving/versions-and-undo), [Going to production](https://animejs.com/documentation/editor/getting-started/going-to-production), [AI coding agents](https://animejs.com/documentation/editor/coding-agents/working-with-an-agent), [Settings](https://animejs.com/documentation/editor/settings), [Troubleshooting](https://animejs.com/documentation/editor/troubleshooting), [Animator Kit](https://animejs.com/animatorkit), [Changelog](https://animejs.com/changelog)

The Anime.js Editor is a browser-based visual editor for Anime.js animations.
It runs alongside a local dev server, shows animations written in your code as
editable controls and a timeline, and saves changes back into your source
files. It is a **separate package**, `@animatorkit/editor`, not part of the
`animejs` runtime package; the engine's 5.0.0 release notes introduced it.
Editor releases are versioned independently: Editor 1.2.0 requires Anime.js
5.1.0 or later.

## Install and setup

Prerequisites: Anime.js 5+, a local web server, and ES modules. The UMD/global
build of Anime.js is not supported.

From the project root, run:

```bash
npx @animatorkit/editor
```

It installs missing packages (`animejs`, editor dependencies), configures the
project, creates `editor.config.json`, and adds a rules block to `AGENTS.md`.
Editor 1.0.x used deprecated dependencies; use 1.1.0 or later.

### With Vite

The setup command adds a plugin to the Vite config, or creates
`vite.config.mjs` when none exists:

```js
import { defineConfig } from 'vite';
import editor from '@animatorkit/editor/vite';

export default defineConfig({
  plugins: [editor()],
});
```

Then run `vite dev`. The plugin runs the save server inside the Vite dev
server and loads the editor only during development.

### Without Vite

The setup command adds an `editor` script that starts the save server; keep it
running beside your own dev server:

```bash
npm run editor
```

The default save-server port is 7348 (`npm run editor 7349` changes it). The
editor must load before the code that creates animations:

```js
// src/dev.js — development entry
import '@animatorkit/editor';
import './main.js';
```

Point the development build at `src/dev.js` and production at `src/main.js`.
With a bundler such as webpack, Rollup, or esbuild, use the same dev-entry
split. With direct browser modules, use an import map and import the editor
first.

### Docked mode

To open the editor docked beside the page (1.1+ script URL):

```html
<script src="http://localhost:7348/__docked__/iframe.js"></script>
```

Put it in `<head>` before any other script. The 1.1 script URL replaces the
1.0 boot script; `data-docked="false"` replaces the old
`data-tweaks-floating` attribute.

### Editor Kit

```bash
npx @animatorkit/editor kit
```

Paste the Editor Kit key from your account page when prompted. With Vite,
nothing else changes. Without Vite, import `@animatorkit/editor-kit` instead
of `@animatorkit/editor` (or map it in the import map); never load both — the
second one errors. Kit is not committed to the repo: each developer with a
seat runs `npx @animatorkit/editor kit` once after cloning. To return to the
free editor, run `npx @animatorkit/editor free`.

## Workflow

The source code is the single source of truth; the editor keeps no separate
project file.

1. Write an animation, timeline, or layout in code and give the call a
   non-empty `id`.
2. Run the page; the editor lists every call carrying an `id`.
3. Select it and edit values, eases, timing, keyframes, and properties in the
   editor window, on the timeline, or with the transform gizmo while the page
   plays.
4. Press SAVE (or Cmd/Ctrl+S). The editor rewrites the edited values in the
   source file and leaves the rest of the file as it was.
5. Reload and continue. Edits made in code also show up in the editor after
   reload; unsaved editor edits persist in the browser tab across reloads.

The editor **cannot create** a new animation, timeline, layout, or timeline
child — write those in code with an `id` and reload. Calls without an `id`
still run but get no row. Function-based values, custom ease functions, and
callbacks stay as written: the editor plays but cannot edit them. Use
`stagger()` or `random()` to keep distributions editable.

## What you can edit

Calls that appear in the Objects list, grouped into Setters, Animations,
Timelines, and Layouts:

| Call | Folder |
| --- | --- |
| `animate(targets, { id, ... })` | Animations |
| `utils.set(targets, { id, ... })` | Setters |
| `createTimeline({ id, ... })` and children with ids | Timelines |
| `createLayout(root, { id, ... })` | Layouts |
| `layout.animate({ id, ... })` / `layout.update(callback, { id, ... })` | Layouts |

Editable values include numbers and units, colors, strings, relative values
(`'+=100'`), property keyframes (`x: [{ to: 100 }, { to: 0 }]`), built-in and
`cubicBezier()`/`linear()` eases, targets (a selector edited as text),
properties (add/remove), durations, delays, loops, and timeline child
positions. Editor Kit adds visual editors for `spring()`, `steps()`,
`irregular()`, `stagger()`, `random()`, and `onScroll()`, plus the CSS and
Three.js transform gizmo.

Not editable:

- Animation keyframes set with the `keyframes` parameter (they play, but use
  property keyframes for editable rows).
- Function-based values such as `x: (el, i) => i * 80` and custom ease
  functions.
- Standalone `createTimer()` calls; add the timer to a timeline with an `id`.

Timeline children each need their own `id`. Use object forms for calls and
syncs so they can carry one:

```js
const intro = createTimeline({ id: 'Hero intro' });

intro.add('.title', { id: 'Title reveal', opacity: [0, 1] }, 0);
intro.set('.card', { id: 'Cards reset', y: 40 }, 0);
intro.add({ id: 'Wait', duration: 300 }, '+=100');
intro.call({ id: 'Start video', callback: startVideo }, 800);
intro.sync({ id: 'Linked loop', target: loopAnimation }, 800);
intro.label('Cards in', 1000);
intro.init();
```

The short forms `call(callback, position)` and `sync(target, position)` still
play but get no row. Duplicate ids, or a label name used twice in a timeline,
disable the affected row (a disabled timeline also disables its children).

For a setter that rebuilds a scene (for example, a particle count), give the
`utils.set()` an `onUpdate` callback that reads the new settings and rebuilds.
Keep the rebuilt animation/timeline's `id` the same; the editor preserves the
playhead time and play state without replaying callbacks.

## Interface and shortcuts

The interface has a menu strip, editor window, timeline, optional docked mode,
and keyboard shortcuts (Ctrl replaces Cmd on Windows/Linux):

- Space play/pause, Shift+Space restart, Shift+S slow motion, Shift+L loop,
  Shift+C clamp playback to selected segments.
- Cmd/Ctrl+S save, Cmd/Ctrl+Z undo, Cmd/Ctrl+Shift+Z redo, Cmd/Ctrl+;
  show/hide the editor, Esc close/clear selection.
- Shift+K add a keyframe at the playhead, Shift+N add a property,
  Cmd/Ctrl+C/V copy/paste keyframes, Cmd/Ctrl+Alt+C/V copy/paste tween
  parameters, Backspace delete selected keyframes or timeline child.
- Shift+1..9 jump to versions, Shift+0 go to SAVED.
- Editor Kit gizmo: P target/pivot, T 2D/3D.

## Saving and history

- With Vite, the save server runs inside the dev server; without Vite, start
  it with `npm run editor`. The save status button shows green (connected,
  saved), yellow count (unsaved changes), red count (failed changes), or grey
  (no save server). A red dot means the save-server connection dropped;
  unsaved edits stay in the editor.
- Save rewrites only changed values; formatting, comments, and the rest of the
  file are preserved. With Vite the page reloads automatically; with another
  build tool keep its watcher running and reload after the build.
- `SAVED` is the code's values. The first edit creates `V1`; versions can be
  added, compared, and deleted. Versions live in the browser tab and survive
  reloads — save the version you want to keep. Undo history survives the
  reload after a save. A row's changes dot reverts that row.
- Unsaved edits live only in the browser tab, so an agent cannot see them.
  Save before handing work back to an agent.

## Configuration

Import `editor` from the editor package and call `editor.config()` right after
the import (keep that code in a dev-only entry):

```js
import { editor } from '@animatorkit/editor';

editor.config({
  warnings: false,
  defaultPlayback: { loop: true },
});
```

Options include `save` (default `true`; `false` disables saving for a public
demo), `defaultLayout`, `defaultPlayback`, `onToggle`, `three` (camera/
renderer overrides or a `render` callback for on-demand scenes), `warnings`,
and `debounceTimer`. `editor.select(id)` selects an object by id;
`showEditor()` reopens a hidden editor (Cmd/Ctrl+; toggles it).

## Free editor vs Editor Kit

The free editor includes saving edits to source, version history and undo,
timeline composition, keyframe editing, the core easing editor, adding and
removing properties, docked mode, and the coding-agent rules.

Editor Kit adds dedicated visual editors for stagger, random, onScroll,
spring, steps, and irregular eases, plus the CSS and Three.js transform gizmo.
Editor Kit 1.1+ also adds a Three.js fly view, per-canvas camera settings, and
scene stats. It is a paid per-developer license with 12 months of updates;
versions released within that period remain usable after updates end. Team
seats are billed per seat per year. Animations and saved code are usable in
client/commercial projects, and the editor runs only during development, so
shipped projects contain no editor code and need no license. The larger
Animator Kit bundle (Editor Kit + course + templates + private Discord) was
listed as coming in early 2027.

## AI coding agents

The setup command adds this marker block to the project's `AGENTS.md` (and to
`CLAUDE.md` unless it imports `AGENTS.md`):

```md
<!-- BEGIN:animejs-editor-rules -->
Before writing animation code, read node_modules/@animatorkit/editor/docs/agents.md and follow its rules.
<!-- END:animejs-editor-rules -->
```

The package installs the full rules at
`node_modules/@animatorkit/editor/docs/agents.md` (1.2 splits them into
`docs/agents.md` and topic files under `docs/agents/`). They cover setup and
load order, `id` rules, which API to use for a request, editable vs non-editable
values, timeline positions and labels, Three.js setup, pre-handoff checks, and
Editor Kit features.

Recommended split: the agent writes animations, timelines, layouts, timeline
children, callbacks, events, and scroll triggers; the human tunes durations,
delays, eases, values, and timeline overlap in the editor. Either side picks
up the other's changes from the shared source file.

## Production

Saved code is plain Anime.js and imports only from `animejs` (the save adds
imports for functions such as `stagger()` or `cubicBezier()` when needed), so
animations run unchanged in production.

- With Vite, the plugin loads the editor only with `vite dev` and production
  builds never include it. If your code imports the editor for
  `editor.config()`, keep that code in a development-only entry.
- Without Vite, remove the `@animatorkit/editor` import and the docked-mode
  script tag from production code; keep them in a dev-only entry along with
  `editor.config()` calls.

## Versions and troubleshooting

- Version compatibility: Editor 1.2.0 requires `animejs ^5.1.0`; peer
  dependencies include optional `vite >=5` and `three >=0.150`. Editor Kit and
  the free editor must match minor versions (Editor Kit 1.2.0 needs Editor
  1.2.0). Update the free editor with
  `npm install -D @animatorkit/editor@latest && npx @animatorkit/editor`, or
  run `npx @animatorkit/editor@latest kit` to update both. After an
  incompatible update, the kit command installs the latest Editor Kit supported
  by the key plus its matching editor and required Anime.js range.
- Editor does not show: check the Vite plugin or editor import, ensure the
  editor loads before animation code, and press Cmd/Ctrl+; or call
  `showEditor()`.
- An animation has no row: give the call a non-empty `id`, use the object form
  for timeline `call`/`sync`, avoid two copies of `animejs` being bundled, and
  remember standalone `createTimer()` has no row.
- SAVE disabled: the save server is not running, or `editor.config({ save:
  false })` is set.
- Page shows the old animation after save: a save only writes files; keep the
  build watcher running and reload (Vite reloads itself).
- A value returns after reload: unsaved edits persist in the tab; save or
  press REVERT.
- Editor loads twice: free editor and Editor Kit both loaded; keep one import.
- Editor Kit not loading or inactive: run `npx @animatorkit/editor kit`, check
  the license/account page, then reload.
- Three.js gizmo missing: select a mode button, animate through the Three.js
  adapter, load the editor before creating the renderer, and keep the scene
  rendering while paused. 1.2 removed the `three.layer` config option; 1.1
  removed `three.onDraggingChanged`.

## Sources

- [Anime.js Editor](https://animejs.com/editor)
- [Editor manual](https://animejs.com/documentation/editor)
- [Installation](https://animejs.com/documentation/editor/getting-started/installation)
- [Workflow](https://animejs.com/documentation/editor/getting-started/workflow)
- [What you can edit](https://animejs.com/documentation/editor/getting-started/what-you-can-edit)
- [Going to production](https://animejs.com/documentation/editor/getting-started/going-to-production)
- [Save and the save server](https://animejs.com/documentation/editor/saving/save-and-the-save-server)
- [Versions and undo](https://animejs.com/documentation/editor/saving/versions-and-undo)
- [Keyboard shortcuts](https://animejs.com/documentation/editor/interface/keyboard-shortcuts)
- [Working with an agent](https://animejs.com/documentation/editor/coding-agents/working-with-an-agent)
- [AGENTS.md](https://animejs.com/documentation/editor/coding-agents/agents-md)
- [Settings](https://animejs.com/documentation/editor/settings)
- [Troubleshooting](https://animejs.com/documentation/editor/troubleshooting)
- [Animator Kit](https://animejs.com/animatorkit)
- [Changelog](https://animejs.com/changelog)
- [Editor npm package](https://www.npmjs.com/package/@animatorkit/editor)
