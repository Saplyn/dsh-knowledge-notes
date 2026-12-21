# Serde: the Rust serialization framework

> Last verified: 2026-12-21 · Applies to: Serde 1.0.230 (MSRV 1.71, edition 2021) · Status: verified
> Sources: [Serde overview](https://serde.rs/), [Serde data model](https://serde.rs/data-model.html), [Using derive](https://serde.rs/derive.html), [Container attributes](https://serde.rs/container-attrs.html), [Variant attributes](https://serde.rs/variant-attrs.html), [Field attributes](https://serde.rs/field-attrs.html), [Enum representations](https://serde.rs/enum-representations.html), [Deserializer lifetimes](https://serde.rs/lifetimes.html), [Feature flags](https://serde.rs/feature-flags.html), [No-std support](https://serde.rs/no-std.html), [Implementing Serialize](https://serde.rs/impl-serialize.html), [Implementing Deserialize](https://serde.rs/impl-deserialize.html), [serde 1.0.230 docs](https://docs.rs/serde/1.0.230/serde/), [serde_core 1.0.230 docs](https://docs.rs/serde_core/1.0.230/serde_core/), [serde_bytes docs](https://docs.rs/serde_bytes/latest/serde_bytes/), [serde_path_to_error docs](https://docs.rs/serde_path_to_error/latest/serde_path_to_error/), [serde-untagged docs](https://docs.rs/serde-untagged)

## Mental model

- Serde is a framework, not a wire format. A type implements `Serialize`/`Deserialize`; a format crate implements `Serializer`/`Deserializer`; both meet at the Serde data model, so one type can work with many formats.
- The data model has 29 types: 14 primitives (`bool`, signed/unsigned integers, `f32`/`f64`, `char`), `string`, byte array, `option`, `unit`, `unit_struct`, `unit_variant`, `newtype_struct`, `newtype_variant`, `seq`, `tuple`, `tuple_struct`, `tuple_variant`, `map`, `struct`, `struct_variant`.
- `Serialize::serialize` calls exactly one `Serializer` method; `Deserialize::deserialize` passes a `Visitor` that the deserializer drives with data-model values.
- The Rust-type-to-data-model mapping is chosen by the `Serialize`/`Deserialize` impl, not by the format. Newtypes can be transparent; maps and structs may be equivalent in JSON but distinct to binary formats.
- Code is generic and monomorphized at compile time; there is no runtime reflection or type information.

## Install and versions

- `serde = { version = "1.0", features = ["derive"] }` for derives; each data format is a separate dependency (for example `serde_json = "1.0"`).
- Import and derive: `use serde::{Serialize, Deserialize};` then `#[derive(Serialize, Deserialize)]`.
- All Serde-ecosystem crates must agree on the serde 1.0 major. A mismatch produces the confusing "the trait `Serialize` is not implemented" error even with derives; `cargo tree -d` finds duplicate versions.
- Verified release on 2026-12-21: `serde` 1.0.230, MSRV 1.71, crate edition 2021. Default features are just `std`; `derive` is opt-in.
- Since serde 1.0.220 (September 2025), the traits live in `serde_core` and `serde` re-exports them. Format crates may depend on `serde_core` so they can build in parallel with `serde_derive`; crates that derive or use the ordinary API should depend on `serde` (per the `serde_core` docs).

## Derive and attributes

- Derive covers most structs and enums, including generic ones. Manual impls are for unusual mappings.
- Container attributes: `rename`, `rename_all`, `rename_all_fields`, `deny_unknown_fields`, `tag`, `tag` + `content`, `untagged`, `default`, `default = "path"`, `transparent`, `remote`, `from`, `try_from`, `into`, `bound`, `crate`, `expecting`. `rename`/`rename_all` accept separate `serialize`/`deserialize` values.
- Field attributes: `rename`, `alias`, `default`, `default = "path"`, `flatten`, `skip`, `skip_serializing`, `skip_deserializing`, `skip_serializing_if = "path"`, `serialize_with`, `deserialize_with`, `with = "module"`, `borrow`, `bound`, `getter`.
- Variant attributes: `rename`, `alias`, `rename_all`, `skip`, `skip_serializing`, `skip_deserializing`, `serialize_with`, `deserialize_with`, `with`, `borrow`, `bound`, `other`, `untagged`.
- Unknown fields are ignored by default in self-describing formats. `#[serde(deny_unknown_fields)]` rejects them. It cannot be combined with `flatten` on the outer struct or on the flattened field.
- Missing fields: `#[serde(default)]` uses the struct's or field type's `Default`; `#[serde(default = "path")]` calls a function. `Option<T>` fields deserialize to `None` when missing without any attribute. `null` and absence both normally yield `None` for an `Option` field in JSON.
- `skip` omits a field in both directions; `skip_serializing` / `skip_deserializing` affect one direction. A skipped-deserialized field is filled from `Default` (or `default = "path"`). `skip_serializing_if = "Option::is_none"` is the usual way to omit absent optional fields on the wire.
- `flatten` requires a named-field struct, flattens a struct or map field into its parent, is incompatible with `deny_unknown_fields`, requires `alloc` for deserialization, and may buffer. Useful for grouped metadata and for capturing extra fields into `HashMap<String, Value>`.
- `transparent` serializes a newtype or single-field braced struct exactly like its field. `#[serde(remote = "...")]` derives impls for a foreign type.
- `from` / `try_from` deserialize an intermediate type and convert (the latter fallibly, with a `Display` error); `into` serializes by converting (requires `Clone`). Use them for validation or bridging wire DTOs and domain types.
- `with = "module"` needs `serialize` and `deserialize` functions; `serialize_with` and `deserialize_with` can be used independently.
- Renames, aliases, defaults, and skip rules are wire-contract changes. Add `alias` when accepting an old field name while migrating.
- Field/variant-level bounds are written with `bound = "T: MyTrait"`; this replaces Serde's inferred bounds and is useful for generic types whose serialized form differs from the field type.

## Enum representations

| Representation | Attribute | Shape | Notes |
|---|---|---|---|
| Externally tagged (default) | none | `{"Request": {...}}` | Works for every variant kind and most text/binary formats; the only form that works in no-alloc builds |
| Internally tagged | `#[serde(tag = "type")]` | `{"type": "Request", "id": ...}` | Struct, unit, and newtype-of-struct/map variants; tuple variants are a compile error; needs `alloc` to deserialize |
| Adjacently tagged | `#[serde(tag = "t", content = "c")]` | `{"t": "Str", "c": "..."}` | Any variant kind; needs `alloc` to deserialize |
| Untagged | `#[serde(untagged)]` | `{"id": ..., "method": ...}` | No tag; variants are tried in declaration order, first success wins; needs `alloc`; slow and vague errors |

- On a named-field struct, `#[serde(tag = "type")]` adds the struct's wire name (or `serde(rename)`) as a field when serializing, in front of the real fields.
- `#[serde(other)]` on a unit variant handles unknown tags for internally or adjacently tagged enums only. A variant marked `#[serde(untagged)]` must be ordered last.
- `#[serde(variant_identifier)]` and `#[serde(field_identifier)]` help parse identifiers supplied as either strings or integers by different formats.
- Untagged deserialization buffers content and is the usual reason a Serde-heavy hot path is unexpectedly slow. Prefer externally or internally tagged shapes, or a hand-written `Deserialize`; `serde-untagged` is a targeted alternative.

## Deserializer lifetimes and borrowing

- `Deserialize<'de>` means the type can borrow from data of lifetime `'de`. `DeserializeOwned` is the higher-ranked bound `for<'de> Deserialize<'de>`: the value owns whatever it deserializes.
- Use `T: Deserialize<'de>` when the input outlives the decoded value and borrowing is desired; use `DeserializeOwned` for reader-based APIs and anything that must outlive the input.
- Strings and byte arrays have three forms during deserialization: transient (`visit_str`), borrowed (`visit_borrowed_str`), and owned (`visit_string`). Transient data may not outlive the visitor call; borrowed data lives for `'de`; owned data is a `String`/`Vec<u8>`.
- `&str` and `&[u8]` fields borrow implicitly. `Cow<'a, str>`, nested borrowed structs, and similar types need `#[serde(borrow)]`; use `#[serde(borrow = "'a + 'b")]` to select lifetimes explicitly.
- Avoid `'static` bounds such as `T: Deserialize<'static>` or `Deserialize<'de> + 'static`; they are almost never what you want. For `Serde` impls that borrow, bound `'de: 'a`.
- Borrowing is format- and entry-point-dependent. `serde_json::from_str` / `from_slice` can lend unescaped input; `from_reader` cannot (it needs owned data); stream-based readers generally cannot borrow.

## Features and no_std

- Verified features of `serde` 1.0.230: `std` (default), `alloc`, `derive`, `rc`, `unstable`.
  - `alloc`: `String`, `Box<T>`, `Vec<T>`, and `Cow<T>` impls without `std`.
  - `rc`: `Rc<T>` and `Arc<T>` impls. Identity is not preserved and deserialization does not deduplicate; serialized references are copied, and every deserialized pointer starts with strong count 1.
  - `unstable`: impls requiring unstable Rust functionality.
- Disable defaults for no_std: `serde = { version = "1.0", default-features = false, features = ["derive"] }`; add `"alloc"` if heap types are needed. Cargo features are unified, so any dependency enabling `std` re-enables it across the graph; disable `std` in format crates too.
- Without `alloc`, `String`/`Vec` impls and allocating derive features are unavailable. Untagged enums cannot be deserialized without alloc; internally/adjacently tagged enums need alloc for deserialization; `flatten` needs alloc. Externally tagged enums work no-alloc.

## Manual implementations

- `Serialize` has one method: `fn serialize<S: Serializer>(&self, s: S) -> Result<S::Ok, S::Error>`. Pick exactly one `s.serialize_*` entry point for the type's data-model shape.
- Compound serialization has three steps: init (`serialize_seq`, `serialize_tuple`, `serialize_struct`, `serialize_map`, plus variant forms), add elements/fields/entries, then `end()`. Pass the known length when required; `serialize_seq`/`serialize_map` take `Option<usize>` because a length may be unknown.
- `Deserialize` calls a typed `deserializer.deserialize_*` method and supplies a `Visitor`. Implement the `visit_*` methods you accept and a useful `expecting` message; unsupported visit methods have default implementations that return a type error.
- `deserialize_any` is only for self-describing formats. A type that relies on it (like `serde_json::Value`) cannot be deserialized by non-self-describing formats such as Postcard. Typed `deserialize_*` calls are hints, not guarantees: JSON may call `visit_i64` for any signed integer even if asked for `i32`.
- `serde_bytes` enables the efficient `serialize_bytes`/`deserialize_bytes` handling for `&[u8]` and `Vec<u8>`, either with `#[serde(with = "serde_bytes")]` or the `Bytes`/`ByteBuf` wrappers. The normal slice/vector impls treat bytes as a sequence.
- `serde_path_to_error` wraps any `Serializer`/`Deserializer` and reports the field path (for example `dependencies.serde.version`) at which an error occurred.
- Test round-trips plus missing fields, unknown fields, wrong types, and legacy aliases. Assert on error classification or path, not only display text.

## Practical rules

1. Keep wire DTOs separate from domain types. Derive on boundary structs, then map explicitly or with `try_from` / `into` so field names, optionality, and defaults stay out of the domain model.
2. Decide strictness up front: default ignores unknown fields; `deny_unknown_fields` is strict but incompatible with `flatten`.
3. Use `flatten` and untagged enums deliberately: both can buffer and allocate, and they interact with `deny_unknown_fields`, borrowed data, and non-self-describing formats.
4. Treat enum representation as part of the protocol, not an afterthought. Externally tagged is the portable default; untagged is the least precise for errors and matching.
5. Prefer `DeserializeOwned` at API boundaries that consume readers or temporary buffers; use borrowed `Deserialize<'de>` only when the input's lifetime is part of the API.
6. When a format rejects a shape, fix the DTO mapping (or use the format's value type / `with` helper) rather than writing ad-hoc `Serialize` impls everywhere.
7. Check the `serde` feature set and MSRV in the workspace; `derive`, `alloc`, and `rc` are not enabled by default, and feature unification can turn `std` back on.

## Related notes

- [Serde formats: serde_json, TOML and RON](serde-formats.md) — format choice, features, limits, and security notes.
- [Cargo and tooling](cargo-and-tooling.md) — dependency, feature, and MSRV policy.
- [Types and values](types-and-values.md) — DTO boundary and modelling guidance.
