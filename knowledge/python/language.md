# Python Language (3.11–3.15)

> Last verified: 2026-12-30 · Applies to: Python 3.11–3.15 (latest 3.15.3; 3.14.11 bugfix; 3.13.18/3.12.16/3.11.18 security-only) · Status: verified
> Sources: [What's new in 3.15](https://docs.python.org/3/whatsnew/3.15.html), [What's new in 3.14](https://docs.python.org/3/whatsnew/3.14.html), [What's new in 3.13](https://docs.python.org/3/whatsnew/3.13.html), [What's new in 3.12](https://docs.python.org/3/whatsnew/3.12.html), [Python support for free threading](https://docs.python.org/3/howto/free-threading-python.html), [PEP 790](https://peps.python.org/pep-0790/)

Python 3.11–3.15 are the supported lines on 2026-12-30. The verification machine runs
3.14.10, so 3.15-only features below (`lazy` imports, `frozendict`, `sentinel`,
`re.prefixmatch`) are not available there until upgrading.

## Release model and current versions

- Annual October feature release with 12-month cadence ([PEP 602](https://peps.python.org/pep-0602/)).
  3.13+ gets 2 years bugfix + 3 years security-only source fixes (5 years total); 3.9–3.12 had
  1.5 + 3.5. Each release has a schedule PEP (3.15: [PEP 790](https://peps.python.org/pep-0790/)).
- Latest 3.15.3 (2026-12-08; 3.15.0 on 2026-10-09), bugfix to 2028-10, security to 2031-10;
  previous bugfix line 3.14.11 (2026-12-08; 3.14.0 on 2025-10-07); security-only 3.13.18,
  3.12.16, 3.11.18 (2026-10-25); 3.10 EOL since 2026-10-01 (last 3.10.22); 3.16 pre-release
  (3.16.0a2, 2026-11-10; final planned 2027-10-06).
- Floor: new code should target 3.14/3.15; libraries and services should assume 3.12+ (NumPy
  2.6, scikit-learn 1.10 and Django 6.1 require >= 3.12 per PyPI, 2026-12-30); 3.11 only if forced.

## What changed in 3.12–3.15 (author checklist)

### 3.12 (released 2023-10-02)

- PEP 695 generics (`def f[T]`, `type Alias[T] = ...`), PEP 701 f-strings, PEP 684
  per-interpreter GIL, PEP 709 inlined comprehensions; removed `distutils`, `imp`,
  `asynchat`, `asyncore`; `venv` drops setuptools; `utcnow()` deprecated.

### 3.13 (released 2024-10-07)

- New default REPL (PyREPL: multiline editing, F1 help, F2 history, F3 paste mode, colored
  tracebacks; `PYTHON_BASIC_REPL` restores the old shell). Experimental free-threaded build
  (`python3.13t`, `--disable-gil`; PEP 703) and experimental JIT (off by default; PEP 744).
- PEP 667 `locals()` snapshots in optimized scopes; PEP 696 type-parameter defaults, PEP 702
  `warnings.deprecated()`, PEP 705 `ReadOnly`, PEP 742 `TypeIs`. Removed 19 PEP 594 modules
  (`cgi`, `crypt`, `telnetlib`, ...), `2to3`, `lib2to3`, `tkinter.tix`; support becomes 2+3 years.

### 3.14 (released 2025-10-07)

- PEP 649/749 deferred annotations: stored unevaluated, resolved on demand, so forward refs
  need no quotes; read with `annotationlib.get_annotations(obj, format=Format.VALUE)`.
  `from __future__ import annotations` still works in 3.14; deprecation (a
  `DeprecationWarning`) is planned only *after* 3.13 reaches EOL (no sooner than 2029), with
  removal at least two releases later — do not start new code on it. Class annotations are
  no longer readable from instances.
- PEP 779: free-threaded build officially supported, still optional. PEP 734
  `concurrent.interpreters` + `InterpreterPoolExecutor`; PEP 750 t-strings (`t"..."` ->
  `string.templatelib.Template`); PEP 758 `except A, B:` (no brackets, no `as`); PEP 765
  `return`/`break`/`continue` leaving `finally` -> `SyntaxWarning` (no concrete plan to error;
  `-We` can fail); PEP 768 `sys.remote_exec()`; REPL syntax highlighting.
- Incremental GC (3.14.0–3.14.4) was reverted in 3.14.5 and 3.15 after memory-pressure reports;
  3.14.11 uses generational GC. Also: `int()` no longer uses `__trunc__`; boolean
  `NotImplemented` raises `TypeError`; `map(strict=)`; `functools.partial` is a method descriptor.

### 3.15 (released 2026-10-09)

- PEP 810 explicit lazy imports: `lazy import json` / `lazy from pathlib import Path` defer
  loading until first use, module scope only (`SyntaxError` in functions/classes/`try`, or with
  star/future imports); failures raise on first use. Also `__lazy_modules__`,
  `-X lazy_imports=all`, `PYTHON_LAZY_IMPORTS`, `sys.set_lazy_imports*`; `types.LazyImportType`.
- PEP 814 `frozendict`: immutable, insertion-ordered, order-insensitive equality/hash, equal to a
  `dict`, implements `collections.abc.Mapping` and `|` — **not** a `dict` subclass
  (`isinstance(x, dict)` is false); hashable only if keys and values are. PEP 661 `sentinel()`:
  `MISSING = sentinel("MISSING")` is unique, truthy, identity-compared, picklable when importable
  by module/name; `dataclasses.MISSING`/`KW_ONLY` are sentinels in 3.15.
- PEP 686 UTF-8 mode on by default: `open()`, stdio and pipes use UTF-8 regardless of locale
  (`PYTHONUTF8=0`/`-X utf8=0` disables; `encoding="locale"` gives old behavior). PEP 798
  unpacking in comprehensions (`[*L for L in lists]`, `{**d for d in dicts}`), PEP 799 `profiling`
  + Tachyon, `math.integer` (PEP 791), PEP 803 `abi3t` ABI, PEP 831 frame pointers by default.
- JIT upgraded (LLVM 21, tracing frontend, register allocation): 3.15 what's new reports ~7–8%
  geomean over the standard interpreter on x86-64 Linux and 11–12% over the tail-calling
  interpreter on AArch64 macOS, with individual workloads ranging from ~15% slower to >100%
  faster. Still experimental and opt-in (`PYTHON_JIT=1`); official Windows/macOS binaries ship
  it built but disabled. The macOS installer now includes the free-threaded build by default
  alongside the standard build; Windows 64-bit binaries use the tail-calling interpreter
  ([Using Python on macOS](https://docs.python.org/3/using/mac.html)).
- Removals/deprecations: `__cached__` no longer set (use `__spec__.cached`); `__loader__`/
  `__package__` deprecated (scheduled for removal); `re.match()` soft-deprecated for
  `re.prefixmatch()`; `profile` -> `profiling.tracing`; stdlib `__version__`/`version`/`VERSION`
  deprecated (removal 3.20; use `sys.version_info`); `importlib.resources.files(package=...)`,
  `Loader.load_module()`, `sre_*` and `http.server` CGI removed. PyREPL adds colored completions
  and `from ... import` attribute completion (`PYTHON_BASIC_COMPLETER` -> `rlcompleter`).

## Core semantics and idioms

### Values, identity, equality, mutability

- `==` compares values; `is` compares identity — use `is` only for `None`, sentinels and enum
  members (small-int/str interning is a CPython detail, so `is` on numbers/strings is a bug).
  `bool` subclasses `int` (`True == 1`, `{1: "a", True: "b"}` has one key); `1.0 == 1`;
  `float('nan') != nan`, so compare floats with `math.isclose()`.
- Mutable: `list`, `dict`, `set`, `bytearray`; immutable: `tuple`, `str`, `bytes`, `frozenset`,
  `frozendict`. `a += b` mutates a list but rebinds a tuple/str; assignment aliases (`b = a`), so
  copy with `copy.copy()`/`copy.deepcopy()` or constructors. Dicts keep insertion order (3.7+);
  dict keys must be hashable.
- **Pitfall:** mutable defaults are created once (`def f(x, acc=[])` accumulates); use
  `acc=None` then `if acc is None: acc = []`. Shallow copies (`rows[:]`, `dict.copy()`) share
  nested objects; `asdict()`/`deepcopy()` recurse (watch cycles).

### Generators, context managers, decorators

- Iterators and generators (`yield`) are single-use: `iter(obj)`, `next(it)`, exhaustion via
  `StopIteration` (swallowed by `for`); `next(it, default)`; `yield from`; `send()`/`throw()`/
  `close()`; a generator's `return value` becomes `StopIteration.value`. Never iterate a
  generator twice; genexps capture their outer iterable eagerly. `zip(a, b, strict=True)`
  (3.10+) and `map(f, *iters, strict=True)` (3.14+) catch length mismatches.
- `with expr as x:` calls `__enter__`/`__exit__` (truthy `__exit__` suppresses the exception).
  Reusable ones: `@contextlib.contextmanager` (`try/finally` around `yield`) and
  `@asynccontextmanager`; compose cleanup with `ExitStack`, `suppress()`, `nullcontext()`,
  `closing()`, `chdir()` (3.11+). In 3.15 `ExitStack` accepts descriptor-based enter/exit and
  generator/coroutine functions decorated with `contextmanager` stay open across iteration.
- Decorators apply bottom-up and replace the function; use `functools.wraps()`. Common:
  `@property`, `@staticmethod`, `@classmethod`, `@cached_property` (lock-free since 3.12),
  `@lru_cache`/`@cache` (pure functions, hashable args), `@singledispatch`, `@warnings.deprecated`
  (3.13). `functools.Placeholder` (3.14) reserves slots in `partial()`; `@typing.override`
  (3.12) is type-checker only. **Closure pitfall:** `[lambda: i for i in range(3)]` all return
  `2`; bind with `lambda i=i: i`.

### Dataclasses and pattern matching

- `@dataclass` (e.g. `@dataclass(frozen=True, slots=True, kw_only=True)`) generates `__init__`,
  `__repr__`, `__eq__`; `frozen=True` adds `__hash__` and blocks assignment; `slots=True` returns
  a new class and forbids manual `__slots__`; `kw_only=True` avoids inherited-default ordering
  errors; `weakref_slot=True` (3.11+). Use `field(default_factory=list)` for mutable defaults.
  `__match_args__` comes from non-keyword-only fields; `asdict()`/`astuple()` recurse and copy;
  `replace()`/`fields()` help. 3.14 adds `field(doc=...)` and reads annotations in `FORWARDREF`
  mode; 3.15 makes `MISSING`/`KW_ONLY` sentinels. Use `attrs`/`pydantic` for validators or schema.
- `match` (3.10) is a soft keyword; the first matching `case` runs (no fallthrough), `case _:`
  is the wildcard. `case x:` is a **capture**: always matches, binds `x`, and must be last
  (`SyntaxError: name capture 'x' makes remaining patterns unreachable`). Constants need
  dotted value patterns (`case Color.RED:`); a bare name captures. Literal patterns compare
  with `==`; `|` combines; `as` binds; `if` guards.
- Sequence patterns `[a, b]` do not match `str`/`bytes`; mapping patterns `{"k": v}` ignore
  extra keys; `[first, *rest]` works. Positional class patterns `Point(1, y)` use
  `__match_args__`; keyword patterns `Point(x=1, y=y)` match attributes by name. Dataclasses
  and enums are the natural subjects; a guard that raises does not fall through.

### Exceptions

- `try/except/else/finally`: `else` runs when no exception was raised; `finally` always runs.
  `except Exception` excludes `KeyboardInterrupt`/`SystemExit`, which bare `except:` catches.
  Use `raise X from Y` (or `from None`); `Exception.add_note()` (3.11+) attaches context.
- `ExceptionGroup`/`BaseExceptionGroup` + `except*` (PEP 654, 3.11) handle multiple failures,
  e.g. from `TaskGroup`; `return`/`break`/`continue` are a `SyntaxError` inside `except*`
  (verified on 3.14.10). Since 3.14, `except A, B:` needs no parentheses only without `as`.
- `finally` with `return`/`break`/`continue` swallows exceptions and overrides return values;
  3.14 emits `SyntaxWarning` (PEP 765) and leaves a future `SyntaxError` open; `-We` makes it
  an error. `sys.exception()` (3.11+) and `sys.exc_info()` expose the active exception.

### Typing and annotations

- Prefer built-in generics (`list[int]`, `dict[str, int]`) and `X | Y` (3.10+). On 3.14+
  forward references need no quotes; avoid `__annotations__` internals — use
  `typing.get_type_hints()` or `annotationlib.get_annotations()`. `from __future__ import
  annotations` still works in 3.14 (no runtime warning in 3.14.10); deprecation is planned
  after 3.13 EOL (no sooner than 2029), not in 3.14.
- PEP 695 (3.12): `def first[T](xs: list[T]) -> T`, `class Box[T]`, `type Pair[T] =
  tuple[T, T]`; bounds/constraints (`T: Hashable`, `T: (int, str)`), `*Ts`, `**P`. Type
  parameters are scoped to the declaration; `type` aliases are evaluated lazily.
- Modern toolkit: `Self`/`LiteralString` (3.11), `assert_never`/`Never` (3.11), `@override`
  (3.12), `TypeVar` defaults / `TypeIs` / `ReadOnly` (3.13), `TypeForm` and TypedDict
  `closed`/`extra_items` (3.15). `Protocol` gives structural typing; `runtime_checkable` only
  checks member presence (`issubclass` needs method-only protocols). Annotations are not
  enforced at runtime: run mypy, pyright or ty in CI and validate data with `pydantic`/`msgspec`.

## Concurrency model

- The GIL lets only one thread run Python bytecode at a time. Threads still help with blocking
  I/O and C calls that release the GIL; they do not speed up pure-Python CPU work. Use
  processes, interpreters, or a free-threaded build for CPU parallelism.
- Free-threaded build: 3.13 experimental and opt-in (`python3.13t`, `--disable-gil`;
  `PYTHON_GIL`/`-X gil` re-enable the GIL; check `sys._is_gil_enabled()` and
  `sysconfig.get_config_var("Py_GIL_DISABLED")`). 3.14: officially supported, still optional
  (PEP 779). 3.15: `abi3t` stable ABI (PEP 803) and the macOS installer ships the free-threaded
  build by default. Importing a C extension not marked free-threading-safe re-enables the GIL
  with a warning; verify third-party wheels and use explicit `threading.Lock`.
- JIT: experimental since 3.13 and off by default; 3.14 official Windows/macOS binaries include
  it (disabled; `PYTHON_JIT=1` enables it), it was not recommended for production, and
  free-threaded builds did not support JIT. 3.15 upgraded it substantially but it remains
  experimental/opt-in; the 3.15 free-threading docs still do not announce JIT support, so do not
  combine JIT with a free-threaded build without checking the current docs.
- Choosing: `threading`/`ThreadPoolExecutor` for blocking I/O; `ProcessPoolExecutor`/
  `multiprocessing` for CPU-bound work (picklable args, `__main__` guard; `forkserver` default on
  Unix except macOS since 3.14); `concurrent.interpreters`/`InterpreterPoolExecutor` (3.14+) for
  isolated same-process parallelism; `asyncio` for many concurrent network/I/O operations.
- `asyncio`: `asyncio.run(main())`; `async def`/`await`; `TaskGroup` (3.11+) cancels siblings on
  failure and raises `ExceptionGroup`/`BaseExceptionGroup`; `asyncio.timeout()` (3.11+) raises
  `TimeoutError`; `asyncio.to_thread()` (3.9+) offloads blocking calls; `TaskGroup.cancel()`
  (3.15). Never block the loop or nest `asyncio.run()`; the policy system is removed in 3.16 —
  use `loop_factory=` / `Runner` (3.11+).

## Common pitfalls (quick list)

- Mutable defaults, `is` on values, bare `except:`, `finally` + `return`, aliasing/shallow copies,
  late-binding closures, and `case x:` capturing instead of comparing.
- Naive vs aware `datetime` (ordering raises `TypeError`); `utcnow()` is deprecated; pass
  `encoding=` explicitly (implicit UTF-8 defaults only from 3.15).
- Assuming threads give CPU parallelism, that `fork` is still the default start method on 3.14+,
  or that JIT/free-threading is on by default; relying on deprecated `__loader__`/`__package__`
  or stdlib `__version__` attrs (3.15).
