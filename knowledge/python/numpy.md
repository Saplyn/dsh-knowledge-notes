# NumPy

> Last verified: 2026-12-30 · Applies to: NumPy 2.6.0 (Python 3.12–3.15) · Status: verified
> Sources: [NumPy 2.6.0 release notes](https://github.com/numpy/numpy/releases/tag/v2.6.0), [NumPy 2.5.0 release notes](https://numpy.org/doc/stable/release/2.5.0-notes.html), [NumPy 2.0 migration guide](https://numpy.org/doc/stable/numpy_2_0_migration_guide.html), [Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html), [Random Generator](https://numpy.org/doc/stable/reference/random/generator.html), [Interoperability with NumPy](https://numpy.org/doc/stable/user/basics.interoperability.html)
>
> NumPy 2.6.0 was released 2026-12-28 and requires Python >=3.12; wheels cover 3.12–3.15 ([PyPI](https://pypi.org/project/numpy/2.6.0/)). NumPy 2.5.0 dropped Python 3.11. NumPy 2.x is ABI-incompatible with 1.x binaries, so compiled extensions must be rebuilt against 2.x.

NumPy provides fixed-type, strided, multi-dimensional arrays and fast C-level
elementwise and reduction operations. The main things to get right are **views vs
copies** (mutation and memory) and **dtype promotion** (results and overflow).

## The ndarray model

An `ndarray` is a pointer to a flat buffer plus `shape`, `dtype` and `strides`
(bytes to step along each axis); `itemsize`/`nbytes` describe element and total
size. A view (slice, transpose, reshape when possible) reinterprets the same
buffer.

```python
import numpy as np

a = np.arange(12, dtype=np.int32).reshape(3, 4)  # C order by default
a.shape, a.dtype, a.strides, a.itemsize, a.nbytes
# ((3, 4), dtype('int32'), (16, 4), 4, 48)
a.T.shape, a.T.strides        # (4, 3), (4, 16) — a view, not a copy
np.shares_memory(a, a.reshape(2, 6))   # True — a view when no copy is needed
```

- `strides` are in bytes; non-contiguous arrays (e.g. `a[:, ::2]`, `a.T`) make
  some operations copy internally.
- `a.reshape(...)` returns a view when possible, otherwise a copy. Setting
  `a.shape`/`a.dtype` in place was deprecated in 2.5; use `np.reshape(a, shape)`
  (or `copy=False` to require a view) and `a.view(dtype)` instead.

## Creation

```python
np.zeros((2, 3), dtype=np.float64); np.ones_like(a); np.full((2, 2), 7)
np.arange(0, 10, 2)            # [0 2 4 6 8]
np.linspace(0, 1, 5)           # 5 evenly spaced points, endpoints included
np.eye(3, dtype=np.float32)
np.empty((2, 2))               # uninitialised — fill before reading
np.asarray([[1, 2], [3, 4]])   # copy only if needed; preferred over np.array
```

Pass `dtype=` explicitly at boundaries (file/network input, empty arrays,
integer counters) rather than relying on inference. `np.zeros`/`np.full` are
faster and clearer than building Python lists of lists.

## Indexing, slicing, and copies

```python
m = np.arange(12).reshape(3, 4)
m[1:3, ::2]                    # basic slicing -> view
m[[0, 2]]                      # integer-array (fancy) indexing -> copy
m[m % 2 == 0]                  # boolean mask -> flat copy
m[np.ix_([0, 2], [1, 3])]      # outer-product selection of rows x cols
m[..., None]                   # add a trailing length-1 axis
m[np.newaxis, :]               # add a leading length-1 axis
```

- Basic slicing, `...`, `None`/`np.newaxis`, `reshape` (when possible),
  `transpose`/`.T`, and `swapaxes` return **views**.
- Integer-array and boolean indexing return **copies**, even when the selection
  is contiguous. `m[m > 5]` is always 1-D.
- For N-D fancy indexing use `np.ix_` (or index arrays reshaped to broadcast),
  and remember the selection order follows the broadcast index arrays.

## Views vs copies

```python
a = np.arange(5)
v = a[1:4]
v[0] = 99
a                                  # array([ 0, 99,  2,  3,  4]) — view mutation
np.shares_memory(a, v)             # True
np.shares_memory(a, a[[1, 2]])     # False — fancy indexing copied
a[1:4].copy()                      # explicit independent copy
```

`np.shares_memory(a, b)` is the reliable test (can be costly for large arrays);
`np.may_share_memory` is cheap but conservative. `copy=` changed in NumPy 2.0
([migration guide](https://numpy.org/doc/stable/numpy_2_0_migration_guide.html#adapting-to-changes-in-the-copy-keyword)):

```python
x = np.arange(3)
np.array(x, copy=False)            # never copy; ValueError if a copy is required
np.array(x, copy=None)             # copy only if needed
np.array(x, copy=True)             # always copy (the default for np.array)
np.asarray(x)                      # copy only if needed — preferred
np.array(x, dtype=np.float64, copy=False)  # raises ValueError: Unable to avoid copy
```

## Broadcasting

Broadcasting aligns shapes from the **right**; each dimension must be equal, one
of them must be 1, or the dimension is missing. Size-1 dimensions stretch without
copying, and the result takes the elementwise maximum shape. A mismatch such as
`(3,)` with `(4,)` raises `ValueError`.

```python
x = np.arange(3)                    # (3,)
y = np.arange(4)[:, None]           # (4, 1)
(x + y).shape                       # (4, 3)
np.arange(3)[:, None] + np.zeros((1, 4))   # (3, 4) — outer-sum trick
np.broadcast_to(x, (2, 3)).flags.writeable  # False — read-only view
np.broadcast_shapes((3, 1), (1, 4))         # (3, 4)
```

Pitfalls: a `(n,)` vector is not a `(n, 1)` column; `(3, 2)` and `(2, 3)` do not
broadcast; `np.broadcast_to` never copies, so assign to `np.array(...)` or
`.copy()` before mutating.

## Ufuncs, reductions, and axes

```python
a = np.array([[1.0, 2.0], [3.0, 4.0]])
np.sin(a) * 2 + 1                  # elementwise, no Python loop
out = np.empty_like(a)
np.add(a, 1, out=out)              # write into a preallocated buffer
a.sum(), a.sum(axis=0), a.sum(axis=1)   # 10.0, [4., 6.], [3., 7.]
a.mean(axis=1, keepdims=True).shape     # (2, 1) — broadcasts back
a.argmax(axis=0)                   # [1, 1] — integer positions
np.any(a > 3), np.all(a > 0)       # True, True
```

- `axis=0` collapses rows (one result per column); `axis=1` collapses columns.
  `keepdims=True` keeps the reduced axis as size 1 so the result broadcasts with
  the input (useful for normalisation).
- `np.sum` on booleans counts `True`; `np.argmax`/`np.argmin` return positional
  indices (use `np.unravel_index` on a flat index).
- `where=` and `initial=` are available on reductions (e.g. `np.max(a, axis=0,
  initial=0)`, `np.sum(a, axis=0, where=a > 2)`), but `where` without `initial`
  can produce surprising values for `max`/`min`.
- **`np.vectorize` is a convenience loop**, not a performance tool: the docs say
  it is "provided primarily for convenience, not for performance" and is
  essentially a `for` loop (it also infers `otypes` on the first call; pass
  `otypes=` for empty inputs). Use ufuncs, `np.apply_along_axis` alternatives,
  or Numba/Cython for hot loops.

## Dtype promotion (NEP 50) and overflow

NumPy 2.x implements NEP 50: Python scalars are "weak" and adopt the array's
dtype when representable, while NumPy scalars keep their precision
([migration guide](https://numpy.org/doc/stable/numpy_2_0_migration_guide.html#changes-to-numpy-data-type-promotion)).

```python
(np.float32(3) + 3.).dtype                          # float32 (float64 in 1.x)
(np.array([3], dtype=np.float32) + 3.0).dtype       # float32 — weak Python float
(np.array([3], dtype=np.float32) + np.float64(3)).dtype  # float64 — strong scalar
np.result_type(np.int8, 1)                          # int8
```

- Cast explicitly when precision matters: `arr.astype(np.float64)`,
  `np.asarray(x, dtype=...)`, `np.result_type(...)`; in 2.6 use
  `np.add(..., casting="no")`-style checks to catch accidental casts.
- Fixed-width integer arithmetic wraps (arrays silently, NumPy scalars with a
  `RuntimeWarning`): `np.array([127], dtype=np.int8) + np.int8(1)` wraps, and
  `np.array([1], dtype=np.uint8) + 300` raises `OverflowError`. Choose a wider
  dtype (`int64`, `float64`) before arithmetic that can overflow.
- NumPy 2.6 tightens Python-scalar casting:
  `np.concatenate((np.array([1], dtype=np.uint8), 300), axis=None)` and
  `np.choose` raise `OverflowError` for out-of-range Python ints; `np.append`
  currently promotes to `int64` with a `FutureWarning` that says it will follow
  `concatenate` rules — prefer
  `np.concatenate((arr, values), axis=None)` or wrap scalars in a list.

## Random numbers: use `Generator`

```python
rng = np.random.default_rng(42)          # Generator (PCG64); pass it around
rng.normal(loc=0.0, scale=1.0, size=(2, 3))
rng.integers(0, 10, size=5)              # high is exclusive
rng.choice(["a", "b", "c"], size=3, p=[0.5, 0.3, 0.2])
rng.random(4)                            # uniform [0, 1)
rng.permutation(5); arr = np.arange(5); rng.shuffle(arr)
```

- `np.random.default_rng(seed)` is the recommended entry point and is
  reproducible; `np.random.seed`/`np.random.rand` mutate the legacy global
  `RandomState` and should only be used for old code. `Generator` and
  `RandomState` draw different streams, so do not mix them when reproducibility
  matters.
- For independent streams, spawn child seeds:
  `child = np.random.SeedSequence(42).spawn(2)[0]`; `np.random.default_rng(child)`.
- Pass an explicit `Generator` into functions instead of reseeding globals; in
  parallel code give each worker a distinct seed/stream.

## Linear algebra

```python
A = np.array([[3.0, 1.0], [1.0, 2.0]])
b = np.array([9.0, 8.0])
x = np.linalg.solve(A, b)              # prefer over np.linalg.inv(A) @ b
A @ x                                  # matmul; same as np.matmul
np.linalg.lstsq(A, b, rcond=None)[0]   # least squares
np.linalg.norm(A), np.linalg.eigvals(A)
```

- `@`/`np.matmul` follows NumPy matmul semantics: 2-D matrices multiply; 1-D
  operands are promoted then removed; stacks of matrices broadcast over leading
  dimensions. `*` is elementwise, not matrix multiplication.
- NumPy 2.6 deprecates `np.dot` when `a.ndim >= 2` and `b.ndim > 2`; migrate to
  `@`. `np.linalg.qr` dropped the old `'full'`/`'economic'` modes — use
  `'reduced'`/`'raw'`.

## NaN and float comparison

```python
a = np.array([1.0, np.nan, 3.0])
np.isnan(a)                                     # mask; use this, not a == np.nan
np.nanmean(a), np.nanstd(a)                     # ignore NaN (all-NaN warns)
np.isclose(np.nan, np.nan)                      # False
np.isclose(np.nan, np.nan, equal_nan=True)      # True
np.allclose(np.array([1.0]), np.array([1.0 + 1e-9]))
```

- NaN compares unequal to everything, including itself; `np.nan_to_num` replaces
  NaN with a value, and `np.isfinite` filters both NaN and infinities.
- `np.isclose`/`np.allclose` default to `rtol=1e-05, atol=1e-08`; pass explicit
  tolerances for domain-specific checks. Use `np.testing.assert_allclose` in
  tests. `np.errstate(divide="ignore", invalid="ignore")` suppresses warnings
  for intentional inf/NaN, not real bugs.

## Interop

```python
buf = bytearray(8)
arr = np.frombuffer(buf, dtype=np.int32)   # zero-copy view of the buffer
view = memoryview(arr)                     # buffer protocol in the other direction

import pandas as pd
df = pd.DataFrame({"a": [1, 2, 3]})
arr = df["a"].to_numpy()                   # pandas 3 CoW: may be read-only
arr = df["a"].to_numpy(copy=True)          # writable copy

import torch
t = torch.from_numpy(np.arange(3))         # shares memory with the ndarray
arr = t.numpy()                            # shares memory (CPU tensor)
arr = np.from_dlpack(t)                    # DLPack; generally a view
```

- NumPy converts foreign objects in order: buffer protocol, `__array_interface__`,
  then `__array__`; DLPack is only used explicitly via `np.from_dlpack`, which
  generally returns a view. NumPy 2.6 adds DLPack support for NumPy scalars;
  NumPy 2.5 made `from_dlpack` raise `BufferError` (instead of `RuntimeError`)
  for unsupported device/dtype/dimensions.
- `torch.from_numpy(arr)` shares memory on CPU (and the tensor is not
  resizable), so mutations are visible in both directions; `torch.tensor(arr)`
  copies. CUDA tensors must be moved to CPU (`.cpu()`) before NumPy access.
- pandas 3 Copy-on-Write can make `to_numpy()` read-only when it is a view; copy
  before mutating (see the pandas note in this domain).

## NumPy 2.x migration checklist

- Removed from the main namespace (use replacements): `np.float_` → `np.float64`,
  `np.complex_`/`np.cfloat` → `np.complex128`, `np.NaN` → `np.nan`, `np.Inf`/
  `np.infty` → `np.inf`, `np.NINF`/`np.PINF`, `np.alltrue` → `np.all`,
  `np.sometrue` → `np.any`, `np.product` → `np.prod`, `np.cumproduct` →
  `np.cumprod`, `np.round_` → `np.round`, `np.string_` → `np.bytes_`,
  `np.unicode_` → `np.str_`, `np.in1d` → `np.isin`, `np.row_stack` → `np.vstack`,
  `np.trapz` → `np.trapezoid`; `ndarray.ptp` → `np.ptp(arr)` and
  `newbyteorder` → `view`. `ruff check --select NPY201` auto-fixes many.
- `np.core` is private (`np._core`); `np.lib` is reduced to submodules such as
  `np.lib.array_utils`, `np.lib.npyio`, `np.lib.stride_tricks`; `np.strings` is
  the new string-ufunc namespace (prefer over `np.char`).
- Scalar `repr` is now explicit: `repr(np.float64(3.0))` is `'np.float64(3.0)'`;
  `.item()` returns a Python scalar. Windows default integers are now 64-bit.
- NumPy 2.5: `descending=True` for `np.sort`/`np.argsort`;
  `ndarray` supports `match`/`case` structural pattern matching;
  `np.reshape` instead of setting `.shape`; default allocator switched to
  `PyMem_RawMalloc`.
- NumPy 2.6: `np.top_k(a, k)` (returns `(values, indices)`) and
  `np.minmax(a, axis=...)` (returns `(min, max)`); `descending=` for
  `np.partition`/`np.argpartition`; `linalg.qr` legacy modes removed; `np.dot`
  high-dim deprecation; stricter Python-scalar casting (above); `np.append`
  future change; StringDType NaN-like inequality comparisons now return `True`;
  undocumented `dtype` positional argument of `ndarray.any`/`ndarray.all`
  removed.

## Pitfalls

- `and`/`or`/`not` on arrays raise `ValueError: The truth value of an array ...
  is ambiguous`; use `&`, `|`, `~` with parentheses: `(x > 5) & (x < 8)`.
  `x > 5 & x < 8` parses as `x > (5 & x) < 8` and gives the wrong answer.
- Fancy/boolean indexing copies; slice/transpose/reshape views mutate the parent.
- Integer arrays overflow silently (arrays) or raise on out-of-range Python
  scalars (NEP 50); verify dtypes before multiplying counts or timestamps.
- `np.vectorize` and Python `for` loops over arrays are slow; preallocate
  (`np.empty`) or collect lists and call `np.concatenate`/`np.array` once.
- `np.array(x, copy=False)` now raises if a copy is needed; use `np.asarray` for
  "copy if needed".
- `np.empty` contains arbitrary memory; `np.arange` with float steps can include
  rounding surprises — prefer `np.linspace` for fixed counts.
- Do not use `==`/`!=` with NaN; use `np.isnan`/`np.isclose` (or `equal_nan=True`).
- `dtype=object` arrays are slow and store pointers; keep numeric/string data in
  typed dtypes. `np.matrix` is legacy — use `ndarray` + `@`.
- `np.append`/`np.concatenate` in a loop reallocates each time; collect first.
- `np.dot` with high-dimensional `b` is deprecated in 2.6 — use `@`.

Related: [Python language](language.md).
