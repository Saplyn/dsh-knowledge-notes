# Serde formats: serde_json, TOML and RON

> Last verified: 2026-12-21 · Applies to: serde_json 1.0.157, toml 1.2.3+spec-1.1.0, toml_edit 0.25.22+spec-1.1.0, ron 0.12.3 · Status: verified
> Sources: [serde_json docs](https://docs.rs/serde_json/latest/serde_json/), [serde_json features](https://docs.rs/crate/serde_json/latest/features), [serde_json README](https://github.com/serde-rs/json), [toml docs](https://docs.rs/toml/latest/toml/), [toml features](https://docs.rs/crate/toml/latest/features), [toml README](https://github.com/toml-rs/toml), [toml_edit docs](https://docs.rs/toml_edit/latest/toml_edit/), [ron docs](https://docs.rs/ron/latest/ron/), [ron Options](https://docs.rs/ron/latest/ron/options/struct.Options.html), [ron Extensions](https://docs.rs/ron/latest/ron/extensions/struct.Extensions.html), [yaml_serde docs](https://docs.rs/yaml_serde/latest/yaml_serde/), [serde_yaml crate](https://crates.io/crates/serde_yaml), [RUSTSEC-2026-0649](https://rustsec.org/advisories/RUSTSEC-2026-0649), [RUSTSEC-2026-0650](https://rustsec.org/advisories/RUSTSEC-2026-0650), [RUSTSEC-2026-0659](https://rustsec.org/advisories/RUSTSEC-2026-0659), [postcard crate](https://crates.io/crates/postcard), [bincode crate](https://crates.io/crates/bincode)

## Choosing by job

| Need | Prefer | Notes |
|---|---|---|
| HTTP/API payloads, cross-language data, unknown schemas | `serde_json` | Human-readable, self-describing; no comments or trailing commas; typed structs or `Value` |
| Human-edited configuration | `toml` | Tables, comments and datetimes; root must be a table; use `toml_edit` to keep comments when editing |
| Rust-centric config or save files with enums | `ron` | Rust-like syntax, comments, trailing commas; advanced serde attributes are restricted |
| YAML configuration or interchange | `yaml_serde` | Maintained fork by the YAML organization; `serde_yaml` is deprecated |
| Embedded/compact binary wire data | `postcard`, CBOR (`ciborium`), `bincode` | Non-self-describing; add explicit version, length and depth checks |

## serde_json 1.0.157

- MSRV 1.71; `std` is the default feature. For no_std with a memory allocator, disable default features and enable `alloc`. JSON without an allocator requires `serde-json-core`.
- Use typed DTOs for known schemas; use `Value`, `Map`, and `Number` for dynamic, partial, or pass-through data.
- `Value` is an enum (`Null`, `Bool`, `Number`, `String`, `Array`, `Object`). `json!` constructs values, and `from_value` / `to_value` convert between values and typed data.
- Indexing a `Value` returns `&Value`; a missing key, wrong container type, or out-of-range index yields `Value::Null`. Printing a `Value` produces JSON text, so strings include quotes; use `as_str`, `as_i64`, and similar methods to extract plain Rust values.
- Object key order: by default `Map` keeps keys in lexicographic order; the `preserve_order` feature switches `Map` to insertion order backed by `IndexMap`. With `preserve_order`, `Map::remove` is a swap-remove; use `shift_remove` to preserve the relative order of the remaining keys.
- Main functions: `from_str`, `from_slice`, `from_reader`; `to_string`, `to_string_pretty`, `to_vec`, `to_writer`; `Deserializer` and `StreamDeserializer` for custom parsing or multiple values in one stream.
- `from_reader` requires `DeserializeOwned`, does not buffer internally, and is usually slower than reading the input and calling `from_slice`. Wrap a `File` in a `BufReader`. It expects EOF after the value, so it can block on a persistent socket; for a socket, own a `Deserializer` and deserialize one value from the stream prefix.
- Feature flags: `std` (default), `alloc`, `arbitrary_precision`, `float_roundtrip`, `preserve_order`, `raw_value`, `unbounded_depth`.
  - `arbitrary_precision`: `Number` keeps the textual representation of the number. A JSON number -> `Number` -> JSON number round-trip is identical, and values outside the i64/u64/f64 range can be represented (`Number::from_i128` / `from_u128`).
  - `float_roundtrip`: makes f64 -> JSON -> f64 exact, at roughly twice the float-parsing cost; it targets f64 fidelity rather than `Number`-level arbitrary precision.
  - `preserve_order`: preserves object insertion/source order and changes `Map::remove` behavior as described above.
  - `raw_value`: adds `RawValue`. `&RawValue` borrows from `from_str` / `from_slice`; `Box<RawValue>` is needed for reader-based input. Raw values serialize verbatim, keep their original formatting, and avoid parse/re-serialize work for pass-through fragments.
  - `unbounded_depth`: exposes `Deserializer::disable_recursion_limit`. The default nesting limit is 128. Lifting it without another protection risks stack overflow; use `serde_stacker` and ensure deep values are dropped iteratively. Keep the limit for untrusted input.
- Security, verified 2026-12-21: require `serde_json` >= 1.0.157 when parsing untrusted input. 1.0.157 fixes [RUSTSEC-2026-0650](https://rustsec.org/advisories/RUSTSEC-2026-0650) (parsing `Value` from crafted input could overflow the stack) and [RUSTSEC-2026-0649](https://rustsec.org/advisories/RUSTSEC-2026-0649) (deserializing `RawValue` from an untrusted `Map` could skip JSON validation; direct text/`Value` paths were unaffected). [RUSTSEC-2026-0659](https://rustsec.org/advisories/RUSTSEC-2026-0659) (a non-ASCII key while deserializing a `bool` map key could produce a non-UTF-8 error message) is fixed in >= 1.0.156. Run `cargo audit` in CI.
- Serde behavior: JSON `null` deserializes to `Option::None`; a missing `Option<T>` field also becomes `None`; a missing non-`Option` field is an error unless `default` is set. Unknown fields are ignored unless `deny_unknown_fields` is set; `#[serde(flatten)]` into a map captures unknown fields.

## TOML 1.2.3 (TOML 1.1.0)

- MSRV 1.85, edition 2024. Default features: `std`, `serde`, `parse`, `display`. Optional features include `preserve_order`, `unbounded`, `debug`, and `fast_hash`.
- Main API: `toml::from_str`, `from_slice`, `to_string`, `to_string_pretty`; `Table` (an alias for `Map<String, Value>`); `Value` (`String`, `Integer(i64)`, `Float(f64)`, `Boolean`, `Datetime`, `Array`, `Table`); the `toml!` macro; `Deserializer::parse` and `ValueSerializer` when working with documents/values directly; `Spanned<T>` (`serde_spanned`) to capture source spans.
- A TOML document's root is always a table. The top-level Rust type must deserialize/serialize as a struct or map; bare scalars and arrays are not documents, and conversions through `Table`/`Value` reject them. TOML has no null; integers are i64 and floats are f64; map keys must be strings.
- The crate docs warn that serialization can fail for unsupported types such as enums, tuples, and tuple structs. Keep configuration DTOs table-shaped and test round-trips. `Option::None` in a struct/map field is omitted by the serializer (there is no TOML null); a value position that requires an actual value cannot represent `None` and reports "unsupported None value".
- Ordering: `Table` defaults to lexicographic key order. `preserve_order` stores entries in the order they appear in the source (using `IndexMap`), which affects both `Value`/`Table` and generated output.
- Comments and layout: `toml::to_string` regenerates the document, losing comments and original formatting. For format-preserving edits use `toml_edit`, whose `DocumentMut` preserves comments, spaces, and relative order. Known exceptions: order of dotted keys and absence of a trailing newline are not preserved. `toml_edit` also provides serde support.
- Recursion: the parser has a default nesting limit; the `unbounded` feature disables it and risks stack overflow on untrusted input.
- Migration notes: `Deserializer::new` is deprecated since 0.9 in favor of `Deserializer::parse`. TOML 1.x requires Rust 1.85+.

## RON 0.12.3

- MSRV 1.64. Default feature is `std`; optional features include `indexmap` and `integer128`. RON is no_std-capable but still requires `alloc` and a global allocator; `std::io` entry points are std-only, and the `indexmap` feature also enables std.
- Example:

```ron
GameConfig(
    window_size: (800, 600),
    window_title: "PAC-MAN",
    fullscreen: false,
    key_bindings: {
        "up": Up,
        "down": Down,
    },
)
```

- Supports optional struct names, all enum variant shapes, maps with arbitrary keys, tuples and lists, `Some`/`None`, comments, trailing commas, raw strings, byte strings, and ranges. The syntax is Rust-like, with `(field: value)` for structs and `Variant(...)` for enum values.
- Main API: `ron::from_str`, `ron::to_string`, `ron::ser::to_string_pretty` with `PrettyConfig`, `ron::Options`, `ron::Value`, plus `ron::de::from_reader` / `from_bytes` where applicable.
- `Options`: `recursion_limit` defaults to `Some(128)` and extensions are off by default. Extensions are `UNWRAP_NEWTYPES`, `IMPLICIT_SOME`, `UNWRAP_VARIANT_NEWTYPES`, and `EXPLICIT_STRUCT_NAMES`. Enable them per file with `#![enable(implicit_some)]` or through `Options::default().with_default_extension(...)`.
- Limits: struct, enum, and variant names must be valid Rust identifiers, so an invalid `#[serde(rename = "...")]` name is rejected at runtime. RON is not fully self-describing; `deserialize_any`, internally/adjacently tagged and untagged enums, and `flatten` have limited support and specific restrictions. Examples: maps flattened into structs only support string keys; i128/u128 values are unsupported inside tagged/untagged or flattened shapes; flattened/tagged fields must not contain certain combinations of struct names, newtypes, or zero-length aggregates. Typed RON -> Rust round-trips are guaranteed for non-`deserialize_any` implementations, but round-trips through `ron::Value` are not guaranteed. `ron::value::RawValue` serialized with `PrettyConfig` may absorb surrounding whitespace and comments.
- Use RON for Rust-centric readable data with enums and comments; do not treat it as a cross-language JSON substitute.

## Other formats and companions

- YAML: `serde_yaml` is published as 0.9.34+deprecated (last release 2024) and its upstream is archived. `yaml_serde` 0.10.7 is the YAML organization's maintained fork; it provides `from_str` / `to_string` / `from_reader` and works without std when a global allocator is available. Vet maintenance and security before adopting a YAML crate.
- Postcard: no_std-oriented compact binary format for Serde. As of 2026-12-21, 1.x is stable and 2.0 is still in release candidates. It is non-self-describing, so `deserialize_any` does not work; untrusted input needs explicit length, depth, and version validation.
- bincode: compact binary Serde format. bincode 2 made Serde an optional feature and added its own derive-based path; consult the current migration guide instead of assuming bincode 1 APIs.
- CBOR (`ciborium`), MessagePack, and other formats have Serde adapters; choose by protocol and schema requirements rather than convenience. CSV, `serde_qs`, and environment-variable crates are specialized to their formats' value models.
- Companions worth knowing: `serde_bytes` for efficient byte arrays, `serde_path_to_error` for field paths in errors, `serde_with` for reusable adapters, and `serde-untagged` as a targeted alternative to `#[serde(untagged)]`.

## Untrusted input checklist

1. Cap input size before parsing; keep default nesting/depth limits or wrap with an explicit guard.
2. Use `serde_json` >= 1.0.157; run `cargo audit` or `cargo deny check advisories`.
3. Do not enable `unbounded_depth` (JSON) or `unbounded` (TOML) for untrusted data.
4. For binary formats without self-description, validate lengths, versions, and invariants before trusting decoded structures.
5. Be cautious with `RawValue`, `flatten`, and untagged enums at trust boundaries; they can hide validation or buffer unbounded content.

## Related notes

- [Serde: the Rust serialization framework](serde.md) — data model, derive, attributes, lifetimes, features, and manual impls.
- [Cargo and tooling](cargo-and-tooling.md) — dependency, feature, and audit tooling.
