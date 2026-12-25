# Cordis: plugin model, fibers, effects and injected services

> Last verified: 2026-12-25 · Applies to: @deepseek-ai/cordis 4.2.1 · Status: verified
> Sources: [Cordis Primer](https://deepseek-harness.github.io/deepseek-harness/en/reference/cordis-primer), [Cordis tutorial](https://deepseek-harness.github.io/deepseek-harness/en/develop/cordis-tutorial/), [vendor/cordis source](https://github.com/deepseek-ai/deepseek-harness/tree/master/vendor/cordis), [Spatiotemporal composability paper](https://arxiv.org/abs/2608.25512)

Cordis is the plugin framework behind DeepSeek Harness. Treat it as a **runtime for reversible composition**, not a DI container with plugins attached: a plugin is a definition, each load creates a **fiber**, and every Cordis-managed registration is an **effect** that unwinds with that fiber. The loader and HMR are layers on top. The formal model and its limits are in the paper note in this domain; configuration and hot reload are in the loader note.

## Mental model

- A **plugin** is a function, class, or object with `apply(ctx, config)`. Metadata: display `name`, `inject`, `Config`.
- `ctx.plugin(plugin, config)` creates a **fiber**: one running instance with its own config, dependency view, and effect stack.
- The fiber declares **coeffects** via `inject`: services it requires. It runs only while every required service is available from an active provider.
- Registrations made through `ctx` (listeners, services, child plugins, accessors) are **revertible effects**. `ctx.effect()` is the generic form: run setup, return or yield a disposer.
- The runtime keeps a **committed view** of the providers a fiber activated against. If a provider disappears or is replaced, dependent fibers unload and later reload.
- **Services** are direct capability calls; **events** are typed broadcast/interception. **Loader** turns declarative entries into fibers; **HMR** replaces modules by replacing fibers.

## Quickstart

```ts
import { Context, Service } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context { counter: Counter }
  interface Events { 'app/ready'(message: string): void }
}

class Counter extends Service {
  value = 0
  constructor(ctx: Context) { super(ctx, 'counter') }
  next() { return ++this.value }
}

export const name = 'greeter'
export const inject = ['counter']

export function apply(ctx: Context) {
  ctx.on('app/ready', (message) => {
    ctx.logger.info('%s #%d', message, ctx.counter.next())
  })
}
```

```ts
const root = new Context()
await root.plugin(Counter)
await root.plugin(greeter)
root.emit('app/ready', 'started')
await root.fiber.dispose()
```

`ctx.plugin()` returns a fiber that is also awaitable. `await` waits for current lifecycle work and rethrows startup errors, but it does **not** imply ACTIVE: a PENDING fiber resolves immediately. Check `fiber.state` when readiness matters. Core `ctx.logger` only buffers messages; output requires a logger exporter.

## Plugin shapes

- **Function plugin** — a function `(ctx, config)`; as a module, export `apply` (and optionally `name`, `inject`, `Config`).
- **Object plugin** — `{ name, inject, Config, apply(ctx, config) }`; the loader also accepts a default-exported object.
- **Class plugin** — a `Service` subclass or any class constructed with `new (ctx, config)`. Service subclasses register themselves with `super(ctx, name)`; a `[Service.init]` method runs after construction and may return an effect disposer.
- **`ctx.inject(deps, callback)`** — shorthand for a plugin with `inject`; the callback is unloaded and re-run when a required provider changes.

`inject` is always **required**: an array of service names or a name-to-intercept-metadata map. There is no optional-inject syntax. Use `ctx.get()` for optional probes, or listen to service events if you need reactivity.

All fibers of the same callback share one runtime record; `name` and `Config` are captured at first registration. `inject` is read per call. `ctx.registry.has/get/delete` take a plugin or callback, not a fiber.

## Context, services and ownership

A context is a proxy over the root context with a prototype chain of scopes. Declare your service surface with declaration merging:

```ts
declare module '@deepseek-ai/cordis' {
  interface Context { greeter: GreeterService }
}
```

- `ctx.foo` is **inject-gated**: a plugin that did not declare `foo` gets a runtime error. Root context reads are unchecked.
- `ctx.get('foo')` reads the current isolation scope without an `inject` entry; strict mode (default) returns only an ACTIVE provider. `ctx.set('foo', value)` overwrites an already-provided value from the providing fiber and does **not** notify dependents.
- `ctx.provide(name, value, check?)` is a tracked registration. Duplicate registration in one isolation scope throws. `Service` constructors call it via `super(ctx, name)`.
- Core services (`logger`, `events`, `reflect`, `registry`) are own properties of the root context, not entries in the service store; `ctx.get('logger')` is `undefined` while `ctx.logger` works.
- Do not assign arbitrary properties on a plugin context; use closures, service fields, `ctx.provide`, or `ctx.accessor`.
- `ctx.isolate(name, label?)` derives a child context with an independent realm for one service key. `ctx.intercept(name, metadata)` derives a child context whose service intercept metadata is merged with ancestors.

**Caller-context rule (important).** A service method invoked through `ctx.svc.method()` runs with `this.ctx` rebound to a shadow context whose fiber is the **caller's** fiber, while injected service reads inside the method still resolve from the provider's definition site. Effects, listeners, logging and child plugins created through `this.ctx` inside that method are owned by the caller, not the provider:

```ts
class Registry extends Service {
  constructor(ctx: Context) { super(ctx, 'registry') }

  register(item: Item) {
    return this.ctx.effect(() => {
      add(item)
      return () => remove(item)
    })
  }
}
```

When a consumer calls `ctx.registry.register(item)`, the effect and its disposer belong to the consumer's fiber and unwind when the consumer unloads; the provider stays active. This is why registration helpers on services can auto-clean. Effects created during provider activation (constructor or `apply`) remain provider-owned.

## Fibers and dependency lifecycle

States and numeric values (the `FiberState` `const enum` is erased from the built JS): `PENDING=0`, `LOADING=1`, `ACTIVE=2`, `FAILED=3`, `DISPOSED=4`, `UNLOADING=5`. Do not import `FiberState` as a runtime value in 4.2.1; compare numbers or track status events.

```
PENDING -> LOADING -> ACTIVE -> UNLOADING -> DISPOSED
             \-> FAILED
ACTIVE -> PENDING when a required provider disappears (fiber survives)
```

- **Activation key.** A fiber's epoch is its revision plus the UID of each injected provider implementation. Replacing a provider (new impl UID) changes the epoch and reloads dependents, even when values are equal. In-place `ctx.set` does not change the UID and is invisible to dependents. Replacement therefore means withdraw and reinstall: re-`provide`, or replace the loader entry/fiber.
- **Dependencies.** A plugin starts when every declared service resolves to an ACTIVE provider. Provider changes are notified when the provider becomes ACTIVE and when it leaves ACTIVE; registration while LOADING does not wake dependents. Circular declarations remain PENDING forever; break them by restructuring or by using lazy `ctx.get`/`ctx.inject` after activation.
- **Provider teardown.** When a provider leaves ACTIVE it stops providing; dependents recompute, unload, and only then does the provider finish disposing (its `_unload` waits for dependents of its provisions). Dependents keep a committed view, so `ctx.svc` remains readable during their teardown while strict `ctx.get('svc')` returns `undefined`. This ordering is per provided key, not a blanket parent-before-child guarantee.
- **Async inertia.** If a target changes while `apply` is awaiting, the activation is not cancelled; it runs to completion, then the fiber unloads. It may never become ACTIVE. `await provider` is not a barrier for its dependents' async activation.
- **Failure.** A throwing `apply` or config error stops loading, rolls back partial effects, records the error, and leaves the fiber FAILED; siblings continue. Dependency changes and `restart()` do not clear the failure. `fiber.update()` clears the error and retries; if dependencies are missing it can leave a stale cached state until a later notification/update.
- **Disposal.** `fiber.dispose()` unloads the plugin; repeating it is a no-op (the second call returns `undefined` even though the type says Promise). Child fibers are effects of their parent and dispose with it. The **root** fiber is special: `root.fiber.dispose()` is a restart, removing user root plugins/effects and keeping core services; root remains ACTIVE. A disposed fiber cannot restart; create a new fiber instead.
- **`update()` vs `restart()`.** `update(config)` validates a loaded fiber's candidate before mutation, emits `internal/commit` (persistence), and runs the `internal/update` waterfall; a handler can retain the instance, otherwise it restarts. `restart()` re-runs the callback with the same raw config, without validation or commit, and does not recover a failed fiber. Volatile config is loader-specific.

## Effects

`ctx.effect(setup, label?)` runs `setup` immediately and accepts:

- a disposer function, `null`/`undefined`, or a Promise of one;
- an iterable/array/generator of disposers (the done value is also collected);
- an async iterable/async generator of disposers.

A plugin callback's **return value is itself an effect**; it follows the same rules. Returning an arbitrary value throws `Invalid effect` and fails the fiber.

- **Ownership** is the fiber at the call site. `ctx.on`, `ctx.provide`, `ctx.accessor`, `ctx.mixin`, `ctx.logger.exporter` and `ctx.plugin` are implemented as effects. Native timers, connections, event emitters, external mutations, detached promises, and raw listeners are **not** tracked; wrap them in `ctx.effect`.
- **Disposal order.** Top-level effect disposers start in reverse registration order but run **concurrently**. Nested disposers (returned or yielded from an effect body) run sequentially in reverse order. For ordered async teardown, put the steps in one effect or nest them.
- **Wrapper behavior.** The object returned by `ctx.effect` is a single-shot disposer with a `.then` method. Calling it disposes. Awaiting the wrapper does not dispose; it resolves to the inner dispose function after async setup. Awaiting the result of calling the disposer does wait for async cleanup.
- **Setup failures.** A synchronous throw during setup rolls back only disposers collected/yielded so far; direct registrations made earlier in the body stay. A rejection from an async effect setup runs cleanup but is **not logged** and does not fail the plugin. By contrast, a rejection from the plugin callback itself is logged and fails the fiber.
- **During teardown**, registering new effects throws `cannot create effect on inactive context`. Async generators may still yield one more disposer after disposal begins; disposal waits for setup to settle.

## Events

Declare events by merging into `Events`; listener parameters and return types are inferred. `ctx.on(name, listener, options?)`, `ctx.once(...)`, and the five dispatch methods are owned by the calling fiber (except a `{ global: true }` listener, which bypasses context filters). Options are `{ prepend?, global? }`; a boolean is shorthand for `prepend`.

| Mode | Semantics |
|---|---|
| `emit(name, ...args)` | Synchronous broadcast; return values ignored. Sync throws are collected and rethrown as one `AggregateError` after all listeners; rejected promises are logged through the listener's logger. |
| `parallel(name, ...args)` | Starts all listeners concurrently and awaits all; rejections become an `AggregateError`. |
| `serial(name, ...args)` | Awaits listeners in order; stops at the first bail value. |
| `bail(name, ...args)` | Synchronous version of `serial`. |
| `waterfall(name, ...args, next)` | Around-middleware. Each listener receives a `next` continuation; not calling it vetoes the rest and the default. Calling `next()` twice throws. |

`isBailed(v)` means `v !== null && v !== false && v !== undefined`; `0`, `''`, and `NaN` stop a bail/serial chain. `waterfall` is synchronous in its dispatch shape; return a promise from listeners if the event contract is async. A listener that only observes or annotates must call `next()`, or it silently suppresses downstream behavior.

Dispatch snapshots the hook list; listeners removed before their turn are skipped, and listeners added during a dispatch wait for the next dispatch. `once` removes itself before invoking the callback. Isolation can filter listeners: emitting with a service as `thisArg` (or any context carrying `[Context.filter]`) filters by the service's isolation label; `global: true` bypasses the filter. Internal events such as `internal/status`, `internal/service`, and `internal/dispatch` exist for diagnostics and host integration; do not treat them as public contracts unless documented.

## Configuration

`Config` is any Standard Schema (`~standard.validate` is called synchronously; async validation is rejected). Invalid config throws `ValidationError`; a fiber enters FAILED. The schema's output is the effective config; raw input is retained.

- `fiber.rawConfig` reads/writes raw input; the setter validates and restarts nothing.
- `fiber.effectiveConfig` is the resolved object passed to activation or retained by a successful update; it can remain readable after failure/unload.
- `fiber.resolveConfig(candidate)` runs config hooks and the schema without publishing anything.
- `fiber.update(config)` vs `fiber.restart()`: use `update` for ordinary changes and persistence; use `restart` only to re-run with unchanged config. On a failed fiber, `restart()` rethrows the stored error; `update()` is the recovery path.
- `internal/config` is a waterfall: the built-in schema-validation hook is registered first and is outermost. Normal listeners see the raw candidate inside validation; `{ prepend: true }` listeners wrap the validated result. Loader uses this ordering to interpolate raw config and attach source-located validation errors. Async config hooks are not awaited.
- Volatile fields (`Schema.string().volatile()`, `.get()`) are a **loader + Schemastery** feature: the loader commits new snapshots into running references and emits `loader/volatile-update` without remounting when only volatile fields changed. Direct `fiber.update()` still restarts by default.

## API cheat sheet

| API | What it does |
|---|---|
| `ctx.plugin(plugin, config?)` | Start a fiber under this context; returns an awaitable fiber. |
| `ctx.inject(deps, cb)` | Run a callback as a plugin with required dependencies; re-runs on replacement. |
| `ctx.effect(fn, label?)` | Register a cleanup-aware effect; returns a single-shot async disposer. |
| `ctx.on/once(name, fn, options?)` | Fiber-owned listener; returns a disposer. |
| `ctx.emit/parallel/serial/bail/waterfall` | Dispatch modes above. |
| `ctx.get(name, strict=true)` | Inject-free lookup; strict requires an ACTIVE provider. |
| `ctx.provide(name, value?, check?)` | Register a service owned by this fiber. |
| `ctx.set(name, value)` | Overwrite an already-provided service; only its provider may; no notify. |
| `ctx.isolate(name, label?)` / `ctx.intercept(name, meta)` | Scoped service realm / merged intercept metadata. |
| `ctx.accessor(name, {get,set})` / `ctx.mixin(source, keys)` | Computed context property / forward service members onto `ctx`. |
| `ctx.fiber` | Current fiber; `ctx.fiber.effect`, `.getEffects()`, `.state`, `.uid`, `.config`, `.committed`, `.provisions`. |
| `fiber.await()` / `await fiber` | Wait for current lifecycle work; rethrow startup errors. |
| `fiber.update(config, noSave?)` | Validate and apply a config change; runs the update waterfall. |
| `fiber.restart()` / `fiber.dispose()` | Re-run with same config / unload permanently (root dispose restarts). |
| `ctx.logger(name?)` | Named logger; `ctx.logger.info/warn/error/debug`, `ctx.logger.exporter(...)`. |

## Gotchas

1. **`await ctx.plugin()` does not mean active.** PENDING resolves immediately; async activation may still be in flight. Use `fiber.state` or status events.
2. **`FiberState` is not a runtime export.** It is a `const enum`; import it as a value under the built package and it is absent. Use 0–5 or your own constants.
3. **Augment `@deepseek-ai/cordis`**, not `cordis`; upstream README examples use older package names. Check the installed package for the real specifier.
4. **Core services are not in the service store.** `ctx.get('logger')` is `undefined`; `ctx.logger` is a root own-property.
5. **`inject` has no optional form.** Object values are intercept metadata. Cycles silently PENDING.
6. **`ctx.get` bypasses `inject`; property access does not.** Root reads are unchecked. In an inactive fiber, a declared-but-unavailable service access throws a specific "inactive context" error.
7. **`ctx.set` is not a notification.** An overwrite does not reload dependents; expose replacement by withdrawing and re-providing (or let the loader replace the entry).
8. **Service methods are caller-context-bound.** `this.ctx` inside a method called through `ctx` is the consumer's context; provider-owned cleanup must be created during provider activation.
9. **Disposal is not globally serial.** Top-level async disposers overlap; parent effects can overlap child teardown. Nest effects when order matters.
10. **Async effect-setup failures are silent.** Cleanup runs, but the plugin stays ACTIVE and nothing is logged; handle errors inside async setup or keep setup synchronous and return a disposer.
11. **Failed fibers need `update()`.** Dependency changes and `restart()` do not clear the error; update is the recovery path.
12. **Same callback shares runtime metadata.** `name`/`Config` are fixed at first registration; `inject` is per call. Registry lookup/delete takes the plugin, not the fiber.
13. **Root `fiber.dispose()` is a restart.** It removes user root plugins and effects, keeps core services, and leaves root ACTIVE.
14. **`internal/config` ordering is inverted from intuition.** Schema validation is outermost; normal hooks are inner; prepend hooks wrap validated output.

## Building your own

The load-bearing pieces are: one shared implementation registry keyed by isolation label; per-fiber `committed` snapshots and `dependents` sets; an activation key derived from revision + provider UIDs; a provider teardown guard that waits for dependents; one effect primitive; a deferred activation step; the def-site/use-site shadow context; and explicit config/update hooks. The paper note covers the formal invariants, the ordering and confluence results, and the tradeoffs (external emissions, cycles, key versioning, multi-provider brokers, sandboxing) that a from-scratch system must decide for itself.
