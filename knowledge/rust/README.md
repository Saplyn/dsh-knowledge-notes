# Rust

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Rust Programming Language](https://doc.rust-lang.org/book/), [Rust by Example](https://doc.rust-lang.org/rust-by-example/), [Rust Design Patterns](https://rust-unofficial.github.io/patterns/)

Working reference for writing and reviewing Rust, not a tutorial. It is
decision-oriented: default choices, idioms, traps, and where to look next.
Verified against `rustc 1.100.1` and `cargo 1.100.1` on 2026-12-17; examples
target the 2024 edition.

## Start here

- New to the language: the Book, then Rust by Example, then the topic notes here.
- Writing code now: [cheatsheet.md](cheatsheet.md), then the relevant topic.
- Designing an API or state machine: [api-and-traits.md](api-and-traits.md),
  [types-and-values.md](types-and-values.md), [patterns.md](patterns.md).
- Unsafe or FFI: [unsafe-and-ffi.md](unsafe-and-ffi.md) and the Nomicon.
- Edition or version questions: [modern-rust.md](modern-rust.md).
- Native apps with a web UI: [Tauri](../tauri/README.md) and [Rust commands](../tauri/ipc.md).
- Database work with SQLite: [sqlite-rust.md](../sql/sqlite-rust.md) for SQLx and rusqlite.

## Topic index

| Topic | Use it for |
|---|---|
| [cheatsheet.md](cheatsheet.md) | One-page decision tables: parameters, Option/Result, iterators, errors, conversions, concurrency, naming |
| [ownership-and-borrowing.md](ownership-and-borrowing.md) | Borrowing, lifetimes, Cow, smart pointers, interior mutability, closures |
| [types-and-values.md](types-and-values.md) | Enums, newtypes, parse-don't-validate, derives, Option/Result, builders, const generics |
| [api-and-traits.md](api-and-traits.md) | Naming, parameters and returns, conversions, generics vs dyn, trait design, docs, semver |
| [errors.md](errors.md) | Result vs panic; library and application errors; thiserror/anyhow; error chains |
| [control-flow-and-iterators.md](control-flow-and-iterators.md) | let-else, match, Option/Result chains, iterators, collections, sorting |
| [patterns.md](patterns.md) | Builder, typestate, RAII, strategy/enum vs dyn, actors, anti-patterns |
| [async-and-concurrency.md](async-and-concurrency.md) | Threads, Send/Sync, Mutex/channels, tokio, cancellation, async traits |
| [cargo-and-tooling.md](cargo-and-tooling.md) | Cargo, workspaces, dependencies, testing, lints, logs, tools |
| [unsafe-and-ffi.md](unsafe-and-ffi.md) | Safety contracts, MaybeUninit, FFI, 2024 unsafe changes, Miri |
| [modern-rust.md](modern-rust.md) | Edition 2024 and notable stable features through Rust 1.100 |
| [serde.md](serde.md) | Serde data model, derive and attributes, enum tagging, lifetimes, feature flags, no_std, manual impls |
| [serde-formats.md](serde-formats.md) | Choosing and using serde_json, toml, ron and related formats: features, limits, security, pitfalls |
| [publishing.md](publishing.md) | Publishing Rust crates to crates.io: required metadata, README/license, MSRV, dry-run, workspace path-dependency versions, publish order, SemVer/release |
| [designing-interfaces.md](designing-interfaces.md) | Designing Rust interfaces: unsurprising, flexible, obvious, constrained APIs; dyn compatibility, generic vs dyn, wrappers, fallible destructors, docs, semver, sealed traits, hidden contracts |

## High-frequency rules

1. Default to `Result` + `?`; panic only for bugs, broken invariants, tests, or examples.
2. Take the weakest borrow that works (`&str`, `&[T]`, `&Path`); own data when storing it or returning new data.
3. Model choices with enums and newtypes; make illegal states hard to construct.
4. Validate at the boundary and return a refined type; internal code then relies on the invariant.
5. Do not return `Result<T, String>` from library APIs; use a structured error type.
6. Prefer iterator adapters for simple transforms; use a loop when control flow is complex.
7. Derive `Debug`, `Clone`, `PartialEq`/`Eq` where appropriate; implement `From`/`TryFrom`/`FromStr`.
8. Hold borrows briefly; when the borrow checker fights you, first reconsider ownership.
9. In async code, do not block the runtime; never hold a std `MutexGuard` across `.await`.
10. Keep `unsafe` small, local, documented with `// SAFETY:`, and behind a safe API.
11. Set and respect `rust-version`; using newer syntax raises the MSRV.
12. Reach for patterns only when they remove a real class of bugs — YAGNI.

## Official and recommended sources

Primary learning resources:

- [The Rust Programming Language](https://doc.rust-lang.org/book/) — the Book; start here.
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) — runnable small examples for most concepts.
- [Rust Design Patterns](https://rust-unofficial.github.io/patterns/) — idioms, patterns, anti-patterns.

Reference when needed:

- [The Rust Standard Library](https://doc.rust-lang.org/std/)
- [The Rustonomicon](https://doc.rust-lang.org/nomicon/) — unsafe Rust.
- [The Rust Reference](https://doc.rust-lang.org/reference/) — language rules.
- [The Cargo Book](https://doc.rust-lang.org/cargo/)
- [The Clippy Book](https://doc.rust-lang.org/clippy/)
- [The Rust Edition Guide](https://doc.rust-lang.org/edition-guide/)

Tracking changes:

- [Rust Blog](https://blog.rust-lang.org/) — official announcements, including release posts and newly stabilized features.
- [releases.rs](https://releases.rs/) — detailed community-maintained changelog with per-version pages, stable/beta/nightly versions, and ongoing stabilization PRs.
- [Rust Release Notes](https://doc.rust-lang.org/stable/releases.html) — the official canonical release notes.

Finding crates:

- [docs.rs](https://docs.rs/) — latest documentation for crates.
- [lib.rs](https://lib.rs/) — crate discovery and alternatives.
- [Awesome Rust](https://github.com/rust-unofficial/awesome-rust) — large community-curated index of Rust applications, tools, libraries, and resources. Use its table of contents or GitHub search rather than reading it end to end; verify a candidate's current API and activity with docs.rs/lib.rs.

Additional high-value sources:

- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) — naming, interoperability, docs, semver.
- [Effective Rust](https://www.lurklurk.org/effective-rust/) — concise list of practices.

## Not covered yet

These are deliberate follow-ups, not hidden gaps:

- serde and wire formats; binary parsing and zero-copy (`bytes`, `bytemuck`, `zerocopy`)
- async runtimes and ecosystem crates beyond the core model
- macros (declarative and procedural)
- deep FFI and embedded/no_std
- std internals, allocators, performance profiling
- testing frameworks and larger test design

When a follow-up is requested, extend this domain with focused notes instead of
growing existing files indefinitely.

## Additional resources

- [Rust for Rustaceans (Jon Gjengset, No Starch Press, 2021)](https://nostarch.com/rust-rustaceans)
