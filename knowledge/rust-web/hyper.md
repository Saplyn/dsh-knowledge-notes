# hyper: HTTP/1 and HTTP/2 engine

> Last verified: 2026-12-21 · Applies to: hyper 1.13.1, hyper-util 0.1.22, http-body-util 0.1.5 · Status: verified
> Sources: [hyper docs](https://docs.rs/hyper/1.13.1/hyper/), [server guide](https://hyper.rs/guides/1/server/hello-world/), [client guide](https://hyper.rs/guides/1/client/basic/), [middleware guide](https://hyper.rs/guides/1/server/middleware/), [streaming body docs](https://docs.rs/hyper/1.13.1/hyper/body/index.html)

hyper is a correct, high-performance HTTP/1 and HTTP/2 implementation and a
low-level building block, not a web framework. It provides client and server
connection state machines, parsing, framing and streaming bodies. It does not
provide routing, extractors, TLS termination, DNS, a connection pool or a
high-level client; those live in Axum/Tonic, `hyper-util` or `reqwest`.

## Feature and dependency setup

- hyper 1.x features: `http1`, `http2`, `client`, `server` and `full` (all
  public APIs). No feature is enabled by default.
- hyper talks to a runtime through its `rt` traits. The standard Tokio bridge is
  `hyper_util::rt::TokioIo`; without an adapter, Tokio sockets do not implement
  hyper's I/O traits.
- `http-body-util` supplies `Full`, `Empty`, `BodyExt` and bounded body helpers.
- `hyper-util` supplies Tokio executors, connection adapters, the legacy
  client/pool (`client-legacy`) and tower-to-hyper service adapters.

```toml
hyper = { version = "1", features = ["http1", "http2", "server", "client"] }
hyper-util = { version = "0.1", features = ["tokio", "service"] }
http-body-util = "0.1"
tokio = { version = "1", features = ["full"] }
```

For `hyper-util`'s legacy HTTP client or automatic protocol detection, use the
corresponding `client-legacy`/`server-auto` features. Check feature names
against the installed hyper-util version rather than enabling everything.

## Server

```rust
use std::{convert::Infallible, net::SocketAddr};
use http_body_util::Full;
use hyper::{
    body::{Bytes, Incoming},
    server::conn::http1,
    service::service_fn,
    Request, Response,
};
use hyper_util::rt::TokioIo;
use tokio::net::TcpListener;

async fn hello(_: Request<Incoming>) -> Result<Response<Full<Bytes>>, Infallible> {
    Ok(Response::new(Full::new(Bytes::from("Hello, World!"))))
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    let addr = SocketAddr::from(([127, 0, 0, 1], 3000));
    let listener = TcpListener::bind(addr).await?;

    loop {
        let (stream, _) = listener.accept().await?;
        let io = TokioIo::new(stream);

        tokio::spawn(async move {
            if let Err(err) = http1::Builder::new()
                .serve_connection(io, service_fn(hello))
                .await
            {
                eprintln!("connection error: {err}");
            }
        });
    }
}
```

- `serve_connection` returns a future representing the whole connection; it
  must be polled (usually by spawning it).
- The service is a `hyper::service::Service`, not necessarily a tower service.
  `service_fn` adapts an async function. Use
  `hyper_util::service::TowerToHyperService` to wrap a tower service, or
  implement hyper's `Service` directly.
- HTTP/2 server builders take an executor:
  `http2::Builder::new(TokioExecutor::new()).serve_connection(io, service)`.
  The builder configures HTTP/2-specific limits and keepalive.
- `hyper_util::server::conn::auto` detects HTTP/1 versus HTTP/2 on the same
  listener. Axum builds its server on hyper; use it unless you need custom
  protocol control.
- Server connections should be graceful-shutdown aware. `hyper-util` has
  graceful server helpers (`server-graceful`), and both Axum and Tonic expose
  higher-level shutdown hooks.

## Client

The low-level client is also connection-oriented:

```rust
use http_body_util::{BodyExt, Empty};
use hyper::{body::Bytes, Request};
use hyper_util::rt::TokioIo;
use tokio::net::TcpStream;

let url = "http://127.0.0.1:3000/".parse::<hyper::Uri>()?;
let host = url.host().expect("uri has no host");
let port = url.port_u16().unwrap_or(80);
let io = TokioIo::new(TcpStream::connect((host, port)).await?);

let (mut sender, conn) = hyper::client::conn::http1::handshake(io).await?;
tokio::spawn(async move {
    if let Err(err) = conn.await {
        eprintln!("connection error: {err}");
    }
});

let authority = url.authority().unwrap().clone();
let req = Request::builder()
    .uri(url)
    .header(hyper::header::HOST, authority.as_str())
    .body(Empty::<Bytes>::new())?;

let res = sender.send_request(req).await?;
let mut body = res.into_body();
while let Some(frame) = body.frame().await {
    let frame = frame?;
    if let Some(data) = frame.data_ref() {
        // Consume chunk of the streaming body.
        let _ = data;
    }
}
```

- The connection future must be polled separately from the `SendRequest`.
- The HTTP/1 low-level sender does not add the `Host` header for you in this
  form; build a valid request. HTTP/2 uses the request URI/authority.
- Pooling, DNS, redirects, proxies and TLS are layered on top: use
  `hyper-util`'s client or, for most applications, `reqwest`.
- A body only advances when polled. Process each frame before pulling the next
  to preserve backpressure. Collecting an unbounded body into memory is an
  availability bug; use a size limit or stream it.

## Streaming bodies and frames

Request and response bodies are streams of `Frame`s, not whole buffers. A
frame can contain data or trailers. `hyper::body::Incoming` is the receive
body returned by hyper; `Full`, `Empty`, `Limited` and other implementations
come from `http-body-util`.

- Use `Body::poll_frame` or `BodyExt::frame` for streaming.
- Use `BodyExt::collect()` only for small, bounded bodies.
- `hyper::body::Bytes` is the same cheaply shared buffer type as the `bytes`
  crate; frames hand out `Bytes` chunks.
- Implement `http_body::Body` to provide custom streaming responses, for
  example from a file or channel.

## Cancellation and errors

hyper 1.13 documents its futures as cancel safe: dropping a future before
completion is the supported cancellation mechanism, but the wire behavior
differs by protocol.

- **HTTP/1:** There is no in-protocol way to abort one request without
  affecting its connection. Dropping an in-flight request future closes the
  underlying TCP connection. Subsequent calls on the same `SendRequest` return a
  canceled error and the connection cannot be reused.
- **HTTP/2:** Dropping the request future resets the individual stream with
  `RST_STREAM` (`CANCEL`), notifies the peer and leaves the shared connection
  usable for other requests.
- A service error reaching hyper terminates the connection without a response.
  Axum avoids this by requiring infallible services and converting errors to
  responses; raw hyper services must do the same themselves.
- Do not use default-option behavior as a stable contract: hyper reserves the
  right to change defaults for protection. Set limits explicitly where they
  matter.

## What hyper is not

- Not a router: use Axum, or build a service that does routing.
- Not a gRPC implementation: Tonic adds HTTP/2 framing, codecs, status mapping
  and service generation.
- Not a pool or TLS stack: use hyper-util, reqwest, rustls or a reverse proxy.
- Not runtime-agnostic without glue: Tokio is the common runtime and
  `TokioIo` is the usual bridge.

## Pitfalls

- **Forgetting to poll the connection future.** The sender produces requests,
  but no HTTP state advances until the connection task runs.
- **Not reading the response body.** Dropping a response early can close an
  HTTP/1 connection or reset an HTTP/2 stream.
- **Assuming tower services work directly.** hyper 1 uses its own `Service`;
  wrap with `TowerToHyperService`.
- **Using `full` in libraries.** It pulls unnecessary features; enable only
  `http1`/`http2` and `client`/`server` as needed.
- **Ignoring cancellation semantics.** A dropped HTTP/1 request kills its
  connection; do not build a reuse assumption on it.
- **Unlimited body reads.** Enforce limits before buffering or forward streams.

## Related

- Runtime and timers: [Tokio](tokio.md)
- Service composition and adapters: [tower](tower.md)
- Buffers: [bytes](bytes.md)
