# Axum: routing, extractors and HTTP services

> Last verified: 2026-12-21 · Applies to: Axum 0.8.9 (Tokio 1.55.0, hyper 1.13.1, tower 0.5.3) · Status: verified
> Sources: [axum docs](https://docs.rs/axum/0.8.9/axum/), [Router](https://docs.rs/axum/0.8.9/axum/struct.Router.html), [extractors](https://docs.rs/axum/0.8.9/axum/extract/index.html), [middleware](https://docs.rs/axum/0.8.9/axum/middleware/index.html), [serve](https://docs.rs/axum/0.8.9/axum/serve/index.html), [Axum 0.8 announcement](https://tokio.rs/blog/2025-01-01-announcing-axum-0-8-0)

Axum is an HTTP routing and request-handling framework built on Tokio, hyper and
tower. It is not runtime- or transport-independent: choose Tokio plus hyper when
using it. Its main design benefit is that `Router` is a tower `Service`, so
tower and tower-http middleware compose directly.

## Minimal application

```rust
use axum::{routing::get, Router};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let app = Router::new().route("/", get(|| async { "Hello, World!" }));

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
    axum::serve(listener, app).await?;
    Ok(())
}
```

Requires Tokio's `macros`, `rt-multi-thread` and `net` features (or `full`).
The returned router type must be `Router<()>` before it can be served.

## Routing

```rust
use axum::{extract::{Path, State}, routing::get, Router};
use std::sync::Arc;

#[derive(Clone)]
struct AppState { db: Arc<str> }

async fn get_user(Path(id): Path<u64>, State(state): State<AppState>) -> String {
    format!("{id}: {}", state.db)
}

fn app(state: AppState) -> Router {
    Router::new()
        .route("/users/{id}", get(get_user))
        .with_state(state)
}
```

- Axum 0.8 path syntax: `/{id}` for a single capture and `/{*rest}` for a
  wildcard. The old `/:id` and `/*rest` forms panic at router construction
  unless you explicitly call `Router::without_v07_checks()`. Literal braces are
  escaped as `{{` and `}}`.
- Wildcards must be the last segment and do not match empty segments:
  `/{*rest}` matches `/a` but not `/`; `/x/{*rest}` does not match `/x`.
- A method router chains handlers: `get(list).post(create)`. Adding conflicting
  routes or an empty path panics when the router is built. Static routes take
  precedence over dynamic ones.
- `.nest("/api", router)` strips the matched prefix before calling the nested
  service. Use `OriginalUri` if the upstream URI is needed. Captures in an
  outer dynamic route are included in the nested request's path parameters.
- `.merge(other)` shares paths; only one router may supply a fallback, so call
  `reset_fallback()` before merging when necessary.
- `.fallback(handler)` handles requests that match no path. It is not used for
  a method mismatch on an existing path; use `method_not_allowed_fallback` for
  that.
- `Router<S>` means "missing state `S`", not "has state `S`". `.with_state(s)`
  provides `S` and produces a new router whose missing state type you choose
  (usually `Router<()>`). Routers nested or merged together must have the same
  state type.
- Keep state global (database pool, configuration, clients) in `with_state`.
  Do not store request-derived values there; use `Extension` or a task-local.

## Extractors and request bodies

Extractors are handler arguments implementing `FromRequestParts` (path, query,
headers, state, extensions) or `FromRequest` (consumes the body). Extractors
run left to right, and a body-consuming extractor must be the last argument.
Only one extractor can consume the body; `String` and `Json<T>` together will
not compile.

Common choices: `Path`, `Query`, `HeaderMap`, `Extension`, `State`, `Json<T>`,
`Form<T>`, `String`, `Bytes`, `Request` and `Multipart`. `Body` is a streaming
body; `Bytes` buffers it. The full `Request` gives maximum control but means
the handler must parse everything itself.

Rejections happen before the handler runs and are converted to HTTP responses.
To customize them, accept the rejection type explicitly:

```rust
use axum::{
    extract::{rejection::JsonRejection, Json},
    http::StatusCode,
};

async fn create(payload: Result<Json<serde_json::Value>, JsonRejection>)
    -> Result<Json<serde_json::Value>, (StatusCode, String)>
{
    match payload {
        Ok(Json(value)) => Ok(Json(value)),
        Err(JsonRejection::JsonDataError(_)) =>
            Err((StatusCode::UNPROCESSABLE_ENTITY, "invalid fields".into())),
        Err(JsonRejection::JsonSyntaxError(_)) =>
            Err((StatusCode::BAD_REQUEST, "invalid JSON".into())),
        Err(JsonRejection::MissingJsonContentType(_)) =>
            Err((StatusCode::UNSUPPORTED_MEDIA_TYPE, "expected JSON".into())),
        Err(_) => Err((StatusCode::BAD_REQUEST, "invalid request body".into())),
    }
}
```

`JsonRejection` is `#[non_exhaustive]`, so keep a catch-all arm. Built-in
extractors log rejections at the `axum::rejection` tracing target when the
`tracing` feature (default) is enabled.

For custom extractors, implement `FromRequestParts` for metadata-only extraction
and `FromRequest` when consuming the body. Axum 0.8 uses native async trait
return-position `impl Trait`; do not add `#[async_trait]`. Library integrations
should depend on `axum-core` rather than `axum` where possible.

Using `Option<T>` as an extractor changed in 0.8: `T` must implement
`OptionalFromRequestParts` or `OptionalFromRequest`. This lets an extractor
distinguish "absent" from "present but invalid" rather than silently turning
every rejection into `None`.

## State sharing

- `State` is cloned per request; it should be cheap to clone. Wrap a larger
  resource in `Arc`, or make the state struct consist of cheaply clonable
  handles.
- `FromRef` extracts a sub-state for handlers that need only part of the app
  state. The `macros` feature provides `#[derive(FromRef)]`.
- `Extension<T>` uses request extensions. Missing extension extraction becomes
  a 500, so this is less type-safe than `State` for mandatory dependencies.
- For short-lived request data set by middleware, insert into request
  extensions and extract with `Extension<T>`. Request extensions are not
  automatically copied to response extensions.

## Body limits

Axum's `Bytes` extractor (and `String`, `Json`, `Form`, and other buffering
extractors built on it) rejects bodies larger than 2 MiB by default.

