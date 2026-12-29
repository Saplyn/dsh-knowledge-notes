# tonic: gRPC over HTTP/2

> Last verified: 2026-12-29 · Applies to: tonic 0.14.11, tonic-prost 0.14.11, tonic-prost-build 0.14.11, tonic-health/reflection/web 0.14.11, prost 0.14 · Status: verified
> Sources: [tonic docs](https://docs.rs/tonic/0.14.11/tonic/), [tonic-prost-build](https://docs.rs/tonic-prost-build/0.14.11/tonic_prost_build/), [Channel](https://docs.rs/tonic/0.14.11/tonic/transport/struct.Channel.html), [Server](https://docs.rs/tonic/0.14.11/tonic/transport/struct.Server.html), [Interceptor](https://docs.rs/tonic/0.14.11/tonic/service/interceptor/trait.Interceptor.html), [tonic-health](https://docs.rs/tonic-health/0.14.11/tonic_health/), [tonic-reflection](https://docs.rs/tonic-reflection/0.14.11/tonic_reflection/), [tonic-web](https://docs.rs/tonic-web/0.14.11/tonic_web/)

Tonic is a gRPC-over-HTTP/2 implementation focused on performance,
interoperability and async Rust. Its transport server/client is built on Tokio,
hyper and tower; generated code supplies typed request/response codecs.
Tonic 0.14 moved prost support into separate `tonic-prost` and
`tonic-prost-build` crates.

## Project setup

Proto definition (`proto/helloworld.proto`):

```proto
syntax = "proto3";
package helloworld;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest { string name = 1; }
message HelloReply { string message = 1; }
```

Cargo dependencies:

```toml
[dependencies]
tonic = "0.14"
tonic-prost = "0.14"
prost = "0.14"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }

[build-dependencies]
tonic-prost-build = "0.14"
```

`build.rs`:

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    tonic_prost_build::configure()
        .compile_protos(&["proto/helloworld.proto"], &["proto"])?;
    Ok(())
}
```

- 0.14 split: `tonic` no longer contains the prost codec. Generated code
  references `tonic_prost::ProstCodec`, so `tonic-prost` is required at runtime;
  `tonic-prost-build` is required for protobuf compilation. `tonic-build`
  remains for generic/manual codegen and is not the protobuf generator.
- Keep `tonic`, `tonic-prost`, `tonic-prost-build` and `prost` on compatible
  0.14/0.14 lines. Mixed minors are a common compile-error source.
- `protoc` must be available to `tonic-prost-build` (or provided through the
  prost-build configuration). On systems where it is not on `PATH`, set
  `PROTOC`/`PROTOC_INCLUDE` explicitly.
- Protobuf well-known types are referenced through `prost-types` by default;
  add `prost-types = "0.14"` when generated messages use them.

Include generated code in the application:

```rust
pub mod hello {
    tonic::include_proto!("helloworld");
}
```

This creates message structs plus `hello::greeter_server::{Greeter, GreeterServer}`
and `hello::greeter_client::GreeterClient`.

## Unary server

```rust
use tonic::{transport::Server, Request, Response, Status};

use hello::greeter_server::{Greeter, GreeterServer};
use hello::{HelloReply, HelloRequest};

#[derive(Default)]
struct MyGreeter;

