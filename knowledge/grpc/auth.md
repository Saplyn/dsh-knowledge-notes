# gRPC authentication and transport security

> Last verified: 2026-12-29 · Applies to: gRPC auth model (language-neutral) · Status: verified
> Sources: [Authentication](https://grpc.io/docs/guides/auth/), [PROTOCOL-HTTP2](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md), [Metadata](https://grpc.io/docs/guides/metadata/), [tonic docs](https://docs.rs/tonic/0.14.11/tonic/)

## Two layers

- **Transport security** protects the channel: TLS (with optional mutual client certificates) or ALTS on Google Cloud (Compute Engine / GKE). It authenticates the server and encrypts all exchanged data.
- **Call credentials** authenticate the caller per call, usually by attaching a token or other proof as request metadata. They are separate from channel credentials and are typically composed with TLS.
- gRPC APIs expose credentials objects: channel credentials attach to a channel, call credentials attach to a call, and composite credentials combine both (for example TLS plus an OAuth token). The exact API is language-specific.

## Transport security

- TLS is the standard option: the server presents a certificate, and clients may present client certificates for mutual TLS. HTTP/2 with TLS requires TLS 1.2 or higher with specific cipher and SNI requirements; implementations handle the negotiation.
- ALTS is available for workloads running on Google Cloud (Compute Engine, GKE) and replaces TLS in that environment.
- Cleartext HTTP/2 (`http://`) is possible and useful on trusted local networks, but call credentials should not be sent over an unencrypted channel; many language implementations refuse to attach them without TLS. TLS can be terminated at a proxy or load balancer, in which case the application must only trust that proxy path.
- In Tonic, TLS is opt-in through features (`tls-ring` or `tls-aws-lc`, plus root-store features) and configured on `Server`/`Endpoint`; see [tonic](../rust-web/tonic.md).

## Call credentials and token-based auth

- Common workflow: the client obtains an OAuth 2.0 token (for example for Google APIs), creates call credentials from it, and the library sends the token in request metadata, normally the HTTP `authorization` header. The server verifies the token, usually in a server interceptor or middleware.
- Google default credentials can source tokens from a service-account key file or the compute environment. Only send credentials acquired for Google to Google services; a Google-issued token sent to a third party can be stolen and used against Google.
- Custom mechanisms are implemented with a credentials plugin that produces metadata, or with interceptors. Credentials metadata is bounded by normal header size limits, so keep tokens compact and refresh them out of band.
- Call credentials travel with the RPC and are visible to the server (and possibly to TLS-terminating intermediaries). Never log authorization metadata or return it in responses.

## Authorization and best practices

- Authentication answers who the caller is; authorization (which methods and resources the caller may use) is application-level. Distinguish `UNAUTHENTICATED` (missing or invalid identity) from `PERMISSION_DENIED` (valid identity, insufficient permission); see [status codes](status-and-errors.md).
- Do not trust identity headers such as `x-user-id` from arbitrary clients. If a proxy authenticates requests and forwards identity metadata, accept it only from the trusted proxy and strip client-supplied copies at the edge.
- Interceptors are the usual place to enforce auth consistently across methods; they see request metadata but not response data, so use a middleware layer when authorization needs response handling.
- Keep sensitive values out of `grpc-message` and logs; server-side log the details once and return a stable public error to the client.

## Related

- [Core concepts](concepts.md)
- [Wire protocol](wire-protocol.md)
- [Metadata and header limits](wire-protocol.md)
- [Tonic implementation](../rust-web/tonic.md)
