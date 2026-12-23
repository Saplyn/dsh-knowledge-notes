# Nuxt UI: Theme Studio, Ask, and agent tooling

> Last verified: 2026-12-20 · Applies to: Nuxt UI v4 and its official website · Status: verified
> Sources: [Theme Studio](https://ui.nuxt.com/theme), [Studio source](https://github.com/nuxt/ui/blob/v4/docs/app/pages/theme.vue), [Design System](https://ui.nuxt.com/docs/getting-started/theme/design-system), [Skills](https://ui.nuxt.com/docs/getting-started/ai/skills), [MCP](https://ui.nuxt.com/docs/getting-started/ai/mcp), [llms.txt](https://ui.nuxt.com/llms.txt)

Use [the main Nuxt UI note](nuxt-ui.md) for installation, theming, and components. The package, documentation site, and skill can update independently. Verify component APIs against the project's installed version.

## Theme Studio: design in the browser, commit the theme in code

1. Open [Theme Studio](https://ui.nuxt.com/theme). Start with a preset or set colors, typography, icons, radius, and component defaults. Check both light and dark modes in the component grid and a preview close to the target app.
2. Use **Export** to capture what changed. Treat the output as a starting point: put palette and font tokens in Tailwind's CSS `@theme`, semantic color mappings and global component overrides in `app.config.ts` for Nuxt (or the `@nuxt/ui/vite` plugin's `ui` options for Vue), and CSS variable overrides where appropriate. Use per-instance `ui`/`class` for local exceptions.
3. Review the diff and test contrast, focus, disabled states, and responsive layouts in the real app. The studio preview isn't a substitute for that.

## Official usage skill: conventions and component selection

The [published skill index](https://ui.nuxt.com/.well-known/skills/index.json) lists one official `nuxt-ui` skill with an entry point ([SKILL.md](https://ui.nuxt.com/.well-known/skills/nuxt-ui/SKILL.md)) and references: `components.md`; guidelines for `component-selection`, `conventions`, `design-system`, and `forms`; layouts for `landing`, `dashboard`, `docs`, `chat`, and `editor`; and recipes for `auth`, `data-tables`, `navigation`, and `overlays`. Read only the references relevant to the task: design system for branding, component selection for choosing an overlay or input, and recipes for forms, tables, navigation, or layouts. For theme slot names, check the installed project's generated theme files (`.nuxt/ui/` for Nuxt or `node_modules/.nuxt-ui/ui/` for Vue).

Install with the skills CLI (35+ agents, including Cursor, Claude Code, Codex, Windsurf, and Cline):

```bash
npx skills add nuxt/ui
npx skills add nuxt/ui --agent cursor
npx skills add nuxt/ui --global
npx skills add https://ui.nuxt.com   # if GitHub is slow
```

Reading the public skill doesn't require installing it. The skill's core rules: always wrap in `UApp`, use semantic colors (`text-default`, `bg-elevated`, ...) rather than raw palette colors, read generated theme files for slot names, override priority is `ui`/`class` prop → global config → theme defaults (with `UTheme` between global config and the props), and icons use `i-{collection}-{name}`.

## Browser Ask vs. terminal access

- **Ask** is the site's interactive chat. The site home and Theme Studio show the button on desktop. Use that UI for natural-language help while designing. A user-provided browser capture showed a complete SSE-style response: composable search and documentation lookup, then streamed answer text and a `[DONE]` marker. That confirms the browser flow worked in that capture.
- **The browser chat route is not the public integration.** A plain terminal POST with an empty JSON body to the site's `/api/ai` returned HTTP 403 (re-checked 2026-12-20); a GET returned 404. The successful browser request included a human-verification header. The requests also differed in other ways, so this doesn't isolate the exact reason for the 403. Don't replay or store browser verification values or rely on this internal route from scripts.
- **MCP is the supported programmatic integration.** Connect a Streamable HTTP MCP client to `https://ui.nuxt.com/mcp`. A plain GET returned HTTP 405 and a JSON-RPC `initialize` POST with the appropriate MCP headers returned HTTP 200 (both re-checked 2026-12-20).
  - Tools: `search-components`, `search-composables`, `search-icons`; `get-component` (with `sections`: `usage`, `examples`, `api`, `theme`, `changelog`), `get-component-metadata` (props, slots, events; `full: true` for raw prop schemas); `search-documentation`, `get-documentation-page` (with `headings`); `list-templates`, `get-template`; `list-examples`, `get-example`; `get-migration-guide`.
  - Also exposes MCP resources (components, composables, examples, templates, documentation pages) and guided prompts.
  - Limit exposed tools with the optional `X-MCP-Tools` header, a comma-separated list of exact kebab-case names (no header = all, empty = none).
  - Setup guides cover Claude Code (`claude mcp add --transport http nuxt-ui https://ui.nuxt.com/mcp`), Cursor, VS Code, Windsurf, ChatGPT connectors, and other clients.
  - Prefer `get-component-metadata` for props/slots/events and targeted `get-component` sections for examples or themes. MCP provides component, composable, icon, template, documentation, example, and migration lookup; it is not the same as the browser chatbot.
- **No MCP client?** Fetch [llms.txt](https://ui.nuxt.com/llms.txt) for the documentation index and follow its raw Markdown links (e.g. [Button](https://ui.nuxt.com/raw/docs/components/button.md)). Any documentation page has a Markdown version by appending `.md` to its URL or sending `Accept: text/markdown`; [sitemap.md](https://ui.nuxt.com/sitemap.md) lists every page, [llms-full.txt](https://ui.nuxt.com/llms-full.txt) is the full corpus, and [openapi.json](https://ui.nuxt.com/openapi.json) describes the public endpoints. This is simpler than fetching the whole corpus or calling the chat backend.