#[tonic::async_trait]
impl Greeter for MyGreeter {
    async fn say_hello(
        &self,
        request: Request<HelloRequest>,
    ) -> Result<Response<HelloReply>, Status> {
        let name = request.into_inner().name;
        Ok(Response::new(HelloReply {
            message: format!("Hello, {name}"),
        }))
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let addr = "[::1]:50051".parse()?;
    Server::builder()
        .add_service(GreeterServer::new(MyGreeter))
        .serve(addr)
        .await?;
    Ok(())
}
```

- Implement the generated trait. `#[tonic::async_trait]` is re-exported by
  Tonic's `codegen` feature and is still expected by generated service traits.
- Request/response structs are Prost messages; `Request<T>` carries gRPC
  metadata, extensions and deadlines, and `into_inner()` extracts `T`.
- `Status` is the error type. Return `Ok(Response::new(message))` or an explicit
  `Err(Status::...)`.
- `Server::builder().add_service(...)` returns a Tonic router with
  `serve(addr)`, `serve_with_incoming(...)` and
  `serve_with_shutdown(addr, signal)`.
- Tonic's served service type is a tower service. `Server::builder().layer(...)`
  applies a tower layer to all routes.

## Unary client

```rust
let mut client = hello::greeter_client::GreeterClient::connect(
    "http://[::1]:50051",
).await?;

let response = client
    .say_hello(HelloRequest { name: "Tonic".into() })
    .await?;

println!("{}", response.into_inner().message);
```

- `GreeterClient::connect` uses Tonic's transport channel for an endpoint.
  `Channel` is cheap to clone and can be shared; clones multiplex over a
  buffered connection.
- The channel speaks HTTP/2. Use `https://` with TLS features, or `http://`
  for cleartext h2c in development/trusted networks.
- For multiple endpoints, `Channel::balance_list` load-balances a fixed list;
  `balance_channel` accepts a stream of endpoint changes for dynamic discovery.
- A custom `Channel` can be passed to generated clients; generated clients also
  support interceptors. Use `Endpoint` configuration for timeouts, keepalive,
  TLS and concurrency limits.

## Streaming RPCs

Tonic supports all four gRPC shapes: unary, server streaming, client streaming
and bidirectional streaming.

- A generated server streaming method returns
  `Result<Response<Self::MethodStream>, Status>` where the associated type is a
  pinned, `Send` stream of `Result<Reply, Status>`.
- On the server, client-streaming and bidirectional methods receive a
  `tonic::Streaming<Req>`; on the client, they accept an `IntoStreamingRequest`
  value such as a `tokio_stream` adapter or channel receiver.
- Streaming responses are `tonic::Streaming<T>` on the client; call
  `message().await` until `None`.
- Build streams lazily from a `tokio::sync::mpsc` receiver or an async
  iterator. Do not collect an unbounded stream into memory.
- Backpressure is per-stream at the HTTP/2 flow-control level; a slow consumer
  can block the producer. Bound queues and handle cancellation.

## How tonic maps to the gRPC protocol

- Generated routes follow `/<proto package>.<Service>/<Method>`; the package,
  service and method names form the protocol's case-sensitive HTTP/2 `:path`.
- Tonic is a generic gRPC-over-HTTP/2 library; `tonic-prost` supplies the
  protobuf codec plus the 5-byte gRPC message framing, while transport handles
  HTTP/2 streams, headers and trailers.
- Request metadata maps to HTTP/2 request headers; server initial metadata maps
  to response headers; trailing metadata maps to HTTP/2 trailers. `Status` maps
  to `grpc-status` / `grpc-message` (and `grpc-status-details-bin` when details
  are carried).
- Native clients and servers use HTTP/2; cleartext `http://` is h2c, while
  `https://` relies on ALPN. See the gRPC notes for the wire-level contract:
  [core concepts](../grpc/concepts.md), [wire protocol](../grpc/wire-protocol.md),
  [status codes and errors](../grpc/status-and-errors.md).

## Message limits, deadlines and transport features

- **Message size:** by default the decoding limit is 4 MiB and the encoding
  limit is `usize::MAX`. Generated clients and servers expose
  `max_decoding_message_size` and `max_encoding_message_size`. Set both on the
  service/client for untrusted or large-message workloads.
- **Server timeout:** `Server::timeout(Duration)` imposes a wall-clock budget
  on the handler future. If both client and server set deadlines, the shorter
  one applies. A timeout surfaces as `TimeoutExpired` on the server and as a
  gRPC `Status` with code `Cancelled` and message `"Timeout expired"` to the
  client. This applies to the handler future, not each stream message.
- **Client deadlines:** gRPC `grpc-timeout` metadata is honored even when no
  server timeout is configured. Set a deadline on requests for operations
  where a late response is worse than no response.
- **Compression:** `gzip`, `deflate` and `zstd` support are opt-in features and
  are off by default.
- **TLS:** `tls-ring` and `tls-aws-lc` enable rustls with the selected crypto
  provider; `tls-native-roots` / `tls-webpki-roots` configure trust roots.
  These are not enabled by default. Terminating TLS at a proxy is also valid.
- **HTTP/1:** gRPC is HTTP/2. `Server::accept_http1(true)` is only for gRPC-Web
  setups and requires a gRPC-Web layer; it does not make arbitrary HTTP/1
  clients speak gRPC.
- **Concurrency:** `Server::concurrency_limit_per_connection` limits in-flight
  requests; `load_shed(true)` turns not-ready into
  `RESOURCE_EXHAUSTED` instead of buffering.

## Status and metadata

- `Status` carries a `Code`, message, optional opaque details bytes and a
  metadata map. Use constructors such as `Status::invalid_argument`,
  `not_found`, `permission_denied`, `unauthenticated`, `unavailable`,
  `internal` and `with_details`/`with_metadata` for richer errors.
- Do not put sensitive internal error strings or stack traces in `Status`
  messages. Log details once server-side and return a stable public message.
- Request metadata: `request.metadata()`, `metadata_mut()`,
  `into_inner()`; response metadata: `response.metadata_mut()`. Metadata values
  are ASCII or binary (`-bin` suffix) and are distinct from proxied HTTP
  headers.
- Tonic maps gRPC status trailers/trailers-only responses to `Status` on the
  client. Handle non-OK statuses explicitly; a network/transport failure and a
  non-OK gRPC status are different failure classes.

## Interceptors and tower middleware

```rust
use tonic::{Request, Status, service::interceptor::InterceptedService};
use tonic::service::Interceptor;

#[derive(Clone)]
struct Auth;

impl Interceptor for Auth {
    fn call(&mut self, request: Request<()>) -> Result<Request<()>, Status> {
        let token = request.metadata()
            .get("authorization")
            .and_then(|value| value.to_str().ok())
            .ok_or_else(|| Status::unauthenticated("missing token"))?;
        // Validate `token`; do not log it.
        let _ = token;
        Ok(request)
    }
}

let svc = InterceptedService::new(GreeterServer::new(MyGreeter), Auth);
```

- `Interceptor` is synchronous and sees only request metadata. It can add,
  remove or check metadata and reject with `Status`. It cannot inspect or
  rewrite the response.
- Any `FnMut(Request<()>) -> Result<Request<()>, Status>` is an interceptor.
- Use tower layers for cross-cutting concerns that need the response, metrics,
  retries, timeouts or tracing. Tonic's `Server::layer` accepts tower layers;
  tower-http provides gRPC-aware trace classifiers.
- `Server::trace_fn` adds a tracing span per request. Interceptors are not the
  recommended logging mechanism.

## Sharing a listener with Axum

Tonic's `router` feature (enabled by default) exposes
`tonic::service::Routes`, which is built on an Axum router:

```rust
use tonic::service::Routes;

let grpc = Routes::new(GreeterServer::new(MyGreeter));
let app: axum::Router = axum::Router::new()
    .route("/health", axum::routing::get(|| async { "ok" }))
    .merge(grpc.into_axum_router());

let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
axum::serve(listener, app).await?;
```

- `Routes::into_axum_router()` converts gRPC services into an Axum router;
  `Routes::axum_router_mut()` gives access to the underlying router.
- Enable Axum's `http2` feature when gRPC clients must negotiate HTTP/2 through
  that listener. Alternatively, serve gRPC on its own port with Tonic's
  `Server` and keep the Axum API server separate.
- `Server::add_routes(Routes)` is the Tonic-side equivalent for composing
  routed services under Tonic's server builder.

## Health checking, reflection and gRPC-Web crates

- **Health (`tonic-health = "0.14"`)** implements the standard
  `grpc.health.v1.Health` service:

