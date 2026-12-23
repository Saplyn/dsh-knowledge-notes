# SQL and SQLite

> Last verified: 2026-12-17 · Applies to: SQL fundamentals and SQLite 3.55.0 · Status: verified
> Sources: [SQLite](https://sqlite.org/index.html), [SQLite SQL syntax](https://sqlite.org/lang.html), [SQLite documentation](https://sqlite.org/docs.html), [PostgreSQL SQL reference](https://www.postgresql.org/docs/current/sql.html), [Use The Index, Luke](https://use-the-index-luke.com/)

This domain covers SQL as a query language and SQLite as an embedded database
engine. It includes SQLite extensions and SQLite use from common programming
languages.

SQLite-specific notes live here rather than in language domains because driver
choice, connection setup, PRAGMAs, and extension availability are engine
concerns. The SQL notes use SQLite syntax as the common baseline and call out
places where SQLite differs from other engines; check the target engine's
documentation before relying on a non-portable feature.

The [SQLite official website](https://sqlite.org/index.html) is the reference
for SQLite. SQLite does have extensions; see
[sqlite-extensions.md](sqlite-extensions.md).

## Current environment

- Latest official SQLite release: 3.55.0 (2026-12-07). Local `sqlite3` CLI:
  3.54.1.
- Local SQLite embedded in runtimes: Node.js 26.13.1 and Python 3.14.10 report
  SQLite 3.54.1; Bun 1.4.4 reports 3.53.4. Embedded copies often lag.
- Node.js 26 marks its built-in `node:sqlite` module as a release candidate.
- Local Node, Bun, and Python builds have FTS5 and R*Tree enabled; JSON
  functions are built into modern SQLite.
- Other local runtimes: Rust 1.100.1, Deno 2.9.8, Go 1.27.4.
- Check the runtime actually in use:

  ```sql
  SELECT sqlite_version();
  SELECT sqlite_compileoption_used('ENABLE_FTS5');
  SELECT sqlite_compileoption_used('ENABLE_RTREE');
  PRAGMA compile_options;
  ```

## Topic index

| Topic | Use it for |
|---|---|
| [sql-fundamentals.md](sql-fundamentals.md) | SELECT, joins, GROUP BY, NULL semantics, CTEs, window functions, writes, SQLite syntax differences |
| [sql-design.md](sql-design.md) | Schema and constraints, indexes, query plans, transactions, migrations, security, bulk operations |
| [sqlite.md](sqlite.md) | SQLite engine model, types and STRICT tables, PRAGMAs, WAL/concurrency, CLI, backups, gotchas |
| [sqlite-extensions.md](sqlite-extensions.md) | Official and third-party extensions, FTS5, R*Tree, JSON, ICU, loading and security |
| [sqlite-rust.md](sqlite-rust.md) | SQLx 0.9 and rusqlite 0.44: connection setup, queries, migrations, transactions, offline mode |
| [sqlite-python.md](sqlite-python.md) | Stdlib `sqlite3`: transactions, connection pragmas, rows, threads, extension loading, SQLAlchemy |
| [sqlite-javascript.md](sqlite-javascript.md) | Node `node:sqlite`, Bun `bun:sqlite`, better-sqlite3, Deno, sync APIs and type conversion |
| [sqlite-go.md](sqlite-go.md) | `database/sql` with modernc or mattn, DSN pragmas, connection pool, transactions, build tags |

## Language bindings at a glance

| Language | Main options |
|---|---|
| Rust | [SQLx](sqlite-rust.md) 0.9.1 (async, compile-time checked macros, migrations); [rusqlite](sqlite-rust.md) 0.44.0 (sync, direct) |
| Python | Stdlib [`sqlite3`](sqlite-python.md) (SQLite 3.54.1 here); SQLAlchemy 2.1.10 for ORM use |
| JavaScript/TypeScript | Node [`node:sqlite`](sqlite-javascript.md) (Node 26, release candidate); Bun `bun:sqlite`; better-sqlite3 13.2.0; Deno Node compatibility |
| Go | [`modernc.org/sqlite`](sqlite-go.md) 1.64.0 (pure Go); `mattn/go-sqlite3` 1.14.55 (CGO) |
| Other | C/C++ direct C API; Java/Kotlin SQLite JDBC; C#/.NET `Microsoft.Data.Sqlite`; Android's built-in SQLite |

## Related domains

- [Rust](../rust/README.md) — language and tooling conventions; SQLite-specific
  Rust guidance is in [sqlite-rust.md](sqlite-rust.md).
- [Web development](../web/README.md) and its stack domains — Node/Bun/Deno,
  with [Vue](../vue/README.md), [Nuxt](../nuxt/README.md),
  [Nuxt UI](../nuxt-ui/README.md), [Tailwind CSS](../tailwindcss/README.md),
  [TypeScript](../typescript/README.md), and [Vite](../vite/README.md); the
  JavaScript SQLite guidance is in [sqlite-javascript.md](sqlite-javascript.md).
- [Git](../git/README.md) — repository and commit conventions.

## Not covered yet

- PostgreSQL, MySQL, and SQL Server dialect and administration differences
- ORM deep dives (Diesel, SeaORM, SQLAlchemy, Drizzle, Prisma)
- Browser SQLite/WASM and OPFS persistence
- Advanced third-party extensions such as SpatiaLite and sqlite-vec
