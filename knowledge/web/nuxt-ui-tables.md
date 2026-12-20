# Nuxt UI data tables and lists

> Last verified: 2026-12-20 · Applies to: Nuxt UI 4.13.3 (Nuxt 4, Vue 3.5, Tailwind CSS 4) · Status: verified
> Sources: [Table](https://ui.nuxt.com/docs/components/table), [Pagination](https://ui.nuxt.com/docs/components/pagination), [Listbox](https://ui.nuxt.com/docs/components/listbox), [Tree](https://ui.nuxt.com/docs/components/tree), [Data tables recipe](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/recipes/data-tables), [Component selection](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/guidelines/component-selection)

See [the Nuxt UI overview](nuxt-ui.md) for installation and theming.

## Choose the component

- **UTable** — interactive, multi-column data. Built on `@tanstack/vue-table` v8. It is headless about controls: sorting buttons, filter inputs, selection checkboxes, and pagination UI are yours to render.
- **UListbox** — inline, single-column selectable list (not a dropdown). Supports groups, filter/search, multiple selection, and virtualization.
- **UTree** — hierarchical items with expand/collapse and selection. No built-in loading or empty state in 4.13.3.
- **UPagination** — separate pagination control; one-based page, takes total item count.
- **USelectMenu / UInputMenu** — dropdown selectors for searchable/multiple/grouped choices, or free text plus suggestions.

## UTable basics

Props: `data` (array of objects), `columns` (optional; when omitted, columns are generated from the first row's keys), `loading`, `empty`, `sticky` (`true | 'header' | 'footer'`), `virtualize`, `caption`, `meta`, `watchOptions`. Pass-through TanStack options include `getRowId`, `getSubRows`, `defaultColumn`, `initialState`, plus option groups (`sortingOptions`, `paginationOptions`, `columnFiltersOptions`, `visibilityOptions`, `rowSelectionOptions`, `expandedOptions`, `groupingOptions`, `columnPinningOptions`, `rowPinningOptions`, etc.).

`columns` are `TableColumn<T>` (TanStack `ColumnDef`):

- `accessorKey` (dot paths are supported), `accessorFn`, `id` (needed for display/action columns and stable slot names), `header`, `cell`, `meta` (`meta.class.td`, `meta.style`, ...), `enableSorting`, `enableHiding`, `enableColumnFilter`, `enableGlobalFilter`, `filterFn`, `aggregationFn`.
- In renderers use `row.original` for the source row; `row.getValue(key)` returns the cell value.
- Render functions can use `h()` with `resolveComponent('UButton')` or imported components.

State is controlled through `v-model`: `sorting`, `pagination` (`{ pageIndex, pageSize }`, pageIndex zero-based), `globalFilter`, `columnFilters`, `columnVisibility`, `columnPinning`, `rowSelection`, `expanded`, `grouping`, `rowPinning`, `columnOrder`, `columnSizing`. Omit a binding to let TanStack keep that state internally; use `initialState` to seed it. The template ref exposes `tableApi` (the TanStack table instance) and `tableRef`.

Slots are generated per column id: `#<column-id>-header`, `#<column-id>-cell`, `#<column-id>-footer`; plus `#expanded`, `#empty`, `#loading`, `#caption`, `#body-top`, `#body-bottom`. There is no generic `#cell` or `#header` slot. Cell slot scope: `{ cell, column, getValue, renderValue, row, table }`.

Column definition example:

```ts
import { h, resolveComponent } from 'vue'
import type { TableColumn } from '@nuxt/ui'

const UButton = resolveComponent('UButton')

export const columns: TableColumn<Payment>[] = [{
  accessorKey: 'email',
  enableSorting: true,
  header: ({ column }) => h(UButton, {
    variant: 'ghost',
    label: 'Email',
    icon: column.getIsSorted() === 'asc' ? 'i-lucide-arrow-up-narrow-wide' : 'i-lucide-arrow-down-wide-narrow',
    onClick: () => column.toggleSorting(column.getIsSorted() === 'asc')
  })
}, {
  id: 'actions',
  enableHiding: false,
  meta: { class: { td: 'text-right' } },
  cell: ({ row }) => h(UButton, { label: 'Edit', onClick: () => edit(row.original) })
}]
```

## Wiring features

- **Sorting** — set `enableSorting: true` on columns and bind `v-model:sorting`; render the sort control yourself in the header.
- **Filtering** — `v-model:global-filter` and/or `v-model:column-filters` (`{ id, value }[]`); bind an input to `tableApi.getColumn('email')?.setFilterValue(...)`; custom functions via `filterFn`. For server search, fetch yourself and replace `data`.
- **Pagination** — client mode needs `:pagination-options="{ getPaginationRowModel: getPaginationRowModel() }"` from `@tanstack/vue-table`; otherwise UTable does not paginate. Server mode: fetch one page and drive `UPagination` with the server's total/page size (or use `manualPagination` plus controlled state).
- **Selection** — `v-model:row-selection` is `Record<string, boolean>` keyed by row id; render a checkbox column using `row.getIsSelected()`, `row.toggleSelected()`, and header helpers such as `getIsAllPageRowsSelected()`, `getSomeRowsSelected()`, and `toggleAllPageRowsSelected()`. Provide `getRowId` for stable ids (the default id is the row index). Mark selection/action columns `enableSorting: false` and `enableHiding: false`.
- **Expansion** — `v-model:expanded`, `row.toggleExpanded()`, and an `#expanded` slot; hierarchical data via `get-sub-rows`.
- **Grouping** — `v-model:grouping` plus `groupingOptions: { getGroupedRowModel: getGroupedRowModel() }` and column `aggregationFn`; render grouped rows via `row.getIsGrouped()`.
- **Column visibility / pinning** — `columnVisibility` and `columnPinning` (`{ left, right }`); row pinning uses `rowPinning` (`{ top, bottom }`) and is not supported with `virtualize`.
- **Sticky header/footer** — `sticky` prop. **Virtualization** — `virtualize` (4.1+), requires a height constraint; defaults `estimateSize: 65`, `overscan: 12`.
- **Loading/empty** — `#empty` and `#loading` slots; when `loading` is true with no data, the empty state is replaced by the loading row.

Pagination wiring example:

```vue
<script setup lang="ts">
import { getPaginationRowModel } from '@tanstack/vue-table'

const table = useTemplateRef('table')
const pagination = ref({ pageIndex: 0, pageSize: 5 })
</script>

<template>
  <UTable
    ref="table"
    v-model:pagination="pagination"
    :data="rows"
    :columns="columns"
    :pagination-options="{ getPaginationRowModel: getPaginationRowModel() }"
  />
  <UPagination
    :page="(table?.tableApi?.getState().pagination.pageIndex || 0) + 1"
    :items-per-page="table?.tableApi?.getState().pagination.pageSize"
    :total="table?.tableApi?.getFilteredRowModel().rows.length"
    @update:page="p => table?.tableApi?.setPageIndex(p - 1)"
  />
</template>
```

## UListbox and UTree

- **UListbox**: `items` (`label`, `description`, `icon`, `avatar`, `chip`, `type`, `disabled`, `onSelect`) or `ListboxItem[][]` for groups. `v-model` holds the whole item by default — set `value-key="value"` to bind a primitive; `multiple` gives an array. `filter` shows the search input; `filter-fields` defaults to `[labelKey]`; use `ignore-filter` with `v-model:search-term` for server filtering. `virtualize` needs a height. Slots `#item`, `#item-leading`, `#item-label`, `#item-description`, `#item-trailing`, `#empty`, `#loading`.
- **UTree**: items need a unique key — `get-key` (or `label-key`); the default key is `label`. Bind `v-model` for selection (`multiple` for arrays) and `v-model:expanded` for open nodes; `propagate-select`/`bubble-select` require `multiple`. `nested` defaults to true; `virtualize` flattens and needs a height. Events `@select` / `@toggle`; `defaultExpanded` per item. No built-in loading/empty in 4.13.3 — surround it yourself.
- **UPagination**: `v-model:page` (one-based), `total` = total matching items (not pages), `items-per-page` default 10; `show-edges`, `show-controls`, `to` for links.

## Pitfalls

- `UPagination` totals are item counts; convert between UTable's zero-based `pageIndex` and UPagination's one-based page.
- Add the TanStack row-model factories: pagination needs `getPaginationRowModel`, grouping needs `getGroupedRowModel`; sorting/filtering/expanded models are installed by UTable.
- Default row ids are indices; use `getRowId` for selection, expansion, pinning, or server data. Keep selected ids in `rowSelection` across server pages.
- UTable deep-watches `data` by default; for replace-only flows pass `watchOptions: { deep: false }` and replace the array. `virtualize` does not disable the deep watch.
- Mutate state through `v-model` or `tableApi` setters, not internal row models.
- Wide tables scroll horizontally; there is no built-in mobile card mode. Hide columns with visibility on narrow screens.
- `UApp` is still required for toasts/overlays triggered from table actions.

## Sources

- [Table](https://ui.nuxt.com/docs/components/table)
- [Pagination](https://ui.nuxt.com/docs/components/pagination)
- [Listbox](https://ui.nuxt.com/docs/components/listbox)
- [Tree](https://ui.nuxt.com/docs/components/tree)
- [SelectMenu](https://ui.nuxt.com/docs/components/select-menu)
- [Data tables recipe (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/recipes/data-tables)
- [Component selection (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/guidelines/component-selection)
