# tower: Service, Layer and middleware composition

> Last verified: 2026-12-21 · Applies to: tower 0.5.3, tower-http 0.7.1 · Status: verified
> Sources: [tower docs](https://docs.rs/tower/0.5.3/tower/), [Service](https://docs.rs/tower/0.5.3/tower/trait.Service.html), [Layer](https://docs.rs/tower/0.5.3/tower/trait.Layer.html), [ServiceBuilder](https://docs.rs/tower/0.5.3/tower/struct.ServiceBuilder.html), [Axum middleware ordering](https://docs.rs/axum/0.8.9/axum/middleware/index.html)

Tower is an abstraction for asynchronous request/response services. Axum,
Tonic, hyper (via an adapter) and many Rust networking crates exchange services
through it. `tower-http` supplies HTTP-specific layers; the `tower` crate itself
is protocol-agnostic.

## `Service`

```rust
pub trait Service<Request> {
    type Response;
    type Error;
    type Future: Future<Output = Result<Self::Response, Self::Error>>;

    fn poll_ready(&mut self, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>>;
    fn call(&mut self, req: Request) -> Self::Future;
}
```

A service is conceptually `async fn(Request) -> Result<Response, Error>`, with
an explicit readiness step:

- `call` returns a future immediately; the work can happen later on any task.
- `poll_ready` returns `Ready` when the service can accept **one** request.
  `Pending` means "busy; wake me later" and is how backpressure propagates.
- The caller must obtain `Ready(Ok(()))` before calling `call`. A service is
  allowed to panic if `call` is used without readiness.
- `Ready(Err(_))` means the service is unusable and should be discarded, per
  the `tower-service` contract.
- The same abstraction models clients and servers.

The error type is part of the composition. A layer that adds failure modes
(for example a timeout) changes the error type unless it converts failures to
responses or boxes the error.

## `Layer` and `ServiceBuilder`

`Layer<S>` transforms a service of one type into a service of another type. A
layer is usually a small configuration value that implements `layer(&self,
inner) -> Service`. `ServiceBuilder` composes layers and then applies them to a
service:

```rust
use std::time::Duration;
use tower::ServiceBuilder;

// Generic illustration; `backend` is any Service.
let svc = ServiceBuilder::new()
    .layer(tower_http::trace::TraceLayer::new_for_http())
    .timeout(Duration::from_secs(30))
    .concurrency_limit(64)
    .service(backend);
```

`ServiceBuilder` order is top-to-bottom for requests: the first layer added is
the one that sees a request first, and the last layer is closest to the inner
service. `ServiceBuilder::new().buffer(100).concurrency_limit(10)` therefore
allows more total in-flight work than the reverse order; pick the order based
on whether the buffer is inside or outside the limit.

This differs from repeatedly calling `Router::layer` in Axum: each new
`Router::layer` wraps the previous stack, so the **last** call is outermost.
That is why Axum recommends one `ServiceBuilder` for multiple middleware.

Common builder methods include `buffer`, `concurrency_limit`, `rate_limit`,
`load_shed`, `retry`, `timeout`, `filter`, `filter_async`, `map_request`,
`map_response`, `map_err`, `map_result`, `then`, `and_then`, `boxed`,
`boxed_clone` and `option_layer`. Most require a tower feature flag.

## Middleware catalog

- **Generic tower layers:** concurrency/rate limits, timeouts, retries, load
  shedding, buffering, load balancing (`balance::p2c`), discovery, reconnects,
  steering between services, and `hedge`.
- **tower-http layers:** `TraceLayer`, `CorsLayer`, `CompressionLayer`,
  request ID propagation, timeout, `RequestBodyLimitLayer`, panic catching,
  sensitive headers, header insertion, path normalization, and static-file
  services (`ServeDir`, `ServeFile`).
- **Static-file serving** is typically exposed as a tower service or wrapped
  with `axum::routing::get_service`. WebSockets in Axum use an extractor and
  upgrader, not ordinary request/response middleware.

Use tower-http for HTTP semantics instead of reimplementing CORS, compression,
body limits or tracing in a custom layer. For simple request/response
transformations, `map_request`/`map_response` or Axum's `middleware::from_fn`
are shorter than a hand-written `Service`.

## Axum-specific rules

- Axum requires its outer service to be infallible. A fallible tower layer
  (timeout, load shed, custom error) must be followed by a converter such as
  `HandleErrorLayer` or an `axum::error_handling::HandleError` wrapper.
- `Router::route_layer` applies only to matched routes. Use it for
  authorization so an early rejection does not turn a 404 into a 401.
- Middleware added after routing with `Router::layer` cannot rewrite the URI
  for route matching. To run a layer before routing, wrap the `Router` itself
  as a service using `tower::Layer`.
- Axum assumes services are always ready and does not propagate backpressure
  through routes. Do not place a backpressure-sensitive service inside a
  router without a load-shedding strategy; if necessary, wrap the whole router
  as a service. See the Axum middleware docs on routing and backpressure.
- `ServiceBuilder` + `Router::layer` is the preferred way to apply multiple
  layers in a known order.

## Cloning inner services

Cloning a service after obtaining readiness does **not** clone its readiness.
The clone may be unready even though the original was ready, and calling it can
panic. If a `Service` implementation must move a service into a response
future, take the ready instance instead:

```rust
let clone = self.inner.clone();
let mut ready = std::mem::replace(&mut self.inner, clone);
// move `ready` into the future and call it there
```

This is a common bug in hand-written middleware. It also explains why
`poll_ready` and `call` are separate and `&mut self` operations.

## Errors and cancellation

- Layers are a common place to introduce errors. Decide whether a layer should
  map failures to responses or expose them to the caller. In an axum app,
  convert at the outer boundary.
- A dropped response future cancels the request. Make layer side effects
  cancellation-safe or complete them before returning the future.
- Timeouts cancel the inner future by dropping it. Do not wrap non-cancel-safe
  work in a timeout without checking what happens to partial writes or reads.
- Retry policies must be idempotent-safe at the application level. Retrying a
  non-idempotent POST can duplicate effects.

## Testing

`tower::ServiceExt` provides `oneshot`, `ready` and `ready_oneshot`. `oneshot`
consumes the service and drives readiness before calling it, which is useful for
testing an Axum `Router` without a socket. `ready` is for repeated calls on a
mutable service. Call the service directly only after readiness has been
observed.

## Pitfalls

- **Wrong order.** Layer order changes behavior, especially limits, buffering,
  tracing and timeouts. Write down the intended request path.
- **Unhandled error types.** A layer's error type can prevent the service from
  composing with Axum or another layer.
- **Ignoring backpressure.** Waiting on a busy service is correct unless the
  caller cannot wait; then add load shedding and a response.
- **Cloning after readiness.** See above.
- **Over-layering.** Too many identity wrappers increase compile time and make
  types unreadable; use `boxed`/`boxed_clone` only at deliberate boundaries.
- **Assuming `tower` is hyper's interface.** hyper 1 has its own `Service`
  trait; use `hyper_util::service::TowerToHyperService` to bridge.

## Related

- Runtime and cancellation: [Tokio](tokio.md)
- Observability middleware: [tracing](tracing.md)
