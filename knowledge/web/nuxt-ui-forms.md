# Nuxt UI forms and validation

> Last verified: 2026-12-20 · Applies to: Nuxt UI 4.13.3 (Nuxt 4, Vue 3.5, Tailwind CSS 4) · Status: verified
> Sources: [Form](https://ui.nuxt.com/docs/components/form), [FormField](https://ui.nuxt.com/docs/components/form-field), [AuthForm](https://ui.nuxt.com/docs/components/auth-form), [FileUpload](https://ui.nuxt.com/docs/components/file-upload), [Forms guidelines](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/guidelines/forms)

`UForm` + `UFormField` provide schema or custom validation and error display for any input, including native controls. No validation library is bundled; install Zod, Valibot, Yup, Joi, Regle, or Superstruct (or use a custom `validate` function). See [the Nuxt UI overview](nuxt-ui.md) for installation and theming.

## Component roles

- **UForm** renders a native `<form>`, holds `state`, and routes `FormError`s to matching `UFormField`s.
- **UFormField** wraps a control by `name` and supplies label, description, hint, help, error, and required marker. Its `name` must match the schema path.
- **UAuthForm** is a prebuilt login/register/password-reset form built on `UForm`; pass `fields`, `providers`, `schema`, and `loading`; it manages its own state.
- **UFileUpload** works inside `UFormField`; `v-model` is a `File` or, since 4.12, a `FileUploadItem` (`name`, optional `size`/`type`/`avatar`, extensible).
- Inputs to wrap: `UInput`, `UTextarea`, `USelect`, `USelectMenu`, `UInputMenu`, `UCheckbox`/`UCheckboxGroup`, `URadioGroup`, `USwitch`, `UInputNumber`, `USlider`, `UInputRating`, `UInputDate`, `UInputTime`, `UInputTags`, `UPinInput`, `UListbox`, `UColorPicker`. Use `UFieldGroup` for related inline controls (renamed from `UButtonGroup` in v4).

Selection choice: `USelect` for short fixed lists, `USelectMenu` for long/searchable/multiple/grouped lists, `UInputMenu` when the user can type a value that is not in the list.

## UForm

Key props ([API](https://ui.nuxt.com/docs/components/form#api)):

| Prop | Behavior |
|---|---|
| `state` | reactive form object; with `nested`, inherits the parent state |
| `schema` | Standard Schema object or Superstruct schema |
| `validate` | `(state) => FormError[] \| Promise<FormError[]>`, usable with `schema` |
| `validateOn` | trigger events, default `['blur', 'change', 'input']` |
| `validateOnInputDelay` | debounce for input validation, default 300 ms |
| `transform` | apply schema transformations to submit data, default `true`; v4 no longer mutates form state |
| `nested` | attach to the parent form; `name` is the state path in the parent |
| `loadingAuto` | default `true`: disables all fields while submitting (focused inputs lose focus) |
| `disabled` | disable all inputs |

Events:

- `@submit` fires only when validation passes; the payload carries validated/transformed `data`.
- `@error` fires on a failed submit; `event.errors` have `id`, `name`, and `message`. Use `id` to focus or scroll to the first invalid control.

Exposed through a template ref:

- `submit()` — submits with native HTML5 validation (4.5+).
- `validate({ name?, silent?, nested?, transform? })` — throws on failure unless `silent: true`.
- `setErrors(errors, name?)`, `getErrors(path?)`, `clear(path?)` — `clear()` only removes validation errors, not field state.
- `errors`, `disabled`, `dirty`, `dirtyFields`, `touchedFields`, `blurredFields`.
- There is no built-in reset of form state; reset your own reactive object.

## Validation behavior

- Schema libraries: Zod, Valibot, Regle, Yup, Joi, Superstruct. `schema` accepts Standard Schema objects plus Superstruct.
- Errors are matched to `UFormField` by its `name`. Nested fields use dot notation (`user.email`). Array-item errors carry indices (`tags.0`) and do not match `name="tags"`; use `:error-pattern="/^tags\..+/"`.
- Validation runs on the events listed in `validateOn`; submit always validates.
- `UFormField` props: `name`, `label`, `description`, `help`, `hint`, `error` (`string | boolean`; takes precedence over help), `required` (shows an asterisk), `errorPattern`, `orientation` (`vertical` default; `horizontal` in 4.3+), `eagerValidation`, `validateOnInputDelay`, `size`.
- `UFormField` associates its label with the control via a generated id; an `error` sets the control's error color.
- Server errors: call `formRef.value?.setErrors([{ name: 'email', message: 'Already taken' }])`; clear with `clear()` or clear a path.
- Nested forms use `<UForm nested :schema="childSchema" :name="\`items.${index}\`">`; validating the parent validates all nested forms. Useful for conditional fields and dynamic lists.
- Client validation is not a security boundary; validate again on the server.

## Minimal pattern

```vue
<script setup lang="ts">
import * as z from 'zod'
import type { FormSubmitEvent } from '@nuxt/ui'

const schema = z.object({
  email: z.email('Invalid email'),
  password: z.string().min(8, 'At least 8 characters')
})
type Schema = z.output<typeof schema>
const state = reactive<Partial<Schema>>({ email: '', password: '' })
const toast = useToast()

async function onSubmit(event: FormSubmitEvent<Schema>) {
  await $fetch('/api/signup', { method: 'POST', body: event.data })
  toast.add({ title: 'Account created', color: 'success' })
}
</script>

<template>
  <UForm :schema="schema" :state="state" class="space-y-4" @submit="onSubmit">
    <UFormField label="Email" name="email" required>
      <UInput v-model="state.email" type="email" />
    </UFormField>
    <UFormField label="Password" name="password" required>
      <UInput v-model="state.password" type="password" />
    </UFormField>
    <UButton type="submit" label="Sign up" />
  </UForm>
</template>
```

Submit buttons outside the form (for example in a modal footer): give `UForm` an `id` and use `<UButton type="submit" form="my-form">`, or call `formRef.value?.submit()` (4.5+ runs native HTML5 validation).

## Conventions and pitfalls

- Wrap every form control in `UFormField`; match `name` exactly to the schema.
- `loadingAuto` (default true) disables fields on submit and drops focus; for long forms, watch for this and use an explicit loading button if you want control.
- Use `hint` for short right-aligned hints such as "Optional"; `description` sits under the label and `help` under the control.
- Use `@error` to focus/scroll the first invalid field using `event.errors[0].id`; `scrollIntoView({ block: 'center' })` helps on long forms.
- Fields with array values (`UInputTags`, `UPinInput`) need `error-pattern`.
- Style errors via the form theme (`ui.form`, `ui.formField`, `ui.authForm`, `ui.fileUpload`) or the `ui` prop rather than custom error markup.
- `useFormField` lets custom components consume field state when you wrap your own input.

## Sources

- [Form](https://ui.nuxt.com/docs/components/form)
- [FormField](https://ui.nuxt.com/docs/components/form-field)
- [AuthForm](https://ui.nuxt.com/docs/components/auth-form)
- [FileUpload](https://ui.nuxt.com/docs/components/file-upload)
- [Forms guidelines (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/guidelines/forms)
- [Component selection (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/guidelines/component-selection)
