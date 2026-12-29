# gRPC retries, hedging and connection keepalive

> Last verified: 2026-12-29 · Applies to: gRPC retry, hedging, service config and keepalive guides · Status: verified
> Sources: [Retry](https://grpc.io/docs/guides/retry/), [Request hedging](https://grpc.io/docs/guides/request-hedging/), [Service config](https://grpc.io/docs/guides/service-config/), [Keepalive](https://grpc.io/docs/guides/keepalive/), [Deadlines](https://grpc.io/docs/guides/deadlines/)

## Where policy lives

- Retry, hedging, timeout, load-balancing, health-check and wait-for-ready behavior are configured through the gRPC service config. It applies to a target (for example a hostname), can be supplied by name resolution (xDS or DNS TXT records) or set programmatically, and is expressed as JSON.
- Call settings can be limited to a service or an individual method; retry throttling applies across all services and methods for a server.
- A minimal per-method retry policy:

```json
{
  "methodConfig": [{
    "name": [{"service": "foo.Bar", "method": "Baz"}],
    "retryPolicy": {
      "maxAttempts": 4,
      "initialBackoff": "0.1s",
      "maxBackoff": "1s",
      "backoffMultiplier": 2,
      "retryableStatusCodes": ["UNAVAILABLE"]
    }
  }]
}
```

## Retries

- Retries are enabled by default, but there is no default retry policy. Without a configured policy, gRPC can still perform transparent retries only where it is certain the server application never processed the call.
- Transparent retry: unlimited when the RPC never left the client; a single retry when the RPC reached the server library but was never seen by the application handler. This adds network load and can happen even without a policy; disabling retries on the channel disables both transparent retries and configured policies.
- Configured retry: when an attempt ends with a status listed in `retryableStatusCodes` and the attempt budget is not exhausted, the client starts a new attempt after an exponential backoff delay. Backoff delay gets jitter of plus or minus 20% (100 ms initial becomes a random 80-120 ms).
- Commit point: once response headers are received the RPC is committed; no further retries occur. A retry replaces the failed call and replays the call's buffered messages.
- Server pushback: response metadata `grpc-retry-pushback-ms` (an ASCII signed 32-bit integer) tells the client to wait that many milliseconds before retrying. A negative or unparseable value means do not retry.
- gRPC calls are not assumed to be idempotent. Retry only operations that are safe to repeat or carry an idempotency key and server-side deduplication; retrying non-idempotent mutations can duplicate side effects. Do not list permanent application errors (for example `INVALID_ARGUMENT`) as retryable.
- Throttling: configurable per server as `retryThrottling` with `maxTokens` and `tokenRatio`. The client keeps a token count initialized to `maxTokens`; each failed RPC decrements it by 1, each successful RPC adds `tokenRatio`. When the count falls below half of `maxTokens`, retries are paused until it recovers.
- Supporting implementations expose retry metrics under OpenTelemetry names such as `grpc.client.attempt.started`, `grpc.client.attempt.duration`, `grpc.client.call.duration`, and server-side `grpc.server.call.*` counters.

## Hedging

- Hedging sends additional copies of the same request to different backends to reduce tail latency; the first successful response wins and remaining attempts are cancelled.
- Configured per method with `hedgingPolicy`: `maxAttempts` (mandatory; values above 5 are treated as 5), optional `hedgingDelay`, and optional `nonFatalStatusCodes`.
- The first request is sent immediately. After `hedgingDelay` with no successful response, another is sent, repeating up to `maxAttempts`; an omitted `hedgingDelay` means all attempts are sent immediately. The call deadline bounds the whole chain of hedged attempts.
- If an attempt fails with a status in `nonFatalStatusCodes`, the next hedged request is sent immediately (skipping the delay). If an attempt fails with any other status, all outstanding attempts are cancelled and that error is returned. If all attempts fail, no extra retries happen.
- `grpc-retry-pushback-ms` server pushback also applies: non-retry or a requested delay affects further hedged requests.
- Hedging shares the `retryThrottling` token mechanism. The first request is always sent; additional hedged requests are sent only while the token count is above half of `maxTokens`. Only non-fatal failures or pushback count against the throttle, so malformed requests do not drain the budget. If throttled and no other attempt is in flight, the failure is returned.
- Because hedging multiplies server load, enable it only for idempotent or deduplicated operations and measure the load impact.

## Deadlines and cancellation

- A deadline applies to the entire call, including all retry or hedge attempts; when it expires the call fails regardless of in-flight attempts.
- Retry and hedging never override cancellation: when the client cancels or the deadline expires, outstanding attempts are cancelled and the server should stop its work (see [concepts](concepts.md)).
- Propagate the remaining deadline to downstream services rather than forwarding an absolute timestamp.

## Keepalive

- gRPC keepalive uses HTTP/2 `PING` frames to keep a connection alive and detect a dead peer when no data flows. It is a connection concern, separate from service-level [health checking](services.md).
- Key defaults (per implementation unless noted): client keepalive time `INT_MAX` (disabled), server keepalive time 2 hours; PING timeout 20 seconds for both; client keepalive without outstanding calls false; server permit-keepalive-without-calls false; server minimum permitted time between client pings without data 5 minutes; maximum connection idle/age and their grace periods unlimited.
- Keepalive matters mostly for long-lived connections and streaming RPCs; if it closes the connection, in-flight calls fail and unsent stream data is lost.
- Server operators may enforce minimum ping intervals and answer too-frequent pings with `GOAWAY` debug data `too_many_pings`. Client authors should coordinate settings with service owners, avoid enabling keepalive without calls, and avoid client keepalive intervals much below one minute to prevent self-inflicted load.
- Some implementations enable `TCP_USER_TIMEOUT` with the same value as keepalive timeout when keepalive is enabled. Keepalive PINGs also traverse TCP load balancers, which can reveal dead connections that TCP-only detection misses.

## Related

- [Core concepts](concepts.md)
- [Status codes and error model](status-and-errors.md)
- [Wire protocol](wire-protocol.md)
- [Health checking and reflection](services.md)
- [Tonic implementation](../rust-web/tonic.md)
