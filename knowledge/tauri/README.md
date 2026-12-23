# Tauri

> Last verified: 2026-12-17 · Applies to: Tauri 2.13 · Status: verified
> Sources: [Tauri](https://tauri.app/), [Process model](https://v2.tauri.app/concept/process-model/), [WebView versions](https://v2.tauri.app/reference/webview-versions/), [Updating dependencies](https://v2.tauri.app/develop/updating-dependencies/)

Tauri packages a web frontend with a native Rust core for Windows, macOS,
Linux, Android and iOS. It's an alternative to Electron, not a Rust port of it.
Electron bundles Chromium and Node.js; Tauri normally uses the system webview
and routes native operations through Rust. This can reduce distribution size,
but makes the target OS and webview part of your compatibility matrix.

| Topic | Use it for |
|---|---|
| [Project setup](setup.md) | Prerequisites, scaffolding, project structure, frontend/mobile integration and package versions |
| [Rust and frontend communication](ipc.md) | Commands, invoke, events, channels, state and error handling |
| [Choosing and using plugins](plugins.md) | Official catalog, support metadata, install/register/permissions and troubleshooting |
| [Writing plugins](plugin-development.md) | Plugin scaffolding, identifiers, lifecycle, commands, permissions, platform support and mobile plugins |
| [Permissions and releases](shipping.md) | Capabilities, permissions, mock/WebDriver tests and release builds; see delivery for packaging and signing |
| [delivery.md](delivery.md) | Packaging formats, installers, code signing, app stores, CI and updater delivery |

## Architecture decisions

- Keep rendering and transient UI state in the frontend. Put OS access,
  durable data and multi-window state in the Rust core. For example, expose
  `list_projects` rather than giving a view arbitrary SQL execution. See
  [SQLite in Rust](../sql/sqlite-rust.md) and [Vue](../vue/vue.md).
- Audit Electron dependencies before migrating: browser-compatible UI code
  may transfer, but Node filesystem calls, native Node addons and preload
  bridges need replacements. Prefer Electron if identical Chromium behavior
  or a large Node-specific backend matters more than using the system webview.
- Windows uses WebView2, macOS uses WKWebView and Linux uses WebKitGTK.
  Test CSS, media, keyboard shortcuts and downloads on supported OS versions.
  Mobile shares much of the code, not every plugin or windowing feature.

## Version checks

Registry snapshot: [tauri](https://crates.io/crates/tauri) 2.13.1,
[@tauri-apps/api](https://www.npmjs.com/package/@tauri-apps/api) 2.13.0,
[@tauri-apps/cli](https://www.npmjs.com/package/@tauri-apps/cli) 2.13.1.
Inspect both lockfiles and run `npm run tauri info` in a scaffolded npm app.
The [upgrade guide](https://v2.tauri.app/develop/updating-dependencies/) calls
for matching major/minor versions of `tauri` and `@tauri-apps/api`, and exact
versions for paired plugin crates and JS packages. Use v2 docs, not v1
allowlist examples or the old `@tauri-apps/api/tauri` import.

## Additional resources

- [Tauri start guide](https://tauri.app/start/)
