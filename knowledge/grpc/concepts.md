# gRPC core concepts and RPC lifecycle

> Last verified: 2026-12-29 · Applies to: gRPC protocol model (language-neutral) · Status: verified
> Sources: [Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/), [Deadlines](https://grpc.io/docs/guides/deadlines/), [Cancellation](https://grpc.io/docs/guides/cancellation/), [Metadata](https://grpc.io/docs/guides/metadata/), [PROTOCOL-HTTP2](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)

## Model

- gRPC is a language-neutral RPC framework carried over HTTP/2. Services and messages are normally defined in Protocol Buffers (`.proto`); `protoc` plugins generate client stubs and server interfaces. Other IDLs and message formats are possible, but `application/grpc+proto` is the default mapping.
- A service declares methods; each method has one request type and one response type, with `stream` marking a streaming side. Code generation produces a typed stub (client) and a service trait/skeleton (server).
- A channel is a long-lived logical connection to a host:port. Stubs/client objects are created from a channel. A channel multiplexes concurrent RPCs over HTTP/2 connections; reuse channels rather than creating one per call.
- Language APIs come in synchronous and asynchronous flavors; the protocol itself is asynchronous at the wire level.

## RPC shapes

| Shape | Proto form | Behavior |
|---|---|---|
| Unary | `rpc M(Req) returns (Resp);` | One request message, one response message. |
| Server streaming | `rpc M(Req) returns (stream Resp);` | Client sends one request; server streams zero or more responses, then status. |
| Client streaming | `rpc M(stream Req) returns (Resp);` | Client streams messages, then closes; server returns one response (usually after reading them all, but it may answer early). |
| Bidirectional streaming | `rpc M(stream Req) returns (stream Resp);` | Both sides stream independently; read/write order is application-defined. |

- gRPC guarantees message ordering within an individual RPC. It gives no ordering guarantee across separate RPCs.
- In bidirectional streaming the two directions are independent: the server can wait for all requests, answer per request, or interleave writes in any order.
- Server- and client-streaming shapes share the same HTTP/2 framing; only the number and direction of messages differ (see [wire protocol](wire-protocol.md)).

## Call lifecycle

- The client invocation carries the method name, request metadata, and optional deadline.
- The server may send initial metadata before or after reading the request; it then executes the handler and returns a response, a final status (code plus optional message), and optional trailing metadata.
- A server may finish before the client has sent all requests, for example an immediate error.
- Both sides make independent, local decisions about success. The server can complete successfully while the client sees an error (for example its deadline expired while waiting).
- Cancelling an RPC terminates it immediately. Changes already made are not rolled back; the library cannot forcibly stop application code, so handlers must cooperate.

## Deadlines and cancellation

- A deadline is an absolute point in time; a timeout is a duration that the client converts to a deadline. By default gRPC sets no deadline (language APIs may add one); set realistic deadlines explicitly.
- When the deadline expires the client fails with `DEADLINE_EXCEEDED`. The server also treats the call as expired and cancels it (`CANCELLED` in the server), but the handler must notice and stop any work it spawned.
- Deadline propagation across a call chain should forward the remaining time, not the absolute timestamp, so clock skew between hosts does not matter. Some implementations propagate automatically; others require opt-in.
- A client may cancel when the result is no longer needed; I/O errors and deadline expiry also cancel. Cancellation should propagate to upstream RPCs started for the request.
- Long-running handlers should periodically check cancellation and stop work they initiated. Server-side work continues after a cancel unless the application stops it.

## Metadata

- Metadata is a key/value side channel attached to an RPC, used for authentication, tracing, and custom application headers.
- Keys are ASCII, case-insensitive, and may contain letters, digits, `-`, `_`, and `.`. Keys starting with `grpc-` are reserved for gRPC. Binary values are distinguished by keys ending in `-bin`.
- Headers are sent by the client before the request and by the server before the response. Trailers are sent only by the server when it closes the RPC.
- Metadata is implemented with HTTP/2 headers; languages expose it through call contexts, metadata objects, or interceptors. Server request-header size is commonly limited (8 KiB is the suggested default), so keep metadata small and never put secrets in logs.
- Metadata is visible to the peer and to intermediaries; do not use it as a trusted internal-only channel.

## Channels and transport

- A channel connects to a target (host:port plus resolver/TLS configuration) and owns HTTP/2 connection management, including reconnect, load balancing, and state such as idle/connecting/ready.
- Channel-level options control compression, keepalive, message limits, TLS, and load balancing; call-level options control per-call metadata and deadline.
- Implementations may multiplex many concurrent RPCs on one HTTP/2 connection; HTTP/2 stream IDs identify calls within that connection only.

## Related

- [Wire protocol](wire-protocol.md)
- [Status codes and error model](status-and-errors.md)
- [Retries, hedging and keepalive](reliability.md)
- [Health checking and reflection](services.md)
- [Authentication](auth.md)
- [Tonic implementation](../rust-web/tonic.md)
