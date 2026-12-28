# Public APIs, traits, and generics

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), [The Book: generics and traits](https://doc.rust-lang.org/book/ch10-00-generics.html), [Rust Design Patterns](https://rust-unofficial.github.io/patterns/), [std::convert](https://doc.rust-lang.org/std/convert/)

Deep dive on API contracts, semantic versioning, sealed traits, hidden contracts, and fallible destructors: [designing-interfaces.md](designing-interfaces.md).

## Naming

| Form | Meaning | Examples |
|---|---|---|
| `as_` | Cheap borrowed view | `as_slice()`, `as_str()`, `as_bytes()` |
| `to_` | May allocate or compute; leaves the original | `to_string()`, `to_bytes()`, `to_owned()` |
| `into_` | Consumes `self`, converts ownership | `into_inner()`, `into_bytes()` |
| `is_` / `has_` | Boolean query | `is_empty()`, `has_parent` |
| `iter` / `iter_mut` / `into_iter` | Borrowed / mutable / consuming iteration | Collection methods |
| `new` / `with_*` / `from_*` / `try_from_*` | Construction | `Vec::with_capacity`, `String::from_utf8` |
| Getter | The field name, without `get_` | `len()`, `id()` |

- Types and traits: `UpperCamelCase`, with acronyms treated as words (`TcpLink`,
  `Ipv4Addr`). Functions, variables, and modules: `snake_case`. Constants and
  statics: `SCREAMING_SNAKE_CASE`.
- Name an iterator type after the method that produces it: `iter` -> `Iter`,
  `iter_mut` -> `IterMut`, `into_iter` -> `IntoIter`.
- Be consistent about word order within a crate (`read_u16`, not alternating
  with `u16_read`).
- Error messages should identify the value, field, or path that failed.

## Parameters and returns

```rust
struct Item;

pub fn summarize(items: &[Item]) -> String { /* read-only */ }

pub fn push_all<T, I>(vec: &mut Vec<T>, items: I)
where
    I: IntoIterator<Item = T>,
{
    vec.extend(items);
}

pub fn load(path: impl AsRef<Path>) -> std::io::Result<Vec<u8>> {
    std::fs::read(path)
}
```

- Borrow in parameters when the function only reads; own when it stores,
  returns, or moves data.
- Do not use `&String`, `&Vec<T>`, or `&PathBuf`; use `&str`, `&[T]`, or
  `impl AsRef<Path>` as appropriate.
- `impl IntoIterator<Item = T>` is a good fit when the operation really is "any
  iterable". Do not genericize every parameter for hypothetical callers.
- Return owned data unless the result is explicitly borrowed from a parameter or
  `self`. `Cow` covers "borrow if possible, allocate if needed".
- Return intermediate results to the caller when useful. Avoid APIs that perform
  half the work and then call back into the caller for the rest.
- Methods take `self`, `&self`, or `&mut self` according to ownership. Free
  functions are fine when there is no receiver.

## Conversion traits

| Implement | Not |
|---|---|
| `From<A> for B` | A manual `Into<B> for A`; `From` provides it |
| `TryFrom<A> for B` with a concrete error | `Into` for fallible conversions |
| `FromStr` with a concrete `Err` | A stringly-typed parse error in a library API |
| `AsRef<U>` / `AsMut<U>` | Parsing or validation in a supposedly zero-cost view |
| `Deref` / `DerefMut` for smart pointers and collection wrappers | Using `Deref` to imitate inheritance |
| `Default` when a natural default exists | A default that violates an invariant |
| `Display` and `Debug` | Using `Debug` as a stable external format |

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct Port(u16);

impl TryFrom<u16> for Port {
    type Error = &'static str;

    fn try_from(raw: u16) -> Result<Self, Self::Error> {
        if raw == 0 {
            Err("port cannot be 0")
        } else {
            Ok(Self(raw))
        }
    }
}

impl std::str::FromStr for Port {
    type Err = &'static str;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        s.parse::<u16>().map_err(|_| "port is not a number")?.try_into()
    }
}
```

- Implement `From` only for truly infallible conversions. Use `TryFrom` when
  validation can fail.
- `FromStr::Err` should be a concrete type that callers can match on.
- `AsRef` is for cheap views, not occasional parsing. Do not add generic
  arguments just to accept one extra type.

## Generics, `dyn`, and `impl Trait`

| Need | Choice |
|---|---|
| One type parameter, static dispatch, hot path | Generic `fn f<T: Trait>(t: T)` or `impl Trait` |
| Any value implementing a trait, one at a time | `impl Trait` parameter (anonymous generic) |
| Choose an implementation at runtime | `&dyn Trait` / `Box<dyn Trait>` |
| Store a heterogeneous collection | `Vec<Box<dyn Trait>>` (the trait must be dyn-compatible) |
| Return a closure or iterator without naming its concrete type | `impl Fn(...)` / `impl Iterator<Item = T>` |
| Return one of several closure/iterator types | `Box<dyn Fn(...)>` / `Box<dyn Iterator<...>>` |
| Trait method is generic or returns `Self` | That trait is not directly usable as `dyn Trait`; split or change the design |

```rust
pub fn nonempty_lines(text: &str) -> impl Iterator<Item = &str> {
    text.lines().filter(|line| !line.is_empty())
}
```

- Generics monomorphize and can increase compile time and binary size; `dyn`
  adds indirection and usually allocation. Start with generics/`impl Trait` and
  use `dyn` for runtime polymorphism or heterogeneous collections.
- In argument position `impl Trait` is an anonymous generic; in return position
  it is an opaque concrete type. Callers can use trait methods but cannot rely
  on the hidden type.
- Return-position `impl Trait` in edition 2024 captures all in-scope lifetimes by
  default. Precise control uses `+ use<'a, T>` (1.82+); see
  [modern-rust.md](modern-rust.md).
