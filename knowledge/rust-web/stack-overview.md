# Rust web stack overview

> Last verified: 2026-12-21 · Applies to: Axum 0.8.9, Tokio 1.55.0, hyper 1.13.1, tonic 0.14.11, tower 0.5.3, mio 1.2.6, tracing 0.1.45, bytes 1.12.2 · Status: verified
> Sources: [Tokio docs](https://docs.rs/tokio/1.55.0/tokio/), [Axum docs](https://docs.rs/axum/0.8.9/axum/), [hyper docs](https://docs.rs/hyper/1.13.1/hyper/), [tonic docs](https://docs.rs/tonic/0.14.11/tonic/), [tower docs](https://docs.rs/tower/0.5.3/tower/)

This is the map for the Rust networking stack covered by this domain: Axum and
the Tokio ecosystem crates it is built on or commonly paired with. Each crate
also has a focused note for day-to-day work.

## Version snapshot

| Crate | Verified version | Role |
|---|---|---|
| `axum` | 0.8.9 | HTTP routing, extractors, handlers |
| `tokio` | 1.55.0 | Async runtime, tasks, timers, channels, I/O |
| `hyper` | 1.13.1 | HTTP/1 and HTTP/2 protocol engine |
| `tonic` | 0.14.11 | gRPC over HTTP/2, clients and servers |
| `tower` | 0.5.3 | `Service`/`Layer` composition and middleware |
| `mio` | 1.2.6 | OS readiness events; normally hidden under Tokio |
| `tracing` | 0.1.45 | Structured spans, events and subscribers |
| `bytes` | 1.12.2 | Cheaply shared byte buffers and streaming chunks |

Supporting crates used in the notes: `tracing-subscriber` 0.3.24,
`tower-http` 0.7.1, `hyper-util` 0.1.22, `http-body-util` 0.1.5,
`tokio-util` 0.7.20, `tonic-prost`/`tonic-prost-build` 0.14.11.

## Layers

```text
Axum Router / Tonic service (application logic, routing, extraction)
  -> tower / tower-http layers (auth, limits, tracing, compression)
  -> hyper HTTP/1 or HTTP/2 connection (parsing, framing, bodies)
  -> Tokio task scheduler and I/O driver (tasks, timers, sockets)
  -> mio readiness events (epoll, kqueue, IOCP)
```

- **Axum and Tonic** are service frameworks: they turn requests into responses
  using typed handlers or generated gRPC service stubs.
- **hyper** is the protocol engine. It is deliberately low-level and does not
  depend on tower; adapters exist in `hyper-util`.
- **tower** is the protocol-agnostic `Service`/`Layer` abstraction. `tower-http`
  adds HTTP-specific middleware.
- **Tokio** owns task scheduling, timers, channels, networking, filesystem and
  process APIs. Start one runtime; do not nest runtimes.
- **mio** only reports readiness. It does not poll futures or schedule tasks;
  use it directly only when building a runtime or event loop.
- **bytes** carries body chunks without copying. **tracing** records causality
  across tasks and layers.

## Request path

For an Axum API:

1. Tokio accepts a TCP connection.
2. hyper parses HTTP/1 or HTTP/2 frames and builds `http::Request`.
3. Axum's `Router` (a tower service) matches the route.
4. Configured tower layers run around the matched route.
5. Extractors parse path/query/headers/body; the handler runs.
6. The handler returns `IntoResponse`; hyper frames and writes the body.

For Tonic, the lower path is the same, with an HTTP/2 connection, gRPC framing,
a generated codec and a generated service implementation. tower middleware can
wrap either stack.

## Version seams to watch

- Axum 0.8 targets hyper 1.x and tower 0.5.x. Tonic 0.14 also uses hyper 1.x,
  tower 0.5.x and Tokio 1.x.
- Tonic 0.14 split prost integration into `tonic-prost` (runtime) and
  `tonic-prost-build` (codegen). Keep Tonic and prost crate minor versions
  aligned.
- Axum's path syntax changed in 0.8 (`/{id}`, `/{*rest}`); old syntax panics
  unless explicitly opted out.
- Mixing Axum and Tonic on one listener uses `tonic::service::Routes` and
  `into_axum_router()`; enable Axum's `http2` feature when gRPC clients connect
  through the same listener.
- Runtime feature flags are opt-in. A library should enable only what it uses;
  an application can use Tokio's `full` for convenience.

## Reading order

1. [Axum](axum.md) — HTTP routing, extractors, state, middleware, serving and
   tests.
2. [Tokio](tokio.md) — runtime, blocking work, tasks, cancellation, channels and
   shutdown.
3. [tower](tower.md) — `Service`, `Layer`, `ServiceBuilder`, backpressure and
   error boundaries.
4. [hyper](hyper.md) — direct HTTP/1 and HTTP/2 servers/clients and streaming
   bodies.
5. [tonic](tonic.md) — typed gRPC services, codegen, streaming, status and
   transport configuration.
6. [tracing](tracing.md) — spans, events, subscriber setup and async
   instrumentation.
7. [bytes](bytes.md) — shared buffers, zero-copy slicing and retention rules.
8. [mio](mio.md) — the readiness layer underneath the runtime.

## Cross-cutting rules

1. Keep blocking work off Tokio worker threads.
2. At the Axum boundary, make services infallible by converting errors to
   responses before they reach hyper.
3. Bound request bodies, gRPC messages and channel queues.
4. Attach spans to futures that cross tasks; thread-local span guards are not
   async-safe.
5. Share `Bytes` for zero-copy; do not retain a tiny slice of a huge buffer.
6. Stop accepting work, signal tasks, drain, and enforce a shutdown deadline.
7. Verify version pairing before mixing Tonic prost crates, Axum, hyper and
   tower-http.

## Sources

- [Tokio crate documentation](https://docs.rs/tokio/1.55.0/tokio/)
- [Axum crate documentation](https://docs.rs/axum/0.8.9/axum/)
- [hyper crate documentation](https://docs.rs/hyper/1.13.1/hyper/)
- [tonic crate documentation](https://docs.rs/tonic/0.14.11/tonic/)
- [tower crate documentation](https://docs.rs/tower/0.5.3/tower/)
- [mio crate documentation](https://docs.rs/mio/1.2.6/mio/)
- [tracing crate documentation](https://docs.rs/tracing/0.1.45/tracing/)
- [bytes crate documentation](https://docs.rs/bytes/1.12.2/bytes/)