  ```rust
  let (health_reporter, health_service) = tonic_health::server::health_reporter();
  health_reporter
      .set_serving::<GreeterServer<MyGreeter>>()
      .await;
  Server::builder()
      .add_service(health_service)
      .add_service(GreeterServer::new(MyGreeter))
      .serve(addr)
      .await?;
  ```

  `set_serving`/`set_not_serving` are keyed by the generated server type's
  service name. Update the reporter when the service becomes not serving or is
  shut down. `HealthReporter` is cloneable for updating from another task.
  This is the standard gRPC health service described in
  [health checking](../grpc/services.md).
- **Reflection (`tonic-reflection = "0.14"`, feature `server`)** implements the
  standard `grpc.reflection.v1` and `grpc.reflection.v1alpha` services. Have
  `tonic-prost-build` emit a descriptor set and include it:

  ```rust
  // build.rs
  tonic_prost_build::configure()
      .file_descriptor_set_path(
          std::path::PathBuf::from(std::env::var("OUT_DIR")?).join("helloworld_descriptor.bin"),
      )
      .compile_protos(&["proto/helloworld.proto"], &["proto"])?;

  // application
  const FILE_DESCRIPTOR_SET: &[u8] =
      tonic::include_file_descriptor_set!("helloworld_descriptor");

  let reflection = tonic_reflection::server::Builder::configure()
      .register_encoded_file_descriptor_set(FILE_DESCRIPTOR_SET)
      .build_v1()?;
  // Server::builder().add_service(reflection)
  ```