- Trait objects default to `'static`. Borrowed trait objects need
  `&'a dyn Trait` or `Box<dyn Trait + 'a>`.

### Trait design

- Keep traits small and focused: one capability per trait. Large traits are
  hard to implement, mock, and evolve.
- Default methods reduce implementation burden, but document their assumptions.
- A trait is **dyn-compatible** (formerly "object safe") when it has no generic
  methods, does not return `Self` without `where Self: Sized`, and satisfies the
  other dynamic-dispatch rules. Check the trait docs if `dyn Trait` is needed.
- Seal a trait when external implementations are not part of the contract:

```rust
mod private {
    pub trait Sealed {}
}

pub trait Api: private::Sealed {
    fn run(&self);
}
```

- Extension traits add methods to foreign types locally (subject to the orphan
  rule). Keep them small and avoid colliding method names.
- Do not introduce a trait for a single implementation merely to plan for an
  imaginary second one. Extract it when a real second implementation or test
  seam appears.

## Constructors, builders, and attributes

- Constructors are associated functions returning `Self`. A fallible
  constructor returns `Result<Self, E>`; names such as `try_new`, `open`, or
  `connect` make the cost explicit.
- `new` should usually be cheap and have no side effects. Use `open`/`connect`
  when I/O or parsing is involved.
- Many optional arguments -> `Default` plus struct update syntax, or a builder.
  See [patterns.md](patterns.md) for builder and typestate shapes.
- `#[must_use]` belongs on pure results, builders, and conversions whose
  results should not be ignored. `Result` and `Option` already have it.
- `#[track_caller]` helps panic locations point at the caller for assertion-like
  APIs.
- Private fields plus getters or slices protect invariants. Public fields are a
  permanent commitment.

## Documentation and semantic versioning

- Public rustdoc should explain **why**, the contract, and an example. Document
  `# Errors`, `# Panics`, and `# Safety` sections when applicable.
- Put a crate-level `//!` overview with a minimal example. Run
  `cargo doc --workspace --no-deps` and check for broken links or warnings.
- Use intra-doc links such as ``[`Config`]`` for public types.
- Semver covers public fields, enum variants, function signatures, trait
  implementations, and re-exports. `#[non_exhaustive]` protects types that will
  grow; sealed traits protect implementations; private fields protect internals.
- Do not leak dependency types in the public API unless they are re-exported or
  wrapped. A dependency upgrade can otherwise become a breaking change.
- Consider `cargo semver-checks` in CI for libraries.

## Macros

- Try generics, functions, and derive macros first. Macros are a last resort for
  real syntactic repetition or code generation.
- `macro_rules!` needs attention to hygiene, `$crate`, and exported paths. Write
  down the accepted input syntax.
- Procedural macros are for derives and attribute/function-like code generation.
  Do not hide ordinary control flow in a macro.
- Test compile-fail behavior with `trybuild` or equivalent; test happy paths as
  normal code.

## API self-check

- [ ] Naming follows `as_` / `to_` / `into_`, getter, iterator, and constructor conventions.
- [ ] Parameters are no wider than necessary; ownership and borrowing are explicit.
- [ ] Public types implement `Debug` and the appropriate standard traits.
- [ ] Errors are matchable; `Display` and the `source` chain are intact.
- [ ] Threaded/async APIs require `Send` (and `Sync` where shared).
- [ ] `#[non_exhaustive]` / `#[must_use]` are present where they belong.
- [ ] `# Errors`, `# Panics`, `# Safety`, and runnable examples exist.
- [ ] No internal fields, concrete implementation details, or dependency types leak.
- [ ] No generic or trait machinery exists without a current use.
- [ ] Doc tests and `cargo doc` pass.

## Sources

- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- [The Rust Programming Language: generics, traits, and lifetimes](https://doc.rust-lang.org/book/ch10-00-generics.html)
- [Rust Design Patterns](https://rust-unofficial.github.io/patterns/)
- [std::convert](https://doc.rust-lang.org/std/convert/)
- [Effective Rust: generics and trait objects](https://www.lurklurk.org/effective-rust/generics.html)
