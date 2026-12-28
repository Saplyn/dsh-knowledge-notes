# Designing interfaces

> Last verified: 2026-12-28 · Applies to: Rust 1.100+ (2024 edition) · Status: verified
> Sources: [Rust for Rustaceans](https://nostarch.com/rust-rustaceans), [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), [Cargo Book: SemVer compatibility](https://doc.rust-lang.org/cargo/reference/semver.html), [std docs](https://doc.rust-lang.org/std/)

An API is a contract: **requirements** (bounds, argument types, call order) and
**promises** (trait impls, return types, auto traits, dyn compatibility, docs).
Adding requirements or removing promises is major; relaxing or adding promises
is usually compatible. Basics: [api-and-traits.md](api-and-traits.md); shapes: [patterns.md](patterns.md).

| Principle | Question | Main tools |
|---|---|---|
| **Unsurprising** | Would a Rust user guess correctly? | names, common traits, blanket impls, wrappers |
| **Flexible** | Can callers do what they need? | generics vs `dyn`, borrow vs own, `Cow`, destructors |
| **Obvious** | Is the contract visible and hard to misuse? | docs, semantic types, typestate, `#[must_use]` |
| **Constrained** | Can I change this without breaking users? | visibility, `#[non_exhaustive]`, sealed traits, auto-trait tests |

## Unsurprising

Names are contract: standard names imply standard behavior (`iter` borrows,
`into_inner` consumes `self`, `*Error` implements `std::error::Error`; see
[api-and-traits.md](api-and-traits.md)). Coherence makes you the only crate
that *can* implement standard traits for your types: implement `Debug`,
`Clone`/`Default`, `PartialEq`/`Eq` eagerly, keep `Send`/`Sync` intact (plus
`Hash`, `PartialOrd`, `Ord` where semantics hold), and expose serde behind a
feature. `#[derive(Debug)]` adds `T: Debug` per generic parameter; `Copy` is
easy to add and breaking to remove (users do not expect it).

Rust does not auto-implement `Trait` for `&T`. Add forwarding impls only where
receivers allow: `impl<T: Trait + ?Sized> Trait for &T` when every method takes
`&self`; `&mut T` for `&self`/`&mut self`; `Box<T>` for any mix (`T: Sized` if a
method takes `self`). `?Sized` lets `&dyn Trait`/`Box<dyn Trait>` satisfy the
bound.

Wrappers: `Deref`/`DerefMut` for transparent smart pointers, not inheritance;
with user-controlled inner types prefer associated functions over inherent
methods that could collide. `AsRef`/`AsMut` are cheap views; `From`/`Into`
convert. `Borrow` is narrow: only owned/borrowed forms of the *same* value with
identical `Hash`/`Eq`/`Ord`; use `AsRef` otherwise.

## Flexible

| Signature | Contract |
|---|---|
| `fn f(s: String) -> String` | owned in, owned out; never allocation-free |
| `fn f(s: &str) -> Cow<'_, str>` | view in; may borrow or own, return type fixed to `Cow` |
| `fn f(s: impl AsRef<str>) -> impl AsRef<str>` | anything string-like in; only view access out, type hidden |

None is best; pick what you can keep. Generalize only when users would frequently pass
another type — `&Vec<T>` to `impl AsRef<[T]>` is nominally minor but can break inference (`f(&iter.collect())`).

- **Generic `T: Trait` / `impl Trait`**: the caller picks the type and can pass
  `&dyn Trait`/`Box<dyn Trait>` when the `?Sized` impls above exist. A
  `&dyn Trait` argument forces dynamic dispatch and cannot combine two non-auto
  traits: `&dyn Hash + Eq` is E0225.
- **Return-position `impl Trait`** hides the type; edition 2024 captures all
  in-scope lifetimes (`+ use<'a, ...>`, 1.82+, for precise capture). Capturing
  more later is major, fewer minor; need `Debug`/`Clone`? Use a newtype
  ([modern-rust.md](modern-rust.md)).

**Object safety.** Being dyn-compatible (formerly "object safe") is part of the contract:
it decides whether `dyn Trait` exists. Prefer it unless `dyn` use makes no sense. To keep it:

- Dispatchable methods take `&self`, `&mut self`, `Box<Self>`, `Rc<Self>`,
  `Arc<Self>`, or `Pin<P>` over those; no `Self` outside the receiver, generic
  methods (lifetimes ok), associated constants, or generic associated
  types. Conveniences go behind `where Self: Sized` (as in `Iterator`/`Read`);
  dispatchable methods take `&dyn AsRef<str>`/`&str`, not generic
  `impl AsRef<str>`.
- `async fn` and RPIT trait methods (1.75+) are not dispatchable; without
  `where Self: Sized` they break dyn compatibility (`AsyncFn*` traits are not
  dyn-compatible). For `dyn` async, box the future or use `async-trait`
  ([async-and-concurrency.md](async-and-concurrency.md)).
- Adding a defaulted method with generic parameters or an opaque return type
  (without `where Self: Sized`), or an associated const, is major.

**Borrowed vs owned.** If code stores data, moves it across threads, or calls
`self` methods, own it and ask callers for owned data — do not take `&T` and clone internally.
Otherwise borrow: `&str`/`&[T]`/`&Path`/`impl AsRef<Path>`; small `Copy` scalars are the exception (`[u8; 8192]` is `Copy`, not cheap).
Use `Cow` for conditional ownership (`String::from_utf8_lossy`).

**Fallible and blocking destructors.** `Drop` cannot report errors or `.await`.
Do best-effort cleanup in `Drop`; expose an explicit destructor taking `self`
(`fn close(self) -> io::Result<()>` or `async fn shutdown(self)`) and document
it. Async destructors remain unstable in Rust 1.100 (`async_drop`, #126482), so
an explicit async method is the stable pattern. With `Drop`, the explicit
destructor cannot move fields out, and `Drop` (`&mut self`) runs afterward and
cannot call `close()`. Moving data out in both paths:

| Approach | How | Trade-off |
|---|---|---|
| `Option<Inner>` | `take()` in both destructors; inner has no `Drop` | default; accessors unwrap |
| Takeable fields | `Option::take`, `mem::take` | good with cheap empty values; otherwise many `Option`s |
| `ManuallyDrop` | `ManuallyDrop::take` | no unwraps; `take` is `unsafe`, double take is UB |

Keep `Drop` panic-free; see [patterns.md](patterns.md) and [errors.md](errors.md).

## Obvious

- Document what signatures cannot: `# Panics`, `# Errors`, `# Safety` (also on
  trait methods that may panic/fail). Crate/module end-to-end examples beat
  method examples that restate the signature; use `?`, not `unwrap`.
- `#[doc(hidden)]` hides macro/legacy plumbing from rustdoc, not from the
  compiler; document hidden items (see [Hidden contracts](#hidden-contracts)).
- `#[doc(cfg(...))]` is still nightly-only (`doc_cfg`, E0658); docs.rs builds on
  nightly, so gate it with `#![cfg_attr(docsrs, feature(doc_cfg))]` and describe
  the condition in prose for stable.
- Type-system guidance: two-variant enums instead of `bool` flags; newtypes for
  units/invariants; combine a flag and a pointer into one enum; staged protocols
  use marker types + `PhantomData` to restrict methods per stage. Typestate
  suits protocol stages, not runtime data ([patterns.md](patterns.md)).
- `#[must_use]` on a type, function, or trait (on a trait it warns when an
  `impl Trait`/`dyn Trait` bound by it is discarded); reserve it for results
  where ignoring them is a likely bug.

## Constrained

Fewer public items mean more freedom: `pub(crate)`/`pub(in path)`, private
fields, newtypes. Adding items is normally minor; these are the less obvious
changes (basics: [api-and-traits.md](api-and-traits.md), Cargo SemVer):

| Change | Semver |
|---|---|
| Add a private field when all fields are public | major (breaks struct literal and exhaustive matches) |
| Add an enum variant without `#[non_exhaustive]` | major |
| Add `#[non_exhaustive]` to an existing enum/variant or all-public struct | major (not breaking for a struct that already has a private field) |

`#[non_exhaustive]` lets you add fields or variants in minor releases. Outside
its crate it forbids struct literals and functional update syntax, requires `..`
in struct patterns, and requires a wildcard arm for enums. Add it at
introduction; retrofitting is breaking except on structs already having a
private field. It costs exhaustiveness; skip it on stable types.

**Trait impls and sealed traits.** Removing an impl is breaking. Implementing a
trait for an existing type, or adding a blanket impl, can break downstream code
via ambiguous calls (E0034) or coherence conflicts. Sealing a trait with a
private supertrait ([api-and-traits.md](api-and-traits.md)) makes adding methods
and impls for new foreign types minor; removing documented public methods is
still breaking. Seal closed sets and helper traits, document the seal, and never
seal extension points users must implement. For unsealed traits, a defaulted
method is the safest addition — check name collisions and dyn compatibility; a
non-defaulted method is major.

**Hidden contracts.** A foreign type in your public API (even via an iterator
or `impl Trait`) makes its crate's major version part of your contract: 1.0 to
2.0 changes type identity even if names match. Wrap foreign types or return
`impl Trait` with only the promised traits. Auto traits (`Send`, `Sync`, `Unpin`,
`Sized`, `UnwindSafe`, `RefUnwindSafe`) are inferred from private fields and
leak through `impl Trait`; losing one is breaking with no signature change —
test with `fn is_normal<T: Sized + Send + Sync + Unpin>() {}` per public type.
`#[doc(hidden)]` is not private: user code can name hidden items, and their
public effects (e.g. whether a hidden return type is `Send`) are contract, but
not their names or undocumented signatures.

**The semver trick.** When a breaking release changes little-used API but a
widely used type is unchanged, publish a final minor release of the old major
that depends on the new major and re-exports the unchanged type
(`pub use new::Type`); both majors then share one type. It does not rescue new
methods on unsealed traits, public dependencies without the trick, or an MSRV
bump; see [The semver trick](https://github.com/dtolnay/semver-trick).

## Sources

- [Rust for Rustaceans](https://nostarch.com/rust-rustaceans) — Jon Gjengset, No Starch Press, 2021, chapter 3, "Designing Interfaces".
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/): [future proofing](https://rust-lang.github.io/api-guidelines/future-proofing.html).
- [Cargo Book: SemVer compatibility](https://doc.rust-lang.org/cargo/reference/semver.html); [Rust Reference: dyn compatibility](https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility), [type system attributes](https://doc.rust-lang.org/reference/attributes/type_system.html).
- [The rustdoc book: the `#[doc]` attribute](https://doc.rust-lang.org/rustdoc/write-documentation/the-doc-attribute.html); [Unstable Book: `async_drop`](https://doc.rust-lang.org/unstable-book/language-features/async-drop.html), [`doc_cfg`](https://doc.rust-lang.org/unstable-book/language-features/doc-cfg.html); [The semver trick](https://github.com/dtolnay/semver-trick).
- [std docs](https://doc.rust-lang.org/std/): [`Borrow`](https://doc.rust-lang.org/std/borrow/trait.Borrow.html).
