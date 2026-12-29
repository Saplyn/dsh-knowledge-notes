# Python ecosystem: a decision map

> Last verified: 2026-12-30 · Applies to: Python 3.11–3.15; third-party versions as of 2026-12-30 · Status: verified
> Sources: [Awesome Python](https://awesome-python.com/), [PyPI](https://pypi.org/) (project pages and JSON API), [Django supported versions](https://www.djangoproject.com/download/), [pandas 3.0 release notes](https://pandas.pydata.org/docs/whatsnew/v3.0.0.html), [ty documentation](https://docs.astral.sh/ty/), [PyTorch](https://pytorch.org/)

Versions below are the latest PyPI releases on 2026-12-30. A version is a snapshot, not a recommendation: this note is a decision map for choosing and checking libraries, not a link dump. Deep dives live in [language.md](language.md), [standard-library.md](standard-library.md), [packaging-and-uv.md](packaging-and-uv.md), [numpy.md](numpy.md), [pandas.md](pandas.md), [matplotlib.md](matplotlib.md), [pytorch.md](pytorch.md), [tensorflow.md](tensorflow.md), and [jupyter.md](jupyter.md).

## How to choose (and how to check)

**Selection criteria, roughly in priority order:**

1. **Maintenance and release recency** — last release, commit activity, issue responsiveness, whether a major version is in flight. A 2+ year gap is a yellow flag even for stable libraries (as of this date: seaborn 0.13.2 is from 2024-01, MkDocs 1.6.1 from 2024-08, SymPy 1.14.0 from 2025-04 — not dead, but check that it is acceptable for you).
2. **Python support** — compare `requires_python` with your floor. In 2026 many current data/ML releases need >=3.12 (NumPy 2.6, SciPy 1.18, scikit-learn 1.10, JAX 0.12, Xarray 2026.12); Django 6.1 also needs >=3.12; FastAPI 0.170 and Typer 0.31 need >=3.11; Sphinx 9.2 needs >=3.13. Python 3.10 is EOL (2026-10-01), so a 3.10 deployment pins you to older releases.
3. **Typing** — inline annotations + `py.typed` (PEP 561) or a maintained stub package, so ty/mypy/pyright can check your code.
4. **Dependency footprint** — transitive tree size, wheel availability for your platforms, build tools needed (Rust/C++/Node wheels). Inspect with `uv tree` before committing.
5. **License** — MIT/BSD/Apache-2.0 are frictionless; LGPL (PySide6) has linking/redistribution obligations; GPL (PyQt6) and AGPL can block proprietary or SaaS use. Read the PyPI license field and the project's LICENSE.
6. **Security and auditability** — advisory history, release provenance/attestations, maintainer responsiveness, and whether you can pin and audit (OSV, `pip-audit`, Dependabot/Renovate).
7. **API stability** — pre-1.0 projects (FastAPI 0.x, Typer 0.x, httpx 0.x, marimo 0.x) can break in minor releases; read release notes when bumping.
8. **Docs, community, exit cost** — docs quality, examples, plugin ecosystem, and how hard a replacement would be. Avoid two libraries solving the same layer without a migration reason.

**How to check quickly:**

```bash
# Latest version, requires_python, release date, dependencies (PyPI JSON API)
curl -s https://pypi.org/pypi/<package>/json | python3 -c 'import json,sys; d=json.load(sys.stdin); i=d["info"]; v=i["version"]; print(v, i["requires_python"], d["releases"][v][0]["upload_time"][:10]); print(*i["requires_dist"] or [], sep="\n")'
uv tree --depth 1                 # footprint inside your project; uv tree --package <name> for one member
```

- **PyPI project page** — last release, classifiers, license, links, "requires Python"; the JSON API returns the same plus per-release dates and dependencies.
- **awesome-python.com** — curated categories plus PyPI downloads, GitHub stars, and last-commit signals for discovery ([awesome-python.com](https://awesome-python.com/)).
- **Release history / changelog** — look for a major version in the last 12–18 months and read its migration notes (e.g. pandas 3.0, Django 6.x, Typer 0.29); vendor support pages (Django's supported-versions table) give exact LTS windows.
- **Security** — OSV.dev advisories, PyPI security advisories, `pip-audit` 2.10.1 in CI, Dependabot/Renovate for update PRs.

## Category decisions

Versions in parentheses are the latest PyPI releases on 2026-12-30; `requires_python` is noted only where it constrains your choice.

### Web frameworks and APIs

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| Django | 6.1.4 | Full-stack sites: admin, ORM, auth, migrations built in | 6.1 is not LTS (mainstream to Apr 2027, extended to Dec 2027); **5.2 LTS (5.2.20) gets security fixes to Apr 2028** and **6.2 LTS is planned for Apr 2027**. Requires >=3.12. From Django 2028 every feature release gets 3-year support. |
| FastAPI | 0.170.3 | Typed JSON APIs, OpenAPI docs, async | Built on Starlette 1.11 + Pydantic 2.14 + anyio; still 0.x, read release notes; requires >=3.11. |
| Flask | 3.1.3 | Small services, WSGI apps, maximum ecosystem/simplicity | Sync-first; async via `asgiref` or Quart 0.23.1 (>=3.13); brings Jinja2 + Click; requires >=3.9. |
| Starlette (or Litestar 2.25.0) | 1.11.2 | ASGI toolkit without FastAPI's opinions; Litestar for batteries-included DI/DTOs | Bring your own validation/docs; Litestar has a smaller community. |
| Django REST Framework | 3.18.3 | REST APIs on Django | Serializers/viewsets separate from Django views; check Django compatibility on upgrades. |
| Uvicorn / Gunicorn | 0.58.0 / 27.0.1 | ASGI server / WSGI server | Run behind a reverse proxy in production. |
| Celery (or RQ / Dramatiq / arq) | 5.7.0 | Background jobs and scheduled tasks | Needs a broker (Redis/RabbitMQ); `rq` 3.1.0, `dramatiq` 2.2.1 for simpler sync setups, `arq` 0.28.0 for asyncio + Redis. |

### Validation, settings, serialization

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| Pydantic | 2.14.4 | Validate/parse untrusted data; typed models; FastAPI schemas | v2 is a rewrite vs v1; Rust `pydantic-core`; requires >=3.10. |
| pydantic-settings | 2.16.4 | Settings from env vars, `.env`, secrets files | Separate package from pydantic; supports nested sources. |
| msgspec / attrs / marshmallow | 0.23.0 / 26.1.0 / 4.4.0 | Very fast JSON+validation / lightweight classes with validators / schema-based (de)serialization | Smaller ecosystems or different idioms; stdlib `dataclasses` covers simple cases. |

### Databases, ORM, migrations

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| SQLAlchemy | 2.1.10 | ORM + SQL toolkit for real schemas and transactions | Use 2.x style (`DeclarativeBase`, `Mapped`, `mapped_column`); async via `greenlet` + the `asyncio` extra (e.g. `asyncpg`); requires >=3.11. SQLite details are in the SQL domain's `sql/sqlite-python` note. |
| Alembic | 1.20.1 | Schema migrations for SQLAlchemy | Autogenerate is a starting point; review and test upgrades/downgrades. |
| SQLModel | 0.0.58 | Pydantic + SQLAlchemy models in one class | Pre-1.0 (0.0.x); good for small FastAPI apps, not a general ORM replacement. |
| Peewee / Tortoise ORM | 4.5.5 / 1.2.0 | Lightweight sync ORM / async ORM | Smaller ecosystems; Tortoise needs `asyncpg`/`aiosqlite`; Django projects use the bundled ORM. |
| asyncpg / aiosqlite / redis | 0.32.0 / 0.22.1 / 8.2.1 | Async native drivers | Prefer async drivers in async services; redis-py 8.x offers sync and async clients. |

### HTTP clients and async foundations

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| requests | 2.34.2 | Simple sync HTTP, huge compatibility footprint | Sync only; fine for scripts and classic apps. |
| httpx | 0.29.0 | Sync and async HTTP, HTTP/2 (extra), testable transports | Still 0.x; `respx` 0.23.1 for mocking; used by FastAPI's test tooling. |
| anyio | 4.16.0 | Libraries that must run on asyncio *or* trio | Used by Starlette/httpx; prefer it over raw asyncio in reusable libraries; `uvloop` 0.24.0 is an optional faster loop on Linux/macOS. |
| trio | 0.35.0 | Structured concurrency, nursery-based design | Smaller ecosystem than asyncio; anyio bridges both. |
| aiohttp / Tornado | 3.14.5 / 6.6.2 | Async client+server / mature async framework | aiohttp is no longer the default API choice; Tornado for legacy or WebSocket-heavy code. |

### CLI and terminal UX

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| Typer | 0.31.0 | Typed CLI with minimal boilerplate, Rich help | Click is **vendored** since 0.26 and parameter validation moved to Pydantic in 0.29: Click-specific hooks/plugins and `click_type` no longer work; pre-1.0 API; requires >=3.11 ([Typer release notes](https://github.com/fastapi/typer/blob/master/docs/release-notes.md)). |
| Click | 8.5.1 | Mature, explicit CLI framework; large plugin ecosystem | More boilerplate than Typer; stable 8.x API. |
| Rich | 15.0.0 | Tables, progress bars, log formatting, tracebacks | Makes CLI output readable; pair with Typer/Click. |
| Textual | 8.2.8 | Full-screen TUI apps (widgets, CSS, async) | Built on Rich; heavier than a CLI; fast-moving 8.x line. |
| argparse / Cyclopts | — / 5.10.0 | Zero-dependency tiny CLIs / type-hint-driven Typer alternative | argparse is stdlib but verbose; Cyclopts has a smaller ecosystem. |

### Testing and test data

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| pytest | 9.2.0 | Default test runner | 9.x adds subtests, `pytest.toml` native config, strict mode; removed-in-9 deprecations are errors; requires >=3.10. |
| hypothesis | 6.179.0 | Property-based tests, edge-case discovery | Requires >=3.11; pair with pytest (`hypothesis[pytest]`). |
| pytest-cov / coverage | 7.1.0 / 7.18.1 | Coverage in CI | `--cov` with `[tool.coverage]`; coverage.py 7.18.1. |
| pytest-xdist / pytest-asyncio / pytest-mock | 3.9.0 / 1.5.0 / 3.17.0 | Parallel runs, async tests, mocking | Check plugin support when bumping pytest majors. |
| respx / time-machine / faker / factory-boy | 0.23.1 / 3.6.0 / 40.83.0 / 3.3.3 | Mock httpx / freeze time / fake data / fixtures | Keep generated data deterministic in tests. |

### Lint, format, type checking

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| ruff | 0.17.8 | Lint + format in one fast tool | Replaces flake8/isort/black; configure `[tool.ruff]`; 0.x versioning, Production/Stable classifier. |
| ty | 1.5.0 | Fast type checking + language server, uv/Astral-native | Rust; Production/Stable on PyPI; first-class Pydantic/Django/attrs/pytest support; claims 10x–100x mypy/Pyright speed ([ty docs](https://docs.astral.sh/ty/)); verify plugin parity for your stack. |
| mypy | 2.5.0 | Established type checker, largest plugin/stub ecosystem | 2.5 improves generic inference; next release drops running on Python 3.10; requires >=3.10 today. |
| pyright / basedpyright | 1.1.414 / 1.40.3 | Pylance-style checking / stricter community fork | Node-based (pyright wrapper; basedpyright bundles Node); basedpyright is a fork, not Microsoft. |
| pre-commit | 4.7.0 | Hook management locally and in CI | Optional; ruff and ty can run directly in CI. |

### Data engineering and tabular

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| pandas | 3.1.2 | General tabular analysis, CSV/Excel/SQL glue, default for most teams | pandas 3.0 (2026-01-21) made the string dtype the default and removed deprecated APIs; migrate via 2.3 first ([pandas 3.0 notes](https://pandas.pydata.org/docs/whatsnew/v3.0.0.html)). Requires >=3.11; see [pandas.md](pandas.md). |
| polars | 2.2.0 | Lazy/columnar pipelines, large files, multi-threaded queries | Different API, not a pandas drop-in; 2.x is current; requires >=3.11. |
| PyArrow | 27.0.0 | Columnar interchange (Parquet/Feather), zero-copy with pandas/polars/DuckDB | Brings Arrow dtypes/nulls semantics; common dependency of the others. |
| DuckDB | 2.0.1 | SQL over Parquet/CSV/DataFrames, local analytics | Embedded, no server; 2.0 major; complements rather than replaces a warehouse. |
| Dask / Xarray | 2026.11.0 / 2026.12.0 | Distributed pandas/NumPy / N-dimensional labeled arrays | Dask clusters add complexity; Xarray requires >=3.12; try Polars/DuckDB first on one machine. |

### Machine learning and AI

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| PyTorch | 2.16.0 | Default for deep learning research and custom training | Requires >=3.11; use the PyTorch index for CUDA/CPU variants; large wheels. See [pytorch.md](pytorch.md). |
| TensorFlow (+ Keras 3) | 2.22.1 (Keras 3.16.0) | TF-native models, TF Serving/TFLite, existing TF code | Keras 3 is the default; 2.22 added Python 3.14 support and CUDA 13 packages; requires >=3.10. See [tensorflow.md](tensorflow.md). |
| JAX | 0.12.2 | Functional/transform-based research, TPU/GPU numerics, custom autodiff | Requires >=3.12; ecosystem Flax 0.12.12, Optax 0.2.9 is research-oriented. |
| scikit-learn | 1.10.0 | Classical ML: preprocessing, models, metrics, pipelines | Requires >=3.12; a Python 3.11 env limits you to older sklearn. |
| Transformers / Hub / datasets | 5.27.1 / 2.8.0 / 5.2.0 | Pretrained models, tokenizers, datasets | Transformers 5.x is a major line; pin versions and cache models for reproducibility. |
| XGBoost / LightGBM / CatBoost / statsmodels | 3.5.0 / 4.7.0 / 1.2.10 / 0.15.0 | Gradient-boosted trees / statistical inference on tabular data | XGBoost requires >=3.12; baseline before deep learning on tables; statsmodels for inference, sklearn for prediction. |
| ONNX Runtime / vLLM / LLM SDKs | 1.32.0 / 0.36.0 / openai 3.76.1, anthropic 2.25.0 | Deploy trained models / self-host LLMs / hosted API clients | ONNX export needs per-model testing; vLLM needs >=3.11,<3.15 and GPU for real serving; SDK majors track API changes. |

### Visualization

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| matplotlib | 3.11.2 | Publication-quality static plots; foundation for others | Default for reports/papers; see [matplotlib.md](matplotlib.md). |
| seaborn | 0.13.2 | Statistical plots over pandas DataFrames | Convenience layer on matplotlib; last release 2024-01 — still usable, check for newer feature needs. |
| plotly | 7.3.0 | Interactive charts, web dashboards (Dash), notebooks | 7.x current; heavy JS payload for static pages. |
| altair | 6.4.0 | Declarative Vega-Lite charts, consistent grammar | Requires >=3.11; pairs well with Streamlit/pandas; limited for very large data. |

### Notebooks and interactive computing

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| JupyterLab / Notebook / `jupyter` | 4.7.0 / 7.7.0 / 1.1.1 | Standard multi-kernel IDE / classic notebook UI / install-all meta package | JupyterLab has the extension ecosystem; the `jupyter` meta package just pulls components; see [jupyter.md](jupyter.md). |
| ipykernel | 7.4.0 | Python kernel for notebooks and IDE integration | Manage one env per kernel (`uv add ipykernel` or `uv run --with ipykernel`). |
| marimo | 0.26.1 | Reactive, reproducible notebooks stored as pure Python `.py` files; run as script/app | Still 0.x; different execution model (no hidden state); integrates with uv/PEP 723 ([marimo.io](https://marimo.io/)). |
| nbconvert / papermill | 7.18.0 / 2.7.0 | Execute/render notebooks in CI and reports | Pair with `nbmake` 1.5.5 or pytest for notebook tests. |

### Documentation

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| Sphinx | 9.2.0 | API docs from docstrings (`autodoc`), reST or Markdown via MyST | Requires >=3.13; `furo` 2025.12.19 theme; `myst-parser` 5.2.1 for Markdown. |
| MkDocs (+ Material) | 1.6.1 (+ 9.8.3) | Markdown-first docs sites, fast setup | Core MkDocs last release 2024-08; Material for MkDocs is active and usually the reason to pick it. |

### Web scraping and browser automation

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| beautifulsoup4 + lxml | 4.15.0 + 6.2.1 | Parse static HTML/XML | `lxml` is fast; `html5lib` for lenient parsing; `parsel` 1.12.1 adds CSS/XPath selectors. |
| Playwright | 1.66.1 | JS-rendered pages, end-to-end browser tests, screenshots | Browser binaries need `playwright install`; heavier; respect site ToS and robots. Selenium 4.55.0 only for existing grids/legacy suites. |
| Scrapy | 2.20.0 | Larger crawls with concurrency, pipelines, retries, throttling | Framework learning curve (Twisted); pairs with `parsel`; requires >=3.11. |
| requests / httpx + tenacity + trafilatura | 2.34.2 / 0.29.0 / 9.2.1 / 2.4.0 | Fetching pages and APIs, retries, article-text extraction | Prefer official APIs; rate-limit and set user agents; trafilatura is content extraction, not general scraping. |

### Scientific computing and domain libraries

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| NumPy | 2.6.0 | Array/numerics foundation | Requires >=3.12; NumPy 2.x is ABI-incompatible with 1.x-built extensions — check dependency support. See [numpy.md](numpy.md). |
| SciPy | 1.18.1 | Optimization, stats, signal, sparse, integrate, linalg | Requires >=3.12; builds on NumPy. |
| SymPy / NetworkX | 1.14.0 / 3.7 | Symbolic math (CAS) / graph algorithms | SymPy last released 2025-04, slow for heavy numerics; NetworkX is pure Python, not for huge graphs. |
| Astropy / Biopython | 8.0.3 / 1.89 | Astronomy / bioinformatics | Domain ecosystems; pin versions for reproducible science. |
| GeoPandas / Shapely / pyproj | 1.2.1 / 2.2.0 / 3.8.0 | Geospatial vector data | Shapely 2.x + pyproj + pyogrio/fiona stack; pyproj requires >=3.12. |
| Pint / Numba / Cython | 0.26.2 / 0.68.1 / 3.3.2 | Units / JIT for hot NumPy loops / C extensions | Pint requires >=3.12; Numba has a restricted Python subset; Cython needs a compiler. |
| scikit-image / Pillow / OpenCV | 0.26.0 / 13.0.0 / 5.1.0.95 | Image processing / imaging / computer vision | OpenCV 5.x is a major line; `opencv-python` vs `opencv-python-headless` on servers. |

### GUI

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| PySide6 | 6.12.1 | Qt desktop apps with LGPLv3/GPLv3/commercial licensing | Official Qt bindings; ships Qt; deploy with PyInstaller/Nuitka. |
| PyQt6 | 6.12.2 | Qt apps where GPLv3 or a commercial Riverbank license fits | GPLv3 or commercial only, no LGPL ([Riverbank](https://www.riverbankcomputing.com/software/pyqt/)); API close to PySide6. |
| Tkinter (stdlib) | — | Small internal tools, zero dependencies | Stdlib; dated widgets; no modern theming. |
| Kivy / Flet / wxPython / Toga | 2.3.2 / 1.2.2 / 4.4.0 / 0.6.0 | Touch/mobile UIs / Flutter-based UIs / native-looking desktop / BeeWare native apps | Smaller or different ecosystems; check platform packaging maturity. |

### Packaging, build, and task running

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| uv | 0.14.0 | Project/env/tool manager, lockfile, build, publish | See [packaging-and-uv.md](packaging-and-uv.md); local install is 0.13.15. |
| pip + venv | 26.3.1 | Baseline pip-compatible installs; environments without uv | PEP 668 blocks system installs; pip remains the compatibility floor. |
| build + twine + backends | 1.6.1 / 7.0.0 / hatchling 1.33.0, setuptools 84.2.1, flit-core 4.2.0 | PEP 517 builds and uploads without uv; choosing a backend | setuptools for extensions/legacy; hatchling/uv_build for modern pure Python. |
| maturin | 1.17.3 | Rust extension modules (PyO3) | `uv init --build-backend maturin`; per-platform wheels in CI. |
| Poetry / PDM / pipx / pip-tools | 2.5.4 / 2.30.1 / 1.22.0 / 7.7.0 | Teams on Poetry/PDM; isolated CLI installs; requirements locking | Poetry 2.x and PDM support PEP 621 `[project]`; `uv tool`/`uv pip compile` cover pipx/pip-tools if uv is present. |
| invoke / nox / tox / doit | 3.0.3 / 2026.12.24 / 4.71.1 / 0.37.0 | Task automation / Python-version matrices / build automation | For shell tasks, `just`/`make` or `uv run` scripts are often simpler; nox for Python matrices. |

### Logging, background work, security (cross-cutting)

| Choose | Version | When | Watch-outs |
|---|---|---|---|
| structlog / loguru | 26.1.0 / 0.8.0 | Structured logs / ergonomic app logging | structlog for JSON/structured pipelines; loguru for readable app logs; stdlib `logging` for zero deps. |
| celery / rq / dramatiq / arq | 5.7.0 / 3.1.0 / 2.2.1 / 0.28.0 | Background jobs | Broker required; choose by sync vs asyncio and simplicity. |
| redis / cachetools / diskcache | 8.2.1 / 8.0.5 / 5.6.4 | Shared cache / in-process cache / disk cache | Process-local vs shared; `functools.lru_cache` covers trivial cases. |
| cryptography / pyjwt / passlib | 51.0.1 / 2.15.1 / 1.9.6 | Crypto primitives, tokens, password hashing | Use audited primitives; never roll your own crypto; check wheel/OpenSSL support. |
| jinja2 / mako / tenacity / tqdm | 3.1.6 / 1.4.3 / 9.2.1 / 4.70.2 | Templating / retries / progress bars | Jinja2 is the default template engine; don't retry non-idempotent operations. |

## Archetype quick picks

- **New REST API service:** FastAPI + Pydantic + pydantic-settings + SQLAlchemy 2.1 + Alembic + httpx + pytest, served by uvicorn. Choose Django for admin/auth/ORM out of the box; 5.2 LTS for a long support window.
- **Data pipeline / analytics:** pandas 3.x (or Polars) + PyArrow + DuckDB, plus Dask/Xarray when scale or N-D data requires it; pytest + hypothesis; matplotlib/plotly for checks.
- **ML research / training:** PyTorch 2.16 (+ Lightning if needed) or JAX for research; Transformers/Hub for pretrained models; scikit-learn 1.10 for tabular baselines; ONNX Runtime for deployment; track envs with uv + lockfile.
- **CLI tool:** Typer 0.31 or Click 8.5 + Rich 15; package with uv_build; distribute via `uv tool`/pipx or wheels; pytest + ruff + ty.
- **Desktop app:** PySide6 (LGPL) by default; PyQt6 only if GPL/commercial licensing fits; Tkinter for small internal utilities; package per OS.
- **Notebook-led analysis:** JupyterLab 4.7, or marimo for reactive git-friendly `.py` notebooks; pin the kernel env with uv.

## Related notes

- [language.md](language.md), [standard-library.md](standard-library.md) — language and stdlib foundations; check the stdlib before adding a dependency.
- [packaging-and-uv.md](packaging-and-uv.md) — choosing, pinning, building, and publishing the libraries above.
- [numpy.md](numpy.md), [pandas.md](pandas.md), [matplotlib.md](matplotlib.md), [pytorch.md](pytorch.md), [tensorflow.md](tensorflow.md), [jupyter.md](jupyter.md) — data, ML, and notebook deep dives.