```rust
use axum::extract::DefaultBodyLimit;

let app = Router::new()
    // ...
    .layer(DefaultBodyLimit::max(8 * 1024 * 1024));
```

- `DefaultBodyLimit::max(n)` changes the limit for extractors that opt into it.
- `DefaultBodyLimit::disable()` removes the default limit. Only do this together
  with a global limit.
- `DefaultBodyLimit` is local to extractors that apply it. A handler consuming
  a raw `Body` and polling frames directly bypasses it.
- For a limit that applies to every request and every extractor, use
  `tower_http::limit::RequestBodyLimitLayer` (or `RequestBodyLimit`). This is
  the safer choice for third-party extractors and streaming uploads.
- Large uploads should be streamed and bounded incrementally, not collected.

## Middleware

Middleware is tower `Layer`s. Axum offers shortcuts:

- `Router::layer(layer)` wraps routes already added, including the router's
  fallback. Middleware runs after routing, so it cannot rewrite the path used
  for route matching.
- `Router::route_layer(layer)` runs only when a route matched. It panics if the
  router has no routes yet. Use it for authorization that should leave
  unmatched requests as 404 rather than turning them into 401s.
- `MethodRouter::layer` and `Handler::layer` apply at narrower scopes.
- For axum-only middleware, `middleware::from_fn` accepts an async function
  `async fn(Request, Next) -> Response`; `from_fn_with_state` injects state.
- For reusable, protocol-agnostic middleware, implement `tower::Layer` and
  `tower::Service` or use tower/tower-http combinators.

Ordering:

- Repeatedly calling `Router::layer` wraps the previous stack each time, so
  the **last** call sees the request first.
- A single `ServiceBuilder` layers top-to-bottom: the first layer added sees
  the request first and is outermost. Axum recommends `ServiceBuilder` when
  applying several layers so the order is easy to read.
- A common order is trace outermost, then request ID/timeout/limits, then
  authentication, then the handler. Compression is usually near the response.

```rust
use axum::{routing::get, Router};
use tower::ServiceBuilder;
use tower_http::trace::TraceLayer;

let app = Router::new()
    .route("/", get(|| async { "ok" }))
    .layer(ServiceBuilder::new().layer(TraceLayer::new_for_http()));
```

Middleware that introduces an error type must be converted before it reaches
Axum's infallible service boundary:

```rust
use axum::{error_handling::HandleErrorLayer, http::StatusCode, BoxError, Router};
use std::time::Duration;
use tower::{ServiceBuilder, timeout::TimeoutLayer};

let app = Router::new()
    .route("/", get(|| async { "ok" }))
    .layer(
        ServiceBuilder::new()
            .layer(HandleErrorLayer::new(|err: BoxError| async move {
                if err.is::<tower::timeout::error::Elapsed>() {
                    StatusCode::REQUEST_TIMEOUT
                } else {
                    StatusCode::INTERNAL_SERVER_ERROR
                }
            }))
            .layer(TimeoutLayer::new(Duration::from_secs(10))),
    );
```

The `HandleErrorLayer` is above the timeout layer so it can catch the timeout
error. `HandleErrorLayer` handlers can also run extractors for logging the
method/URI. Axum's `Router::layer` backpressure notes are important: routes are
assumed ready and axum generally does not propagate backpressure through
routing. Avoid placing backpressure-sensitive services inside a router unless
you load-shed or wrap the whole router as a service.

## Error handling

