# TypeScript

> Last verified: 2026-12-17 · Applies to: TypeScript 7.0.2; Vue/Nuxt type-checking tooling at verification uses TypeScript 6.0.3 where noted · Status: verified
> Sources: [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html), [TypeScript 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/), [Nuxt TypeScript guide](https://nuxt.com/docs/guide/concepts/typescript), [TypeScript 6 release notes](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/)

TypeScript adds a static type system to JavaScript. Types are erased at
runtime: they help at edit/compile time and catch mistakes, but they are not
runtime validation. Validate untrusted input at runtime (Zod, Valibot, custom
parsers, etc.).

## Core modelling tools

- **Primitives and literals:** `string`, `number`, `boolean`, `null`,
  `undefined`, and literal types such as `'loading' | 'ready'`.
- **Objects:** `interface` for open object shapes and declaration merging;
  `type` aliases for unions, intersections, mapped types, and tuples.
  TypeScript is structurally typed: a value fits if its shape fits.
- **Arrays and tuples:** `T[]` for homogeneous lists; `[string, number]` for
  fixed positions. Prefer tuples for small positional contracts and objects
  when fields have names.
- **Unions and intersections:** model "one of these" with unions; model
  "all of these" with intersections. A discriminated union is usually the
  clearest state model:

```ts
type State =
  | { status: 'loading' }
  | { status: 'success'; data: string[] }
  | { status: 'error'; error: Error }
```

- **Generics:** parameterize types while preserving relationships. Add
  constraints (`T extends { id: string }`) and keep generic parameters only
  when they carry real information. Avoid generic wrappers whose type
  parameters are not used together.
- **`keyof`, `typeof`, indexed access, mapped/conditional/template-literal
  types:** useful for library APIs and derived types. Keep them out of
  application code when a named type or union is clearer.
- **Utility types:** `Partial`, `Required`, `Pick`, `Omit`, `Record`,
  `ReturnType`, `Parameters`, `Awaited`, `Exclude`, `Extract`, `NonNullable`.
  Compose them for boundaries; do not turn every DTO into a stack of
  conditional types.

## Any, unknown, never, and assertions

- `any` disables checking and spreads unsafety. Avoid it at public boundaries.
- `unknown` is the safe "some value" type: narrow it before use. Use it for
  parsed JSON, errors, and data from untyped libraries.
- `never` represents a value that cannot exist. Use it for exhaustive
  checks:

```ts
function assertNever(value: never): never {
  throw new Error(`unexpected value: ${String(value)}`)
}
```

- `as` is a type assertion, not a runtime conversion or validation. Use it
  only when the compiler genuinely lacks information and the invariant is
  proven elsewhere.
- `satisfies` checks a value against a type without widening the value:

```ts
const routes = {
  home: '/',
  about: '/about',
} satisfies Record<string, string>
```

- `as const` preserves literals and makes arrays/objects readonly. Use it for
  fixed token/config tables that feed a type.

## Narrowing

- `typeof`, truthiness checks, `in`, `instanceof`, equality, and discriminant
  properties narrow unions.
- Prefer discriminated unions over boolean flags and parallel optional fields.
  A `switch` plus an exhaustive `never` branch catches new variants at compile
  time.
- Custom type guards (`value is T`) take a predicate from "compiler knows" to
  "runtime checked"; write the runtime check honestly.
- Keep narrowing local. If a helper returns `T | undefined`, handle the
  `undefined` before passing the value into code that expects `T`.

## Modules, imports, and runtime output

- New code should use ES modules (`import` / `export`).
- Use `import type` / `export type` for type-only imports. This avoids
  accidental runtime imports and works with `verbatimModuleSyntax`.
- `isolatedModules` and `verbatimModuleSyntax` are important for Vite/Oxc and
  other per-file transpilers.
- Enums and namespaces with runtime code require code generation. They can be
  emitted by a compiler but are **not** erasable syntax for Node's built-in
  type stripping. Prefer unions and `as const` objects for new code that may
  run under Node, Vite, or Deno type stripping.
- TypeScript compiles/transpiles to JavaScript, but Vite does not type-check.
  Run `tsc --noEmit` or `vue-tsc --noEmit` separately.

## tsconfig essentials

```json
{
  "compilerOptions": {
    "strict": true,
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "target": "ESNext",
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": true
  }
}
```

- Use `moduleResolution: "Bundler"` for Vite/Vue frontends;
  `module: "NodeNext"` / `moduleResolution: "NodeNext"` for Node-run code.
- `strict` is the baseline. Consider `noUncheckedIndexedAccess` and
  `exactOptionalPropertyTypes` for libraries and data-heavy code; they catch
  real mistakes but may surface many existing issues.
- `noEmit` when another tool (Vite, Oxc, Bun, Deno) produces runtime code.
- `skipLibCheck` reduces noise from dependencies but can hide library typing
  errors; do not use it to avoid fixing your own types.
- For Node.js 26's built-in type stripping, use erasable syntax and
  `erasableSyntaxOnly` + `verbatimModuleSyntax`; see
  [runtime-and-packages.md](../web/runtime-and-packages.md).

## TypeScript 7 and current tooling

TypeScript 7.0 is the native Go port of the compiler, with large speed and
memory improvements. It is compatible with TypeScript 6.0 semantics with a
number of changed defaults and removed deprecated options:

- `strict` defaults to `true`; `module` defaults to `ESNext`; `target`
  defaults to the latest stable ECMAScript version; `types` defaults to `[]`;
  `rootDir` defaults to `./`.
- `target: es5`, `downlevelIteration`, `moduleResolution: node/node10` or
  `classic`, `module: amd/umd/systemjs/none`, `baseUrl`, and several other
  deprecated options are hard errors. Use `moduleResolution: "bundler"` or
  `"nodenext"`, and update path mappings relative to the project root.
- TypeScript 7.0 does not ship the programmatic compiler API; that is planned
  for 7.1. Some tools (for example typescript-eslint at verification) still
  depend on the TypeScript 6 API. The announcement provides
  `@typescript/typescript6` for side-by-side compatibility.
- At verification, Nuxt's TypeScript docs still recommend installing
  `typescript@6` alongside `vue-tsc` because `vue-tsc` is not yet compatible
  with TypeScript 7. Check the current Nuxt/Vue docs before forcing TS 7 in a
  Vue project that relies on `vue-tsc`.
- Vite transpiles with Oxc, not the TypeScript compiler API, so Vite itself
  is not bound to the vue-tsc/TS 7 issue. Type-checking remains a separate
  step.

## Common pitfalls

- `any` at API boundaries; parse with a runtime schema instead.
- Duplicating a domain type as a loose DTO and pretending they are the same
  shape.
- Mutating `readonly` data or relying on type assertions to erase errors.
- Using `as` to silence a real validation problem.
- Ignoring `strict` errors in tests or build scripts; use a narrower override
  and document it.
- Forgetting that type-level correctness does not validate JSON, forms, URLs,
  environment variables, or server responses.
- Using complex lookup/conditional types in application code where a simple
  named union is clearer.

## Sources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)
- [Nuxt TypeScript guide](https://nuxt.com/docs/guide/concepts/typescript)
- [TypeScript 6.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/)
- [TSConfig reference](https://www.typescriptlang.org/tsconfig/)
