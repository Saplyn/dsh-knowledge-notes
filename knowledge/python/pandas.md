# pandas

> Last verified: 2026-12-30 · Applies to: pandas 3.1.2 (Python >=3.11; NumPy >=2.0.2, >=2.3.3 on Python 3.14) · Status: verified
> Sources: [pandas 3.0.0 release notes](https://pandas.pydata.org/docs/whatsnew/v3.0.0.html), [pandas 3.1.0 release notes](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html), [Migration guide: Copy-on-Write and string dtype](https://pandas.pydata.org/docs/user_guide/migration.html), [DataFrame.groupby](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html), [pandas.merge](https://pandas.pydata.org/docs/reference/api/pandas.merge.html), [read_parquet](https://pandas.pydata.org/docs/reference/api/pandas.read_parquet.html)
>
> pandas 3.1.2 (2026-11-30) is the latest patch; 3.1.0 released 2026-10-22 and 3.0.0 on 2026-01-21 ([3.1.2 notes](https://pandas.pydata.org/docs/whatsnew/v3.1.2.html)). 3.1 requires NumPy >=2.0.2 (>=2.3.3 on Python 3.14) ([PyPI](https://pypi.org/project/pandas/3.1.2/)). PyArrow is optional but strongly recommended: `pip install "pandas[pyarrow]"` gives the Arrow-backed default string dtype and Parquet support.

pandas 3.x is a major release. Much 1.x/2.x advice about copies, string dtypes,
date units and offset aliases is now wrong; the sections below reflect 3.1 behavior.

## Upgrade path and 3.x breaking changes

Upgrade through pandas 2.3 first to surface deprecation warnings, then to 3.1.
pandas 3.0 introduced `pandas.errors.Pandas4Warning` (will become errors in 4.0)
and `Pandas5Warning`; treating those as errors in CI catches upcoming removals.

- **Copy-on-Write is the default and only mode.** Every subset/method result
  behaves as a copy; chained assignment never works and emits a
  `ChainedAssignmentError` warning; `SettingWithCopyWarning` is removed;
  `mode.copy_on_write` has no effect and is deprecated. Constructors copy NumPy
  arrays by default (`copy=False` opts out). Arrays from `.values`/`.to_numpy()`
  can be read-only views. See the [CoW guide](https://pandas.pydata.org/docs/user_guide/copy_on_write.html).
- **New default `str` dtype.** String columns are inferred as `str`
  (`pd.StringDtype(na_value=np.nan)`), backed by PyArrow when installed,
  otherwise by NumPy `object`. Missing values are always `NaN`; non-string
  assignment raises. It is an extension dtype, not `np.dtype`, so
  `dtype == object`, `np.issubdtype` and passing it as a NumPy `dtype=` break;
  use `pd.api.types.is_string_dtype`, `select_dtypes(include=["str"])`, or
  `astype("object")` for mixed Python objects. `astype("str")` now preserves
  missing values (`1.5, NaN` → `"1.5", NaN`) instead of stringifying them.
- **Timezones use stdlib `zoneinfo`** instead of pytz by default (pytz is no
  longer a required dependency; install `pandas[timezone]` if needed). Ambiguous
  or nonexistent local times now raise `ValueError` instead of pytz exceptions.
- **Datetime resolution.** String/datetime parsing defaults to microseconds
  (`datetime64[us]`), falling back to nanoseconds only when precision requires.
  In 3.1, numeric input keeps the `unit=` for interpretation but the result
  dtype also defaults to `us` (`pd.to_datetime([1], unit="s").dtype` is
  `datetime64[us]`). Use `as_unit()` for an explicit unit and avoid
  `astype("int64")` on datetimes (unit-dependent).
- **Offset aliases renamed/removed:** `M`→`ME`, `Q`→`QE`, `Y`→`YE`, `BM`→`BME`,
  `BQ`→`BQE`, `BY`→`BYE` (and `SM`→`SME`, `CBM`→`CBME`). `freq="M"` now raises
  `ValueError`; use `freq="ME"` and lowercase `"h"`, `"min"`, `"s"`.
- **`groupby` defaults `observed=True`** (3.0): unobserved categorical groups are
  dropped; pass `observed=False` to keep empty/zero groups. Nullable and PyArrow
  floats now treat `NaN` as `NA` consistently (arithmetic yields `<NA>`);
  `future.distinguish_nan_and_na` is an experimental opt-in.
- **Deprecated/removed keywords:** `copy=` is deprecated and has no effect on
  many methods (truncate, tz_convert, astype, reindex, rename, merge, ...;
  `.copy()` is the explicit copy); `inplace=` is deprecated (3.1) on methods
  that never truly worked in place — `drop`, `rename`, `reset_index`,
  `set_index`, `dropna`, `drop_duplicates`, `sort_values`, `sort_index`, `query`,
  `eval`; `fillna`/`replace` keep it. `DataFrame.stack()` defaults to
  `future_stack=True`; `concat(ignore_index=True, keys=...)` raises
  `ValueError`; `Series.values` for tz-aware/period/interval dtypes is
  deprecated in 3.1 (`Pandas4Warning`) — use `.array`/`.to_numpy()`.
- 3.1 additions: `DataFrame.select(...)`, `filter(cond=...)` for boolean masks,
  parallel `read_csv` (>=5 MB files), and `pd.col` expressions (3.0). 3.0 added
  Arrow PyCapsule support (`DataFrame.from_arrow`, `__arrow_c_stream__`),
  `left_anti`/`right_anti` merges, and validated `how=` in `merge`.

## Core objects and indexing

```python
import numpy as np
import pandas as pd

df = pd.DataFrame({
    "ts": pd.to_datetime(["2026-01-01", "2026-01-02", "2026-01-03"]),
    "city": ["Berlin", "Paris", "Berlin"],
    "temp": [2.5, 4.0, 1.5],
})
df.dtypes; df.shape; df.info()
df["temp"]; df[["city", "temp"]]
df.loc[df["city"] == "Berlin", ["temp"]]   # label-based; slices are inclusive
df.iloc[0:2, 1:3]                          # positional; end exclusive
df.at[0, "temp"]; df.iat[0, 1]             # fast scalar access
df.loc[df["temp"] > 2, "flagged"] = True   # the only way to update df
df.assign(temp_f=df["temp"] * 9 / 5 + 32)  # returns a new frame
df.select("city", temp_f=pd.col("temp") * 9 / 5 + 32)  # 3.1 + pd.col (3.0)
```

- `.loc` is label/boolean-mask based with inclusive slices; `.iloc` is purely
  positional with exclusive end; `.at`/`.iat` fetch/set one scalar.
- Under CoW, `sub = df[mask]; sub["x"] = 0` updates `sub` only. To update the
  parent use `df.loc[mask, "x"] = 0` or `df["x"] = ...`. `df["x"][0] = 1` is
  chained assignment: it warns (`ChainedAssignmentError`) and does nothing.
- `df["a"].to_numpy()` may be a read-only view of pandas data under CoW; use
  `.to_numpy(copy=True)` before in-place NumPy mutation. Defensive `.copy()`
  calls are no longer needed for correctness.
- `df.query("temp > 2")`, `df.assign(...)`, `pd.col(...)` (3.0) and
  `DataFrame.select(...)` (3.1) express column computations without lambdas.

## Dtypes and missing values

```python
s = pd.Series(["a", "b", None])             # dtype: str
s.dtype, pd.isna(s).tolist()                # (str, [False, False, True])
pd.Series([1, None], dtype="Int64")         # nullable; missing shows <NA>
pd.Series([1, 2], dtype="int64[pyarrow]")   # Arrow-backed
pd.Series([1.5, np.nan]).astype("str")      # ['1.5', nan] — missing preserved
df.convert_dtypes(dtype_backend="pyarrow")
```

- Inferred defaults: `int64`, `float64`, `bool`, `str`, `category`,
  `datetime64[us]`/`[ns]`, `timedelta64[...]`, and `object` when mixed.
  Nullable extension dtypes (`Int64`, `Float64`, `boolean`, `string`) and Arrow
  dtypes (`"int64[pyarrow]"`, `"string[pyarrow]"`) use `pd.NA`; NumPy-backed
  dtypes use `np.nan`/`pd.NaT`/`None`.
- Use `pd.isna()`/`notna()`, `fillna()`, `dropna()` for dtype-agnostic handling.
  `pd.NA` in a boolean context (`if ser[0]`) raises "boolean value of NA is
  ambiguous"; use `pd.isna(x)` on scalars, `.fillna(False)` or `.isna()` masks.
- The default `str` dtype cannot hold non-strings: setting a number raises.
  If a column really holds mixed objects, build it with `dtype="object"` or
  `astype("object")`; detect strings with `pd.api.types.is_string_dtype`.
- Nullable/Arrow floats: `NaN` is treated as `NA` by default, so
  `Float64` arithmetic can produce `<NA>`; `pd.options.future.distinguish_nan_and_na`
  changes this experimentally.
- Convert deliberately: `pd.to_numeric(s, errors="coerce")`,
  `s.astype("category")`, `s.astype("Int64")`, `df.convert_dtypes()`.

## CSV, Parquet, and Arrow I/O

```python
df.to_csv("data.csv", index=False)
df = pd.read_csv("data.csv", parse_dates=["ts"], usecols=["ts", "city", "temp"])
df_arrow = pd.read_csv("data.csv", parse_dates=["ts"], dtype_backend="pyarrow")
df.to_parquet("data.parquet", index=False)      # requires pyarrow/fastparquet
small = pd.read_parquet("data.parquet", columns=["ts", "temp"],
                        filters=[("temp", ">", 2.5)], dtype_backend="pyarrow")
```

- CSV is text: dtypes are re-inferred and dates remain `str` unless you pass
  `parse_dates=`/`date_format=`; pin types with `dtype=`, limit with
  `usecols=`/`nrows=`, and use `na_values=`.
- 3.1 speeds up the default C `read_csv` engine (typically 2–3×) and reads
  local, uncompressed files ≥5 MB in parallel; thread count is
  `mode.max_threads` (default min(CPUs, 6)); set it to 1 when your app already
  parallelises: `with pd.option_context("mode.max_threads", 1): ...`.
  `engine="pyarrow"` is an optional alternative.
- Parquet is columnar, typed and compressed; `columns=` and `filters=` are pushed
  down. Requires `pyarrow` (or `fastparquet`); use `index=False` when the index
  is not meaningful. Prefer Parquet over pickle for durable data — pickle is
  sensitive to pandas/Python versions.
- Arrow interop (3.0): `DataFrame.from_arrow(obj)`/`Series.from_arrow(obj)`, and
  pandas objects export via the Arrow PyCapsule stream interface
  (`__arrow_c_stream__`). `dtype_backend="pyarrow"` produces Arrow dtypes that
  round-trip cleanly to/from PyArrow and Polars.

## Groupby

```python
out = (df.groupby("city", as_index=False)
         .agg(n=("temp", "size"),
              mean_temp=("temp", "mean"),
              max_temp=("temp", "max")))
df.groupby("city")["temp"].transform("mean")     # row-aligned result
df.groupby("city").filter(lambda g: len(g) > 1)  # keep whole groups
df.groupby(pd.Grouper(key="ts", freq="ME"))["temp"].mean()
```

- Named aggregation (`name=(column, func)`) is the clearest way to build a
  result frame; `as_index=False` keeps group keys as columns. `size` counts
  rows; `count` excludes missing values. `transform` broadcasts an aggregate
  back to the original shape (usually better than a merge for adding column
  means); `filter` keeps or drops whole groups.
- `observed=True` is the 3.0 default: grouping by a categorical drops
  unobserved categories. Pass `observed=False` if empty/zero groups are needed.
  NaN keys are dropped by default (`dropna=False` keeps them).
- 3.0 added `skipna=` to groupby `sum`/`mean`/`median`/`prod`/`min`/`max`/`std`/
  `var`/`sem`, `kurt` in `agg`, and fixed unobserved-group results for
  `observed=False` (`prod`/`all`/`any`/`groups`).
- Use `sort=False` to preserve first-seen order. `pd.Grouper`/`resample` bucket
  datetimes; `.value_counts()` on a groupby gives per-group counts.

## Merge, join, and concat

```python
orders = pd.DataFrame({"order_id": [1, 2], "customer_id": [10, 11], "amount": [5.0, 7.0]})
customers = pd.DataFrame({"customer_id": [10, 12], "name": ["Ada", "Lin"]})
merged = orders.merge(customers, on="customer_id", how="left",
                      validate="many_to_one", indicator=True)
anti = orders.merge(customers, on="customer_id", how="left_anti")  # 3.0
rows = pd.concat([orders, orders], ignore_index=True)
cols = pd.concat([orders, customers], axis=1, join="inner")
```

- `how`: `inner` (default), `left`, `right`, `outer`, `cross`, `left_anti`,
  `right_anti`; invalid values raise in 3.0. `validate` accepts `one_to_one`/`1:1`,
  `one_to_many`/`1:m`, `many_to_one`/`m:1`, `many_to_many`/`m:m` and raises
  `MergeError` on violation. `indicator=True` adds `_merge` with values
  `left_only`, `right_only`, `both`; `suffixes=("_x", "_y")` resolves collisions.
- **Pitfalls:** duplicate keys on either side multiply rows — check row counts
  and use `validate`; **null keys match other null keys**, unlike SQL joins.
  `merge` ignores indexes when joining on columns; `join` joins on the index.
  Use `merge_asof`/`merge_ordered` for time-ordered joins.
- `concat(axis=0)` stacks rows and keeps duplicate indexes unless
  `ignore_index=True`; `concat(axis=1)` aligns on the index (outer by default,
  `join="inner"` for intersection). `keys=` adds a level; 3.0 raises when
  `ignore_index=True` is combined with `keys`. 3.0 also stopped ignoring `sort`
  when all inputs have a `DatetimeIndex`. Don't concat inside a loop — collect
  frames and call `pd.concat` once.

## Reshaping

```python
df["month"] = df["ts"].dt.month
long = df.melt(id_vars=["ts"], value_vars=["temp"],
               var_name="metric", value_name="value")
wide = long.pivot(index="ts", columns="metric", values="value")
summary = df.pivot_table(index="city", columns="month", values="temp",
                         aggfunc="mean", fill_value=0)
```

- `melt` goes wide → long; `pivot` goes long → wide and raises if index/column
  pairs are duplicated — use `pivot_table` (which aggregates, default mean) for
  non-unique data; `margins=True` adds totals and 3.0 forwards `**kwargs` to
  `aggfunc`. `crosstab` builds frequency tables; `explode` expands list columns;
  `pd.cut`/`pd.qcut` bin numeric data.
- `stack`/`unstack` move between columns and index levels; in 3.0
  `DataFrame.stack()` defaults to `future_stack=True` (passing `False` warns).
  `melt` keeps the original index unless `ignore_index=True`.

## Sorting, deduplication, and counts

```python
df.sort_values(["city", "temp"], ascending=[True, False],
               na_position="last", kind="stable")
df.drop_duplicates(subset=["city"], keep="last", ignore_index=True)
df["city"].value_counts(normalize=True, dropna=False)
```

- `sort_values` defaults to `na_position="last"`; `kind="stable"` preserves
  order of ties; `inplace` is deprecated — reassign instead. `sort_index` sorts
  by labels.
- `drop_duplicates` keeps the first occurrence by default; `keep=False` drops
  all duplicates; `duplicated(keep=...)` returns the mask. `nlargest`/
  `nsmallest` are faster than sorting for top-k; `rank` handles ties.
- `value_counts` defaults: `sort=True`, `ascending=False`, `dropna=True`,
  `normalize=False` — pass `dropna=False` to include missing. For multiple
  columns use `df.value_counts(subset=[...])` or `df.groupby(...).value_counts()`.

## Datetime, timezone, resample, rolling

```python
pd.to_datetime(["2026-01-01 10:00", "2026-01-01 11:00"], format="%Y-%m-%d %H:%M")
pd.to_datetime(["2026-01-01T10:00:00Z"], utc=True)   # datetime64[us, UTC]
ts = pd.Series(pd.date_range("2026-01-01", periods=24, freq="h"))
ts.dt.tz_localize("UTC").dt.tz_convert("Asia/Shanghai")
ts.dt.floor("h"); ts.dt.normalize()
df.set_index("ts").resample("D")["temp"].mean()
df.rolling("3D", on="ts")["temp"].mean()
```

- `pd.to_datetime(..., format=..., errors="coerce", utc=True)`: an explicit
  `format` is faster and stricter; `errors="coerce"` turns bad values into
  `NaT`; mixed formats need `format="mixed"`.
- 3.x date dtype defaults to `datetime64[us]`; convert with
  `Series.dt.as_unit("ns")` or `Series.dt.as_unit("s")`. Converting datetimes to
  integers with `astype("int64")` is unit-dependent; normalise the unit first.
- Timezones: `.dt.tz_localize` makes a naive series aware (ambiguous/nonexistent
  DST times raise `ValueError`; `ambiguous=`/`nonexistent=` control this),
  `.dt.tz_convert` changes zone, `.dt.tz_convert(None)` converts to UTC and
  drops tz. `.dt.tz` is a `zoneinfo.ZoneInfo` by default.
- `resample` needs a `DatetimeIndex` or `on=`; use aliases `"h"`, `"D"`,
  `"ME"`, `"QE"`, `"YE"`; `closed=`/`label=` control bucket edges; combine with
  `.agg(...)`. `rolling("7D")` gives a time-based window; `expanding()`,
  `ewm()`, `asfreq()`, and `pd.Grouper(key=..., freq=...)` complement it.
- `infer_freq` still returns a string in 3.1 with a `Pandas4Warning`; opt into
  offsets with `pd.set_option("future.infer_freq_returns_offset", True)` and
  use `.freqstr` when the string is needed.

## Performance guidance

- Vectorise: arithmetic, comparisons, `np.where`, `.isin()`, `.clip()`, and
  built-in reductions. Avoid `iterrows()` (row-by-row Python objects); if a loop
  is unavoidable use `itertuples()` or `.to_numpy()`, or `apply(..., engine="numba")`
  with numba installed. `apply(axis=1)` is still a Python loop.
- Read only what you need: `usecols=`, Parquet `columns=`/`filters=`; smaller
  dtypes (`category`, `int32`, Arrow dtypes) reduce memory; `dtype_backend="pyarrow"`
  on read gives Arrow-backed columns.
- Categoricals for low-cardinality strings: lower memory and faster groupby/joins;
  keep `observed=True` unless empty categories are required.
- CoW removes the need for defensive copies; reassign (`df = df.sort_values(...)`)
  and drop extra references so pandas can avoid copying.
- Collect rows in a list of dicts and build one `DataFrame` (or `concat` once);
  never append row-by-row. `DataFrame.select`/`assign` keep chains readable
  without mutating.
- `query`/`eval` can use numexpr when installed, but plain boolean masks are
  usually fast enough; measure before optimising. Prefer `transform` to
  merge-back for group aggregates, and `as_index=False` + named aggregation
  over resetting indexes.

## Pitfalls

- **Index alignment.** `df["a"] + s` aligns on index labels; mismatched indexes
  produce NaN. Use `.to_numpy()` or align/reset explicitly; assignment
  `df["new"] = s` also aligns.
- **`NaN` vs `None` vs `<NA>`.** Default dtypes use `NaN`, nullable/Arrow dtypes
  use `<NA>`; `object` columns may keep `None`. Use `pd.isna`, not `== None` or
  `is None` checks.
- **Merge surprises.** Duplicate keys multiply rows; null keys match each
  other; `merge` ignores indexes on column joins. Verify row counts and use
  `validate=`/`indicator=`.
- **`inplace=True`** returns `None` and is deprecated on non-in-place methods;
  reassign (`df = df.dropna()`) instead. `fillna`/`replace` keep the keyword,
  and since 3.0 return the updated object either way.
- **Chained assignment** (`df["x"][0] = 1`, `df[df.a > 0]["x"] = 1`) warns
  `ChainedAssignmentError` and does not update `df`. `SettingWithCopyWarning`
  no longer exists. Use `.loc`/`.at`.
- **Read-only arrays.** `.to_numpy()`/`.values` may be read-only under CoW;
  copy before mutating, and remember `.values` for tz/period/interval is
  deprecated (lossy).
- **`str` dtype checks.** `df.dtypes["city"] == object` is False for string
  columns in 3.x; use `is_string_dtype` and `select_dtypes(include=["str"])`.
- **`read_csv` dates** stay `str` without `parse_dates=`; `astype("int64")` on
  datetimes is unit-dependent; `M`/`Q`/`Y` frequencies raise.
- **`pd.NA` in `if`** raises; use `pd.isna(x)` on scalars or `.fillna(False)`.
- **`observed=True`** drops unobserved categories in groupby; `value_counts`
  drops NaN unless `dropna=False`; `groupby` drops NaN keys unless
  `dropna=False`.
- Constructors copy NumPy arrays by default; pass `copy=False` only when you
  control the array and want shared mutation.

## Polars as an alternative

Polars 2.2.0 (2026-11-24; requires Python >=3.11) is a Rust/Arrow-native
DataFrame library with eager `DataFrame` and lazy `LazyFrame` APIs, no index,
and parallel execution; 2.2 adds out-of-core joins. It fits large, columnar,
Parquet/Arrow-heavy workloads and pipelines that benefit from lazy optimisation,
while pandas remains the safer choice for the wider statistics/Excel ecosystem
and code written around an index. Polars has no row index, so reset a meaningful
pandas index into a column before converting; conversion helpers
`pl.from_pandas(...)` and `DataFrame.to_pandas()` exist (check index and dtype
options in the [pandas migration guide](https://docs.pola.rs/user-guide/migration/pandas/)).

Related: [NumPy](numpy.md).