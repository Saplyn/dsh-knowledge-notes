# Cordis isolation and interception: realms, metadata and resolution

> Last verified: 2026-12-25 · Applies to: @deepseek-ai/cordis 4.2.1 · Status: verified
> Sources: [Cordis Primer](https://deepseek-harness.github.io/deepseek-harness/en/reference/cordis-primer), [Cordis tutorial](https://deepseek-harness.github.io/deepseek-harness/en/develop/cordis-tutorial/), [vendor/cordis source](https://github.com/deepseek-ai/deepseek-harness/tree/master/vendor/cordis), [Spatiotemporal composability paper](https://arxiv.org/abs/2608.25512)

This note covers the concrete 4.2.1 mechanics of `Context.isolate` and `Context.intercept`: realm resolution, the service store, intercept metadata merge order, caller-context resolution and the traps worth knowing before reimplementing them. For lifecycle, effects and service semantics see [the core note](core.md); for the formal model see [the paper note](paper-spatiotemporal-composability.md); for loader options see [the loader note](loader-and-hmr.md).

## Two independent scoped maps

A Cordis context is a prototype chain carrying two independent maps:

| Map | API | Purpose |
| --- | --- | --- |
| Isolation map | `ctx.isolate(name, label?)` | Service name → realm symbol; partitions the service store |
| Intercept map | `ctx.intercept(name, config)` | Service name → intercept metadata for that service's consumers |

Both are created by prototype-linking (`Object.create`) in `Context.extend`:

- `ctx.isolate(name, label?)` sets `shadow[name] = label ?? Symbol(name)` on a new isolation-map layer;
- `ctx.intercept(name, config)` sets `config` on a new intercept-map layer;
- child contexts inherit both maps from the parent; the parent is never mutated;
- derived contexts are realizations whose inverse is simply discarding the child context (no cleanup is required for the derivation itself);
- the two maps compose independently: isolating a service does not change its metadata, and intercepting metadata does not change its realm.

## Isolation (`ctx.isolate`)

`Context.isolate(name: string, label?: symbol)` derives a child context whose reads/writes of `name` resolve against the given label. `label` is a symbol:

```ts
const tenant = root.isolate('logger', Symbol.for('tenant-a'))
const consumer = tenant.plugin(consumerPlugin)
```

Semantics verified against 4.2.1:

- **No label = fresh realm every call.** `label ?? Symbol(name)` creates a new symbol, so two `ctx.isolate('a')` calls do not share a realm, even though both use the same service name.
- **Same label = shared realm.** Two contexts created with the same symbol share providers and can see each other's values.
- **The default realm is separate.** The root's default realm symbol for a name is allocated lazily by `provide`; `ctx.isolate('a')` without a label does not join it. Use an unisolated context to read the default realm.
- **No fallback across an isolation boundary.** A derived context never falls back to the enclosing plugin's injected binding for the isolated name; until a provider exists in the new realm, `ctx.get` returns `undefined` and property access throws an unavailable/inactive error. The parent's default realm remains unaffected.
- **Children inherit the map.** Plugins and derived contexts below the isolated context inherit its isolation map, so `ctx.plugin` under `tenant` creates children that resolve that realm.
- **One provider per realm symbol.** `ctx.provide` in the same realm throws `service "<name>" has been registered`; different realm symbols can each have a provider.
- **`ctx.set` is realm-scoped and does not notify.** It overwrites the value in the current context's realm, only from the providing fiber; dependents are not notified.

### Store and resolution mechanics

- `ReflectService.store` is keyed by the **realm symbol**, not by `(service name, realm)`. Each `Impl` records `name`, `value`, provider `ctx` (including its isolation), `isolate` symbol, `dependents`, and an optional availability `check`.
- `ReflectService._getImpl(name, strict)` resolves `ctx[Context.isolate][name]` → `store[symbol]`; strict mode requires the providing fiber to be `ACTIVE`.
- `locate(ctx, name)` is the inject-aware resolver used by property access:
  1. Start at the access context; read the realm symbol for `name`.
  2. Walk the current fiber's `provisions` for a matching provision in that realm.
  3. Stop at an isolation boundary if the enclosing context isolates the name again.
  4. Otherwise consult the fiber's `committed` view and declared `inject` entries.
  5. Continue to the parent fiber; unresolved access is `undefined`/throws.
- When a provider leaves `ACTIVE`, `notify` recomputes dependent targets only for fibers whose context's realm symbol for the name matches the changed provision's realm. Dependents keep their `committed` view until their own cleanup finishes; provider teardown waits for those dependents.
- `ctx.get(name)` bypasses `inject` and is strict by default; property access (`ctx.foo`) is inject-gated and, for an inactive provider, throws a specific inactive-context error.
- `register`/`provide` from an isolated context writes into that realm; the provider fiber stores provisions with that realm. Replacing a provider (new UID) reloads only dependents in the matching realm.
- Event filtering uses `Context.filter` when a service/context is passed as `thisArg`; `{ global: true }` listeners bypass it (see [core](core.md#events)).

### Label trap: store is keyed only by symbol

Because the store is keyed only by realm symbol, reusing one label symbol for two different service names collides. A runtime probe on 4.2.1:

```js
const shared = Symbol.for('shared')
const sx = root.isolate('x', shared)
const sy = root.isolate('y', shared)
sx.provide('x', 'x-value')
sy.provide('y', 'y-value') // Error: service "y" has been registered at <root>
```

Treat labels as per-service realm labels; use a fresh symbol per service unless the same realm is intentionally shared. `Symbol.for(key)` creates a process-global symbol, while plain `Symbol()` creates a fresh one; this matters when passing labels across modules.

## Interception (`ctx.intercept`)

`Context.intercept(name, config)` derives a child context that adds metadata for one service. Plugins started below that context see the metadata merged into the service's resolved intercept metadata:

```ts
const app = root.intercept('logger', { target: 'app' })
const debug = app.intercept('logger', { level: 'debug' })
const consumer = debug.plugin({
  inject: { logger: { level: 'inject', scope: 'consumer' } },
  apply(ctx) {
    ctx.logger.info('hello') // service reads merged metadata at call time
  },
})
```

### Sources of metadata

1. **Inject metadata (lowest precedence).** `inject` accepts an array of names or a name → config object. `Inject.resolve` normalizes both into `name → metadata | null`; class static `inject` and `@Inject` declarations also contribute. Loader entries can add/merge `inject` metadata.
2. **Ancestor intercepts (increasing precedence).** Starting from the root, each context in the caller's context chain that has an entry for the name contributes metadata; deeper/nearer contexts override earlier ones.
3. **Merge order.** `inject` first, then ancestor intercepts **root → leaf** (closest to root first, deepest last). This is the order implemented by `Service[Service.resolveIntercept]`.

The default merge is shallow `Object.assign({}, ...values)`: later (higher-precedence) fields overwrite earlier fields, and nested objects are replaced, not deep-merged. Override `[Service.mergeIntercept](...values)` for deeper or field-specific merging. With no metadata at all the default merge returns `{}`.

Verified merge result for `inject = {level:'inject', target:'inject', injectOnly:true}`, root intercept `{level:'root', target:'root', rootOnly:true}`, leaf intercept `{level:'leaf', target:'leaf'}`:

```js
{ level: 'leaf', target: 'leaf', injectOnly: true, rootOnly: true }
```

### How a service reads metadata

Interception does **not** replace the dependency value or automatically wrap the service. A service that cares about metadata calls:

```ts
class Logger extends Service {
  constructor(ctx: Context) { super(ctx, 'logger') }
  readConfig() { return this[Service.resolveIntercept]() }
  [Service.mergeIntercept](...values: any[]) {
    return Object.assign({}, ...values)
  }
}
```

`this[Service.resolveIntercept]()` returns the merged metadata visible to the current caller. A provider can use it to enforce policy (for example, read-only access) or choose behavior without changing the consumer or forcing a reload. The `Service` base class declares a phantom metadata type (`Service<Meta>`) so TypeScript can type `ctx.intercept`/`inject` metadata; at runtime it is a plain object/config.

### Caller-context rule for metadata

Service methods called through a consumer context are traceable: `this.ctx` inside the method is bound to the **caller/use-site** context, while injected service reads inside the method resolve from the provider's definition site. Consequences:

- The intercept chain used by `resolveIntercept` comes from the **caller's context chain**, not from a provider-only scope.
- Inject metadata is located from the fiber that admits the access (via the traceable caller/definition-site machinery); it is the lowest-precedence input.
- Looking up a provider's intercept from a consumer outside that provider's scope does **not** include metadata added only around the provider. A probe with a provider under `root.intercept('cfg', {providerOnly:true})` and a consumer under plain `root` returned `{level:'inject', injectOnly:true}`; `providerOnly` did not leak.
- Effects, listeners, logging and child plugins created through `this.ctx` inside the method belong to the caller's fiber, not the provider's. Keep provider-owned setup in the provider's activation.

See [core](core.md#context-services-and-ownership) for the general caller-context rule.

### Isolation + interception together

`isolate` and `intercept` are orthogonal and can be chained in either order:

```ts
const tenant = root
  .isolate('logger', Symbol.for('tenant-a'))
  .intercept('logger', { level: 'debug' })
const consumer = tenant.plugin(consumerPlugin)
```

- The realm selects which provider implementation is visible.
- The intercept chain selects which metadata that provider's service sees for this caller.
- Loader entries expose both as `isolate` and `intercept` options, and entry `inject` metadata participates in the same merge; see [loader-and-hmr](loader-and-hmr.md).

## Gotchas

1. **No-label isolate is anonymous.** `ctx.isolate('a')` twice creates two realms. Use a shared symbol label to share.
2. **Same label shares; labels are per service.** Reusing one symbol label for different service names collides because the store is keyed only by symbol. Use fresh labels or `Symbol.for` deliberately.
3. **No fallback.** An isolated context with no realm provider stays unbound even when the default realm has a provider; property access throws and `ctx.get` returns `undefined`.
4. **Default vs isolated realm.** `isolate` does not target the default realm; the root default realm is created lazily on `provide`.
5. **Parent is not mutated.** Deriving contexts is a pure child-chain operation; discard the child to drop the scope. Existing siblings and the parent keep their realm/intercept maps.
6. **`set` does not notify.** Overwrite only affects the current realm's value; dependents see it only through committed-view behavior, not a reload. Replacement with notification requires withdrawing and re-providing.
7. **Merge order.** Inject metadata is lowest; ancestor intercepts apply root → leaf. Do not reverse it.
8. **Shallow merge by default.** Nested objects are replaced by the higher-precedence config; override `[Service.mergeIntercept]` if you need deep/field merge.
9. **Interception is explicit.** A service that never calls `resolveIntercept` ignores metadata; Cordis does not wrap the value or proxy the method to apply it automatically.
10. **Consumer-chain, not provider-chain.** Add intercept metadata on an ancestor of the consumer; provider-only intercepts do not affect consumers outside that provider scope.
11. **One provider per realm.** `provide` in the same realm throws; different realms can provide independently. Isolation is a scoping mechanism, not a multi-provider broker or load balancer.
12. **Not a security boundary.** Isolation/interception are runtime naming and metadata mechanisms inside a trusted runtime; untrusted code can reach host APIs directly. Use process/VM/sandbox boundaries for security.
13. **Event filters use `Context.filter`.** Passing a service/context as `thisArg` filters listeners by its isolation label; `global: true` bypasses. This is separate from intercept metadata.
14. **Loader vs core.** `isolate`/`intercept` options are loader-level entry features; core only exposes the derived-context APIs. `inject` metadata comes from plugin/entry declarations, not from `intercept` alone.

## Porting implications (typed hosts)

When reimplementing these semantics outside JavaScript, the durable design points are:

- Model isolation as a **persistent scope chain** derived without mutation; keep the default realm per service key separate from anonymous and named realms.
- Key the service table by `(service, realm)` rather than by realm alone; this avoids Cordis's symbol-collision trap while preserving realm semantics, and makes per-key labels natural.
- Keep a **committed view** for the base context so provider teardown can wait for dependents and dependents can read old bindings during cleanup; derived contexts that add realms/metadata can resolve live if they are not lifecycle-managed.
- Type metadata on service keys, carry it through inject declarations, and merge in order **inject (lowest) → ancestor intercepts root → leaf (highest)**. Provide an explicit `resolve` accessor for services; automatic value wrapping requires a provider resolver and is a separate design choice.
- Without a dynamic `this`/Proxy, a service method cannot automatically see the caller's context; pass metadata or a context explicitly, or bind a resolver at the provider. Do not silently claim Cordis-equivalent automatic interception.
- Isolation is only meaningful if provider replacement, notification and teardown use the same realm identity; test realm-scoped reload, drain and `set` separately from default-realm behavior.

## Verification

Checked against the installed `@deepseek-ai/cordis` 4.2.1 package (`lib/index.js`/`src/*.ts`) and runtime probes on Node 26.13.1:

- default realm read, fresh anonymous isolate, same-label sharing, no fallback from an isolated realm, and parent default unchanged;
- reusing one label symbol for two service names produced `service "y" has been registered at <root>`;
- intercept merge through a service method returned `{level:'leaf', target:'leaf', injectOnly:true, rootOnly:true}`, confirming inject-lowest and root→leaf precedence plus shallow merge;
- a provider-only intercept was not visible to a consumer under a plain context, confirming the caller-context chain.

## Related

- [core](core.md) — plugin model, fibers, effects, caller-context rule, events and API cheat sheet
- [paper-spatiotemporal-composability](paper-spatiotemporal-composability.md) — isolation/interception in the formal model, monoids, priority and gaps
- [loader-and-hmr](loader-and-hmr.md) — loader `isolate`/`intercept`/`inject` entry options, config and HMR
