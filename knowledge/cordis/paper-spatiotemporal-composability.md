# Spatiotemporal composability: the Cordis paper as a design brief

> Last verified: 2026-12-25 · Applies to: arXiv:2608.25512v1, Cordis 4.2.1 · Status: verified
> Sources: [A Programming Paradigm for Spatiotemporal Composability](https://arxiv.org/abs/2608.25512), [Cordis Primer](https://deepseek-harness.github.io/deepseek-harness/en/reference/cordis-primer), [vendor/cordis source](https://github.com/deepseek-ai/deepseek-harness/tree/master/vendor/cordis), [loader source](https://github.com/deepseek-ai/deepseek-harness/tree/master/vendor/loader)

*Yifan Shi, Wei Zhang, Tianyi Cui, arXiv:2608.25512 (92 pp.).* The paper gives formal foundations for dynamic composition and presents Cordis as a realization. It is most useful as a design brief: it explains which guarantees a plugin runtime can actually give, what assumptions those guarantees rest on, and what remains outside them. For runtime/API details, see [the core note](core.md) and [the loader note](loader-and-hmr.md).

## The problem: two axes of dynamic composition

Static composition (imports, calls, inheritance) is fixed before execution. Plugin hosts and self-evolving agent harnesses need to add, remove, and replace parts while running. The paper separates two requirements:

- **Temporal composability** — removing a component reverses everything it did to the shared environment, safely and completely.
- **Spatial composability** — components declare dependencies; the system resolves, provides, and withdraws them as providers come and go, and coordinates lifecycles accordingly.

VS Code illustrates both failures: extensions share an extension host and cannot unload code without restarting it; `deactivate` is a shutdown callback whose cleanup is written apart from setup; and inter-extension dependencies are largely untyped or absent. Self-evolving agent harnesses sharpen the need: frequent self-modification would repeatedly discard in-flight state, and ad hoc reloading can break dependents or create cycles. The fallback — OS processes for temporal composability, container orchestration for spatial composability — loses process-local state, needs redundant replicas, and turns local calls into network calls.

The diagnosis is that effect systems describe what a computation *does* and coeffect systems describe what it *needs*, but both are static analyses over lexically fixed scopes. The paper instead **reifies** them as runtime mechanisms: effects become context transformations that return an inverse; coeffects become a dependency table checked against each component's specification.

## Revertible effects

An effect is modeled as a context transformation paired with an inverse. An **effect context** pairs the current state with an accumulator of inverses; tracking composes a new inverse onto the accumulator, and recovery applies the accumulator and resets it. If each inverse truly reverts its step, recovering after the step gives the same result as recovering before it (Theorem 7), so `accumulator(currentState) = initialState` is preserved.

The important refinement: the inverse need **not** be a global two-sided inverse. An **effect function** receives the current state and returns a successor plus an inverse that restores the state at which the effect was applied (Definitions 8 and 12). It can choose a different inverse at each state, which is how real disposers remember what they allocated or inserted. Lifting an effect one level does not preserve the full witness unless the stronger `g ∘ f = id` holds; what always survives is the recovery target (Theorem 15). So "every transformation carries an inverse" means a per-application, one-sided inverse supplied at the point of effect, not a global bijection.

An **effect iterator** reifies activation as a sequence of stages: each iteration yields a new state, an inverse, and optionally a continuation (Section 3.1.3). Loading runs the iterator; unloading applies accumulated inverses in reverse order, so each inverse meets the state its own application produced. That is why LIFO disposal is structural rather than conventional; generators map naturally onto the continuation. This yields **local** temporal composability only. Interleavings and arbitrary revert orders are handled in Section 3.4.

## Reactive coeffects

A **coeffect context** is a finite partial map from keys to typed values. Each key carries a value type and a set of operations, so a coeffect is a small interface, not just a dictionary slot; those operations define what observations can be made of the value. Provision writes a binding and returns an inverse that removes it; provision is therefore itself a tracked effect. Accessing an absent key fails, so a component should activate only when its declarations are satisfied.

A **specification** is the set of keys a component declares; satisfaction means all are currently bound. Every transition is classified against it as *activating*, *deactivating*, or *neutral*. Activation runs the effect iterator; deactivation runs its accumulator. A neutral change — a provider updating a value in place — triggers no reload by itself. Reactivity here is not "notify on every mutation"; it is recomputing satisfaction at each effect boundary and acting only when it flips.

Two extensions make this practical (Section 3.2.3):

- **Isolation** resolves the same key through a realm table, so it can bind differently in different contexts. It derives a new context rather than mutating the shared table, so discarding the derived context is its inverse.
- **Interception** attaches metadata to a key's access. Component-declared and context-carried metadata are merged by a per-key monoid, with the enclosing context taking priority. A provider can consult that metadata when a dependency is called — enforcing read-only access, for example — without changing the consumer or forcing a reload.

Reactivity also needs to know when operations interact. Operations at **distinct keys** are independent and commute (Theorem 45). Within one key, commutativity is a design property:

- A table of uniquely identified registrations (routes, listeners) commutes: each registration adds and removes its own entry.
- An ordered chain (middleware) does not: insertion changes what other entries see.
- An allocator commutes only if its handles are unobservable or compared up to renaming; POSIX `open`'s lowest-descriptor rule breaks commutativity, while `mmap`/`creat` do not.

The paper attaches a commutativity witness to each coeffect, just as it attaches a revert witness to each effect function — but the runtime checks neither.

## One context, equivalence, and independence

The paper unifies state, accumulator, and coeffect table into one recursive context type and requires every interaction to pass through it (Section 3.3.1). Formally, allowed **context-mediated iterators** consist only of operations on declared keys, provisions of the component's own keys, and child instantiations. A component that reads a counter no key binds falls outside the class; "everything through the context" is a discipline the developer adopts, not something the runtime infers. Within the discipline, a fiber reads only keys it declares and writes only its own table plus values at declared keys.

Exact restoration of physical state is impossible (`free` does not restore heap layout; deleting a name does not make the next allocation reuse it). The paper therefore defines **observational equivalence** (Section 3.3.2): an observer of a value may run only the operations published at its key, and two values are equivalent when every finite test built from those operations agrees on definedness and outcomes. Recovery is read up to this equivalence. That is honest, but it sets the boundary: state no key binds gets no guarantee.

Finally, Section 3.4 lifts local guarantees to a system. Two iterators are **independent** when every transformation of one — forward maps and yielded inverses — commutes with every transformation of the other, and neither disturbs what the other yields. Under pairwise independence, effects can be reverted in **any permutation** (Theorem 43). Context-mediated iterators are independent when provisions and declarations are disjoint and shared keys are commutative (Theorem 47). The division of labor: **commuting work is carried by revertible effects; order-sensitive work is carried by the dependency structure.** Within a component the accumulator imposes LIFO; across components a declared coeffect imposes provider-before-consumer.

## Calculus and metatheory

Section 4 gives operational semantics. A **component** is a triple: dependency specification, provision keys, and witnessed effect iterator. A **fiber** is one instantiation, carrying a parent, its own table, a retirement flag, and a lifecycle state. A registry holds fibers by name; the active coeffect context is derived as the union of active fibers' tables, so each key has one provider. Orchestration rules insert, retire, and remove fibers; lifecycle rules begin, iterate, finish, divert, leave, and unload.

Two mechanisms do most of the work. A fiber's **committed view** records the provider identity of each declared key at activation; its **target view** is recomputed from current state. It runs only while they agree; changes divert an in-flight activation or trigger deactivation. The **guard** lets a provider stop providing as soon as it enters unloading, but forbids running its accumulator while any consumer's committed view still names it. Since unloading removes the fiber from the active union, dependents stop targeting it; progress shows the guard releases under its assumptions. In an asynchronous host, a mid-transition divert cannot abort an in-flight iteration; the iteration lands and the whole episode is then unwound.

| Result | What it establishes | Key assumptions |
|---|---|---|
| Preservation (Thm. 64) | Every rule preserves registry well-formedness: parent pointers, disjoint provisions, total committed views, installed providers for committed keys. | Invariant holds initially. |
| Global temporal (Thm. 68; Cor. 69) | A fiber's accumulator leaves every table where other fibers' intervening steps would have left it, up to observational equivalence; a closed episode empties its own table. | Pairwise independence (Lemma 66), from commutativity witnesses and disjoint provisions; entangled pairs are ordered by the rules (Lemma 67); revert witnesses are author obligations, not runtime-checked. |
| Spatial ordering (Thm. 70) | Activation only when declared keys are provided; a provider's episode brackets each consumer's; a bound key moves only by operations of declaring fibers. | The `relied` guard and committed view. |
| Resolution coherence (Thm. 71) | Every iteration runs against one committed resolution; if the target changes, the activation either never completes or the episode is fully unwound. | An async/inertial host may land one stale iteration; it then gets the full-unwind branch. |
| Progress (Thm. 73) | No deadlock and bounded transitions; maximal lifecycle sequences reach quiescence. | **Assumed:** provider precedence acyclic, iterator length bounded by `K`, finitely many fiber names ever. |
| Confluence (Thm. 80) | Given the same orchestration inputs, any schedule reaches the same quiescent state up to renaming and observational equivalence — the canonical one-episode-per-supported-fiber load in dependency order. | **Assumed:** every active component installs every key it declares; failed fibers excluded; concerns the final state, not emissions or traces. |

Section 4.4 accommodates async inertia, failures (`FAILED` is recorded and not retried against an unchanged environment), isolation realms, and configuration revisions. Two boundaries are worth repeating: in async hosts a component may finish an iteration after its target changed; and a failed activation is excluded from confluence because whether an iteration raises can depend on the state it met.

## Paper versus Cordis 4.2.1

The architecture matches: `ctx.effect` is the single cleanup-aware registration point; listeners, service provisions, accessors, mixins, and child plugins go through it; `inject` is resolved per active provider; `fiber.committed` fixes the provider set for an episode; `_unload` waits for dependents; the context proxy enforces declaration-based access; and loader/HMR are separate tiers.

Notable differences:

1. **API names and `ctx.set`.** The paper uses `ctx.use`, `ctx.set`, `ctx.get`. 4.2.1 uses `ctx.plugin` (plus `ctx.inject`) to instantiate and `ctx.provide` to bind a service. `ctx.get` reads without `inject`; `ctx.set` only overwrites a service the same fiber already provided and does not notify dependents. Replacement that dependents should observe must withdraw and reinstall.
2. **Store is a service registry.** The paper's `@@store` is a realm-to-value map. In 4.2.1 it is `ReflectService.store`, mapping realm symbols to `Impl` records (provider, check predicate, dependents); `ctx[Context.isolate]` maps service names to realms. No raw `@@store` exists.
3. **Notification timing.** Algorithm 2 calls `notify` inside `set`. In 4.2.1, `provide` while LOADING does not notify; notification occurs when the fiber becomes ACTIVE and when it leaves ACTIVE, so dependents never activate against a half-loaded provider. The rule is "publish on ACTIVE," not "notify at registration."
4. **Lifecycle states and target representation.** The paper has four states (`INACTIVE`, `RELOADING`, `ACTIVE`, `UNLOADING`) plus failure. 4.2.1 exposes six: `PENDING`, `LOADING`, `ACTIVE`, `FAILED`, `UNLOADING`, `DISPOSED`. Target identity has no direct field; it is an epoch string built from fiber revision and resolved implementation UIDs.
5. **Accumulator versus disposer collection.** The paper models one accumulator. 4.2.1 stores a `DisposableList`; `clear()` returns entries in reverse registration order, but `_unload` starts them in reverse order and awaits all with `Promise.all`. Nested effect disposers are chained sequentially in reverse. LIFO is exact for nested effects and for the start order of top-level disposers, not their completion order.
6. **Iterators are optional authoring style.** The paper models every activation as an iterator; 4.2.1 accepts a plain disposer, promise, or generator. Generators and async iterables are supported and check the epoch before each step.
7. **Loader and HMR.** The paper's loader entry lists `id`, `url`, `isolate`, `intercept`, `config`, `disabled`. The installed loader uses `id`, `name`, `config`, `group`, `disabled`, `inject`, with isolation/interception as loader options. `Group` is loader-aware, not a plain component. HMR is a separate package with host-specific module-cache eviction; the paper's transactional rollback is a design sketch, not a core guarantee.
8. **Extra machinery.** Config validation, `fiber.update` with an `internal/update` waterfall, `restart`, `rawConfig`/`effectiveConfig`, source locations, and retained `FAILED` errors are implementation features with no direct counterpart in the paper's pseudocode. They matter for a real host.

The Koishi case study is evidence of adoption and expressiveness in one TypeScript ecosystem; the authors acknowledge it is observational, from one host language, and on Cordis v3 rather than the paper's v4.

## Boundaries and open problems

- **Boundary and emissions (Section 6.1).** A location is inside only if the system can exclusively modify it and restore its prior state. *Acquisition* of access (open a descriptor, allocate a block) can be a tracked effect; an *emission* through that channel (write bytes, send a datagram) crosses the boundary and acts as identity. Emissions need withholding until commit or **compensation** (delete a file, refund a charge). Compensation composes in LIFO order, but the commutation proofs do not transfer to a coarser equivalence. For agent harnesses, model calls, user messages, and external API writes are emissions.
- **Service multiplexing (Section 6.2).** The calculus assumes one provider per key — a deliberate simplification. Multiple implementations require isolation realms or a broker component that owns the key and dispatches among backends. A broker also enables load balancing, rolling updates, and cross-process invocation; it is a pattern, not a core primitive.
- **Access control versus sandboxing (Section 6.3).** Declaration plus proxy mediation resembles capability-based access, and intercepted metadata can carry policy. But this is not a security boundary against untrusted code: a malicious component can reach the host runtime directly. Real isolation needs a process, VM, separate runtime, or fault-isolation mechanism, with an attenuated capability bridge.
- **Cycles and granularity (Section 6.5).** Mutual dependencies leave all involved components permanently inactive. This is predictable from declarations, but the runtime does not resolve it. Decomposing cores from integration components removes cycles and can grow integration components quadratically; bundling, convention-based wiring, and scaffolding mitigate the authoring cost. Progress likewise assumes acyclicity.
- **Dependency typing and versioning (Section 6.6).** Linking is nominal: key identity alone connects provider and consumer. Independent development causes interface drift and key collision. Key namespacing, peer dependencies (Cordis's current approach, relying on semver discipline and a single resolved version), and structural compatibility each address part of the gap; a unified solution remains open.
- **Language, OS, and evidence (Sections 6.4 and 6.7).** Temporal composability needs closures and runtime module loading/unloading; spatial composability needs typed dependency access and transparent mediation (typeclasses/traits/module augmentation; proxies/descriptors; metaprogramming). A co-designed language could make contexts implicit, check effects/coeffects/cycles statically, and support structural dependency matching; a co-designed OS could supply sandboxing and reified resources. Empirically, there is no overhead or productivity comparison, and async inertia plus external emissions remain outside recovery guarantees.

## Design rules for your own plugin system

**Essential**

1. **Make the context the only mutation path.** Every API a plugin uses to register a listener, route, timer, child plugin, or service should return a disposer and be tracked by the owning fiber. Writes to globals or external objects sit outside your recovery boundary.
2. **Use per-application inverses, not a promise of global invertibility.** Require disposers to be idempotent and to undo *their* operation at the state where it ran. Define what is reified and what is external; use compensation for the rest.
3. **Give each activation a lifecycle owner and unwind in reverse order.** Nesting is the reliable way to order teardown steps. Do not rely on completion order of sibling async disposers.
4. **Replace imperative dependency discovery with declarations and a committed view.** Activate only when all declared keys are satisfied; commit provider identity at activation; react to provider presence/absence, not every value change. Replacement should withdraw and reinstall.
5. **Order provider teardown after dependents, and signal them before tearing down.** Stop publishing, let consumers recompute and start unloading, keep bindings readable through their committed view, then run your accumulator. Detect cycles from declarations and decompose them; a cyclic graph simply never activates.
6. **Separate configuration identity from activation identity.** A stable entry id plus a fresh fiber per enablement makes reconciliation, disable/enable, provider replacement, and HMR tractable. Update only changed fields: config via hooks, realms via remap, interception in place, disabled via unload/reload.
7. **Design keys for commutativity.** Prefer unique-id registration tables over shared ordered lists. If operations do not commute, serialize them in one provider or express order as a dependency. Remember that hiding unneeded outcomes can coarsen equivalence and make a key commute.
8. **Define state and equivalence explicitly.** Decide which resources are reified as coeffects and which operations are observable; explain the acquisition/emission split to authors. Never call an emitted message or external write "rolled back."

**Strongly recommended**

9. **Isolation and interception** if multi-tenancy, testing, or policy is expected: realms resolve the same key differently without cloning components, and context-carried intercept metadata constrains dependencies without reloading.
10. **A declarative loader** with stable ids, per-field updates, nested groups, include files, validation, and HMR. The loader is optional, but it turns a runtime into a platform. HMR follows from fiber replacement; module-cache eviction is the hard, host-specific part.
11. **Observability and failure semantics.** Expose active fibers, declared/provided keys, committed resolutions, and labelled effect trees. Record startup failures on the fiber, keep siblings running, and do not retry unchanged failures.
12. **Do not confuse capability checks with a sandbox.** For trusted plugins, undeclared-access errors are a discipline; for untrusted code, use process/VM isolation and an attenuated bridge.

**Tradeoffs to make consciously:** discipline versus coverage (escape hatches create unrevertible state); reactivity versus churn (provider-identity changes reload dependents; brokers and finer keys reduce churn at the cost of indirection); single provider versus multiplexing (choose per key); acyclic dependencies versus expressiveness (decomposition adds components and configuration); runtime mediation versus static guarantees; transactional HMR versus module-loader complexity.

The smallest coherent core is: a context object, one effect-registration primitive, per-owner disposer collection, a dependency table with provider identity and satisfaction predicates, a lifecycle machine with committed/target views and a teardown guard, and an optional loader with stable entry ids and fiber replacement. The calculus specifies how these interact; the implementation is a set of compromises for async JavaScript and real module systems.
