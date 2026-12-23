# JavaScript naming conventions

> Last verified: 2026-12-22 · Applies to: JavaScript and TypeScript, Vue 3.5, React 19.3 · Status: verified
> Sources: [Google TypeScript Style Guide — Naming](https://google.github.io/styleguide/tsguide.html#naming), [Google JavaScript Style Guide — Naming](https://google.github.io/styleguide/jsguide.html#naming), [Airbnb JavaScript Style Guide — Naming Conventions](https://github.com/airbnb/javascript#naming-conventions), [Airbnb React/JSX Style Guide — Naming](https://github.com/airbnb/javascript/tree/master/react#naming), [Vue Style Guide](https://vuejs.org/style-guide/), [Vue Composables](https://vuejs.org/guide/reusability/composables.html), [Vue Component Events](https://vuejs.org/guide/components/events.html), [Vue Custom Directives](https://vuejs.org/guide/reusability/custom-directives.html), [Pinia: Defining a Store](https://pinia.vuejs.org/core-concepts/), [React: Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks), [React: Responding to Events](https://react.dev/learn/responding-to-events), [React: useState](https://react.dev/reference/react/useState), [typescript-eslint naming-convention](https://typescript-eslint.io/rules/naming-convention/), [MDN: Lexical grammar](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar)

Naming guides are conventions, not JavaScript language rules. The language
only requires valid identifiers. Choose a small set of rules, apply them
consistently, and enforce them with lint rather than debating isolated names.

## Common JavaScript rules

| Identifier | Convention | Examples |
|---|---|---|
| Variables, parameters, functions, methods, properties, module aliases | lowerCamelCase | `customerId`, `getUser()`, `isLoading` |
| Classes, constructors, types, interfaces, enums | UpperCamelCase (PascalCase) | `UserCard`, `HttpClient`, `TodoItem` |
| Deeply immutable module-level or exported constants, enum members | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT`, `HTTP_OK` |
| Private class members | `#field` native private field; `_prefix` is only a social convention | `#cache` |

- Ordinary local `const`s stay lowerCamelCase even though they cannot be
  reassigned. Uppercase is for values that are deeply immutable, not merely
  declared `const`. Google uppercases module-local constants; Airbnb only
  exported immutable ones. Pick one rule per repo.
- Booleans commonly use an `is`/`has`/`can`/`should` prefix (`isLoading`,
  `hasError`, `canSubmit`). This is a readability convention, not a hard rule
  in the style guides.
- Prefer descriptive names and full words. Do not delete letters inside words
  (`customerId`, not `cstmrId`), avoid ambiguous abbreviations (`nErr`,
  `pcReader`) and Hungarian notation (`kSecondsPerDay`). Short names are fine
  only in small scopes or non-exported parameters (Google).
- Function and method names are usually verbs or verb phrases (`fetchUser`,
  `handleSubmit`). Getters use `getX`; boolean getters may use `isX`/`hasX`;
  setters use `setX` (Google).
- Acronyms: Google treats them as words (`loadHttpUrl`, not `loadHTTPURL`);
  Airbnb allows all-uppercase or all-lowercase forms (`HTTPRequests` or
  `httpRequests`) and prefers avoiding acronyms. Be consistent.
- In TypeScript, do not encode type information in names: avoid `IUser`,
  `opt_`, `strName`, and `userArray`; name an interface after what it
  represents, not with an `I` prefix. Type parameters are `T` or PascalCase.
- Leading or trailing underscores do not make a property private. Google's
  TypeScript guide forbids them for private members; Airbnb discourages them.
  Use `#private` fields or closures. Use `$` only for framework-required names
  (and the optional Observable suffix), never decoration.
- Identifier grammar: names cannot start with a digit; letters, `$`, `_`, and
  many Unicode `ID_Start`/`ID_Continue` characters are allowed, while reserved
  words cannot name variables or functions. Google style restricts names to
  ASCII and avoids `$` unless a framework requires it.

## File names

There is no language-wide rule; match the framework and keep it consistent.

- Plain JS/TS modules commonly use kebab-case (`user-service.js`). Google's JS
  guide requires all-lowercase file names with only `-` or `_` punctuation;
  Airbnb's rule is that the base filename matches the name of its default
  export.
- React docs do not mandate file names, but their examples use PascalCase
  component modules (`App.js`, `ChatRoom.js`) and match hook file names to the
  hook (`useOnlineStatus.js`, `useCounter.js`). Airbnb's React guide codifies
  PascalCase filenames. A common layout is `ComponentName.jsx`/`.tsx`,
  `useThing.js`/`.ts`, and kebab-case utility modules.
- Vue SFC filenames should be consistently PascalCase or kebab-case
  (`MyComponent.vue` or `my-component.vue`), never mixed. PascalCase gives
  better editor autocomplete; kebab-case avoids mixed-case issues on
  case-insensitive file systems.
- Normalize external snake_case at the boundary (API or database payloads)
  instead of leaking it into JS identifiers.

## Vue

- Component names are always multi-word, except the root `App` component; this
  prevents collisions with native HTML elements.
- Use PascalCase component identifiers in JS/JSX and in SFC or string
  templates; in-DOM templates require kebab-case because HTML is
  case-insensitive. Kebab-case everywhere is also acceptable if the project
  is consistent.
- Name structure: base components get a project prefix (`BaseButton`,
  `AppTable`, `VIcon`); tightly coupled children include the parent name
  (`TodoListItemButton`); words go from most general to most specific
  (`SearchButtonClear`, not `ClearSearchButton`); avoid abbreviations.
- Props are declared in camelCase (`greetingText`). Use kebab-case in in-DOM
  templates; SFC and JSX templates may use either but should not mix styles.
  A component `v-model` maps to prop `modelValue` and event
  `update:modelValue`.
- Event names are case-transformed automatically: `emit('someEvent')` matches
  `@some-event`. The docs recommend kebab-case event listeners in templates.
- Composables use a camelCase `use` prefix (`useMouse`, `useFetch`). Stateful
  logic goes in a composable; stateless helpers such as formatting or
  validation are plain functions without `use`. See
  [Vue composables](../vue/vue-composables.md).
- In `<script setup>`, a camelCase variable starting with `v` (`vFocus`)
  becomes the `v-focus` directive; `app.directive('focus', ...)` registers a
  directive without the `v-` prefix.
- Pinia store factories follow the composable convention: `useCartStore`,
  `useUserStore`. See [Pinia](../vue/pinia.md).

## React

- Component names must start with a capital letter; use PascalCase component
  identifiers (`StatusBar`, `SaveButton`). Lowercase JSX tags refer to built-in
  or string elements, not components. Reference a component in PascalCase and
  a value holding a rendered element in camelCase
  (`const userCard = <UserCard />`).
- Hooks must start with `use` followed by a capital letter (`useState`,
  `useOnlineStatus`). The linter enforces this contract. Only use the `use`
  prefix for functions that call Hooks (or are intended to soon); stateless
  helpers stay plain (`getSorted`, not `useSorted`).
- State follows `[something, setSomething]`:
  `const [count, setCount] = useState(0)`. Updater parameters are commonly
  the initial letter or `prevSomething` (`setAge(a => a + 1)`).
- Event-handler functions use `handle` plus the event name (`handleClick`,
  `handleMouseEnter`); event-handler props use `on` plus a capital
  (`onClick`, `onPlayMovie`); the event object parameter is usually `e`.
- Custom prop names use camelCase; React DOM props keep their DOM names
  (`className`, `htmlFor`).
- Files follow the conventions in the previous section: no official rule, but
  PascalCase component modules and hook-named files are standard practice.

## TypeScript and enforcement

- TypeScript uses the same naming as JavaScript, with PascalCase for types,
  interfaces, enums, and classes. Do not add `I` prefixes or other type
  decorations.
- `@typescript-eslint/naming-convention` can enforce formats, prefixes and
  underscores through selectors and modifiers. It is feature-frozen and needs
  type information only for rules that use `types` selectors. For React
  function components, allow PascalCase for the relevant function/variable
  selectors (or both camelCase and PascalCase for functions).
- React: `eslint-plugin-react-hooks` provides `rules-of-hooks` (Hooks may only
  be called from components and `use`-named custom Hooks);
  `eslint-plugin-react` provides `jsx-pascal-case` for PascalCase JSX
  component names.
- Vue: `eslint-plugin-vue` provides `vue/multi-word-component-names`,
  `vue/component-name-in-template-casing`, and
  `vue/component-definition-name-casing`.
- ESLint core rules such as `camelcase`, `new-cap`, and `id-length` cover
  basic naming; framework-aware naming is better enforced with the plugins
  above.

## Related notes

- [Vue components](../vue/vue-components.md) — SFC structure, props, events and
  component API.
- [Vue composables](../vue/vue-composables.md) — composable behavior, directives and
  plugins.
- [Pinia](../vue/pinia.md) — store definition and usage.
- [TypeScript](../typescript/typescript.md) — type system and tooling.

## Adjacent topics not covered yet

- A dedicated React note: component lifecycle, hooks, state management, and
  testing conventions are not yet documented in this domain.
