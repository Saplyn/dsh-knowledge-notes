# Jupyter

> Last verified: 2026-12-30 · Applies to: jupyter 1.1.1, JupyterLab 4.7.0, Notebook 7.7.0, jupyter-core 5.9.1, ipykernel 7.4.0, nbclient 0.11.0, nbformat 5.11.1 · Status: verified
> Sources: [JupyterLab 4.7 changelog](https://jupyterlab.readthedocs.io/en/stable/getting_started/changelog.html), [Notebook 7.7 changelog](https://jupyter-notebook.readthedocs.io/en/stable/changelog.html), [ipykernel changelog](https://ipykernel.readthedocs.io/en/stable/changelog.html), [nbclient: Executing notebooks](https://nbclient.readthedocs.io/en/latest/client.html), [uv: Using uv with Jupyter](https://docs.astral.sh/uv/guides/integration/jupyter/), [Jupyter Server: Security](https://jupyter-server.readthedocs.io/en/latest/operators/security.html)

Jupyter is a set of components, not one package: a notebook document format (`.ipynb`), a server, a browser UI, and language **kernels** that execute cells. Everything below was checked against the 2026-12-30 releases.

## Components and versions

| Package | Version | Role / notes |
|---|---|---|
| `jupyter` | 1.1.1 | Convenience metapackage: installs Notebook, JupyterLab (added in 1.1), the IPython kernel, ipywidgets, nbconvert and jupyter-console. Don't depend on it from libraries; install components directly. |
| JupyterLab | 4.7.0 | Full web IDE: file browser, multiple tabs, terminals, debugger, extension manager. Requires Python >= 3.11. |
| Notebook | 7.7.0 | Single-document notebook UI **built on JupyterLab 4.7 components**; extensions compatible with JupyterLab 4.0; supersedes the legacy Notebook 6.x. Requires Python >= 3.11 (3.10 dropped). |
| ipykernel | 7.4.0 | The Python kernel. Python >= 3.11; 7.x adds experimental kernel subshells. |
| jupyter-core | 5.9.1 | `jupyter` CLI, paths and config resolution; Python >= 3.10. |
| nbclient | 0.11.0 | Executes notebooks headlessly; provides the `jupyter execute` command. |
| nbformat | 5.11.1 | Reads/writes/validates `.ipynb` (notebook format 4.x). |

At the same verification: IPython 9.19.1, nbconvert 7.18.0, jupyter-server 2.20+ (CurveZMQ kernel transport encryption).

- **Lab vs Notebook vs console:** JupyterLab is the full workbench; Notebook 7 is the focused single-notebook experience using the same components (same kernel, same `.ipynb`); a **console** is a kernel attached to a REPL — the terminal `jupyter console` or a JupyterLab code console. They all share notebooks/kernels, so switching UI does not change your files.
- **Kernel ≠ environment:** a notebook stores only a kernelspec name; it runs whatever interpreter that kernelspec points to, which may differ from the environment that launched Jupyter. Print `sys.executable` in the notebook when imports seem wrong.

## Install and run

```bash
uv init myproj && cd myproj
uv add jupyterlab
uv run jupyter lab                # http://localhost:8888/lab

# Keep Jupyter out of project dependencies, but run against the project env:
uv run --with jupyter jupyter lab
# Ad-hoc, fully isolated install:
uv tool run jupyter lab
```

- `uv add jupyterlab` + `uv run jupyter lab` is the simplest project setup; `uv run --with jupyter ...` keeps Jupyter out of `pyproject.toml` while the notebook still imports the project's installed packages ([uv guide](https://docs.astral.sh/uv/guides/integration/jupyter/)). With a plain `pip` setup, `pip install jupyter` installs the full notebook toolchain (Notebook, JupyterLab, kernel, ipywidgets, nbconvert, console); `pip install jupyterlab notebook` is the explicit equivalent.
- `jupyter lab` serves `http://localhost:8888/lab` and prints an auth token on startup. `jupyter notebook` opens the Notebook 7 UI.
- Install packages from the kernel, not from the server: `%pip install pkg` runs in the kernel's interpreter and shows its output in the cell. `!pip install` uses the server shell and can hit the wrong environment. With uv, `!uv add` edits the project; `!uv pip install` without a project kernel installs into Jupyter's isolated env and may vanish when the server restarts; `uv venv --seed` enables `%pip` into the project venv.

## Kernels and kernelspecs

```bash
python -m ipykernel install --user --name myenv --display-name "Python (myenv)"
jupyter kernelspec list
```

- The command registers the **current** interpreter; run it from the environment you want the notebook to use. `--user` writes to the user kernels directory; omit it to register inside the active environment.
- **uv project kernel** (recommended when installing packages inside notebooks): `uv add --dev ipykernel`, then `uv run ipython kernel install --user --env VIRTUAL_ENV "$(pwd)/.venv" --name=project`; start the server with `uv run --with jupyter jupyter lab`, then pick the `project` kernel.
- A kernelspec is a directory containing `kernel.json` (e.g. `argv: ["python", "-m", "ipykernel_launcher", "-f", "{connection_file}"]`, `display_name`, `language`, and optional `metadata`). `jupyter --paths` shows user and environment kernel directories; jupyter-core 5 prefers environment-level paths when running inside a venv (`JUPYTER_PREFER_ENV_PATH` overrides).
- `ipykernel` 7.x (7.4.0 current): Python >= 3.11; `psutil` is optional at runtime; 7.0 introduced experimental **kernel subshells** (concurrent execution from a console while a cell runs) with intended 6.x compatibility, but downstream code may be affected — pin `ipykernel<7` if a tool breaks.
- In JupyterLab 4.7 / Notebook 7.7, a notebook can be **locked to its kernel** ("Lock kernel choice" / "Notebook kernel: Locked"); the `kernel_lock` metadata field is experimental.

## IPython essentials

```python
%load_ext autoreload
%autoreload 2            # 0/off, 1/explicit, 2/all, 3/complete; reloaded before each cell
%run script.py           # execute a script in this namespace (not a subprocess)
%timeit sum(range(10**6))
!python --version        # shell escape (runs on the server)
obj?                     # docstring; obj?? shows source (opens bottom panel in 4.7/7.7)
from IPython.display import display, Markdown
display(df)              # rich display; the last expression of a cell auto-displays
```

- `%%capture cap` captures a whole cell's output into `cap.stdout`/`cap.stderr`; `%%time`, `%%bash` and `%%writefile` are other common cell magics. `%pip` is the kernel-aware installer.
- `%autoreload 2` reloads all modules except `%aimport` exclusions; caveats: C extensions and some class/property rewrites cannot be reloaded ([autoreload docs](https://ipython.readthedocs.io/en/stable/config/extensions/autoreload.html)). Still restart before final checks — autoreload is a convenience, not reproducibility.
- JupyterLab/Notebook 7 normally render matplotlib figures inline without `%matplotlib inline`; that magic is only needed for older setups or non-default backends.
- Use `display()` for multiple objects, DataFrames, images and Markdown; `print()` only writes text to stdout.

## Notebook format and execution tooling

- An `.ipynb` file is JSON (nbformat 4.x): cells with `cell_type` (`code`/`markdown`/`raw`), `source`, `outputs`, `execution_count`, plus metadata (`kernelspec`, `language_info`, cell tags). Use `nbformat.read(..., as_version=4)` / `nbformat.write()` and `nbformat.validate()` rather than hand-editing JSON, especially with outputs.
- **nbclient** executes notebooks headlessly (the caller writes the result with `nbformat`); **nbconvert** converts and can execute. Pick nbclient/`jupyter execute` for execution-only jobs, nbconvert for HTML/PDF reports.

```bash
jupyter execute notebook.ipynb --inplace                 # nbclient CLI: execute and overwrite input
jupyter execute notebook.ipynb --inplace --allow-errors --timeout=600
jupyter execute notebook.ipynb --output=executed         # write executed.ipynb instead of overwriting
jupyter nbconvert --to notebook --execute --inplace notebook.ipynb
jupyter nbconvert --to notebook --execute notebook.ipynb   # writes notebook.nbconvert.ipynb
jupyter nbconvert --to html --execute notebook.ipynb       # execute + render report
```

```python
import nbformat
from nbclient import NotebookClient

nb = nbformat.read("notebook.ipynb", as_version=4)
client = NotebookClient(nb, timeout=600, kernel_name="python3", allow_errors=False)
client.execute()                    # raises CellExecutionError on the first failing cell
nbformat.write(nb, "executed.ipynb")
```

- `jupyter execute` only writes the executed notebook with `--inplace` or `--output=<base>`; by default it executes and writes nothing. It skips cells tagged `skip-execution` by default (`NbClientApp.skip_cells_with_tag`).
- `NotebookClient`/`ExecutePreprocessor` and the `jupyter execute` CLI all default to **no** timeout in nbclient 0.11.0 (the nbclient docs still say 30 s); pass `timeout=600` / `--timeout=600` for long cells (`-1` also disables). nbconvert: `--ExecutePreprocessor.timeout=600`.
- Both abort on the first exception unless you pass `allow_errors=True` / `--allow-errors` (nbconvert) — use that only for notebooks that intentionally demonstrate errors. A failing cell makes the command exit non-zero, which is what CI should rely on.
- `nbconvert` requires `--to` (no default since 6.0); `--to notebook --execute` saves outputs, `--to html --execute` renders. nbconvert 7.18.0 is current.

## Reproducibility practices

- **Hidden state is the main failure mode:** out-of-order execution, deleted definitions that still live in the kernel, and outputs that no longer match the code. Before sharing/committing/CI, **Restart Kernel and Run All Cells** from a clean kernel; rely on top-to-bottom execution; add assertions at checkpoints (`assert len(df) == n`, shape/dtype checks).
- **Move reusable logic into modules** (`src/` package) imported by the notebook and tested with pytest; keep notebooks for narrative and orchestration. `%autoreload 2` helps while editing modules, but restart before declaring success.
- **Pin the environment:** commit `uv.lock`/`pyproject.toml` (or a lockfile/requirements), run Jupyter from that environment, and create a project kernel. Record `sys.version` and package versions at the top of report notebooks; Colab installs are ephemeral and not reproducible.
- **Output hygiene:** `nbstripout --install` installs a git filter that removes outputs and execution counts on commit (the filter is declared `required`, so failures are not silently ignored); `nbstripout --install --attributes .gitattributes` also creates the attributes file. Keep executed outputs only where they are the deliverable (docs/reports), and never commit tokens, PII, credentials or large data dumps in outputs. Clear stale outputs before a clean run.
- **Jupytext** for reviewable notebooks: store a `# %%`-cell **percent-format** `.py` alongside the `.ipynb` (`jupytext --sync nb.ipynb nb.py`; declare pairs in `jupytext.toml` or notebook metadata). Percent format is recommended when you want explicit cell markers, works in VS Code/PyCharm/Spyder, runs as a plain script, and diffs cleanly in review.
- **Papermill** for parameterized runs: tag a cell `parameters`, then `papermill in.ipynb out.ipynb -p alpha 0.6` (`-f params.yaml`, `-y` for YAML); it executes with the parameters and saves the executed notebook — good for sweeps and scheduled reports.
- **nbval** for notebook tests: `pytest --nbval` executes notebooks and compares outputs; `--nbval-lax` runs them and checks for errors, comparing outputs only for cells marked `#NBVAL_CHECK_OUTPUT` (less brittle than exact-output comparisons). Add notebooks to CI alongside `jupyter execute`/`nbconvert --execute`.
- Version-control note: notebooks are JSON with outputs; without stripping, every run produces a noisy diff. Common setup: nbstripout + jupytext for code review, outputs regenerated in CI, and a small protected set of executed notebooks for documentation.

## Hosted and alternative surfaces

- **JupyterHub** — multi-user Hub that spawns one Jupyter server per user behind pluggable authenticators (OAuth, LDAP, etc.); the standard answer for team/class deployments ([docs](https://jupyterhub.readthedocs.io/)). Not the same as single-user `jupyter lab`.
- **Google Colab** — hosted notebooks with free/paid GPU/TPU runtimes; installs and VM state are ephemeral, and notebooks can access your Google Drive. Shared notebooks can run code with your account's access — review before running.
- **VS Code** — Jupyter extension opens `.ipynb`/interactive windows; install `ipykernel` in the project venv and select that environment as the kernel (uv's guide covers this for uv projects). Best for refactoring/debugging; the file stays a normal `.ipynb`/`.py`.
- **marimo** — a reactive Python notebook: cells form a dependency graph, changing one reruns its dependents, and notebooks are stored as Python files runnable as scripts or as web apps (`marimo run`); no hidden state by design ([marimo docs](https://docs.marimo.io/)). Choose it for reproducible pipelines/internal tools; tradeoffs are a stricter execution model and a smaller extension ecosystem than JupyterLab.
- **JupyterLab 4.7 / Notebook 7.7 highlights:** read-only notebooks can open in view-only mode; kernel locking (experimental); `?`/`??` help in a bottom panel; CSV viewer with "Default delimiter" and comment-line support; faster/multi-language debugger-console completions; MathJax 4.1; recently used commands; Notebook 7.7 can open notebooks without starting a kernel, and shows custom drives as tabs. Invalid `jupyter_lab_config.py`/`jupyter_config.py` now stop startup instead of being silently skipped.
- **ipykernel 7.4 / nbclient 0.11:** ipykernel 7.4 requires Python 3.11+, defers `psutil`, and continues the 7.x subshell work; nbclient 0.11 is a maintenance release (minimum versions, ignore a parallel-closing error) with the same `jupyter execute` CLI.

## Security

- **Running a notebook executes arbitrary code with your user's privileges.** Cell code, `!shell` escapes, `%run`, `%pip install` (setup code runs) and `jupyter execute`/`nbconvert --execute` all execute without a browser prompt. Never run untrusted notebooks on a machine or CI runner that holds secrets; use a container/sandbox with least privilege.
- **Opening untrusted notebooks:** Jupyter sanitizes untrusted HTML/JS outputs and never trusts Markdown HTML/JS; outputs are trusted only after you execute them in your own session (signature in `~/.local/share/jupyter/nbsignatures.db`) or after `jupyter trust nb.ipynb` / File → Trust Notebook. Do not mark a notebook you did not create as trusted just to see its outputs. Executed notebooks can also contain JavaScript in outputs — treat HTML exports as active content.
- **Server access = code execution:** token authentication is on by default and the token is printed at startup; `jupyter server list` shows running servers and tokens. Set a password (`jupyter server password`) or disable auth only when another layer (authenticating proxy) enforces access. The server binds to localhost by default — for remote access prefer SSH tunneling or a reverse proxy with TLS, or JupyterHub; see [Running a public Jupyter Server](https://jupyter-server.readthedocs.io/en/latest/operators/public-server.html).
- **Kernel transport:** kernel ZMQ sockets are unencrypted on localhost by default; any local process that can reach them can read IOPub output. jupyter-server 2.20+ supports CurveZMQ transport encryption: kernelspec declares `"metadata": {"supported_encryption": ["curve"]}` and `c.KernelManager.transport_encryption = "auto"` (or `"required"`); ipykernel 7.3+ handles the keys, and pyzmq must be built with libsodium (`python -c "import zmq; print(zmq.has('curve'))"`).
- **nbconvert rendering:** `/nbconvert/` endpoints add `sandbox allow-scripts` to the Content-Security-Policy by default (`c.ServerApp.nbconvert_csp_sandbox = True`); exports themselves may still contain JavaScript. Don't host untrusted exports or trust an HTML export just because it came from Jupyter.
- **CI:** treat notebooks as code — review diffs (nbstripout/jupytext help), pin dependencies, run in an isolated environment, and pass secrets via env vars at runtime rather than committing them in notebook output.

## Related notes

- [NumPy](numpy.md), [pandas](pandas.md), [matplotlib](matplotlib.md) — data and plotting used inside notebooks.
- [PyTorch](pytorch.md), [TensorFlow and Keras](tensorflow.md) — training/inference in notebooks; long training runs usually belong in scripts/modules, with notebooks for analysis and reporting.
