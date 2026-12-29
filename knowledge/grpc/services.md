# gRPC health checking and reflection services

> Last verified: 2026-12-29 · Applies to: grpc.health.v1, grpc.reflection.v1 / v1alpha · Status: verified
> Sources: [Health checking](https://grpc.io/docs/guides/health-checking/), [health.proto](https://github.com/grpc/grpc-proto/blob/master/grpc/health/v1/health.proto), [Reflection](https://grpc.io/docs/guides/reflection/), [reflection.proto](https://github.com/grpc/grpc-proto/blob/master/grpc/reflection/v1/reflection.proto)

## Health checking (`grpc.health.v1.Health`)

- Health checking is a standard gRPC service, not a private convention. The server library supplies an implementation; the application must report status changes and tell the library about shutdown.
- The service exposes `Check` (unary), `Watch` (server-streaming), and `List` (a non-atomic snapshot of all known services; may fail with `RESOURCE_EXHAUSTED` if there are too many). `Watch` immediately sends the current status and then a message on every change.
- A request names a service via `service`; the empty string `""` means the health of the whole server.
- `ServingStatus` values: `UNKNOWN` (0), `SERVING` (1), `NOT_SERVING` (2), `SERVICE_UNKNOWN` (3, only from `Watch` when the requested service is unknown). A watch for an unknown service stays open and reports the status once the service becomes known.
- Server side workflow: create the health service with the library, add it to the server, update the reporter to `SERVING`/`NOT_SERVING` as your service changes, and notify the library before shutdown so clients are informed.

### Client-side health checking

- Clients can be configured through the service config with `healthCheckConfig.serviceName` (or `""` for the whole server).
- With it enabled, the client opens a `Watch` on the health service when a connection is established. It does not send requests until the health service reports `SERVING` for that service. If the service becomes unhealthy, the client stops sending requests to it and resumes when it is healthy again.
- A failed watch is retried with exponential backoff; an `UNIMPLEMENTED` response disables health checking for that client. Some load-balancing policies (for example `pick_first`) disable health checking because it does not fit their model.
- The underlying subchannel is considered `READY` while health is `SERVING` and `TRANSIENT_FAILURE` when it is `NOT_SERVING` or the watch fails.
- Health checking is distinct from HTTP/2 keepalive: health is per service, keepalive is per connection.

## Reflection (`grpc.reflection.v1.ServerReflection`)

- Server reflection is a standard gRPC service that lets a client ask a server for its protobuf service and message definitions (file descriptors, including referenced types), so tools can encode requests and decode responses without local `.proto` files.
- The v1 service has a single bidirectional streaming RPC, `ServerReflectionInfo`; the older `v1alpha` service is still used by some tools and should be served alongside v1 if broad tool compatibility matters.
- Tools such as `grpcurl` and Postman rely on reflection. It is not enabled automatically: the server author must add the reflection service and register the generated file descriptor set.
- Reflection is a security and exposure decision. If the API is public, consider whether exposing the full schema is acceptable. Behind proxies or load balancers, route the reflection service along with the application services or the tooling will fail in confusing ways.
- In Rust, `tonic-reflection` provides the server implementation: see [tonic](../rust-web/tonic.md).

## Related

- [Core concepts](concepts.md)
- [Wire protocol](wire-protocol.md)
- [Tonic implementation](../rust-web/tonic.md)
