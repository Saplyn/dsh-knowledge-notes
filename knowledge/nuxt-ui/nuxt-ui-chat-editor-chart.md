# Nuxt UI chat, editor, and charts

> Last verified: 2026-12-20 · Applies to: Nuxt UI 4.13.3 (Nuxt 4, Vue 3.5, Tailwind CSS 4) · Status: verified
> Sources: [Chat layout](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/chat), [Editor layout](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/editor), [Chat](https://ui.nuxt.com/docs/components/chat), [ChatMessages](https://ui.nuxt.com/docs/components/chat-messages), [ChatMessage](https://ui.nuxt.com/docs/components/chat-message), [ChatPrompt](https://ui.nuxt.com/docs/components/chat-prompt), [ChatPromptSubmit](https://ui.nuxt.com/docs/components/chat-prompt-submit), [ChatReasoning](https://ui.nuxt.com/docs/components/chat-reasoning), [ChatTool](https://ui.nuxt.com/docs/components/chat-tool), [Editor](https://ui.nuxt.com/docs/components/editor), [EditorToolbar](https://ui.nuxt.com/docs/components/editor-toolbar), [Chart](https://ui.nuxt.com/docs/components/chart), [Chat template](https://ui.nuxt.com/templates/chat), [Editor template](https://ui.nuxt.com/templates/editor)

See [the Nuxt UI overview](nuxt-ui.md) for installation and theming.

## Chat components (Vercel AI SDK)

Components: `UChatMessages` (conversation list and auto-scroll), `UChatMessage` (one message), `UChatPrompt` (enhanced form textarea), `UChatPromptSubmit` (status-aware send/stop/reload button), `UChatReasoning` (collapsible thinking block), `UChatTool` (tool-call status/output, approval actions), `UChatShimmer` (streaming text effect), `UChatPalette` (chat embedded in a modal/drawer/palette), `UChatAttachment` (file chips, 4.13+).

Dependencies and data:

- Install `ai` + `@ai-sdk/vue` (+ `@comark/nuxt` for Nuxt Markdown rendering, or `@comark/vue` for Vue). Register `@comark/nuxt` in `modules` for Nuxt.
- `@nuxt/ui` declares `ai` as an optional peer (`^6 || ^7`); docs examples target AI SDK v7.
- Messages are AI SDK `UIMessage[]`: `{ id, role, parts }`; parts include text, reasoning, tool parts (`tool-<name>`), source/file parts. Use the guards `isTextUIPart`, `isReasoningUIPart`, `isToolUIPart` from `ai`. The `content` prop on `UChatMessage` is deprecated.
- Chat components do not parse Markdown; render text through Comark in `#part`/`#content` and sanitize untrusted content. The official skill uses `<Comark :markdown="...">`; some migration docs use `<Markdown :value="...">` — check the installed `@comark` version.
- Helpers from `@nuxt/ui/utils/ai`: `isPartStreaming`, `isToolStreaming`, `isToolApprovalPending`, `toFileUIParts` (4.13+).

Key APIs:

- `UChatMessages`: `messages`, `status` (`submitted | streaming | ready | error`), `shouldAutoScroll` (default false; opt in), `autoScroll` (true/Button props/false), `user`/`assistant` defaults, `compact`; slots `#part="{ part, index, message, streaming }"`, `#footer` for a sticky prompt (4.13+, replaces `spacing-offset`), `#indicator`; exposed `scrollToBottom()`, `scrollToMessage(id)`, `isAtBottom`.
- `UChatMessage`: `id`, `role`, `parts`, `variant`, `color` (4.8+), `side`, `actions` (Button props + `onClick(e, message)`), `compact`; slots `header`, `leading`, `files`, `body`, `content`, `part`, `actions`.
- `UChatPrompt`: `v-model` (string), `v-model:files` (4.13+), `v-model:queue` (4.13+), `status`, `error`, `submitOnEnter` (default true: Enter submits, Shift+Enter newline; false: Ctrl/Cmd+Enter submits), `accept`/`multiple`, `autofocus`, `autoresize`; emits `submit`, `close`, `send`, `remove`; slots `header`, `files`, `footer`, `body` (4.10+, replaces textarea), `leading`/`trailing`. There is no `actions` prop on ChatPrompt — use `#footer` for controls.
- `UChatPromptSubmit`: `status` defaults to ready; per-status defaults (ready: primary/solid arrow-up; submitted/streaming: neutral/subtle stop; error: error/soft reload); emits `stop`, `reload`.
- `UChatReasoning`: `text`, `streaming`, `duration`, `autoOpen` (default true), `autoCloseDelay` (500 ms; 0 disables), `shimmer`, `v-model:open`; default slot for a custom body.
- `UChatTool`: `text`, `suffix`, `streaming`, `loading`, `error`, `variant` (`inline` default / `card`), `actions` (4.10+, approval flows), `v-model:open`; `#actions` slot.
- `UChatPalette`: slots `default`, `prompt`; child ChatMessages render compact.

Streaming wiring: `useChat` from `@ai-sdk/vue` provides `messages`, `status`, `sendMessage`, `stop`, `regenerate`. The server pattern uses `streamText`, `convertToModelMessages`, `toUIMessageStream`, and `createUIMessageStreamResponse`.

Page pattern (adapted from the official chat layout):

```vue
<UDashboardPanel>
  <template #body>
    <UContainer class="flex-1 flex flex-col min-h-dvh">
      <UChatMessages :messages="messages" :status="status" should-auto-scroll class="flex-1">
        <template #part="{ part, message, streaming }">
          <UChatReasoning
            v-if="isReasoningUIPart(part)"
            :text="part.text"
            :streaming="isPartStreaming(part, streaming)"
          />
          <Comark
            v-else-if="isTextUIPart(part) && message.role === 'assistant'"
            :markdown="part.text"
          />
        </template>
        <template #footer>
          <UChatPrompt v-model="input" :status="status" @submit="onSubmit">
            <UChatPromptSubmit :status="status" @stop="stop()" @reload="regenerate()" />
          </UChatPrompt>
        </template>
      </UChatMessages>
    </UContainer>
  </template>
</UDashboardPanel>
```

Home/empty state: show a heading and `UChatPrompt`; on the first `sendMessage`, navigate to the chat page. Render `UChatMessages` even with zero messages when using `#footer`.

## Editor components (TipTap 3)

- `UEditor`: `v-model` accepts an HTML string, JSON content, or Markdown (or null); `content-type` infers `html` for strings and `json` for objects — set `'markdown'`/`'html'`/`'json'` explicitly when needed. Default extensions: StarterKit, Placeholder (when `placeholder` is set), Image, Mention, and Markdown when `content-type="markdown"`. Configure via `starter-kit`, `placeholder`, `image`, `mention`, `markdown`; add more with `extensions`; `:starter-kit="false"` gives a plain-text editor. Emits `update:modelValue`; exposes `editor`.
- `UEditorToolbar` (must be inside `UEditor`'s default slot): `layout` `fixed` (default), `bubble` (selection), or `floating` (empty lines); `items` are `EditorToolbarItem[]` (or arrays for groups) with `kind` (heading, link, image, blockquote, lists, taskList, codeBlock, horizontalRule, paragraph, undo/redo, clearFormatting, ...), `label`, `icon`, `onClick`, nested `items`, `slot`; `should-show` predicate; defaults neutral/ghost/primary/soft/sm.
- Menus: `UEditorSuggestionMenu` (`/`), `UEditorMentionMenu` (`@`), `UEditorEmojiMenu` (`:`), each with `items` and `char`; `suggestion` prop (TipTap matching, 4.7+); mention `ignore-filter` + `v-model:search-term` (4.4+).
- `UEditorDragHandle`: block drag/reorder; extends Button; emits `node-change`/`hover`.
- Install `@tiptap/core`, `@tiptap/vue-3`, `@tiptap/pm`, and any extension packages you import directly (UEditor already brings TipTap + StarterKit).

Editor pattern:

```vue
<UEditor
  v-slot="{ editor }"
  v-model="content"
  content-type="markdown"
  placeholder="Write, type '/' for commands..."
  :ui="{ base: 'p-4 sm:p-14', content: 'max-w-4xl mx-auto' }"
>
  <div class="sticky top-0 z-10 flex justify-end gap-2 border-b bg-default py-2">
    <UEditorToolbar :editor="editor" :items="toolbarItems" />
  </div>
  <UEditorSuggestionMenu :editor="editor" :items="suggestionItems" />
  <UEditorMentionMenu :editor="editor" :items="mentionItems" />
  <UEditorDragHandle :editor="editor" />
</UEditor>
```

SSR/hydration: if Prosemirror throws duplicate-plugin errors, add `@nuxt/ui > prosemirror-state`, `-transform`, `-model`, `-view`, `-gapcursor` to Vite `optimizeDeps.include`. Collaboration/Y.js setup belongs in `onMounted`; disable StarterKit undo/redo when using Y.js. Sanitize stored/rendered HTML and configure link/image validation before publishing user content.

## Charts

`UChart` is built on TanStack Charts v1 (install `@tanstack/charts`, an optional peer `^1`). It renders SVG on the server.

- Props: `type` (`line` default, `area`, `bar`, `donut`), `data`, `index` (x-axis key / donut label), `categories` (series keys or `{ key, label, color }`; for a donut the first category supplies values), `colors`, `stacked`, `curve`, `points`, `grid`, `x-axis`/`y-axis`, `x-label`/`y-label`, `legend`, `format(value)` (axis + tooltip), `tooltip`, `transition`, `thickness` (donut, 24), `height` (300 default) / `aspect-ratio` / `width` / `initial-width` (640), `aria-label`/`aria-description`, `definition`, `ui`.
- Slots: `#tooltip="{ title, rows, points }"`, `#center` (donut). Events: `select`, `focusChange`, `focusGroupChange`.
- Series colors come from `--ui-chart-1..6` (4.12+); define `--ui-chart-*` in CSS to rebrand. More series than colors repeat as lighter tints.
- SSR: fixed `height` hides the chart until measured; use `aspect-ratio` to render immediately on the server. Always supply `aria-label` for meaningful charts.

```vue
<UChart
  type="bar"
  :data="data"
  index="month"
  :categories="[{ key: 'revenue', label: 'Revenue' }]"
  :format="v => currency.format(v)"
  aria-label="Monthly revenue"
/>
```

## Pitfalls

- Chat: `status` and message parts drive the UI; use the AI SDK guards for part types; `should-auto-scroll` is opt-in; sanitize Markdown. Use `parts`, not `content`.
- Chat prompt: submissions while `submitted`/`streaming` are ignored unless queued; setting `error` disables the textarea.
- Editor: call `vue-tsc`/build after load; floating menus reflow — tune `update-delay`/`resize-delay`; use `should-show` to limit toolbars.
- Charts: prefer `aspect-ratio` for SSR-visible charts; a `definition` prop overrides `data`/`index`/`categories` and its own tooltip wins.

## Sources

- [Chat layout (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/chat)
- [Editor layout (official skill)](https://ui.nuxt.com/.well-known/skills/nuxt-ui/references/layouts/editor)
- [Chat](https://ui.nuxt.com/docs/components/chat), [ChatMessages](https://ui.nuxt.com/docs/components/chat-messages), [ChatMessage](https://ui.nuxt.com/docs/components/chat-message), [ChatPrompt](https://ui.nuxt.com/docs/components/chat-prompt), [ChatPromptSubmit](https://ui.nuxt.com/docs/components/chat-prompt-submit)
- [ChatReasoning](https://ui.nuxt.com/docs/components/chat-reasoning), [ChatTool](https://ui.nuxt.com/docs/components/chat-tool), [ChatPalette](https://ui.nuxt.com/docs/components/chat-palette), [ChatAttachment](https://ui.nuxt.com/docs/components/chat-attachment), [ChatShimmer](https://ui.nuxt.com/docs/components/chat-shimmer)
- [Editor](https://ui.nuxt.com/docs/components/editor), [EditorToolbar](https://ui.nuxt.com/docs/components/editor-toolbar), [EditorSuggestionMenu](https://ui.nuxt.com/docs/components/editor-suggestion-menu), [EditorMentionMenu](https://ui.nuxt.com/docs/components/editor-mention-menu), [EditorDragHandle](https://ui.nuxt.com/docs/components/editor-drag-handle)
- [Chart](https://ui.nuxt.com/docs/components/chart)
- [Chat template](https://ui.nuxt.com/templates/chat), [Editor template](https://ui.nuxt.com/templates/editor)
