# Python Standard Library Essentials (3.11–3.15)

> Last verified: 2026-12-30 · Applies to: Python 3.11–3.15 (latest 3.15.3; 3.14.11 bugfix; 3.13.18/3.12.16/3.11.18 security-only) · Status: verified
> Sources: [Python standard library](https://docs.python.org/3/library/), [What's new in 3.15](https://docs.python.org/3/whatsnew/3.15.html), [What's new in 3.14](https://docs.python.org/3/whatsnew/3.14.html), [What's new in 3.13](https://docs.python.org/3/whatsnew/3.13.html), [What's new in 3.12](https://docs.python.org/3/whatsnew/3.12.html), [What's new in 3.11](https://docs.python.org/3/whatsnew/3.11.html)

The high-value stdlib modules, what to use each for, and version changes from the 3.11–3.15
release notes. Language semantics live in [language.md](language.md); SQLite transaction,
pragma, and threading depth is in [SQLite from Python](../sql/sqlite-python.md). "3.15" items
require the current release and are absent from the local 3.14.10 interpreter.

## Files, paths, and temp files

- `pathlib` is the default filesystem API: `p = Path("data") / "x.txt"`, `p.read_text(encoding="utf-8")`,
  `p.write_text(text, encoding="utf-8")`, `p.open(...)`, `p.iterdir()`, `p.glob("**/*.py")`,
  `p.rglob(...)`, `p.mkdir(parents=True, exist_ok=True)`, `p.resolve(strict=False)`,
  `p.is_relative_to(...)`, `p.with_suffix(".json")`, `p.relative_to(root, walk_up=True)` (3.12).
  Added: `Path.walk()` (3.12), `Path.from_uri()` + `PurePath.full_match()` (3.13), `Path.copy()`,
  `copy_into()`, `move()`, `move_into()` and `Path.info` (3.14), `Path.mkdir(parent_mode=)` (3.15).
  `is_reserved()` was removed in 3.15 (use `os.path.isreserved()`). Relative paths depend on the
  process CWD; prefer `Path(__file__).parent` or an explicit absolute root.
- `os`/`os.path`: `os.environ`/`os.getenv`, `os.scandir`, `os.replace` (atomic replace),
  `os.makedirs(exist_ok=True)`, `os.process_cpu_count()` (3.13), `os.reload_environ()` (3.14);
  `os.path` for string/legacy paths (`splitroot` 3.12, `isreserved` 3.13). Use `os` for env,
  file descriptors, processes and platform checks; `pathlib` for path manipulation.
- `shutil`: `copy2` (preserves metadata), `copytree`, `rmtree(onexc=...)` (3.12; replaces
  deprecated `onerror`), `which`, `make_archive`, `disk_usage`. For atomic writes, write a temp
  file in the same directory and `os.replace()` it into place.
- `tempfile`: `TemporaryDirectory()` and `NamedTemporaryFile(delete_on_close=...)` (3.12) as
  context managers, `mkstemp`, `gettempdir`, `SpooledTemporaryFile`. On Windows an open temp file
  cannot be reopened by name; prefer `TemporaryDirectory` plus a normal file.
- Compression: `gzip`, `bz2`, `lzma`, `zipfile`, `tarfile`; `compression.zstd` added in 3.14
  (PEP 784). Third-party `zstandard` only when supporting older Pythons.

## CLI, serialization, and text

- `argparse`: `ArgumentParser`; `add_argument("--count", type=int, choices=..., default=...)`,
  `nargs`, `action="store_true"`, `BooleanOptionalAction` for `--flag/--no-flag`, subparsers;
  `parse_args(argv)` raises `SystemExit` on error, `parse_known_args()` tolerates extras. 3.13
  `deprecated=` marks options/subcommands; 3.14 adds colored help and `suggest_on_error`; 3.15
  enables suggestions by default and infers `dest` from a single-dash long option when both forms
  are given (pass `dest=` to keep old behavior). Give `main(argv=None)` and pass `argv` so tests
  can call it. For rich multi-command CLIs, `click`/`typer` are usually better; argparse stays
  best for zero-dependency single scripts.
- `json`: `loads`/`dumps` and `load`/`dump`; `indent`, `sort_keys`, `ensure_ascii=False`,
  `default=` for custom types; `object_hook`/`object_pairs_hook`; `array_hook` (3.15). It outputs
  `NaN`/`Infinity` by default (non-standard; set `allow_nan=False` for strict JSON). `python -m
  json` (3.14) replaces the soft-deprecated `json.tool`. For speed use `orjson`/`msgspec`, for
  validation `pydantic`, for YAML `PyYAML`.
- `tomllib` (3.11): read-only TOML parser; `tomllib.load(f)` needs a binary file (open with
  `"rb"`), `tomllib.loads(s)`; raises `TOMLDecodeError`; TOML 1.1 support in 3.15. For writing or
  editing TOML use `tomli-w` (write) or `tomlkit` (style-preserving).
- `csv`: `reader`/`writer`, `DictReader`/`DictWriter`; always open files with `newline=""`;
  `QUOTE_NOTNULL`/`QUOTE_STRINGS` (3.12) distinguish `None` from `""`; `field_size_limit()`;
  `Sniffer` for dialects. For large or typed tabular data use pandas/polars.
- `re`: compile once with `re.compile`; use `.search`, `.fullmatch`, `.prefixmatch` (3.15;
  `.match` is soft-deprecated), `.finditer`, `.sub`; raw strings `r"..."`; flags `re.IGNORECASE`,
  `MULTILINE`, `DOTALL`, `VERBOSE`, `ASCII`; atomic groups `(?>...)` and possessive quantifiers
  `*+`/`++`/`?+` (3.11); `\z` (3.14); `re.PatternError` (3.13; `re.error` alias). Pitfalls: `match`
  is prefix-only, nested quantifiers can backtrack catastrophically, and regex is not a parser
  for HTML/JSON.

## Dates and time

- `datetime`: `datetime.now(tz)`, `date.today()`, `datetime.fromisoformat`/`date.fromisoformat`
  (expanded in 3.11), `strftime`/`strptime`, `timedelta`; `datetime.UTC` (3.11) is the UTC alias;
  `date.strptime`/`time.strptime` added in 3.14. Prefer timezone-aware UTC internally and convert
  at display edges; comparing naive and aware datetimes raises `TypeError`; `utcnow()` and
  `utcfromtimestamp()` are deprecated since 3.12. 3.15 `strptime` raises `ValueError` for `%d`
  without a year. `python-dateutil` for fuzzy parsing and recurrences.
- `zoneinfo`: `ZoneInfo("Europe/Berlin")` (3.9+) uses IANA keys and handles DST; declare the
  `tzdata` package on Windows/minimal images without a system tz database. Avoid `pytz` in new
  code. Use `time.monotonic()`/`time.perf_counter()` for durations and benchmarks, never wall clock.

## Data structures and iteration

- `collections`: `deque` (O(1) ends, `maxlen`), `defaultdict` (factory called on missing; `d[k]`
  inserts), `Counter` (`most_common()`, `total()` 3.10, symmetric difference `c ^ d` 3.15),
  `namedtuple`, `ChainMap`, `OrderedDict` (rare; plain dict is ordered), `collections.abc` ABCs.
  Start with `dict`/`list`/`set`; use `.get()` when a missing-key insert is unwanted.
- `itertools`: lazy, single-use: `chain`/`chain.from_iterable`, `islice`, `groupby` (sort first),
  `batched` (3.12; `strict=` 3.13), `pairwise` (3.10), `product`/`combinations`/`permutations`,
  `accumulate`, `zip_longest`, `tee`, `repeat`, `count`. `more-itertools` for extras.
- `functools`: `lru_cache`/`cache` (pure functions, hashable args), `cached_property` (lock-free
  since 3.12), `wraps`, `partial` (`Placeholder` 3.14; a method descriptor since 3.14), `reduce`
  (`initial=` keyword 3.14), `singledispatch`/`singledispatchmethod`, `total_ordering`,
  `cmp_to_key`. Avoid caching bound methods (keeps `self` alive) or side-effectful functions.
- `heapq`/`bisect`: `heapq` is a min-heap (`heappush`, `heappop`, `heapify`, `heapreplace`,
  `nlargest`/`nsmallest`); 3.14 adds `heappush_max`, `heappop_max`, `heapify_max`,
  `heapreplace_max`, `heappushpop_max`. `bisect_left`/`bisect_right`/`insort` maintain sorted
  lists (`key=` 3.10). Use `sortedcontainers` for balanced trees or ordered maps.
- `dataclasses`: see [language.md](language.md) for decorator options; `field(default_factory=...)`,
  `frozen`/`slots`/`kw_only`, `asdict`, `replace`, `fields`; 3.14 `field(doc=...)`; 3.15
  `MISSING`/`KW_ONLY` sentinels. Use `pydantic`/`attrs` for validation or converters.

## Enums, context managers, and imports

- `enum`: `Enum` for named constants, `StrEnum` (3.11) for values stored as strings, `IntEnum`
  for int interop, `Flag`/`IntFlag` (`boundary=` 3.11) for bit flags; `auto()`, `@unique`,
  `@verify` (3.11), `EnumType` (3.11), public `EnumDict` (3.13). Members are singletons: compare with `is`.
- `contextlib`: `contextmanager`/`asynccontextmanager`, `suppress`, `nullcontext`, `ExitStack`
  (dynamic cleanup), `closing`, `chdir` (3.11), `redirect_stdout`/`redirect_stderr`. 3.15:
  `ExitStack` accepts descriptor-based enter/exit, and generator/coroutine functions decorated
  with `contextmanager` stay open across iteration/await.
- `importlib`: `importlib.import_module("pkg.mod")`, `importlib.util.find_spec`. `importlib.metadata`:
  `version("pkg")`, `metadata("pkg")`, `entry_points(group="...")`, `packages_distributions()`;
  3.15 raises `MetadataNotFound` when a metadata directory lacks a metadata file.
  `importlib.resources`: `files("pkg").joinpath("data.txt").read_text(encoding="utf-8")`,
  `as_file()` for a real path; 3.13 allows directory/multi-argument access and un-deprecates the
  helpers; the `package=` argument of `files()` was removed in 3.15. For plugins prefer
  `entry_points` over custom scanning.

## Logging, subprocess, and concurrency

- `logging`: `logging.getLogger(__name__)` per module; configure once at the entry point
  (`logging.basicConfig(level=..., format=...)` or `dictConfig`); use handlers/formatters and
  `logger.exception()` in `except` blocks; avoid `print` for application logs. 3.15 deprecates
  module `__version__` attrs; custom handlers' `strm` argument is removed in 3.16 (use `stream=`).
  `structlog` or `loguru` for structured/friendlier logging.
- `subprocess`: `subprocess.run([sys.executable, "script.py", arg], check=True,
  capture_output=True, text=True, timeout=...)`; `Popen` for streaming/interactive; pass `cwd`
  and `env`; avoid `shell=True` unless the command string is trusted (injection risk); use list
  arguments and `sys.executable` to stay in the same interpreter.
- `concurrent.futures`: `ThreadPoolExecutor` (I/O), `ProcessPoolExecutor` (CPU), and
  `InterpreterPoolExecutor` (3.14); `submit`/`map`/`as_completed`/`wait`; exceptions surface on
  `.result()` or iteration. Process pools need picklable module-level functions and an
  `if __name__ == "__main__":` guard; `forkserver` is the default start method on Unix except
  macOS since 3.14; default worker count uses `os.process_cpu_count()` since 3.13.
- `asyncio`: `asyncio.run(main())`, `create_task`, `TaskGroup` (3.11; preferred over bare
  `gather`, cancels siblings and raises `ExceptionGroup`), `asyncio.timeout()` (3.11),
  `to_thread()` (3.9), `gather`, `Runner`; `TaskGroup.cancel()` 3.15. The event loop is
  single-threaded: never block it with sync I/O. Policy system deprecated 3.14/removed 3.16.
  Use `httpx`/`aiohttp` for async HTTP; stdlib `urllib.request` is fine for simple sync requests.

## Security, IDs, numbers, and tests

- `hashlib`/`secrets`: `hashlib.sha256(data).hexdigest()`, `hashlib.file_digest(f, "sha256")`
  (3.11), `hmac.new(key, msg, "sha256")` + `hmac.compare_digest()`; `secrets.token_urlsafe(32)`,
  `token_hex`, `choice` for tokens/passwords; use `secrets`/`os.urandom`, never `random`, for
  security values. Store passwords with `hashlib.scrypt` or `argon2-cffi`/`bcrypt`, not SHA-256.
- `uuid`: `uuid4()` random, `uuid7()` time-ordered (3.14; Unix-ms prefix, good for DB keys),
  `uuid5(NAMESPACE_DNS, name)` deterministic, `NIL`/`MAX` (3.14); store as `str`, 16-byte `bytes`
  or `UUID`; CLI `python -m uuid` (3.12; `--count` 3.14). Avoid `uuid1` where MAC privacy matters.
- `statistics`: `mean`, `median`, `mode`, `stdev`, `variance`, `quantiles`, `correlation`,
  `linear_regression`, `fmean`; `kde`/`kde_random` 3.13. Good for small samples; use NumPy/pandas
  for large arrays.
- `decimal`/`fractions`: `Decimal("0.1")` (from `str`, not `float`), `localcontext()`/`getcontext().prec`,
  `ROUND_HALF_UP`; `Decimal.from_number()` 3.14. `Fraction(1, 3)` for exact rationals
  (`from_number` 3.14; `as_integer_ratio` input 3.14). Use Decimal for money/tax; float for
  scientific work.
- `unittest`: `TestCase`, `unittest.mock` (`patch`, `MagicMock`), `python -m unittest discover`;
  `--durations=N` 3.12; colored output and `assertHasAttr`/`assertIsSubclass`/`assertStartsWith`
  (plus `assertNot*` variants) 3.14; 3.15 `assertWarns*` no longer swallows non-matching warnings
  and `assertLogs()` accepts a formatter. Prefer `pytest` for new projects (fixtures,
  parametrization, plugins); unittest is fine for zero-dependency or existing suites.
- `sqlite3`: `sqlite3.connect("app.db")`, `with con:` commits or rolls back (does not close), `?`
  placeholders, `row_factory = sqlite3.Row`; 3.12 `Connection.autocommit` + CLI; 3.13
  `ResourceWarning` for unclosed connections; 3.15 makes `connect()` parameters other than
  `database` keyword-only. See [SQLite from Python](../sql/sqlite-python.md) for pragmas,
  transactions, threading, and SQLAlchemy.

## Reach for third-party when

| Need | Better choice |
|---|---|
| Rich CLI, completion, subcommands | `click`, `typer` |
| Validation, settings, JSON schema | `pydantic` (or `msgspec`) |
| Fast JSON or msgpack | `orjson`, `msgspec` |
| Arrays, tabular data, stats at scale | `numpy`, `pandas`, `polars` |
| HTTP clients (sync/async) | `requests`, `httpx` |
| Testing | `pytest` |
| Structured logging | `structlog`, `loguru` |
| TOML writing/editing, YAML | `tomli-w`, `tomlkit`, `PyYAML` |
| Fuzzy date parsing, recurrences | `python-dateutil` |
| Password hashing | `argon2-cffi`, `bcrypt` |
| Ordered/balanced containers | `sortedcontainers` |
| Time-zone data on minimal images | `tzdata` |
