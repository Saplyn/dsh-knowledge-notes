# gRPC over HTTP/2 wire protocol

> Last verified: 2026-12-29 · Applies to: gRPC over HTTP/2 (PROTOCOL-HTTP2); gRPC-Web (PROTOCOL-WEB) · Status: verified
> Sources: [PROTOCOL-HTTP2](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md), [PROTOCOL-WEB](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md), [HTTP-to-gRPC status mapping](https://github.com/grpc/grpc/blob/master/doc/http-grpc-status-mapping.md), [Compression](https://grpc.io/docs/guides/compression/), [Metadata](https://grpc.io/docs/guides/metadata/)

## Transport shape

- Native gRPC requires HTTP/2. One RPC is one HTTP/2 stream; the HTTP/2 stream ID identifies the call within that connection (it is not globally unique).
- Request: `Request-Headers` in HEADERS/CONTINUATION frames, then zero or more `Length-Prefixed-Message` items in DATA frames, then END_STREAM.
- Response: either `Response-Headers`, messages, and `Trailers` (as a final HEADERS frame with END_STREAM), or a single `Trailers-Only` HEADERS block for an immediate error.
- HTTP/2 DATA frame boundaries do not align with gRPC message boundaries; implementations must not assume alignment.
- Because HEADERS metadata and DATA messages are separate, gRPC can send initial metadata before any response message and final status/trailers after the last message.

## Request headers

Required/standard fields on the wire:

- `:method POST`, `:scheme http` or `https`, `:authority` (host/authority), and `:path /<Service-Name>/<method>`.
- `<Service-Name>` normally comes from the proto package and service name (`package.Service`), and `<method>` is the RPC method name. The path is case-sensitive. Some implementations allow overriding it, but that is discouraged and can break service config and routing.
- `te: trailers` is required by the spec as a proxy-compatibility signal (a proxy that does not understand it can fail fast).
- `content-type: application/grpc`, optionally with `+proto`, `+json`, or a custom suffix. A server should return HTTP 415 if the content type does not start with `application/grpc`.
- `grpc-timeout`: an optional positive integer (at most 8 digits) plus a unit: `H` hour, `M` minute, `S` second, `m` millisecond, `u` microsecond, or `n` nanosecond. Omitted means an infinite timeout (clients may impose a deployment default).
- `grpc-encoding`: the message compression algorithm for this direction (`identity`, `gzip`, `deflate`, `snappy`, or custom). `grpc-accept-encoding` lists accepted algorithms for the opposite direction.
- `user-agent`: recommended structured format such as `grpc-java/1.2.3`.
- Application metadata may follow; header names starting with `grpc-` are reserved unless defined by the spec.

Reserved headers (`:`-prefixed) come first in HTTP/2; implementations should send timeout immediately after them and call-definition headers before custom metadata.

## Message framing

- Every message, including each message in a stream, is encoded as: 1-byte compressed flag (`0` or `1`), 4-byte big-endian unsigned message length, then the message bytes.
- A compressed flag of `1` means the payload uses the algorithm named by the direction's `grpc-encoding` header. If that header is absent, the compressed flag must be `0`.
- Compression is per message. Contexts are not maintained across message boundaries; each message is compressed independently.
- For unary RPCs there is exactly one request message and one response message. Streaming RPCs repeat the framing for each message; request end-of-stream is END_STREAM on the last DATA frame (send an empty DATA frame with END_STREAM if no more data remains).

## Response and trailers

- Response headers contain `:status 200`, `content-type`, optional `grpc-encoding` and `grpc-accept-encoding`, and custom metadata.
- Trailers contain `grpc-status` (ASCII decimal integer, 0-16), optional `grpc-message` (percent-encoded UTF-8), optional `grpc-status-details-bin` (base64 of a `google.rpc.Status` protobuf), and custom metadata.
- A `Trailers-Only` response carries `:status`, `content-type`, and the trailers in one HEADERS block, used for immediate errors.
- `grpc-status` must be present even when the status is `OK` (0). `grpc-message` is percent-encoded; decoders should be lenient and must not fail the call on malformed percent escapes.
- `grpc-status-details-bin` is allowed only with a non-OK status and its embedded code must not contradict `grpc-status`. Clients must verify that consistency.
- Successful gRPC responses use HTTP status 200 even when the RPC status is an error. Intermediaries and broken deployments may send non-200 HTTP status without `grpc-status`. When `grpc-status` is present it must be used; when it is absent, clients map the HTTP status: 400 -> `INTERNAL`, 401 -> `UNAUTHENTICATED`, 403 -> `PERMISSION_DENIED`, 404 -> `UNIMPLEMENTED`, 429/502/503/504 -> `UNAVAILABLE`, and all other codes (including 200) -> `UNKNOWN`. Servers must not use this table in reverse to choose an HTTP status.

## Metadata on the wire

- Custom metadata keys use lowercase ASCII letters, digits, `-`, `_`, and `.`. Values are printable ASCII unless the key ends in `-bin`.
- Binary values are base64 encoded (RFC 4648); implementations must accept padded and unpadded input and should send unpadded. Duplicate header names may be comma-joined; split `-bin` values on commas before decoding.
- Order of distinct custom metadata headers is not guaranteed; repeated values for the same name are semantically grouped.
- ASCII values should not have leading/trailing whitespace. Servers may limit request headers (suggested default 8 KiB), and clients may limit response headers and trailers (suggested 8 KiB each). Size calculations follow HTTP/2 `SETTINGS_MAX_HEADER_LIST_SIZE`: sum of uncompressed name and value lengths plus 32 per field, with binary values measured after base64 encoding.
- Metadata is normal HTTP/2 headers and can be seen by proxies; never treat it as a secure internal side channel.

## Compression behavior

- Compression is negotiated per message direction and may be asymmetric: a request can be compressed while the response is not, or use a different algorithm.
- If a server receives a request encoded with an algorithm it does not support, it returns `UNIMPLEMENTED` and advertises acceptable algorithms in the response's `grpc-accept-encoding` header.
- A peer should not compress with an algorithm the other side did not advertise; if it does, the receiver may treat it as unsupported. Servers should send messages uncompressed when the client has not advertised a supported algorithm.
- Per-message compression must be reset between messages. When compression is disabled for a message, send it uncompressed (important for attacks such as BEAST/CRIME in some contexts).
- Common algorithms are `identity`, `gzip`, `deflate`, and `snappy`, plus custom codecs by agreement.

## Transport-level failures

- `RST_STREAM` means immediate full closure of that stream; propagate an error to the application. Mapping of HTTP/2 error codes to gRPC codes:
  - `REFUSED_STREAM` -> `UNAVAILABLE` (no processing occurred; safe to retry, possibly elsewhere).
  - `CANCEL` sent by client -> call cancellation; sent by server -> `CANCELLED`.
  - `ENHANCE_YOUR_CALM` -> `RESOURCE_EXHAUSTED`; `INADEQUATE_SECURITY` -> `PERMISSION_DENIED`.
  - `STREAM_CLOSED` has no mapping (no open stream to notify; log it).
  - `NO_ERROR`, `PROTOCOL_ERROR`, `INTERNAL_ERROR`, `FLOW_CONTROL_ERROR`, `SETTINGS_TIMEOUT`, `FRAME_SIZE_ERROR`, `COMPRESSION_ERROR`, and `CONNECT_ERROR` map to `INTERNAL`.
- `GOAWAY` carries the last stream ID the server accepted. Streams started after that ID are considered `UNAVAILABLE` and may be retried elsewhere; already accepted streams may continue.
- `PING` frames are used for keepalive. If a server-initiated PING is not answered in time, the server closes outstanding calls with `CANCELLED`; if a client's PING fails, its calls close with `UNAVAILABLE`.
- On connection failure, client calls fail with `UNAVAILABLE`; server-side open calls fail with `CANCELLED`.
- HTTP/2 with TLS requires TLS 1.2 or higher and imposes cipher and SNI constraints; `http://` (cleartext h2c) is possible but belongs only on trusted networks.

## gRPC-Web differences

- gRPC-Web is a separate protocol for browser clients: content types `application/grpc-web` (or `+proto`/`+json`; default `+proto`) and `application/grpc-web-text` (base64-encoded text streams). It does not require HTTP/2 and works over any HTTP version.
- It has no HTTP/2 stream IDs, `GOAWAY`, or HTTP/2 `PING` keepalive. Responses end at body EOF.
- gRPC status and trailers are encoded in the response body as a final length-prefixed message whose first byte has the most significant bit set to 1; an uncompressed trailers frame starts with `0x80`. Trailer names in that block are lowercase. HTTP/2-style trailing headers are not available.
- A gRPC-Web proxy or server-side adapter translates between gRPC-Web and native gRPC. Common browser gRPC-Web clients support unary and server-streaming calls only; client and bidirectional streaming are not supported by these implementations, and the spec lists bidirectional streaming as pending.
- Clients send `X-User-Agent` instead of `User-Agent`. For text streams, the response may be base64-encoded in chunks with padding at chunk boundaries; do not set `Content-Transfer-Encoding: base64`.
- Tonic provides this translation with the `tonic-web` crate (see [tonic](../rust-web/tonic.md)).

## Related

- [Core concepts](concepts.md)
- [Tonic implementation](../rust-web/tonic.md)
- [hyper HTTP/2 engine](../rust-web/hyper.md)
