# gRPC status codes and error model

> Last verified: 2026-12-29 · Applies to: gRPC status model (language-neutral) · Status: verified
> Sources: [Status codes](https://grpc.io/docs/guides/status-codes/), [Error handling](https://grpc.io/docs/guides/error/), [PROTOCOL-HTTP2](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)

## Standard error model

- Every RPC ends with a status: an integer code (0-16) and an optional message string. The server application or the gRPC library picks the status; applications should only use the defined codes.
- `OK` (0) is success. Any other code is an error, even though the HTTP status of the response is normally 200.
- Some codes are never produced automatically by the library and normally come from user code: `INVALID_ARGUMENT`, `NOT_FOUND`, `ALREADY_EXISTS`, `FAILED_PRECONDITION`, `ABORTED`, `OUT_OF_RANGE`, `DATA_LOSS`. Other calls can come from either the library or the application.

## Code reference

| Code | Id | Meaning |
|---|---|---|
| OK | 0 | Not an error; returned on success. |
| CANCELLED | 1 | Operation cancelled, usually by the caller. |
| UNKNOWN | 2 | Unknown error; the application could not provide more specific information. |
| INVALID_ARGUMENT | 3 | Client supplied an invalid argument; problematic regardless of system state (for example a malformed field name). |
| DEADLINE_EXCEEDED | 4 | Deadline expired before completion. For state-changing operations this may be returned even if the operation later completed successfully. |
| NOT_FOUND | 5 | Requested entity was not found. May also be used to hide an entire class of resources from callers. |
| ALREADY_EXISTS | 6 | The entity the client tried to create already exists. |
| PERMISSION_DENIED | 7 | Caller lacks permission. Do not use for caller-identity failures (use `UNAUTHENTICATED`) or resource exhaustion (`RESOURCE_EXHAUSTED`). Does not imply the request is valid or the entity exists. |
| RESOURCE_EXHAUSTED | 8 | A resource, quota, or capacity is exhausted. |
| FAILED_PRECONDITION | 9 | System state does not allow the operation; client must fix state before retrying. |
| ABORTED | 10 | Operation aborted, typically due to a concurrency conflict (sequencer check, transaction abort). Client should retry at a higher level. |
| OUT_OF_RANGE | 11 | Operation attempted past the valid range (for example seeking past EOF). |
| UNIMPLEMENTED | 12 | Operation is not implemented or not supported/enabled. |
| INTERNAL | 13 | Internal invariant broken; serious internal error. |
| UNAVAILABLE | 14 | Service is currently unavailable; usually transient and retryable with backoff (not always safe for non-idempotent calls). |
| DATA_LOSS | 15 | Unrecoverable data loss or corruption. |
| UNAUTHENTICATED | 16 | Request lacks valid authentication credentials. |

## Choosing between overlapping codes

- `UNAVAILABLE` when the client can retry just the failing call; `ABORTED` when the client should retry at a higher level (for example restart a read-modify-write); `FAILED_PRECONDITION` when the client should not retry until the system state is explicitly fixed.
- `NOT_FOUND` may intentionally hide whether an entity exists (for example feature rollout or allowlists); `PERMISSION_DENIED` for user-specific access denial.
- `INVALID_ARGUMENT` for arguments invalid regardless of state; `FAILED_PRECONDITION` for otherwise valid arguments rejected by current state; `OUT_OF_RANGE` for a value outside the valid range.
- `UNAUTHENTICATED` when the caller cannot be identified or credentials are missing/invalid; `PERMISSION_DENIED` when the caller is authenticated but lacks access.

## Library-generated failures

Typical mapping produced by gRPC runtimes:

| Situation | Status |
|---|---|
| Client application cancels RPC | `CANCELLED` |
| Deadline expires before a status arrives | `DEADLINE_EXCEEDED` |
| Method not found on server | `UNIMPLEMENTED` |
| Server shutting down | `UNAVAILABLE` |
| Handler throws an exception / does not terminate with a status | `UNKNOWN` |
| No data sent before deadline | `DEADLINE_EXCEEDED` |
| Connection breaks after some data was sent | `UNAVAILABLE` |
| Compression algorithm used by client is unsupported by server | `UNIMPLEMENTED` |
| Decompression failure with a supported algorithm | `INTERNAL` |
| Flow-control resource limits reached | `RESOURCE_EXHAUSTED` |
| Flow-control protocol violation | `INTERNAL` |
| Response status cannot be parsed | `UNKNOWN` |
| Credentials failed to produce metadata, or invalid authority | `UNAUTHENTICATED` |
| Request or response protobuf parse error | `INTERNAL` |

- A transport failure (connection broken, timeout, HTTP/2 reset) and a non-OK application status are different failure classes; clients should handle them separately. The on-wire mapping from HTTP/2 resets to gRPC codes is in [wire protocol](wire-protocol.md).
- Do not expose internal details (stack traces, secrets, internal identifiers) in `grpc-message`. Log the detail server-side and return a stable public message.

## Richer error model

- The standard model is intentionally minimal and independent of the payload format. With protobuf, gRPC supports a richer model based on `google.rpc.Status`: a code, a message, and a list of `details` as `google.protobuf.Any` messages. Common detail types live in `google/rpc/error_details.proto` (for example invalid-parameter details, quota violations, retry info, error info, debugging info).
- On the wire, the serialized `google.rpc.Status` is carried in the `grpc-status-details-bin` trailing metadata. `grpc-status` is still set; the embedded code must not contradict it.
- Support varies by language and library, and the standard error model remains the portable baseline. Some implementations do not support the details field at all. Proxies, loggers, and HTTP intermediaries generally do not see trailer details.
- Adding large details to trailers increases header size (the header limit applies), can hurt HTTP/2 header compression, and may cause the original error to be lost if the trailer is too large. Keep error details small.
- Clients that cannot parse the details should fall back to the `grpc-status` code and the `grpc-message` text.

## Related

- [Core concepts](concepts.md)
- [Wire protocol](wire-protocol.md)
- [Tonic status and metadata](../rust-web/tonic.md)
