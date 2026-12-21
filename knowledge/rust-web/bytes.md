# bytes: cheap buffers for networking

> Last verified: 2026-12-21 · Applies to: bytes 1.12.2 · Status: verified
> Sources: [bytes crate docs](https://docs.rs/bytes/1.12.2/bytes/), [Bytes](https://docs.rs/bytes/1.12.2/bytes/struct.Bytes.html), [BytesMut](https://docs.rs/bytes/1.12.2/bytes/struct.BytesMut.html), [hyper body streaming](https://docs.rs/hyper/1.13.1/hyper/body/index.html)

`bytes` provides `Bytes`, a cheaply cloneable and sliceable contiguous byte
buffer, `BytesMut`, its uniquely owned mutable counterpart, and the `Buf` /
`BufMut` traits. It is the buffer vocabulary of hyper, Axum, Tonic, Tokio's
codec helpers and most networking crates.

## When to use which type

| Need | Type |
|---|---|
| Read-only chunk shared across tasks, layers or responses | `Bytes` |
| Build or append bytes, then publish them | `BytesMut` |
| Owned mutable `Vec<u8>` already fits the job | `Vec<u8>` |
| Generic read/write over contiguous or non-contiguous buffers | `Buf` / `BufMut` |
| Static response bytes | `Bytes::from_static` |
| Bytes owned by a mapped file or other allocation | `Bytes::from_owner` |

Use `Bytes` when data is shared or sliced; use `Vec<u8>` when you simply need
an owned growable array. `Bytes` adds reference counting and a vtable, which is
wasted overhead for a buffer that is never cloned or sliced.

## `Bytes`

```rust
use bytes::{Buf, Bytes};

let mut data = Bytes::from_static(b"GET / HTTP/1.1\r\n\r\n");
let first_line = data.slice(..14);          // O(1), shares the allocation
let mut rest = data.clone();                // refcount increment
let prefix = rest.split_to(4);              // O(1): prefix = b"GET "
assert_eq!(&first_line[..], b"GET / HTTP/1.1");
assert_eq!(&prefix[..], b"GET ");
assert_eq!(&rest[..], b"/ HTTP/1.1\r\n\r\n");
data.advance(1);                            // needs `Buf`; drops first byte of this view
```

Key properties:

- `clone()` shares the underlying memory; it does not copy the bytes.
- `slice(range)`, `slice_ref`, `split_to`, `split_off` and `truncate` are O(1)
  view changes that keep the buffer shared.
- `from_static` points at constant memory with no allocation; `from_owner`
  wraps another allocation (for example an mmap) and drops it with the last
  `Bytes` handle.
- `is_unique()` reports whether conversion to `BytesMut` can avoid a copy;
  `try_into_mut()` performs that conversion and returns the original `Bytes`
  when the buffer is shared, static or owner-backed.
- `Bytes` derefs to `[u8]` for read-only slice operations and implements `Buf`.

## `BytesMut`

`BytesMut` is a unique mutable view into a potentially shared allocation. The
uniqueness guarantee is what makes mutation safe without a lock.

```rust
use bytes::{BufMut, BytesMut};

let mut buf = BytesMut::with_capacity(1024);
buf.put_slice(b"hello ");
buf.put_u16(1234);
let first = buf.split();        // O(1), leaves an empty buffer with spare capacity
buf.put_slice(b"next frame");
let second = buf.split();

let response: bytes::Bytes = first.freeze(); // zero-cost immutable publication
```

- `split()` / `split_to()` separate views cheaply; `unsplit()` recombines
  contiguous splits cheaply.
- `freeze()` converts to `Bytes` at zero cost.
- `reserve()` may reclaim unused capacity in an existing allocation before
  allocating. `try_reclaim()` does the same but never allocates and reports
  whether it succeeded.
- `extend_from_slice`, `put*`, `resize` and `BufMut` append data. Reserve up
  front when the size is known to avoid repeated growth.
- `BytesMut::clone()` deep-copies; unlike `Bytes::clone()`, it is not free.
- `unsafe { set_len(n) }` is only valid after the first `n` bytes have actually
  been initialized (for example via `spare_capacity_mut`).

## `Buf` and `BufMut`

`Buf` and `BufMut` move a cursor over a buffer. Typical operations are
`remaining()`, `has_remaining()`, `advance()`, `get_u8()`, `get_u16()`,
`get_u32()`, `put_u8()`, `put_slice()`, `chunk()` and `chunks_vectored()`. They
work for contiguous and non-contiguous storage, so generic code should accept
`impl Buf` rather than `&[u8]` when it only needs sequential reads.

Fixed-width `get_*` methods are infallible operations that panic on
insufficient data. For untrusted input, check `remaining()` or use the
`try_get_*` family and handle `TryGetError`. Do not treat a parse failure from a
network buffer as a local bug.

`Buf` is not `std::io::Read`: it is infallible and tracks a cursor, while
`Read` may perform a syscall and fail. Use `read()` only when the bytes still
have to come from the OS.

## How the web stack uses it

- hyper hands received body data to applications as `Bytes` frames inside
  `http_body::Body` frames. `http_body_util::BodyExt::collect()` buffers those
  frames into one `Bytes` and should only be used for bounded small bodies.
- Axum's `Bytes` extractor buffers the whole request body (2 MiB default limit);
  `Json`, `String` and `Form` are built on it. Use a streaming body when the
  payload can be large.
- Responses can be built from `Bytes` without an extra copy, for example
  `axum::body::Body::from(bytes)` or `http_body_util::Full::new(bytes)`.
- Tonic's body and codec APIs are generic over `bytes::Bytes`, so shared
  buffers flow through gRPC without re-copying at crate boundaries.
- Tokio codecs commonly read into `BytesMut`, split out frames, and freeze or
  pass them on.

## Pitfalls

- **Holding a small slice pins the whole allocation.** A `Bytes` view keeps the
  original buffer alive until every view is dropped. For a long-lived small
  fragment from a large body, `Bytes::copy_from_slice` is often the right
  tradeoff.
- **`Bytes` is immutable.** Use `BytesMut` while building; freeze only when the
  contents are final.
- **Shared views can outlive their logical owner.** When passing a `Bytes` to
  another task or storing it, make sure the retained size is acceptable; expose
  only a small slice if that is the intent.
- **Do not collect unbounded streams.** `collect().to_bytes()` on an untrusted
  body is a memory-exhaustion bug; wrap the body in a size limit or process
  frames incrementally.
- **Do not use unsafe `set_len` to skip initialization.** Prefer safe `put` /
  `extend_from_slice` APIs, or initialize the spare capacity explicitly.

## Related

- Generic async and runtime behavior: [Rust async and concurrency](../rust/async-and-concurrency.md)
- HTTP body framing and streaming: see the domain guide's hyper, Axum and Tonic notes.
