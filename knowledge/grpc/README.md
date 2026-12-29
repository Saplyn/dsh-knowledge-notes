# Grpc

## Topic index

| Topic | Use it for |
|---|---|
| [concepts.md](concepts.md) | gRPC model, service definition, four RPC shapes, call lifecycle, deadlines, cancellation, metadata, channels |
| [wire-protocol.md](wire-protocol.md) | gRPC HTTP/2 framing: request/response headers, message framing, status trailers, metadata encoding, compression, transport error mapping, gRPC-Web delta |
| [status-and-errors.md](status-and-errors.md) | gRPC status codes 0-16, choosing between codes, library-generated error mappings, richer google.rpc.Status error details |
| [services.md](services.md) | Standard gRPC health checking service (Check/Watch/List, serving statuses, client health configuration) and server reflection (v1/v1alpha, tools, exposure) |
| [reliability.md](reliability.md) | gRPC service-config retry policies, transparent retries, retry throttling, request hedging, deadline interaction, HTTP/2 PING keepalive defaults |
| [auth.md](auth.md) | gRPC authentication model: transport security with TLS/mTLS/ALTS, per-call credentials and OAuth bearer metadata, custom credential plugins/interceptors, authorization status codes |