Axum requires services at the hyper boundary to have `Error = Infallible`. A
handler's `Result<T, E>` is still converted to a response as long as both `T`
and `E` implement `IntoResponse`; it is not an unhandled service error. Handler
panics are not converted automatically: they drop the connection/task unless a
panic-catching layer (for example tower-http's `catch_panic`) is installed.

```rust
use axum::{
    http::StatusCode,
    response::{IntoResponse, Response},
    Json,
};

#[derive(Debug)]
enum ApiError {
    NotFound,
    Internal(anyhow::Error),
}

impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        match self {
            ApiError::NotFound => StatusCode::NOT_FOUND.into_response(),
            ApiError::Internal(err) => {
                tracing::error!(error = ?err, "request failed");
                StatusCode::INTERNAL_SERVER_ERROR.into_response()
            }
        }
    }
}

async fn handler() -> Result<Json<serde_json::Value>, ApiError> {
    Ok(Json(serde_json::json!({ "ok": true })))
}
```

- Use one application error enum/struct and implement `IntoResponse` centrally.
  `thiserror` can derive the error type; map internal causes to a sanitized
  response and log the details once.
- Extractor rejections are responses before your handler; explicitly handle
  them when a client-facing error format matters.
- Fallible tower middleware needs `HandleErrorLayer` (or `HandleError`) to map
  errors to responses.
- `IntoResponse` can produce JSON, plain text, redirects or streaming bodies.
  Use explicit status codes and headers rather than relying on defaults.

## Serving, shutdown and connection info

```rust
let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
axum::serve(listener, app)
    .with_graceful_shutdown(async {
        tokio::signal::ctrl_c().await.expect("failed to install Ctrl+C handler");
    })
    .await?;
```

- The shutdown future completes to stop accepting new connections; Axum then
  waits for in-flight connections to finish. The hook does not impose a time
  budget, so add your own deadline strategy if shutdown must be bounded.
- Client peer address requires
  `app.into_make_service_with_connect_info::<std::net::SocketAddr>()` and a
  `ConnectInfo<SocketAddr>` extractor. The `tokio` feature is required.
- `axum::serve` accepts a `Listener` and a make-service; it does not provide
  TLS termination. Put a TLS reverse proxy in front or integrate a TLS
  acceptor at the hyper/runtime layer.
- Only `Router<()>` can be converted to a make-service. Calling `.with_state(())`
  explicitly can improve router internals even for stateless apps.

## Testing

A `Router` is a tower service, so tests need no socket or port:

```rust
use axum::{body::Body, http::{Request, StatusCode}, routing::get, Router};
use http_body_util::BodyExt;
use tower::ServiceExt;

#[tokio::test]
async fn hello() {
    let app = Router::new().route("/", get(|| async { "hello" }));

    let response = app
        .oneshot(Request::builder().uri("/").body(Body::empty()).unwrap())
        .await
        .unwrap();

    assert_eq!(response.status(), StatusCode::OK);
    let body = response.into_body().collect().await.unwrap().to_bytes();
    assert_eq!(&body[..], b"hello");
}
```

`oneshot` consumes the router; clone it (routers are cheap to clone) for
multiple requests. Use `body::to_bytes` or `BodyExt::collect` with a bound when
asserting on bodies. Install a tracing subscriber in tests if you need to
assert on spans, and test rejection responses explicitly rather than only
asserting success.

## Feature flags

Defaults: `http1`, `json`, `form`, `query`, `matched-path`, `original-uri`,
`tokio`, `tower-log`, and `tracing` (logs extractor rejections). Optional:
`http2`, `macros` (`#[debug_handler]`, `FromRef` derive), `multipart`, and
`ws` (WebSockets). `axum::serve` requires the `tokio` feature and at least one
of `http1`/`http2`.

Common dependencies: `tokio`, `tower`, `tower-http`, `serde` with `derive`,
`http-body-util` for tests. See [tower](tower.md) for middleware and
[Tokio](tokio.md) for runtime behavior.

## Pitfalls

- **Old route syntax.** `/:id` panics on 0.8; use `/{id}`.
- **Body limit surprise.** JSON larger than 2 MiB fails; choose an explicit
  limit and return a clear 413.
- **Silent state cloning cost.** `State` is cloned per request; make it an
  `Arc` or a struct of cheap handles.
- **Fallible layers inside Axum.** Map errors with `HandleErrorLayer` or the
  service will not satisfy Axum's error model.
- **Route-layer panic.** `Router::route_layer` requires an existing route.
- **404 vs 405.** `.fallback` does not handle unsupported methods on an existing
  route; use `method_not_allowed_fallback`.
- **Authorization leaking 404.** Use `route_layer` for auth middleware.
- **Blocking inside handlers.** Async handlers run on runtime workers; use
  Tokio's `spawn_blocking` for blocking clients/work.
- **Putting request state in `with_state`.** It is global to the router; use
  extensions or a task-local for per-request data.
- **Assuming transport independence.** Axum's `serve`, HTTP bodies and
  middleware are tied to hyper/Tokio.
