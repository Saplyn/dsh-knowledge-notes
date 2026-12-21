# mio: OS readiness events

> Last verified: 2026-12-21 · Applies to: mio 1.2.6 · Status: verified
> Sources: [mio crate docs](https://docs.rs/mio/1.2.6/mio/), [Poll](https://docs.rs/mio/1.2.6/mio/struct.Poll.html), [guide](https://docs.rs/mio/1.2.6/mio/guide/index.html), [Interest](https://docs.rs/mio/1.2.6/mio/struct.Interest.html)

mio is a low-level, portable readiness-event layer over OS I/O multiplexing.
It is **not** a runtime: it does not create tasks, poll futures, wake executors,
buffer data or manage protocol state. Tokio's I/O driver uses mio internally on
supported platforms, so normal applications should depend on Tokio, not mio.

## Core API

| Type / trait | Role |
|---|---|
| `Poll` | Owns the OS selector and blocks waiting for readiness events |
| `Poll::registry()` / `Registry` | Register, reregister and deregister event sources |
| `Events` | Caller-owned buffer filled by `Poll::poll` |
| `Event` | One readiness notification, carrying a `Token` and readiness flags |
| `Token` | Caller-defined ID that maps an event back to its socket/source |
| `Interest` | Readiness interests requested at registration (`READABLE`, `WRITABLE`) |
| `event::Source` | A type that can be registered with mio (sockets, `SourceFd`) |
| `Waker` | Cross-thread way to wake a blocked `Poll` |

## Event-loop outline

1. Create `Poll::new()` and an `Events` buffer.
2. Put every socket into non-blocking mode.
3. Register each source with a unique `Token` and its `Interest`.
4. Call `poll.poll(&mut events, timeout)`.
5. For each event, use `event.token()` to find the source. Drain the ready
   direction (accept/read/write) in a loop until it returns `WouldBlock`.
6. If the operation returns more data later, the next readiness event wakes
   the loop again. Use a map/slab from token to connection state.

```rust
use mio::{Events, Interest, Poll, Token};

const READY: Token = Token(0);

let mut poll = Poll::new()?;
let mut events = Events::with_capacity(128);
poll.registry().register(&mut stream, READY, Interest::READABLE)?;

loop {
    poll.poll(&mut events, None)?;
    for event in &events {
        if event.token() == READY && event.is_readable() {
            // Read/accept in a loop until it returns WouldBlock.
        }
    }
}
```

## Readiness semantics

- A readiness event means an operation may be possible now, not that it will
  succeed. **Spurious events are permitted.** Always handle `WouldBlock` on the
  actual read/write call.
- When a direction is reported ready, drain it until `WouldBlock`. Otherwise
  the selector may not deliver another notification for data that is already
  pending. Treat notifications as edge-triggered even if a platform behaves
  more generously.
- `WouldBlock` is not an error on a non-blocking socket. It means "no more
  progress for this direction now". Other errors still need handling.
- Only `is_readable()` and `is_writable()` are portable. `is_error()`,
  `is_read_closed()` and `is_write_closed()` are hints; the read/write result is
  authoritative.
- One `poll` call can produce multiple events for the same source (for example
  readable and writable separately). Do not assume one event per source.
- If `poll` returns `EINTR`, retry if appropriate. Current mio returns errors
  rather than automatically retrying interrupted poll calls.
- Keep the `Poll` instance alive while its sources are registered. Dropping it
  may cancel in-flight operations and may stop further events for those
  sources.

## Platform mapping

| OS | Selector |
|---|---|
| Linux (and illumos) | epoll |
| macOS, iOS, BSDs | kqueue |
| Solaris | event ports |
| Windows | IOCP |

The API is readiness-oriented. On Windows, which natively uses a completion
model, mio adapts IOCP into readiness notifications, copying received data
through an intermediate buffer when needed. Linux, macOS and Windows are the
common production targets; check the platform list in the crate docs for
others, including WASI support.

## `Interest`, `Source` and extensions

- Simple portable interests are `Interest::READABLE` and
  `Interest::WRITABLE`; combine them with `|`.
- Registering a source with only read interest means write-readiness will not
  be reported. Use `reregister` when the set of interests changes.
- Most application sockets come from `mio::net` (`TcpListener`, `TcpStream`,
  `UdpSocket`, Unix sockets). They are non-blocking.
- On Unix, `mio::unix::SourceFd` can register raw file descriptors for features
  such as `signalfd` or `eventfd`. This is OS-specific and easy to misuse; use
  Tokio's `signal` or `AsyncFd` instead when possible.
- `Waker` lets another thread wake a blocked `Poll`, which is how a runtime
  would inject newly ready tasks or commands. You must still store and handle
  the wakeup payload in your own event loop.

## When to use mio directly

Use mio only if you are building an event loop, runtime, reactor or protocol
engine and need direct control over registration and readiness. If you are
writing an application, use Tokio (or another runtime): it provides task
scheduling, timers, futures, cancellation, `AsyncRead`/`AsyncWrite` and wakeup
integration that mio deliberately leaves to the caller.

## Pitfalls

- **Using blocking sockets.** A blocking `read` inside the event loop defeats
  readiness and can hang the whole loop. Set `O_NONBLOCK`/use mio's socket
  types.
- **One-shot reads.** Reading once per event leaves kernel-buffered data
  undelivered and may stop future notifications. Drain to `WouldBlock`.
- **Confusing readiness with completion.** A writable notification does not
  mean the peer can accept a specific payload; the write can still return
  `WouldBlock` or another error.
- **Reusing tokens without a map.** Allocate one token per active connection
  and keep the mapping in a slab/hash map; remove it on close.
- **Mixing blocking APIs and mio on the same fd.** Operations done outside
  mio's control have unspecified event behavior, especially on Windows.
- **Forgetting to keep `Poll` alive.** Sources are registered against that
  selector instance.

## Related

- Runtime built on top of this layer: [Tokio](tokio.md)
- Protocol layer: see the domain guide's hyper note.
