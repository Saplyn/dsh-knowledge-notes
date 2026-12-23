# dsh-knowledge-notes

A persistent, user-global knowledge base for DeepSeek Harness (DSH).

DSH sessions constantly learn from official documentation. This repository keeps
that reusable knowledge in one place, so future sessions can apply what earlier
sessions studied instead of starting from zero. It is plain Markdown plus Git
history; the optional dsh-knowledge plugin supplies the `/learn` skill. The
local checkout is normally
`~/.dshlyn/knowledge`. This is the checkout root, not its inner topic folder.

**This file is for humans.** If you are an AI agent, read
[AGENT_README.md](AGENT_README.md) instead.

## What it does

- Stores project-agnostic notes about languages, libraries, tools, and
  engineering practices. The current domains include Rust, Tauri, SQL/SQLite,
  web development, Tailwind CSS, Vue, Nuxt, Nuxt UI, TypeScript, Vite, and Git
  conventions.
- Gives agents a choice of two ways to find notes: the optional
  [dsh-knowledge plugin](https://github.com/Saplyn/dsh-knowledge-plugin)
  or the standalone [router](AGENTS.md). Both keep the Markdown files
  as the source of truth.
- Provides the `/learn` skill through the optional dsh-knowledge plugin. Ask the
  agent to learn something and it researches official sources, writes focused
  notes, updates the indexes, commits, and pushes.
- Refreshes stale notes when a project uses a materially newer version of a
  covered library or tool, before the agent relies on the old notes.
- Keeps this knowledge separate from project-specific memory. Project
  architecture, internal APIs, and deployment details belong in that project's
  own notes, not here.

## Install

Clone the store with Git. If you plan to publish your own edits, clone your
fork instead. The examples use a shell with symlink support (Linux, macOS,
or WSL); an agent with direct file access can also read the notes as-is.

```bash
mkdir -p ~/.dshlyn
git clone https://github.com/Saplyn/dsh-knowledge-notes.git ~/.dshlyn/knowledge
```

If the target is already a checkout, use `git pull --ff-only` there instead.
If upgrading an older installation, move the entire checkout including `.git`
via a temporary sibling directory first; do not clone into its topic folder.
Retarget existing symlinks and re-open any editor using the previous checkout.
The `/learn` skill is supplied by the dsh-knowledge plugin, so this store does
not need a `~/.dsh/skills` link. If you previously linked that path to the
store's `skills` directory or `skills/learn`, remove that link.

### Option A: DSH with the dsh-knowledge plugin

Clone the [plugin repository](https://github.com/Saplyn/dsh-knowledge-plugin#install)
separately from this notes checkout. In DSH Web, open **Plugins → Add plugin**
and select the plugin directory. It provides `/learn` and reads
`~/.dshlyn/knowledge` by default. Open
**Knowledge** in the sidebar to search notes, browse by domain, inspect sources
and see validation issues. The panel is read-only; agent tools can also
validate and save notes. The plugin never runs Git or publishes anything.

**Switching bases:** in **Knowledge → Knowledge base**, enter a physical
checkout directory containing `INDEX.md` and `knowledge/` (absolute path or
`~/...`), then select **Switch base**. This affects all sessions of the profile,
including `/learn`. **Use default → Switch base** clears the override. For a
machine-specific default, set `DSH_KNOWLEDGE_ROOT` before launching DSH.
Switching selects files in place; it does not clone, move, or publish them.

| Provided by | Interface | Purpose |
|---|---|---|
| Plugin | `knowledge_status` | Active root, write setting, domains, counts and validation issues |
| Plugin | `knowledge_search` | Find topic IDs and matching sections by keywords or domain |
| Plugin | `knowledge_read` | Read a topic, section or domain guide, with metadata and revision |
| Plugin | `knowledge_update` | Preview and save a topic, update both index entries and add supplied resource links; absent in read-only mode |
| Plugin | [`/learn`](https://github.com/Saplyn/dsh-knowledge-plugin/blob/main/skills/learn/SKILL.md) | Research, use the plugin for validated saves, verify results and follow the selected store's Git policy |

The plugin and this repository are separate. Switching bases does not install
skills; `/learn` comes from the plugin unless a project, custom, or user skill
overrides it.

Ask the agent to run `knowledge_status` and read a known topic. Once verified,
if `~/.dsh/AGENTS.md` is a symlink to this store's `AGENTS.md`, move just that
link aside as a backup. The plugin then supplies routing guidance in sessions
with its tools. No `~/.dsh/skills` link is needed. Start a fresh session to
check the switch.

### Option B: DSH without the plugin

If the path is free, link the standalone router (or merge its instructions
into your existing global instructions):

```bash
ln -s ~/.dshlyn/knowledge/AGENTS.md ~/.dsh/AGENTS.md
```

Start a new session. The router points agents to [INDEX.md](INDEX.md), then
the relevant domain and topic files. To roll back from the plugin, restore
the original router link or use the command above, then disable the plugin.
No conversion, database, or plugin-specific export is required.

## Use

Ask the agent to learn something in natural language; with the plugin installed,
`/learn` is also available:

```text
/learn Rust patterns
```

```text
learn the current Vue Router API
```

The agent will research current official documentation, write or update notes
under `knowledge/<domain>/`, update the indexes, and commit the result. You can
also ask the agent to update a specific note or to re-check a version.

You do not need a special command to recall knowledge. For substantive work on
a covered technology, the global router makes the agent read the relevant
domain notes before planning or editing code.

The files remain ordinary Markdown. With the plugin installed, agents must
use `knowledge_update` rather than editing topic or index files manually.
Humans editing externally should verify links and run `knowledge_status`
before publication. If a topic or either index changed since preview, the
agent must reconcile and preview again.

## How updates work

- With the plugin installed, explicit learning requests are written through its
  `learn` skill; without it, follow [AGENT_README.md](AGENT_README.md).
- If a project uses a major version or several minor releases newer than a
  note's documented version, the agent checks current official docs and
  refreshes the stale note before relying on it.
- A directly verified factual error in a note may be corrected immediately.
- The agent following this store's `/learn` workflow reviews, commits and
  pushes its intended changes separately from the plugin. If a push fails,
  the commit remains local for a retry.
- Commit messages follow Conventional Commits 1.0.0 (documented in the
  [Git notes](knowledge/git/README.md)). History rewrites and force-pushes
  happen only when you explicitly request them.
- The repository is public. Do not ask this store to learn secrets, credentials,
  or confidential project internals.

## Repository layout

```text
~/.dshlyn/knowledge/
├── README.md              # this human guide
├── AGENT_README.md        # agent-facing conventions and maintenance
├── AGENTS.md              # standalone router for external wiring
├── INDEX.md               # domain → location map
└── knowledge/
    └── <domain>/
        ├── README.md      # scope and topic index
        └── <topic>.md     # focused, curated notes
```

The current domain notes are:

| Domain | Notes |
|---|---|
| Tauri | [Tauri README](knowledge/tauri/README.md) — Rust and webviews, frontend integration, IPC, permissions, distribution |
| Rust | [Rust README](knowledge/rust/README.md) — language, ownership, errors, patterns, async, Cargo, unsafe, edition 2024, resources |
| SQL / SQLite | [SQL README](knowledge/sql/README.md) — SQL fundamentals, design/indexing, SQLite, extensions (FTS5, R*Tree, Vec1), Rust/Python/JS/Go bindings |
| Git | [Git README](knowledge/git/README.md) — Conventional Commits, commit types and scopes, breaking changes, footers, SemVer mapping |
| Web development | [Web README](knowledge/web/README.md) — runtimes and packages, testing, browser automation, visuals, naming; links to the stack domains below |
| Tailwind CSS | [Tailwind CSS README](knowledge/tailwindcss/README.md) — v4 setup, theme, variants, custom styles, migration |
| Vue | [Vue README](knowledge/vue/README.md) — Vue 3, Router, Pinia, components, composables, reactivity, SSR |
| Nuxt | [Nuxt README](knowledge/nuxt/README.md) — app structure, data fetching, server routes, rendering |
| Nuxt UI | [Nuxt UI README](knowledge/nuxt-ui/README.md) — components, theming, forms/tables/overlays/layouts, tooling |
| TypeScript | [TypeScript README](knowledge/typescript/README.md) — types, tsconfig, TS 7, tooling compatibility |
| Vite | [Vite README](knowledge/vite/README.md) — dev server, config, env, build, plugins |

## Using it with another agent

The knowledge is plain Markdown, so other agents can read it directly. Point
your agent's global instruction loader at `AGENTS.md` (or copy its rules), and
give it access to `INDEX.md` and `knowledge/`. The `/learn` workflow is shipped
as a DSH skill by the
[plugin](https://github.com/Saplyn/dsh-knowledge-plugin/blob/main/skills/learn/SKILL.md);
other agents can read that SKILL.md and follow it manually if they have
equivalent tools.

## Using it as your own

This is a personal knowledge base, but the structure is portable. Fork the
repository, change the remote, and let your own DSH sessions grow it. The
content is ordinary Markdown, so you can remove domains, add your own, or edit
the router. Select the new root in the plugin or point your standalone
instruction loader at that checkout. Review your fork's publication policy and
remote before allowing an agent to push.

Agent-facing conventions and maintenance rules are in
[AGENT_README.md](AGENT_README.md).
