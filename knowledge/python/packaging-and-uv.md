# Python packaging and uv

> Last verified: 2026-12-30 · Applies to: Python 3.11–3.15 (3.10 is EOL), uv 0.14.0 (local install 0.13.15), pip 26.3.1 · Status: verified
> Sources: [uv documentation](https://docs.astral.sh/uv/), [uv 0.14.0 release notes](https://github.com/astral-sh/uv/releases/tag/0.14.0), [PyPA `pyproject.toml` specification](https://packaging.python.org/en/latest/specifications/pyproject-toml/), [Dependency Groups (PEP 735)](https://packaging.python.org/en/latest/specifications/dependency-groups/), [Inline script metadata (PEP 723)](https://packaging.python.org/en/latest/specifications/inline-script-metadata/), [PyPI Trusted Publishing](https://docs.pypi.org/trusted-publishers/)

**Default in 2026:** a uv project (`pyproject.toml` + committed `uv.lock` + `src/` layout, `uv_build` or hatchling for pure Python), commands run with `uv run`, tools invoked with `uvx`/`uv tool`, and releases published with `uv build --no-sources` + `uv publish` via PyPI Trusted Publishing. Use `uv pip` as a compatibility bridge for pip/requirements workflows, not as a second way to manage a uv project. Plain `pip`/`venv` remains the baseline where uv is unavailable or pip-specific behavior is required.

## 1. Project layout and metadata

```text
acme-tools/
├── pyproject.toml
├── uv.lock               # commit
├── .python-version       # commit (uv and CI read it)
├── README.md
├── src/acme_tools/
│   ├── __init__.py
│   ├── py.typed          # PEP 561: package ships inline type hints
│   └── cli.py
└── tests/
```

`uv init --lib` creates the `src/` package with `py.typed`; `uv init` (application) adds a `[project.scripts]` entry point and `uv run` creates `uv.lock` and `.venv` on first use. `uv init --no-package` skips the build system for non-distributed scripts; `--bare` writes only `pyproject.toml`. Extension modules need a different backend (maturin, scikit-build-core; see §6).

Why `src/`: the current directory is first on `sys.path`, so a flat layout lets `import acme_tools` pick up the in-tree copy instead of the installed package; `src/` forces the installed/editable package to be used and catches files missing from wheels ([PyPA: src layout vs flat layout](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/)). `uv run` installs the project editable, so this costs nothing day to day. `__init__.py` marks a regular package (namespace packages omit it). Ship `py.typed` in typed libraries ([PEP 561](https://peps.python.org/pep-0561/)); stub-only packages use `-stubs` names and `__init__.pyi` (`uv_build` supports them).

Minimal `pyproject.toml` (PEP 621; full spec at [PyPA](https://packaging.python.org/en/latest/specifications/pyproject-toml/)):

```toml
[build-system]
requires = ["uv_build>=0.14.0,<0.15"]
build-backend = "uv_build"

[project]
name = "acme-tools"
version = "0.3.0"
description = "Internal tools for the Acme pipeline"
readme = "README.md"
requires-python = ">=3.12"
license = "MIT"                    # SPDX expression, not a table (PEP 639)
license-files = ["LICEN[CS]E*"]
dependencies = ["httpx>=0.29,<1", "typer>=0.31,<1"]

[project.optional-dependencies]    # published extras: acme-tools[cli]
cli = ["rich>=15"]
all = ["acme-tools[cli]"]          # self-referential extra

[project.scripts]                  # console script -> acme_tools.cli:main()
acme = "acme_tools.cli:main"

[dependency-groups]                # PEP 735: local dev only, never in wheel metadata
dev = ["pytest>=9.2,<10", "hypothesis>=6.179", "ruff>=0.17.8,<0.18", "ty>=1.5,<2"]
```

- **Extras vs groups:** `[project.optional-dependencies]` is published metadata; `[dependency-groups]` is local development only and is not included in sdist/wheel metadata ([PEP 735](https://packaging.python.org/en/latest/specifications/dependency-groups/)). Never put pytest/ruff in extras, and avoid a group name that matches an extra.
- **`requires-python`:** declare the oldest version you actually test. PyPA advises caution with upper bounds, and uv ignores dependency `Requires-Python` upper bounds ([uv: pip compatibility](https://docs.astral.sh/uv/pip/compatibility/)). As of 2026-12-30 the practical floor for new data/ML work is often 3.12 (NumPy 2.6, SciPy 1.18, scikit-learn 1.10, JAX 0.12 require >=3.12; Sphinx 9.2 requires >=3.13); 3.11 still works for many web stacks; 3.10 is EOL (2026-10-01).
- **`version`:** a static string is simplest. Dynamic versioning (`dynamic = ["version"]`, e.g. from git tags) needs backend support (hatch-vcs, setuptools-scm); `needs-recheck` per backend before relying on it.
- **License fields:** PEP 639 replaced the `license = {file/text = ...}` table with an SPDX expression string plus `license-files` globs; it needs recent backends (hatchling 1.27+, setuptools 77.0.3+, flit-core 3.12+, uv_build 0.7.19+) ([PyPA guide](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)).
- **Entry points:** `[project.scripts]` runs the callable with no args and exits with its return value; `[project.gui-scripts]` avoids a console window on Windows; `[project.entry-points."group"]` is the plugin mechanism (pytest plugins, etc.).
- **`[tool.*]`** holds per-tool config (`[tool.ruff]`, `[tool.pytest.ini_options]`, `[tool.uv]`); the subtable name belongs to the project that owns that name on PyPI.

## 2. uv project workflow

```bash
uv init acme-tools                  # app; --lib for a library, --no-package to skip packaging
cd acme-tools
uv add httpx 'typer>=0.31,<1'       # edit [project].dependencies + lock + sync
uv add --dev pytest                 # adds to [dependency-groups].dev
uv add --group lint ruff            # extra dev group
uv add --optional cli rich          # adds to [project.optional-dependencies].cli
uv remove httpx
uv run pytest                       # verify lock + env, then run in the project env
uv run acme --help                  # console script from [project.scripts]
uv sync                             # explicit sync; --extra/--all-extras, --no-dev, --group, --all-groups
uv lock --upgrade-package httpx     # bump one locked package within constraints
uv python pin 3.12                  # write .python-version
uv python install 3.15              # install a managed CPython (python-build-standalone)
```

- `uv run` auto-locks and auto-syncs before running, so `uv run pytest` / `uv run python -c ...` is the normal way to execute anything. It also accepts `--with <pkg>` (one-off dependency), `--no-project` (ignore the project), `--isolated` (fresh env, no lockfile/venv writes), `--python`, `--extra`, and `--exact` (remove extraneous packages). `uv run` is *inexact* by default; `uv sync` is exact and removes packages not in the lockfile.
- `uv add` writes a lower-bound constraint based on the latest compatible release (`--bounds` changes the style); commit the resulting `pyproject.toml` and `uv.lock`. Import a legacy requirements file with `uv add -r requirements.txt` (and `-c constraints.txt` if needed).
- **Python versions:** `.python-version` is written by `uv python pin`; `uv python install/list/find` manage uv-managed CPythons. uv prefers managed Python but uses a compatible system Python before downloading, and downloads automatically when required; disable with `--no-python-downloads` or `UV_PYTHON_DOWNLOADS=manual|never`. `uv venv --python 3.12` creates an env manually if you want to activate it; normally `.venv` is created automatically and should not be committed.
- **Tools — `uvx` vs `uv run`:** `uvx ruff check .` (= `uv tool run ruff`) runs a tool in a cached, isolated env; `uv tool install ruff` puts executables on `PATH`; `uvx ruff@latest` refreshes the cached version; `uv tool upgrade ruff` and `uv tool list` manage installs. Use `uvx` for standalone tools and `uv run` for project tools (pytest, ruff, ty, mypy) so they see project dependencies. `uvx` caches the first-resolved version, so pin or use `@latest` when it matters ([uv: tools](https://docs.astral.sh/uv/concepts/tools/)).

## 3. Single-file scripts with inline metadata (PEP 723)

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.12"
# dependencies = ["httpx>=0.29", "rich>=15"]
# ///
import httpx
```

- `uv init --script example.py --python 3.12` scaffolds the block; `uv add --script example.py 'requests<3' 'rich'` edits it; run with `uv run example.py` or `chmod +x` and execute directly. The `dependencies` field must exist even if empty ([PEP 723](https://packaging.python.org/en/latest/specifications/inline-script-metadata/)).
- A script with inline metadata **ignores the enclosing project's dependencies** — no `--no-project` needed; that is what makes it portable. Without inline metadata, `uv run script.py` inside a project uses the project env.
- Lock scripts explicitly: `uv lock --script example.py` writes `example.py.lock`; commit it if CI runs the script. In uv 0.14, `UV_LOCKED=1`/`UV_FROZEN=1` fail when the script lockfile is missing (earlier uv, including the local 0.13.15, only warned); `--no-locked`/`--no-frozen` override ([0.14.0 release notes](https://github.com/astral-sh/uv/releases/tag/0.14.0)).
- For time-based reproducibility, set `[tool.uv] exclude-newer = "2026-12-01T00:00:00Z"` inside the script block; 0.14 deprecates `exclude-newer` values without a UTC offset in config (the cutoff would depend on the machine's timezone).

## 4. `uv pip`: the pip-compatible interface

```bash
uv venv .venv
uv pip install -r requirements.txt
uv pip compile requirements.in -o requirements.txt   # replaces pip-compile (writes only with -o)
uv pip sync requirements.txt                         # make the env exactly match the lock
uv pip list && uv pip freeze && uv pip check
uv pip install --system ...                          # explicit opt-in to a non-venv target
```

`uv pip` is a drop-in for common pip, pip-tools, and virtualenv workflows and is much faster; it does not invoke pip ([uv: pip interface](https://docs.astral.sh/uv/pip/)). It is *not* an exact clone; differences that bite:

- uv installs into the active or `.venv` env by default and never silently into system Python; use `--system` or `--python` deliberately. `--user` is unsupported.
- uv does not read `pip.conf` or `PIP_INDEX_URL`; configure `uv.toml`, `[tool.uv]`, `--index-url`, or `UV_INDEX_URL`.
- Multi-index resolution defaults to `first-index` (internal index wins; protects against dependency confusion) rather than pip's "best version across indexes".
- `uv pip compile` strips extras by default and requires `-o` to write a file; no bytecode compilation unless `--compile-bytecode`; keyring only via `subprocess`; no `--trusted-host`.
- 0.14: `uv pip` now honors `UV_NO_BUILD`/`UV_NO_BINARY` and per-package variants, and `UV_SYSTEM_PYTHON` is renamed to `UV_PIP_SYSTEM_PYTHON` (the old name warns).

Use `uv pip` for legacy repos, CI images built around requirements.txt, and tools that shell out to pip-compatible commands. For a uv project, prefer `uv add`/`uv sync`/`uv run --with`.

## 5. Lockfile and reproducibility

`uv.lock` is a universal TOML lockfile covering all platforms and Python markers, with exact versions and hashes; it is uv-managed and should be committed, never hand-edited ([uv: project structure](https://docs.astral.sh/uv/concepts/projects/layout/)). `uv.lock` is uv-specific; for other tools export with `uv export --format requirements.txt`, `pylock.toml` (PEP 751), or `cyclonedx1.5`.

| Mode | Lockfile check | Environment | Typical use |
|---|---|---|---|
| default (`uv sync`/`uv run`) | update lockfile if `pyproject.toml` changed | sync to lockfile | local dev |
| `--locked` | **error** if lockfile is stale | sync | CI must not change the lockfile |
| `--frozen` | **none** (use lockfile as-is) | sync | containers where the lockfile is authoritative |
| `--no-sync` | default | untouched | build/lint steps that shouldn't install |
| `uv lock --check` | same as `--locked` | — | pre-commit / CI gate |

- `uv run`/`uv sync` never upgrade packages just because newer ones were released; upgrade explicitly with `uv lock --upgrade` (all, within constraints) or `uv lock --upgrade-package <name>` (one; accepts `==version`). Constraints in `pyproject.toml` cap upgrades.
- Extras are not synced unless requested (`--extra`, `--all-extras`); the `dev` group is synced by default (`--no-dev` to skip, `--all-groups`/`--only-group` for others). `--dev` also works on `uv sync`/`uv run` as a hidden alias for `--group dev` in both 0.14.0 and 0.13.15, but it is not listed in `--help`; use `--group dev` for portable, documented commands.
- Lockfile revision skew: uv 0.14 refuses to rewrite a lockfile to a lower revision (e.g. older uv trying to drop fields written by newer uv) — use one uv version across dev and CI and upgrade together; `--refresh` is the documented escape hatch.
- Workspaces: `[tool.uv.workspace] members = ["packages/*"]` shares one lockfile and one `requires-python` (intersection of members); `uv lock` covers the whole workspace, `uv run --package <name>` / `uv build --package <name>` target a member. Prefer separate projects with `tool.uv.sources` path deps when members need conflicting requirements or separate envs.
- CI: `uv sync --locked --all-extras` (dev group included by default), then `uv run ...`. `astral-sh/setup-uv` can persist the cache, and `uv cache prune --ci` trims it ([uv: GitHub Actions](https://docs.astral.sh/uv/guides/integration/github/)).

## 6. Build backends

| Backend | When it fits | Watch-outs |
|---|---|---|
| `uv_build` (default from `uv init`) | pure-Python packages with the standard `src/<module>/` layout; zero config, fast, strict metadata checks | pure Python only; one top-level module; keep `requires = ["uv_build>=0.14.0,<0.15"]` (0.14 may need to download an older backend if you allow `<0.14`, breaking offline builds) |
| `hatchling` | pure Python needing build hooks, custom file inclusion, or dynamic version/readme plugins (`hatch-vcs`) | non-standard layouts need `[tool.hatch.build]` config |
| `setuptools` | existing projects, C/C++ extensions, widest compatibility with old tooling | heavier; `setup.py` only for programmatic config (e.g. extensions), prefer `pyproject.toml` metadata |
| `maturin` | Rust extension modules (PyO3) and mixed Rust/Python packages | needs a Rust toolchain and per-platform wheels; `uv init --build-backend maturin` |
| `scikit-build-core` | C/C++/Fortran/Cython extensions built with CMake | needs CMake; use `cibuildwheel` for wheel matrices |

- `[build-system]` should be present. Without it uv does not install the project during sync, and `uv build` falls back to legacy setuptools ([uv: packaging guide](https://docs.astral.sh/uv/guides/package/)). uv 0.12+ defines a build system for `uv init` apps and libs.
- `uv build` produces a wheel and an sdist in `dist/`; `uv build --no-sources` ignores `tool.uv.sources` so the build matches what `python -m build` or pip would do — use it before publishing; `uv build --package <name>` in a workspace. `python -m build` (pypa/build 1.6.1) and `twine` remain valid alternatives.

## 7. Versioning and publishing to PyPI

- **Versions:** PEP 440 (`0.3.0`, `1.0.0rc1`, `1.0.0.post1`). `uv version --bump major|minor|patch|stable|alpha|beta|rc|post|dev`, `uv version 1.0.0`, `--dry-run` previews. `uv version` re-locks and syncs by default (`--frozen` / `--no-sync` to skip).
- **PyPI is append-only in practice:** an uploaded version/filename or file content cannot be reused; re-uploading the same version with different bits fails, and deleted files cannot be re-uploaded. Bump the version and rebuild; use *yanking* for broken releases (whole releases only; ignored by installers unless it is the only match) ([PyPI: yanking](https://docs.pypi.org/project-management/yanking/), [PyPI: upload troubleshooting](https://docs.pypi.org/publishing/troubleshooting/)). `uv publish --dry-run` previews an upload.
- **Wheel vs sdist:** publish both for pure Python (`py3-none-any` wheel + sdist). A wheel is install-ready and may contain compiled code for one platform; an sdist is built at install time and is the fallback for other platforms. Compiled projects need per-platform wheels (maturin, cibuildwheel) in CI; keep the sdist as the source of record.
- **Trusted Publishing (recommended):** register a publisher on PyPI with the repo owner, repo name, workflow filename, and (optionally, strongly recommended) an environment such as `pypi` ([PyPI: adding a publisher](https://docs.pypi.org/trusted-publishers/adding-a-publisher/)). The publish job needs `permissions: id-token: write`; `uv publish` then obtains a short-lived token with no stored credentials and revokes it afterwards if possible. Split build and publish jobs so only the publish job holds `id-token: write` ([uv: GitHub Actions publishing](https://docs.astral.sh/uv/guides/integration/github/)):

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7      # pin actions by SHA in real workflows
      - uses: astral-sh/setup-uv@v10
        with: { version: "0.14.0", require-checksums: true }
      - run: uv build --no-sources
      - run: uv run --isolated --no-project --with dist/*.whl tests/smoke_test.py
      - uses: actions/upload-artifact@v7
        with: { name: dist, path: dist/ }
  publish:
    needs: build
    runs-on: ubuntu-latest
    environment: pypi
    permissions: { id-token: write }
    steps:
      - uses: actions/download-artifact@v8
        with: { name: dist, path: dist/ }
      - uses: astral-sh/setup-uv@v10
      - run: uv publish
```

- **Attestations (PEP 740):** PyPI supports them; uv uploads `*.publish.attestation` files found next to the distributions but does not generate them — use `astral-sh/attest-action` or `pypa/gh-action-pypi-publish@release/v1` (v1.11+ generates by default) to create them, or pass `--no-attestations` for indexes that reject them. The PyPA guide uses `pypa/gh-action-pypi-publish` as an alternative publisher ([PyPA publishing guide](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/)).
- **Tokens:** fallback only: `uv publish --token` / `UV_PUBLISH_TOKEN` (PyPI tokens use username `__token__`; username/password uploads are no longer supported). TestPyPI needs its own account and publisher; use `--index testpypi` with `publish-url = "https://test.pypi.org/legacy/"` in `[[tool.uv.index]]`, or `--publish-url`.
- **Retries and custom indexes:** `uv publish` retries failed uploads; PyPI ignores identical already-uploaded files on retry. Other registries may need `--check-url <index-url>`; `--index <name>` selects a configured index. If uploads partially succeed, rerun the same command.

## 8. Quality toolchain map

| Tool | Current | Role | Notes |
|---|---|---|---|
| pytest | 9.2.0 | tests | requires >=3.10; 9.x adds subtests, `pytest.toml` native config, strict mode, and turns removed-in-9 deprecations into errors ([pytest changelog](https://docs.pytest.org/en/stable/changelog.html)) |
| pytest-cov / coverage | 7.1.0 / 7.18.1 | coverage | `uv add --dev pytest-cov` |
| hypothesis | 6.179.0 | property-based tests | requires >=3.11; pair with pytest |
| pytest-xdist / pytest-asyncio / pytest-mock | 3.9.0 / 1.5.0 / 3.17.0 | parallel, async, mocking | check plugin compatibility when upgrading pytest majors |
| ruff | 0.17.8 | lint + format | replaces flake8/isort/black; `uv run ruff check .`, `uv run ruff format .`; config `[tool.ruff]` |
| ty | 1.5.0 | type check + language server | Astral, Rust; `uvx ty check`; Production/Stable on PyPI; first-class Pydantic/Django/attrs/pytest support; claims 10x–100x mypy/Pyright speed ([ty docs](https://docs.astral.sh/ty/)) |
| mypy | 2.5.0 | type check | deepest plugin/stub ecosystem; 2.5 improves generic inference; next release drops running on Python 3.10 ([mypy changelog](https://github.com/python/mypy/blob/master/CHANGELOG.md)) |
| pyright / basedpyright | 1.1.414 / 1.40.3 | type check | Node-based; basedpyright adds stricter defaults and bundles Node |

Pick **one** type checker as the CI gate: `ty` for speed and uv/Astral-native setups, `mypy` when you rely on its plugins or existing config, `pyright`/`basedpyright` when the team standardizes on Pylance-style checking. Running two during a migration is a deliberate choice, not a default. `pre-commit` 4.7.0 remains a reasonable optional hook runner; ruff and ty can run directly in CI.

A workable `dev` group: `["pytest>=9.2,<10", "pytest-cov>=7.1", "hypothesis>=6.179", "ruff>=0.17.8,<0.18", "ty>=1.5,<2"]`. CI: `uv sync --locked --all-extras && uv run pytest && uv run ruff check . && uv run ruff format --check . && uv run ty check`.

## 9. When plain pip/venv is still reasonable

- **uv is not installed and cannot be added** (locked-down CI, distro packaging, some corporate images, minimal containers). Stdlib `venv` + `ensurepip` + pip is the baseline that always exists; the PyPA tutorial still teaches it.
- **You depend on pip-specific behavior:** `pip.conf`/`PIP_INDEX_URL`, `--user` installs, `--trusted-host`, keyring auto/import, legacy `.egg-info`, or pip's multi-index semantics. uv deliberately differs here.
- **Downstream consumers build with pip/build:** testing that your sdist installs with `pip install --no-binary :all: .` or `python -m build` is a real compatibility check before publishing; `uv build --no-sources` approximates it.
- **PEP 668 externally managed environments:** plain pip refuses to install into system Python; uv also avoids it by default. Use a venv, or `uv tool`/`pipx` for applications.
- For Docker, both work: `pip install --no-cache-dir` in a venv is simple; the uv pattern (copy the uv binary, `uv sync --locked --no-install-project`, then sync the project) gives faster, layer-cache-friendly builds.

## 10. Pitfalls

1. **Do not mix project mode and `uv pip`.** `uv pip install` into a uv-managed `.venv` bypasses `pyproject.toml`/`uv.lock`; the next `uv sync` (exact) removes the package. Use `uv add`, `uv run --with`, or `uvx`.
2. **Never edit `uv.lock`.** Resolve conflicts by tightening `pyproject.toml` constraints or `uv lock --upgrade-package`; `uv lock --check` tells you if the file is stale.
3. **`--locked` ≠ `--frozen`.** `--locked` fails when `pyproject.toml` and the lockfile disagree; `--frozen` skips the check and can install stale dependencies. Use `--locked` in CI; `--frozen` only when the lockfile is known-good (e.g. a prebuilt image).
4. **Lockfile revision skew.** uv 0.14 refuses to lower a lockfile revision; mixed uv versions fail or diverge. Pin uv in CI and dev, and upgrade together. `uv lock --refresh` is the escape hatch; expect a revision bump again later.
5. **PEP 723 inside a project.** A script with `# /// script` metadata ignores the project's dependencies; a plain `uv run script.py` does not. Lock scripts (`uv lock --script`) if CI runs them, and remember 0.14's stricter `UV_LOCKED`/`UV_FROZEN` behavior.
6. **`uvx` caching.** `uvx ruff` reuses the first cached version indefinitely; use `uvx ruff@latest` or `uv tool upgrade`. Don't run project tools through `uvx` — pytest/ty/mypy would miss project dependencies.
7. **`uv init` defaults changed.** Apps and libs now get a build system and `src/` layout by default; projects without `[build-system]` aren't installed and `uv build` falls back to legacy setuptools. Use `--no-package` deliberately, not by accident.
8. **`uv_build` is pure Python only**, and its version range should track uv (`>=0.14.0,<0.15` for uv 0.14). Extension modules need maturin/scikit-build-core; `--build-backend` implies `--package`.
9. **`tool.uv.sources` is uv-only.** Build for release with `uv build --no-sources`; PyPI rejects URL dependencies in published metadata, and other build frontends ignore sources.
10. **Irreversible PyPI uploads.** Reusing a version/filename or re-uploading deleted files fails; bump the version. Yank broken releases; deletion is permanent and does not free the version/filename — bump the version and rebuild. Keep `dist/` clean before `uv build` so stale artifacts aren't uploaded.
11. **System Python.** `uv pip` defaults to a venv; `--system` can break OS-managed packages (PEP 668). Never `sudo pip install`; in 0.14 use `UV_PIP_SYSTEM_PYTHON`/`--system`, not `UV_SYSTEM_PYTHON`.
12. **uv ignores pip config.** `pip.conf`/`PIP_INDEX_URL` do nothing; use `uv.toml`, `[tool.uv]`, or `UV_INDEX_URL`. For internal indexes, mark them `explicit = true` and pin packages with `[tool.uv.sources]` to avoid dependency confusion.
13. **uv 0.14 behavior changes** (local install is 0.13.15, so these differ locally): content-addressed cache is the default and rejects wheels with duplicate output paths (`UV_INSECURE_NO_ZIP_VALIDATION=1` is a temporary opt-out); system certificate store is default on macOS/Windows (`--tls-ca-store bundled` restores the old behavior); indexes' advertised download sizes are enforced (`ignore-file-sizes = true` per index); `UV_LEGACY_TAR_BACKEND` is ignored; console/GUI script names are validated (letters, digits, `.`, `-`, `_` only); the global `--isolated` flag is removed (`--no-config` skips config discovery); `uv init --virtual` is removed (`--no-package`); `uv venv --system/--no-system` are removed. Check the [0.14.0 release notes](https://github.com/astral-sh/uv/releases/tag/0.14.0) before upgrading a shared repo.

Related notes: [language.md](language.md) — Python 3.11–3.15 language features, free-threading, and release cadence; [standard-library.md](standard-library.md) — stdlib modules (`venv`, `tomllib`, `importlib.metadata`, `typing`, `sqlite3`) that reduce third-party needs.
