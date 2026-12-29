# Rust Web

## Topic index

| Topic | Use it for |
|---|---|
| [bytes.md](bytes.md) | bytes 1.x: Bytes/BytesMut sharing and mutation, zero-copy slicing, Buf/BufMut, HTTP body usage and retention pitfalls |
| [tracing.md](tracing.md) | tracing 0.1: spans, events, subscribers, EnvFilter, structured fields, async instrumentation and HTTP/gRPC integration |
| [tokio.md](tokio.md) | Tokio 1.55: runtime flavors and features, blocking work, tasks/JoinSet, select and cancellation safety, channels, timers, networking, testing and graceful shutdown |
| [mio.md](mio.md) | mio 1.2: Poll/Registry/Events/Token/Interest, readiness semantics, spurious events and draining, OS selector mapping, relation to Tokio |
| [tower.md](tower.md) | tower 0.5: Service poll_ready/call, Layer, ServiceBuilder order, middleware catalog, Axum error/backpressure rules, cloning hazard |
| [axum.md](axum.md) | Axum 0.8.9: routing and path syntax, extractors and body limits, state, tower middleware ordering, error model, graceful serving and testing |
| [hyper.md](hyper.md) | hyper 1.13: low-level HTTP/1 and HTTP/2 servers/clients, hyper-util and TokioIo adapters, streaming bodies, cancel safety, feature flags |
| [tonic.md](tonic.md) | tonic 0.14 gRPC: tonic-prost/tonic-prost-build setup, unary and streaming services/clients, status/metadata, interceptors, TLS/limits/timeouts, Axum coexistence, health/reflection/gRPC-Web crates, protocol mapping |
| [stack-overview.md](stack-overview.md) | Stack map: layers, request path, verified versions, version seams and cross-cutting rules for Axum and the Tokio ecosystem |
