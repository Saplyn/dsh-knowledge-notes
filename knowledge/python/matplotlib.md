# Matplotlib

> Last verified: 2026-12-30 · Applies to: Matplotlib 3.11.2 (Python >=3.11; NumPy >=1.25) · Status: verified
> Sources: [What's new in 3.11.0](https://matplotlib.org/stable/release/prev_whats_new/whats_new_3.11.0.html), [3.11.2 release](https://github.com/matplotlib/matplotlib/releases/tag/v3.11.2), [API changes 3.11.0](https://matplotlib.org/stable/api/prev_api_changes/api_changes_3.11.0.html), [Application Interfaces (APIs)](https://matplotlib.org/stable/users/explain/figure/api_interfaces.html), [Backends](https://matplotlib.org/stable/users/explain/figure/backends.html), [Customizing with style sheets and rcParams](https://matplotlib.org/stable/users/explain/customizing.html)
>
> 3.11.2 (2026-09-11) is the latest patch; 3.11.0 shipped 2026-06-11. Matplotlib 3.11.2 requires Python >=3.11 and NumPy >=1.25 ([PyPI](https://pypi.org/project/matplotlib/3.11.2/)). 3.11 is the release that overhauled text and font rendering.

Matplotlib has an explicit object-oriented `Figure`/`Axes` API and an implicit
`pyplot` state machine. Use the OO API for scripts, libraries and reproducible
figures; use `pyplot` mainly for quick interactive work.

## Object-oriented API vs pyplot

- `plt.subplots()` creates a `Figure` and `Axes`; keep the returned objects and
  call methods on them. `pyplot` keeps a "current" figure/axes (`gcf`, `gca`),
  retains created figures until closed, and can silently act on the wrong
  figure when mixed with explicit objects — avoid mixing the two styles.
- 3.11 allows a standalone `Figure()` to be attached to/detached from pyplot with
  `plt.figure(fig)` (e.g. to show it interactively), and `figsize` accepts units:
  `(600, 400, "px")`, `(10, 6, "cm")` or `(None, 4)` for a partial size.

```python
import matplotlib
matplotlib.use("Agg")            # before importing pyplot; see Backends below
import matplotlib.pyplot as plt

x, y = [0, 1, 2, 3], [0, 1, 4, 9]
fig, ax = plt.subplots(figsize=(6.4, 4.8), layout="constrained")
ax.plot(x, y, label="signal", linewidth=2)
ax.set(xlabel="time (s)", ylabel="amplitude", title="Signal")
ax.grid(True, which="major")
ax.legend(loc="upper left", frameon=False)
fig.savefig("signal.png", dpi=150, bbox_inches="tight")
plt.close(fig)
```

## Common plots, labels, ticks, and legends

- Plot methods on `Axes`: `ax.plot` (lines), `ax.scatter`, `ax.bar`/`ax.barh`,
  `ax.hist`, `ax.boxplot`/`ax.violinplot`, `ax.errorbar`, `ax.fill_between`,
  `ax.step`, `ax.imshow`, `ax.contour`/`ax.contourf`, `ax.pcolormesh`,
  `ax.axhline`/`ax.axvline`/`ax.axvspan`, `ax.annotate(..., xy=..., xytext=...)`.
- Labels and scales: `ax.set(xlabel=, ylabel=, title=, xscale="log",
  yscale="log")`, `ax.set_xlim`/`ax.set_ylim`, `fig.suptitle`;
  `ax.set_xticks(ticks, labels=["a", "b"], rotation=30, ha="right")`,
  `ax.tick_params(...)`; `ax.grid(True, which="major")`.
- Colorbars: `im = ax.imshow(...)`; `fig.colorbar(im, ax=ax, label="value")`.
- Legends: `ax.legend(loc="upper left", ncol=2, frameon=False)`. An `"outside ..."`
  location is only valid for figure/subfigure legends — `fig.legend(loc="outside
  upper right")` works, while `ax.legend(loc="outside upper right")` raises
  `ValueError`; for an outside axes legend use
  `ax.legend(loc="upper left", bbox_to_anchor=(1.02, 1), borderaxespad=0)`.
- Dates: `fig.autofmt_xdate()` rotates/formats date ticks; `matplotlib.dates`
  offers locators/formatters when pandas/NumPy date axes need finer control.
- 3.11 added `ax.grouped_bar(datasets, tick_labels=...)` for grouped bar charts,
  `hatchcolor` separate from `edgecolor`, `edgegapcolor` on patches,
  `legend.linewidth`, and `bar_label` padding options.

```python
import numpy as np
grid = np.arange(9).reshape(3, 3)
fig, ax = plt.subplots(figsize=(5, 3.2), layout="constrained")
im = ax.imshow(grid, origin="upper", aspect="auto", cmap="viridis")
fig.colorbar(im, ax=ax, label="value")
ax.set_xticks([0, 1, 2], labels=["a", "b", "c"], rotation=30, ha="right")
ax.set_xlabel("column"); ax.set_ylabel("row")
fig.savefig("heatmap.svg", bbox_inches="tight")   # vector output
plt.close(fig)
```

## Subplots and layout

- `fig, axs = plt.subplots(nrows, ncols, figsize=..., sharex=True, sharey=True,
  layout="constrained", squeeze=False)`; index `axs[i, j]`, iterate `axs.flat`;
  `plt.subplot_mosaic([["left", "right"], ["left", "bottom"]])` for irregular
  grids; `fig.add_subplot`, `fig.subfigures`.
- Prefer `layout="constrained"` over `fig.tight_layout()`: it avoids overlapping
  labels, works with `colorbar`/legends/`suptitle`, and does not need calling
  after drawing. Do not combine constrained layout with `tight_layout()`;
  `fig.set_layout_engine("constrained")` switches at runtime, and
  `fig.subplots_adjust(...)` is for manual placement. In 3.11 `Figure.clear()`
  resets subplot parameters to defaults.
- Figure-level legend for multi-panel figures: `fig.legend(loc="outside upper
  right", ncol=2)`; don't call it without labelled artists.

```python
fig, axs = plt.subplots(2, 2, figsize=(7, 5), layout="constrained",
                        sharex=True, sharey=True, squeeze=False)
for ax in axs.flat:
    ax.plot([0, 1], [0, 1])
axs[0, 1].set_title("panel")
fig.suptitle("Overview")
fig.savefig("panels.pdf", bbox_inches="tight")
plt.close(fig)
```

## Styling: rcParams and style sheets

- Options live in `matplotlib.rcParams` (global). Precedence: runtime rcParams >
  style sheets > `matplotlibrc`. Set runtime defaults with
  `mpl.rcParams["lines.linewidth"] = 2` or `mpl.rc("lines", linewidth=2)`;
  restore with `plt.rcdefaults()`.
- Prefer scoped changes in libraries and scripts:
  `with mpl.rc_context({"font.size": 9, "pdf.fonttype": 42}): ...` (also a
  decorator) and `with plt.style.context("ggplot"): ...`.
- Style sheets: `plt.style.use("ggplot")`, `plt.style.use(["dark_background",
  "petroff8"])`, list names with `plt.style.available`. Style sheets only affect
  style-related rcParams (e.g. `backend` is ignored there).
- 3.11: accessible color cycles `petroff6`/`petroff8` are now built-in styles
  (`petroff10` since 3.10); `okabe_ito` is a registered named color sequence and
  colormap. Set the cycle with
  `mpl.rcParams["axes.prop_cycle"] = cycler(color=mpl.color_sequences["okabe_ito"])`.
  The 3.11 release-notes snippet `cycler(color="okabe_ito")` raises
  `ValueError: ... 'o' does not look like a color arg` in 3.11.2; pass the
  resolved sequence (verified locally). Grid styling now has separate
  `grid.major.*` and `grid.minor.*` rcParams, and `axes.prop_cycle` strings are
  parsed restrictively for security.

```python
import matplotlib as mpl
from cycler import cycler
import matplotlib.pyplot as plt

plt.style.use("ggplot")
with plt.style.context("petroff8"):          # 3.11 accessible cycle
    fig, ax = plt.subplots(); ax.plot([0, 1, 2], [0, 1, 4]); plt.close(fig)
with mpl.rc_context({"font.size": 9, "axes.titlesize": 10,
                     "axes.prop_cycle": cycler(color=mpl.color_sequences["okabe_ito"])}):
    fig, ax = plt.subplots(figsize=(3.5, 2.5))
    ax.plot([0, 1, 2], [0, 1, 4], label="a"); ax.legend()
    fig.savefig("paper.pdf", bbox_inches="tight"); plt.close(fig)
```

## Colormaps

- Access the registry via `matplotlib.colormaps["viridis"]`; the default
  `image.cmap` is `viridis`. Pass `cmap=` and explicit `vmin`/`vmax` or a
  `norm=` (`LogNorm`, `TwoSlopeNorm`, `BoundaryNorm`) to `imshow`, `pcolormesh`,
  `scatter` (`c=`+`cmap=`), `contourf`, etc., then add a colorbar.
- Choose by data type ([Choosing Colormaps](https://matplotlib.org/stable/users/explain/colors/colormaps.html)):
  sequential/perceptually uniform (`viridis`, `cividis`, `magma`, `plasma`,
  `inferno`) for ordered magnitudes; diverging (`RdBu_r`, `coolwarm`, `PiYG`)
  centred on a meaningful midpoint such as 0 (use `TwoSlopeNorm`); cyclic
  (`twilight`, `hsv`) for phase/wrapped values; qualitative (`tab10`, `Set2`,
  `okabe_ito`, `petroff8`) for categories. Avoid `jet`/`rainbow`: non-monotonic
  lightness exaggerates some bands and misleads in grayscale.
- Colorblind-safe options include `viridis`/`cividis` and the `okabe_ito` and
  `petroff6`/`petroff8` sequences. Show the colorbar for quantitative maps, and
  label it with units.
- 3.11: colormap constructors accept `bad=`, `under=`, `over=` at creation
  (`ListedColormap(colors, bad=..., under=..., over=...)`) and
  `cmap.with_alpha(alpha)` returns a faded copy. In-place mutation of colormaps
  (e.g. `cmap.set_bad(...)`) is **pending-deprecated** — use creation kwargs or
  `with_extremes(...)` (which returns a copy); `.copy()` only isolates a change,
  it does not remove the pending deprecation.

```python
import numpy as np
import matplotlib as mpl
import matplotlib.pyplot as plt
from matplotlib.colors import TwoSlopeNorm, ListedColormap

data = np.array([[-1.0, 0.0], [0.5, 1.0]])
fig, ax = plt.subplots(figsize=(4, 3), layout="constrained")
im = ax.imshow(data, cmap=mpl.colormaps["RdBu_r"],
               norm=TwoSlopeNorm(vmin=-1, vcenter=0, vmax=1))
fig.colorbar(im, ax=ax, label="deviation")
custom = ListedColormap(["red", "green", "blue"], bad="lightgrey",
                        under="darkblue", over="purple")   # 3.11
faded = mpl.colormaps["viridis"].with_alpha(0.6)           # 3.11
fig.savefig("map.png", dpi=150, bbox_inches="tight"); plt.close(fig)
```

## Backends, headless use, and Jupyter

- Without an explicit backend Matplotlib picks the first usable one:
  MacOSX, QtAgg, GTK4Agg, Gtk3Agg, TkAgg, WxAgg, then **Agg**. Agg is
  non-interactive and is selected on Linux when no display is available; on a
  desktop machine the default may be `qtagg`.
- For headless jobs/servers set `MPLBACKEND=Agg` in the environment or call
  `matplotlib.use("Agg")` **before** importing `pyplot`. Calling `use()` after
  pyplot import may not switch cleanly; `matplotlib.use("Agg", force=True)`
  does switch in 3.11.2 (verified locally). `plt.show()` on Agg only warns
  `FigureCanvasAgg is non-interactive, and thus cannot be shown` — save files
  instead.
- Backend errors such as `Cannot load backend 'TkAgg' ... no display name` mean
  a GUI backend was chosen on a headless host; install/use a GUI toolkit or
  switch to Agg.
- Jupyter: the default inline backend (`ipykernel.pylab.backend_inline`)
  renders a static image once, at the end of the cell (`plt.show()` triggers
  display); figures are not zoomable/updatable. For interactive widgets install
  `ipympl` and run `%matplotlib widget`; `%matplotlib inline` selects inline
  explicitly. `plt.show()` is optional in notebooks — the inline backend
  displays the current figure automatically.
- Scripts should not end in a blocking `plt.show()` under a GUI backend; guard
  interactive display behind `if __name__ == "__main__":` or use `savefig`.

## Saving figures

- `fig.savefig(fname, dpi=..., bbox_inches=..., pad_inches=..., transparent=...,
  facecolor=..., format=..., metadata=...)`; the format is inferred from the
  extension, or set `format=`. Vector formats: `pdf`, `svg`, `eps`; raster:
  `png`, `jpg`, `tif`. `savefig.dpi` defaults to `"figure"` (the figure's `dpi`,
  default 100), so pass `dpi=300` (or more) for raster output; vector formats
  ignore `dpi` except for rasterised artists.
- `bbox_inches="tight"` crops to the drawn artists (including outside legends);
  `pad_inches` defaults to 0.1, and `pad_inches="layout"` uses the constrained
  layout padding. `bbox_extra_artists=[...]` includes annotations not attached
  to an axes. `PdfPages` writes multi-page PDFs; `pil_kwargs` passes PNG/JPG
  options; `metadata` stores title/author/description.
- Save before closing/showing; `plt.close(fig)` frees memory. Pyplot warns
  `RuntimeWarning: More than 20 figures have been opened...` when figures are
  not closed (verified locally), and interactive backends keep windows alive —
  close figures in loops and batch jobs.
- Fonts in output: 3.11 embeds Type 3 (default `pdf.fonttype: 3`) and Type 42
  (`pdf.fonttype: 42`, TrueType) without the old limitations, and text should be
  selectable/copyable in PDF viewers. Some journals require TrueType — set
  `pdf.fonttype: 42`. SVG defaults to `svg.fonttype: "path"` (glyphs as paths,
  renders identically everywhere but text is not editable); use `"none"` to keep
  `<text>` elements.
- 3.11.2 fixed PDF `hexbin` clipping and improved image resampling speed; 3.11
  changed image rendering/alpha handling, so pixel-exact comparison against
  pre-3.11 output may fail.

## Publication-quality figures

- Work in inches: `figsize=(3.5, 2.6)` for a single-column figure, ~7 in for
  double column; use `layout="constrained"` and check at final size. Use a
  consistent font family (match the document), and set sizes explicitly in
  points with `rc_context` (`font.size`, `axes.labelsize`, `axes.titlesize`,
  `xtick.labelsize`, `ytick.labelsize`, `legend.fontsize`).
- For raster output use `dpi=300` or higher; for print/papers prefer PDF/SVG so
  text and lines stay sharp. Avoid resizing exported PNGs.
- Check legibility: readable font sizes at final scale, line widths ~1.5–2,
  distinct markers and line styles (not color alone), colorblind-safe palette
  (`okabe_ito`, `petroff8`, `viridis`), grayscale-safe lightness, no chartjunk.
- A compact paper-style setup:

```python
with mpl.rc_context({"font.size": 9, "axes.titlesize": 10,
                     "axes.labelsize": 9, "xtick.labelsize": 8,
                     "ytick.labelsize": 8, "legend.fontsize": 8,
                     "pdf.fonttype": 42, "svg.fonttype": "none"}):
    fig, ax = plt.subplots(figsize=(3.5, 2.6), layout="constrained")
    ax.plot([0, 1, 2], [0, 1, 4], linewidth=2, label="model")
    ax.set_xlabel("time (s)"); ax.set_ylabel("value"); ax.legend()
    fig.savefig("figure.pdf", bbox_inches="tight")
    fig.savefig("figure.png", dpi=300, bbox_inches="tight")
    plt.close(fig)
```

## pandas integration

- pandas' `Series.plot`/`DataFrame.plot` use matplotlib by default
  (`pd.options.plotting.backend == "matplotlib"`) and are thin wrappers around
  matplotlib plotting calls ([pandas visualization](https://pandas.pydata.org/docs/user_guide/visualization.html)).
  They return the matplotlib `Axes` (or a NumPy array of `Axes` when
  `subplots=True`).
- Pass `ax=` to compose into an existing OO figure: `df.plot(x=..., y=..., ax=ax)`.
  Without `ax`, `DataFrame.plot()` creates a new figure, while `Series.plot()`
  draws on the current axes when a figure exists (verified with pandas 3.1.2);
  always pass `ax` when you need predictable layout. `kind=` selects
  line/bar/barh/hist/box/kde/area/scatter/hexbin/pie.
- `df.plot(subplots=True, layout=(2, 2))` returns an array of axes; pandas
  applies `fig.autofmt_xdate()` for date indexes. Styling comes from rcParams, so
  set the style/rc context before plotting. pandas 3.1.0 lists matplotlib
  3.10.5 as its lowest tested optional version; pandas 3.1.2 fixed a `plot()`
  `ConversionError` for timezone-aware data with missing values.
- Close figures created by pandas (`plt.close(fig)`) and prefer returning the
  figure/axes from plotting functions rather than relying on pyplot globals.

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame({"x": [1, 2, 3], "y": [2, 1, 4]})
fig, ax = plt.subplots(figsize=(5, 3), layout="constrained")
df.plot(x="x", y="y", ax=ax, legend=False)   # returns ax
ax.set_ylabel("y")
fig.savefig("pandas_plot.png", dpi=150, bbox_inches="tight")
plt.close(fig)
```

## Matplotlib 3.11 changes worth knowing

- **Text/font overhaul:** libraqm enables complex scripts (Arabic, Hebrew),
  bidirectional text, ligatures and combining marks; remove any old
  `arabic_reshaper`/`python-bidi` pre-processing (text would be reversed twice).
  Missing glyphs fall back to the Last Resort font
  (`font.enable_last_resort`); `.ttc` font collections and all SFNT family names
  are supported; `MPL_IGNORE_SYSTEM_FONTS` ignores system fonts.
- **Math text:** italic and normal math fonts are now distinguished
  (`mathtext.default`), with new `\phantom`, `\llap`, `\rlap`, `\underline`.
  If you set `mathtext.default: it` in `matplotlibrc`, change it to `normal` to
  keep prior behavior.
- **Figure management/size:** attach standalone figures with `plt.figure(fig)`;
  `figsize` accepts `"in"`/`"cm"`/`"px"` and a partial `None`; `Figure.clear()`
  resets subplot parameters; `ax.xaxis_inverted`/`invert_xaxis` are discouraged
  in favour of the standard getter/setter on the axis (not removed).
- **Removed/deprecated:** `matplotlib.cm.get_cmap` and `plot_date` are removed;
  in-place colormap modification and arbitrary `axes.prop_cycle` expressions are
  pending-deprecated. 3.11.1/3.11.2 are bug-fix releases (image resampling, hexbin PDF
  clipping, mathtext braces, GIF frame skew, HiDPI toolbars, and more).

## Pitfalls

- **Global state:** `plt.*` mutates the current figure/axes; rcParams and
  `plt.style.use` are global. Use OO objects and `rc_context`/`style.context` in
  libraries; set defaults once at script start.
- **Figure leakage:** pyplot keeps figures alive until closed; repeated
  `plt.figure()`/`plt.subplots()` in loops exhaust memory and trigger the
  >20-figures warning. Close explicitly (`plt.close(fig)`), or reuse one figure
  and clear its axes.
- **Blocking `show()`:** GUI `plt.show()` blocks until windows close; on Agg it
  warns and does nothing. Save then close in batch code; only call `show()` in
  interactive/GUI contexts or notebooks.
- **Backend errors:** `matplotlib.use()` after importing pyplot is unreliable
  (use `force=True` or set the backend first); a GUI backend on a headless host
  fails to load. Set `MPLBACKEND=Agg` in CI/containers. If `~/.config/matplotlib`
  is not writable, Matplotlib warns and creates a temporary cache dir — set
  `MPLCONFIGDIR` to a writable path to avoid slow imports.
- **`imshow` orientation/aspect:** default `origin="upper"` puts row 0 at the
  top and default `aspect="equal"` keeps square pixels, so axes may not fill the
  subplot. Use `origin="lower"` for Cartesian images, `aspect="auto"` to
  stretch, `extent=[left, right, bottom, top]` for physical coordinates, and
  `interpolation="nearest"` to show pixels. 3.11 made image rendering and
  `alpha` handling more accurate, so old pixel comparisons can differ.
- **Legends outside axes:** `ax.legend(loc="outside ...")` raises; use
  `fig.legend(loc="outside upper right")` or `bbox_to_anchor`. Calling
  `fig.legend()` with no labelled artists warns.
- **Layout conflicts:** do not use `layout="constrained"` with
  `fig.tight_layout()`; `bbox_inches="tight"` can change final dimensions, so
  export all figures with the same settings.
- **Dates/pandas:** set the date axis on the right axes object;
  `fig.autofmt_xdate()` only affects the figure it is called on; pandas
  `.plot()` without `ax=` may create a new figure.
- **Fonts:** missing glyphs render as boxes unless a covering font is installed;
  check `font.family`/`font.sans-serif` and avoid relying on system-only fonts.
  Explicitly configure fonts for publication output.

Related: [NumPy](numpy.md), [pandas](pandas.md).
