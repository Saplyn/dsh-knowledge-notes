# Tokio: runtime, tasks and async I/O

> Last verified: 2026-12-21 · Applies to: Tokio 1.55.0, tokio-util 0.7.20 · Status: verified
> Sources: [Tokio crate docs](https://docs.rs/tokio/1.55.0/tokio/), [runtime](https://docs.rs/tokio/1.55.0/tokio/runtime/index.html), [tasks](https://docs.rs/tokio/1.55.0/tokio/task/index.html), [select!](https://docs.rs/tokio/1.55.0/tokio/macro.select.html), [graceful shutdown guide](https://tokio.rs/tokio/topics/shutdown), [testing guide](https://tokio.rs/tokio/topics/testing)

This note covers Tokio-specific APIs and operating rules. For the general async
model, `Future`, `Send`/`Sync`, and cancellation concepts see [Rust async and
concurrency](../rust/async-and-concurrency.md).

## Runtime

`#[tokio::main]` creates a runtime and blocks on the async `main`. The default
is the multi-threaded, work-stealing scheduler; small programs can use
`#[tokio::main(flavor = "current_thread")]`.

```toml
# Application
tokio = { version = "1", features = ["full"] }

# Library: enable only what you use
tokio = { version = "1", features = ["rt", "net"] }
```

- `rt` enables `tokio::spawn`, the current-thread scheduler and task utilities.
- `rt-multi-thread` enables the work-stealing scheduler. It is separate from
  `rt` and implies the task APIs.
- `net`, `time`, `sync`, `fs`, `process`, `signal`, `macros` and `io-util`
  enable their respective modules. `full` includes all of those but excludes
  `test-util`, `parking_lot` and unstable features.
- The multi-threaded runtime starts one worker per CPU by default;
  `TOKIO_WORKER_THREADS` overrides that count.
- When building a runtime manually, no I/O or time drivers are enabled. Call
  `enable_all()` (or `enable_io()`/`enable_time()`) on the builder, or network
  and timer types fail at runtime.
- A current-thread runtime only makes progress while its `block_on` future is
  executing. `Handle::block_on` does not drive it.
- Do not call `Runtime::block_on` from inside an async task on the same runtime.
  Use `spawn_blocking` for a blocking operation, or a separate thread/runtime
  with an explicit channel boundary.
- `tokio::task::LocalSet` and `tokio::runtime::LocalRuntime` support `!Send`
  futures via `spawn_local`. They are rarely needed in web services; prefer
  making state and futures `Send`.

## Blocking work

Tokio schedules cooperative tasks on core threads. Any synchronous code that
does not reach an `.await` prevents other tasks on that worker from running.

- Use `tokio::task::spawn_blocking` for synchronous file/network clients,
  CPU-bound work or anything that may block for a long time. It runs on a
  separate blocking thread pool and cannot be aborted once started.
- `tokio::task::block_in_place` is available only on the multi-threaded runtime.
  It converts the current worker into a blocking thread and moves other work
  away; use it only for short, controlled blocking sections.
- Never hold a `std::sync::MutexGuard` across `.await`. Guard scope should end
  before the await point. Use `tokio::sync::Mutex` only if the lock genuinely
  must be held across an await.
- A destructor can also block. Dropping a guard or a synchronous handle inside
  async code is still running on a runtime thread.
- For CPU-bound parallelism, prefer a dedicated pool (for example `rayon`) or
  a thread boundary rather than overloading the async runtime's blocking pool.

## Tasks, joins and cancellation

- `tokio::spawn` schedules a task and returns a `JoinHandle`. The task may panic
  or be cancelled; awaiting the handle reports a `JoinError`. Dropping a
  `JoinHandle` detaches the task, so failures become invisible.
- Dropping the runtime cancels its tasks. Within an async program, task
  lifetimes are not tied to the request that spawned them unless you manage
  them.
- `JoinHandle::abort` is cooperative: a task is cancelled the next time it
  yields at an `.await`. A task that never yields may finish normally. Await the
  handle to observe that cancellation completed. `spawn_blocking` tasks cannot
  be aborted once running.
- `JoinSet` tracks a dynamic collection of tasks. `join_next().await` yields
  results as tasks finish; dropping the `JoinSet` aborts all tasks it still
  tracks; `shutdown().await` aborts and waits for them. `join_all()` panics if
  any task returns a `JoinError`, so use `join_next` when failures must be
  handled.

`tokio::select!` waits for the first branch and drops (cancels) the others. Its
poll order is randomized by default; `biased;` polls top-to-bottom, making the
first branch responsible for fairness. A branch's `if` precondition is checked
once per `select!` call, so do not use it with a stale `is_elapsed()` check that
can race with the timer.

When a `select!` sits in a loop, only use **cancellation-safe** operations in
the branches. Common cancel-safe operations include `mpsc::Receiver::recv`,
`watch::Receiver::changed`, `TcpListener::accept`, `AsyncReadExt::read` and
`StreamExt::next`. `read_exact`, `read_to_end`, `write_all`, `Mutex::lock` and
`Semaphore::acquire` are not cancellation safe: dropping the future loses
progress or queue position. For one-off shutdown cancellation, losing progress
is usually fine; for repeated message receipt, it is a bug.

## Channels and synchronization

| Need | Primitive |
|---|---|
| One value from one producer to one waiter | `oneshot` |
| Many values, many producers, one consumer | `mpsc` |
| Each value delivered to every subscriber | `broadcast` |
| Latest value, multiple observers | `watch` |
| Limit concurrent work | `Semaphore` |
| Task notification without a payload | `Notify` |
| Async mutual exclusion | `tokio::sync::Mutex` / `RwLock` |

- `mpsc::channel(capacity)` is bounded and applies backpressure: `send().await`
  waits when full. `unbounded_channel` never waits and lets memory grow without
  bound; use it only when an upstream bound exists.
- After all `Sender` handles are dropped, `Receiver::recv` drains buffered
  messages and then returns `None`. `Receiver::close` stops new sends and lets
  the receiver drain remaining messages for a clean shutdown.
- `broadcast` receivers each receive every value, but a slow receiver can fall
  behind and observe a lag error. `watch` stores only the latest value; use
  `borrow_and_update()` to mark a value as seen.
- Tokio's sync primitives are runtime-agnostic and work across runtimes or
  outside Tokio. Prefer `std::sync::Mutex` for short critical sections that do
  not cross an await.
- `Semaphore` permits can be owned and moved; use it to cap concurrent
  database calls or upstream requests. Backpressure from a bounded channel is
  often simpler than an unbounded channel plus a semaphore.

## Time

`tokio::time::{sleep, timeout, interval}` use Tokio's timer driver. Paused
time is for tests, not production. `tokio::time::timeout(duration, future)`
returns `Err(Elapsed)` if the inner future has not completed; if the inner
future itself returns a `Result`, handle both layers.

Avoid real `sleep` calls in tests. `#[tokio::test(start_paused = true)]` makes
time advance when the only pending work is timer-based, and requires the
`test-util` feature. `tokio-test` provides `io::Builder` mocks for
`AsyncRead`/`AsyncWrite` code.

## Networking and I/O

- `tokio::net::TcpListener`/`TcpStream` and `UnixListener`/`UnixStream` are the
  non-blocking socket APIs. Accepting in a loop and spawning a task per
  connection is the basic server pattern.
- `AsyncReadExt`/`AsyncWriteExt` provide `read`, `read_exact`, `write_all`,
  `read_to_end` and line helpers; `BufReader`/`BufWriter` reduce syscalls.
  Remember the cancellation-safety rules above.
- `tokio::fs` operations are implemented with the blocking pool; they are not
  a replacement for a high-throughput storage design, and they can still
  saturate the blocking pool if used carelessly.
- `tokio::process` and `tokio::signal` are feature-gated. On Unix, handle
  both Ctrl+C and `SIGTERM` if the process is managed by an init system.

## Graceful shutdown

The pattern is: decide when to stop, tell every component, then wait for
components to finish.

1. Trigger: `tokio::signal::ctrl_c()` and platform termination signals, or an
   application-owned channel.
2. Notify: share a `tokio_util::sync::CancellationToken` (clone it per task) or
   a `watch` channel. `CancellationToken::cancelled()` is cancel safe.
3. Track: use a `JoinSet` or `tokio_util::task::TaskTracker` for the tasks that
   must finish. `TaskTracker::close()` followed by `wait().await` waits for all
   tracked tasks.
4. Drain with a deadline: stop accepting connections, let in-flight requests
   finish within a configured budget, then abort remaining tasks and log what
   did not finish. The runtime should not simply be dropped while important
   writes are in progress.

Servers provide their own accept-loop shutdown hooks: Axum's
`with_graceful_shutdown` and Tonic's `serve_with_shutdown`. Those hooks stop
accepting and drain connections, but they do not replace coordination for
background workers, queues or spawned request tasks.

## Pitfalls

- **Dropped join handles.** A failed background task is then invisible. Keep
  handles in a `JoinSet` or await them explicitly.
- **Unbounded queues.** They convert backpressure into latency and memory
  growth. Bound at the edge and propagate `Pending` or rejection.
- **Blocking in async code.** One synchronous call can stall every task on a
  worker thread.
- **Nested runtimes.** Creating or blocking on a runtime from inside an async
  task is a common source of panics and deadlocks.
- **Cancellation-unsafe loops.** `select!` around a method that documents no
  cancellation safety can lose messages or partial I/O.
- **Holding locks across await.** Use small scopes and clone data out.

## Related

- Async model and cancellation: [Rust async and concurrency](../rust/async-and-concurrency.md)
- Error types and reporting: [Rust errors](../rust/errors.md)
- Buffer patterns: [bytes](bytes.md)
- Observability: [tracing](tracing.md)