  `build_v1()` serves v1; `build_v1alpha()` serves the legacy v1alpha service
  used by older clients such as some `grpcurl` versions. Serving both is a
  common compatibility move. Reflection is not enabled by default and exposes
  your schema, so treat it as a deliberate deployment decision.
- **gRPC-Web (`tonic-web = "0.14"`)** translates gRPC-Web requests for a Tonic
  server without a separate proxy and adds CORS handling for gRPC-Web
  preflight requests:

  ```rust
  Server::builder()
      .accept_http1(true) // for cleartext HTTP/1 browser clients
      .layer(tonic_web::GrpcWebLayer::new())
      .add_service(GreeterServer::new(MyGreeter))
      .serve(addr)
      .await?;
  ```

  With TLS, browsers negotiate HTTP/2 through ALPN and `accept_http1` is not
  needed. Only unary and server-streaming calls are supported; client and
  bidirectional streaming and WebSocket transports are not. See the
  [gRPC-Web protocol differences](../grpc/wire-protocol.md).

## Pitfalls

- **Forgetting the Tonic 0.14 split.** Missing `tonic-prost` or using
  `tonic-build` instead of `tonic-prost-build` produces confusing generated-code
  errors and a version mismatch.
- **Calling a gRPC endpoint with plain HTTP/1.** gRPC requires HTTP/2; use a
  gRPC client or a gRPC-Web layer on the edge.
- **Unbounded message/stream sizes.** Defaults protect decode at 4 MiB, but the
  encode limit is effectively unlimited. Set both limits and stream large data.
- **Cancelled handlers may leave spawned work running.** A timeout drops the
  handler future; tasks it spawned continue unless they observe cancellation.
  Ensure cleanup and side effects are cancellation-safe.
- **Using interceptors for logging.** They only see requests and return no
  response access; use tower layers/tracing.
- **Exposing `Status` details.** gRPC error messages and metadata are visible
  to clients.
- **Blocking handlers.** All service methods run on Tokio tasks; use
  `spawn_blocking` for synchronous dependencies.
- **Assuming TLS is enabled.** TLS features are opt-in; verify `https://`
  client configuration and trust roots explicitly.
- **Expecting gRPC service-config retries.** Tonic 0.14 does not implement
  service-config retry or hedging policies. Add retries with a tower retry
  layer or application logic, bound them, and deduplicate non-idempotent
  requests. See [gRPC retries and hedging](../grpc/reliability.md).

## Related

- gRPC protocol: [core concepts](../grpc/concepts.md),
  [wire protocol](../grpc/wire-protocol.md),
  [status codes and errors](../grpc/status-and-errors.md),
  [reliability](../grpc/reliability.md),
  [health checking and reflection](../grpc/services.md),
  [authentication](../grpc/auth.md)
- Runtime and shutdown: [Tokio](tokio.md)
- Protocol engine and HTTP/2: [hyper](hyper.md)
- Middleware and channels: [tower](tower.md)
- HTTP router coexistence: [axum](axum.md)
