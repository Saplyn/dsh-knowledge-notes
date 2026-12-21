# tracing: spans, events and subscribers

> Last verified: 2026-12-21 · Applies to: tracing 0.1.45, tracing-subscriber 0.3.24, tracing-attributes 0.1.32 · Status: verified
> Sources: [tracing docs](https://docs.rs/tracing/0.1.45/tracing/), [tracing-subscriber docs](https://docs.rs/tracing-subscriber/0.3.24/tracing_subscriber/), [Tokio tracing guide](https://tokio.rs/tokio/topics/tracing), [EnvFilter](https://docs.rs/tracing-subscriber/0.3.24/tracing_subscriber/filter/struct.EnvFilter.html)

`tracing` is a structured diagnostics facade built for async code. It is not a
logging implementation: libraries emit spans and events, and an application
installs a `Subscriber` that filters and records them.

## Concepts

- **Span** — a period of work with a start and end, a name, level and typed
  fields. A span is entered/exited around code and nests inside a current span.
- **Event** — a point-in-time record with a level, message and structured
  fields, interpreted within the current span context.
- **Subscriber** — receives span lifecycle notifications and events; decides
  what is enabled and how to record it.
- **Layer** — a composable piece of behavior for a subscriber (formatting,
  filtering, metrics, OpenTelemetry export).

The key difference from `log` is causality: every event can be attributed to the
span context where it happened, even though many Tokio tasks share a thread.
Libraries depend only on `tracing` and use macros; they never install a global
subscriber.

## Installing a subscriber (binary only)

Add `tracing-subscriber` with the features you use. `EnvFilter` and runtime
`RUST_LOG` filtering need the `env-filter` feature.

```rust
use tracing_subscriber::{fmt, prelude::*, EnvFilter};

fn init_tracing() {
    let filter = EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| EnvFilter::new("info"));

    tracing_subscriber::registry()
        .with(filter)
        .with(fmt::layer())
        .init();
}
```

- Call this as early as possible in `main`.
- `fmt::init()` is the shortest form; with `env-filter` enabled it applies
  `RUST_LOG`, otherwise it installs the formatter without that filtering.
- `tracing_subscriber::fmt::layer().json()` emits newline-delimited JSON for
  log pipelines; `compact()` / `pretty()` change the human-readable layout.
- `init()` panics if a global subscriber is already set. Tests can use
  `try_init`, or install a scoped subscriber with
  `tracing::subscriber::with_default`.
- `EnvFilter` syntax is a superset of `env_logger`: for example
  `RUST_LOG=info,my_crate=debug,hyper=warn`. Span and field filters are also
  supported, such as `my_crate[request{id=42}]=debug`.
- Filters can be global (`registry().with(filter)`) or per-layer
  (`layer().with_filter(filter)`), allowing different outputs to see different
  subsets of data.

## Emitting spans and events

```rust
use tracing::{debug, error, info, instrument};

#[instrument(skip(self), fields(peer_addr = %addr))]
async fn handle(&mut self, addr: std::net::SocketAddr, payload: &[u8]) {
    debug!(bytes = payload.len(), "received request");
    match validate(payload) {
        Ok(value) => info!(?value, "request accepted"),
        Err(err) => error!(error = ?err, "request rejected"),
    }
}
```

- `#[instrument]` creates a span named after the function, records arguments
  as fields, and attaches it to the async future. Use `name = "..."`,
  `skip(...)` or `skip_all` to control noise.
- Field sigils: `%value` uses `Display`, `?value` uses `Debug`. Prefer typed
  fields (`error`, `user_id`, `status`, `duration_ms`) over stuffing everything
  into the message.
- `field::Empty` declares a field that can be recorded later with
  `span.record`; this is useful when a value is known only at the end of a
  request.
- Use `warn!` for handled recoverable problems and `error!` for failures that
  need attention. Do not log the same error at every layer; log once with
  enough structured context and return it.
- `tracing::enabled!` / `event_enabled!` check whether a callsite is enabled
  when formatting an expensive value.

## Async pitfalls

**Do not hold `Span::enter()` across `.await`.** The returned guard is
thread-local; tasks can migrate between worker threads and interleave on one
thread. An entered guard then attributes events to the wrong task.

Use one of these instead:

```rust
use tracing::Instrument;

// Attribute form attaches the span to the future.
#[tracing::instrument(skip(payload))]
async fn handle(payload: Vec<u8>) { /* ... */ }

// Manual form: attach a span to a future before spawning/awaiting.
let span = tracing::info_span!("worker", job_id = 42);
tokio::spawn(async move {
    // work
}.instrument(span));
```

- Spawned tasks do not automatically inherit the spawner's span; pass and
  attach the span explicitly (or derive a new span with a parent/context).
- Synchronous code can use `Span::enter` safely within the lexical scope;
  `span.in_scope(|| ...)` is the concise form for a closure.
- Guard lifetimes in async functions should be scoped to the immediate sync
  block, not across awaits.

## HTTP and gRPC integration

- Axum uses tower-http's `TraceLayer::new_for_http()` for request/response
  tracing. Configure its `on_request`, `on_response` and error callbacks
  instead of hand-writing timing logs.
- Tonic has `Server::trace_fn` for adding a span per request and supports
  tower-http tracing with gRPC status classification.
- Add request IDs as span fields and put the same ID in response headers so
  logs and clients can be correlated.
- `tracing-opentelemetry` and `tracing-subscriber` layers can export the same
  spans to an OTLP collector; sampling and export buffering belong in the
  subscriber/layer configuration.

## Pitfalls

- **No subscriber is silent.** Events emitted before a subscriber is installed,
  or with no subscriber at all, are dropped.
- **One global subscriber.** Libraries must not call `set_global_default`; use
  `tracing` macros only.
- **Unstructured blobs.** `info!("user {} did {}", ...)` is a log line; a
  structured field can be filtered, aggregated and indexed.
- **Secrets in spans.** Fields are recorded very widely; never put tokens,
  passwords or full request bodies in them.
- **Logging every layer.** Duplicate error logs at extraction, service and
  middleware layers make incident response harder.
- **Version mismatch.** `tracing`, `tracing-core` and `tracing-subscriber` are
  released on independent schedules; let Cargo unify compatible 0.1.x/0.3.x
  versions and keep `tracing-attributes` compatible.

## Related

- [Rust async and concurrency](../rust/async-and-concurrency.md)
- [Rust errors](../rust/errors.md)
- HTTP integration: see the domain guide's Axum, Tonic and tower notes.
