# Cordis loader, configuration and hot module replacement

> Last verified: 2026-12-25 · Applies to: @deepseek-ai/cordis 4.2.1, @deepseek-ai/cordis-plugin-loader 1.2.1, cordis-plugin-include 1.2.1, cordis-plugin-group 1.2.1 · Status: verified
> Sources: [Cordis Primer](https://deepseek-harness.github.io/deepseek-harness/en/reference/cordis-primer), [Cordis tutorial: configuration](https://deepseek-harness.github.io/deepseek-harness/en/develop/cordis-tutorial/05-config), [Cordis tutorial: composition and HMR](https://deepseek-harness.github.io/deepseek-harness/en/develop/cordis-tutorial/06-composition-and-hmr), [loader source](https://github.com/deepseek-ai/deepseek-harness/tree/master/vendor/loader), [include source](https://github.com/deepseek-ai/deepseek-harness/tree/master/vendor/include), [group source](https://github.com/deepseek-ai/deepseek-harness/tree/master/vendor/group), [Spatiotemporal composability paper](https://arxiv.org/abs/2608.25512)

The core `@deepseek-ai/cordis` package has no loader, config file, or HMR. Those live in optional packages: `cordis-plugin-loader` owns an entry tree, `cordis-plugin-include` backs it with YAML/JSON files, and `cordis-plugin-group` nests entry lists. This note covers those layers. For the core lifecycle and plugin APIs, see [the core note](core.md).

## Minimal composition

```ts
import { Context } from '@deepseek-ai/cordis'
import Loader from '@deepseek-ai/cordis-plugin-loader'
import Include from '@deepseek-ai/cordis-plugin-include'

const root = new Context()
root.baseUrl = new URL('./', import.meta.url).href
await root.plugin(Loader)
await root.plugin(Include, { path: './cordis.yml' })
```

Set `baseUrl` on the context that mounted `Include`; the shipped `@deepseek-ai/cordis/bin.js` launcher sets it on the root and then loads `Loader` plus an `Include` entry for `./cordis.yml`. Relative entry names resolve against that URL; bare package specifiers resolve from the configuration project's package scope.

```yaml
- id: timer
  name: '@deepseek-ai/cordis-plugin-timer'
- id: app
  name: ./hello.ts
  config:
    who: world
```

Entries start concurrently. List order does **not** decide activation order; service dependencies (`inject`) do.

## Entry options and module loading

Entry fields in loader 1.2.1:

| Field | Meaning |
|---|---|
| `id` | Stable identity used for reconciliation, lookup, and patching. Explicit ids are strongly recommended. |
| `name` | Module specifier: relative path, package name, or `cordis:` builtin registered by the host. |
| `config` | Value passed to the plugin as its config. |
| `group` | With `true`, `config` is a nested list of entries. |
| `disabled` | Boolean or `!!js` expression; truthy means do not mount. |
| `inject` | Extra required services / intercept metadata merged into the entry fiber's `inject`. |
| `isolate` | Loader option: per-key realm mapping for entry scopes. |
| `intercept` | Loader option: per-key service intercept metadata for entry scopes. |

`name` is a module specifier, not a URL field; the paper's loader describes a `url` field, but the installed Cordis loader calls it `name`. `EntryTree.update()` accepts `Omit<EntryOptions, 'id' | 'name'>`: to change the module or entry identity, remove and recreate the entry. Anonymous entries receive generated ids, which may change after a config edit and cause remounts; use explicit ids for anything whose instance state matters.

For each entry the loader imports the module, normalizes exports (`default`, then `__esModule` interop), logs an "apply plugin" message, and calls `ctx.registry.plugin(plugin, config)`. A module may export `name`, `inject`, `Config`, and `apply` (or a default function/class/object). Class static `inject`/`Config` work for default-exported classes. The entry's own `inject` is merged into the fiber after creation. The entry `config` goes to the entry plugin; if a wrapper `apply(ctx, config)` mounts a child service, forward it explicitly with `ctx.plugin(Service, config)`.

The loader logs "apply plugin" **before** config validation and before `apply` runs, so seeing that line does not prove the plugin activated. Entry module errors are reported through `ctx.logger`; install an exporter if you need to see them.

Loader APIs include `loader.create(options, parent?, position?)`, `loader.update(id, options, parent?, position?)`, `loader.remove(id)`, `loader.resolve(id)`, `loader.resolveGroup(id)`, `loader.locate(fiber?)`, and `loader.await()`. `loader.await()` drains loader tasks and fiber lifecycle work; it does not adopt detached promises created by a plugin.

## Expressions, disabled rows, and validation

Using the Include YAML dialect, `config` and `disabled` entries may carry the `!!js` tag:

```yaml
- id: app
  name: ./hello.ts
  disabled: !!js "!ctx.get('profileContext')"
  config:
    greeting: !!js process.env.DEMO_GREETING ?? 'Hello'
```

- Expressions are evaluated recursively against the entry's context after declared injections activate; both globals like `process.env` and services (`ctx.get('flag')`) are reachable.
- `!!js` uses direct evaluation, not a sandbox. Do not treat it as a security boundary.
- Only `config` and `disabled` are expression-capable; other entry metadata stays literal.
- A `disabled` expression is evaluated at every mount decision. A truthy result keeps the row unmounted; a disabled group disables its children.
- A throwing `disabled` expression skips the row (logged); a throwing `config` expression fails the entry fiber before `apply`.
- Patches and config files replace a row's `config` wholesale; they do not deep-merge it. Restate fields that should survive.

Config is validated before activation through the plugin's `Config` schema (Standard Schema). Invalid config produces a `ValidationError` and a FAILED fiber; entry option errors produce `EntryValidationError`; malformed YAML produces `ConfigFileError`. When the value came from a file, the loader attaches `file:line:column` source positions and entry stack frames. Sibling entries still start. A schema-valid config that names an unavailable resource should be rejected by the plugin as early as possible.

The loader registers an `internal/config` hook to interpolate expressions before validation; the built-in validation listener is outermost, so normal hooks see the raw candidate and `prepend` hooks wrap the validated result.

## Include, groups, and patches

- **Include** reads YAML 1.2 core schema plus the `!!js` tag; the top-level value must be an array of mappings. It supports `path`, `initial` entries, `patches`, and `enableLogs`. Runtime edits are written back through a journal, and file edits win conflicts. Unsupported tags or shapes reject with `ConfigFileError`.
- **Group** is a loader-aware plugin whose `config` is a nested entry list. It mounts children under a loader-aware entry group and reconciles updates by id. In 1.2.1, group children share the parent entry tree's id space rather than a `group-id:child-id` namespace; give child entries unique ids across sibling groups. Nested Include creates separate subtrees and adds `:` path segments to full ids.
- Hosts add patch layers above Include. In a patch, a row with a matching id can replace `config` wholesale; a truthy `name` conventionally asserts the existing plugin rather than renaming it. Patch semantics are host-defined; do not infer deep merging or renaming.

## Volatile configuration

Volatile fields are a **loader + Schemastery** feature, not core Cordis. A schema field marked `.volatile()` returns a stable reference read with `.get()`. The loader compares raw config ignoring volatile fields; when only volatile fields changed on an ACTIVE fiber in an unchanged context, it resolves the candidate, checks that ordinary effective values still match, commits new snapshots into the running references, and emits `loader/volatile-update` (with changed paths) to the owning fiber. The plugin is not remounted. If an ordinary field changed, the entry follows the normal update/remount path. Direct `fiber.update()` still runs the normal update waterfall and restarts by default.

Values are detached, recursively frozen snapshots; keep the reference for later reads or capture the value for one operation, including across an `await`. The loader writes ordinary values to config files; `simplify()` unwraps references.

## Failures and diagnostics

| Failure | What happens |
|---|---|
| Missing entry module | `ModuleNotFoundError`; row has no fiber; siblings continue. |
| Invalid config | `ValidationError`; fiber FAILED; source position if from a file. |
| `apply` throws | Error logged; fiber FAILED; partial effects rolled back; siblings continue. |
| Invalid entry option | `EntryValidationError`; row not created. |
| Bad YAML or non-array root | `ConfigFileError`; Include fiber FAILED; no child rows. |
| `!!js` in `config` throws | Error logged; fiber FAILED; `apply` never ran. |
| `!!js` in `disabled` throws | Error logged; no entry fiber created. |
| Missing injected service | No error; fiber PENDING; process may exit 0. |
| Detached async rejection | Not adopted by loader; can terminate the process under the host's policy. |

Core logging only buffers messages unless an exporter is registered. The shipped `cordis/bin.js` installs no exporter and can exit 0 silently after a failed entry; a host must add a diagnostics exporter and its own fail-loud policy. DSH's boot layer, for example, adds required-entry auditing and treats unhandled rejections as fatal.

PENDING is a legitimate state, not an error. Inspect fiber states and the registry when an entry "does nothing"; remember `FiberState` is a `const enum` and is not a runtime export in 4.2.1.

## Hot module replacement

HMR is not in core. The paper sketches a three-phase design: classify changed/imported modules as accepted or declined, find stale entries, then transactionally dispose and recreate their fibers while invalidating module caches. Real HMR is host-specific because module unloading is host-specific:

- A loader entry owns a fiber and the imported module namespace. Replacing a module means disposing the old fiber and instantiating a new one from the reloaded module.
- In Node, ESM has no public cache-eviction API. Real HMR needs loader internals, a custom module system, or a restart boundary; Node's CommonJS cache is separate.
- Source-watch rollback, config/profile reconciliation, and failure policies are policies of the HMR package, not guarantees of the loader or core. DSH replaces the upstream HMR plugin with its own `@deepseek-ai/dsh-hmr` for this reason.
- The loader's `loader.exit()` hook lets a host request a full restart when hot replacement is impossible.
- `loader.await()` and fiber inertia do not cover detached async work or in-flight external effects. Those remain the plugin's responsibility.

## Gotchas

1. **YAML order is not activation order.** Entries start concurrently; use `inject` for ordering.
2. **PENDING is silent.** A missing service causes no error; inspect `fiber.state` and services.
3. **Failures can be invisible.** Core logger buffers; without an exporter, `bin.js` may exit 0 after a bad config or missing module.
4. **`!!js` is eval, not a sandbox.** It can reach globals and services available to the entry.
5. **Anonymous ids move.** A generated id can change after a config edit, causing remounts; set explicit ids.
6. **Group children share the parent tree's ids** in 1.2.1; duplicate child ids across groups collide.
7. **Patches and config updates replace config objects.** They do not deep-merge; restate all fields you intend to keep.
8. **Entry `inject` is extra dependency metadata**, not module-level injection; wrapper plugins must forward config to child services.
9. **Renaming an entry is not an update.** `EntryTree.update()` cannot change `id` or `name`; remove and recreate.
10. **Detached work is not awaited.** `loader.await()` drains loader/fiber tasks only; unhandled rejections may crash the process.
11. **Volatile fields need Schemastery and loader.** They are not a core config feature; direct `fiber.update()` restarts.
12. **HMR is a host problem.** Do not assume a portable transactional module-reload guarantee from the core loader.
