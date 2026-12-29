# TensorFlow and Keras

> Last verified: 2026-12-30 · Applies to: TensorFlow 2.22.1, Keras 3.16.0 (TF Python 3.10–3.14; Keras 3 Python >= 3.11) · Status: verified
> Sources: [What's new in TensorFlow 2.22](https://blog.tensorflow.org/2026/12/whats-new-in-tensorflow-222.html), [TensorFlow 2.22.1 release notes](https://github.com/tensorflow/tensorflow/blob/r2.22/RELEASE.md), [Keras 3.16.0 release notes](https://github.com/keras-team/keras/releases/tag/v3.16.0), [Keras: Getting started](https://keras.io/getting_started/), [Install TensorFlow with pip](https://www.tensorflow.org/install/pip), [tf.function API docs](https://www.tensorflow.org/api_docs/python/tf/function)

TensorFlow 2.x runs eagerly by default and compiles to graphs with `tf.function`; **Keras 3** is the high-level API bundled with current TensorFlow (pinned `keras >= 3.12.0` in TF 2.22, current release 3.16.0). Keras 3 also runs on JAX, PyTorch, NumPy and pluggable backends, so "Keras" and "TensorFlow" are no longer the same choice.

## 2.22 status and strategic context

- TF 2.22.1 is the current patch release on 2.22.0 (2.22 announced 2026-12-09): **Python 3.14 support** (`cp314` on Linux/macOS/Windows; Python 3.10–3.14 supported), **`tensorflow-cuda13`** packages (CUDA 13.0 + cuDNN 9.12) alongside the default CUDA 12.5 + cuDNN 9.10 wheels, **oneDNN 3.14.1**, and a pinned stable `keras >= 3.12.0`.
- **TensorBoard is no longer a default dependency since TF 2.21** (TF 2.22's notes repeat it as a breaking change): the `tensorboard` package is not installed by default. `tf.summary.*` and `tf.keras.callbacks.TensorBoard` raise `ImportError` until you `pip install tensorboard` ([release notes](https://github.com/tensorflow/tensorflow/blob/r2.22/RELEASE.md)).
- **Read the project's direction before starting new work:** the 2.22 announcement says the TF team will "continue to focus our resources exclusively towards fixing critical bugs and updating dependencies", accepting only critical fixes from the community; it recommends **Keras 3, JAX and TorchTPU** for new generative-AI work, and moving from TensorFlow Lite to **LiteRT** ([TF 2.22 blog](https://blog.tensorflow.org/2026/12/whats-new-in-tensorflow-222.html)). TensorFlow remains a stable choice for existing TF/TF Serving/tf.data systems, not the default bet for a greenfield GenAI stack.

## Install and GPU setup

- Use pip (TensorFlow is only officially released to PyPI; the docs advise against conda). Python 3.10–3.14; create an isolated environment first.
- CPU: `pip install tensorflow` (or `tensorflow-cpu`). Linux/WSL2 NVIDIA GPU: `pip install "tensorflow[and-cuda]"` (default CUDA 12.5 + cuDNN 9.10 wheels). CUDA 13: `pip install tensorflow-cuda13` (CUDA 13.0 + cuDNN 9.12, initial support). Exact package names and tested versions live in the [official pip install guide](https://www.tensorflow.org/install/pip); do not copy wheel URLs or CUDA versions from old posts.
- Verify: `python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"`.
- Platform limits: no official GPU support on macOS; macOS x86 wheels ended at TF 2.16 (Apple Silicon arm64 is supported); native-Windows GPU support ended at 2.10 — use WSL2. Linux AArch64 CPU wheels are built by AWS.

```python
import tensorflow as tf

gpus = tf.config.list_physical_devices("GPU")
for gpu in gpus:
    tf.config.experimental.set_memory_growth(gpu, True)  # grow on demand; call before GPU init
# Alternative: cap memory with tf.config.set_logical_device_configuration(...)
```

Memory growth must be set before TensorFlow initializes the GPU (before the first op/model); it cannot be configured on a physical device that already has virtual devices configured. Without it, TF may reserve most of the GPU and cause OOM for other processes.

## Eager tensors and variables

```python
x = tf.constant([[1.0, 2.0], [3.0, 4.0]])       # immutable tf.Tensor
v = tf.Variable(0.0, trainable=True)            # mutable, tracked by tf.Module/Keras
v.assign_add(1.0)
arr = x.numpy()                                 # explicit copy to NumPy (CPU)
h = tf.cast(x, tf.float16)
```

- `tf.Tensor` is immutable; every op returns a new tensor. `tf.Variable` holds mutable state (model weights, counters, BatchNorm statistics) and is tracked by `tf.Module`/Keras for checkpointing.
- Eager execution is the default: Python control flow, printing and `.numpy()` work directly. `.numpy()` is not available on symbolic tensors inside a graph (e.g. inside `tf.function` without eager execution).
- Prefer `tf.cast` for dtype changes and keep variables in `float32` for stability unless using a mixed-precision policy.

## `tf.function`, AutoGraph and retracing

```python
@tf.function(input_signature=[
    tf.TensorSpec([None, 32], tf.float32),
    tf.TensorSpec([32, 10], tf.float32),
    tf.TensorSpec([10], tf.float32),
])
def forward(x, w, b):
    tf.print("runs at execution time")   # tf.print: runtime; Python print() runs only at trace
    return tf.matmul(x, w) + b
```

- `@tf.function` traces a Python function into a graph once per **input signature** and executes the graph on later calls. Use it for training steps and hot loops; keep `@tf.function` boundaries around tensor code, not around Python orchestration.
- **Python side effects run only during tracing:** `print`, appending to Python lists and mutating Python state. Use `tf.print`, `tf.Variable`/`tf.TensorArray`, or `tf.py_function` for runtime behavior; AutoGraph converts `if`/`for` whose conditions are tensors into graph ops (conditions built from Python values are resolved at trace time). `tf.config.run_functions_eagerly(True)` is a debugging switch, not a production setting.
- **Retracing** happens when the Python arguments change type/value (Python ints, lists) or when tensor shapes become less specific. Symptoms: graph count grows, startup slows, warnings in the log. Fix with `input_signature=[tf.TensorSpec(...)]`, pass tensors instead of Python values, and `@tf.function(reduce_retracing=True)`; keep variable creation outside the traced function.
- `jit_compile=True` requests XLA compilation (best on TPU/GPU with static shapes). XLA rejects dynamic shapes and some ops; use it selectively and benchmark.
- Avoid capturing Python objects that hold tensors or state in a `tf.function`; pass them as arguments or make them `tf.Variable`s.

## `GradientTape` and `tf.Module`

```python
class Linear(tf.Module):
    def __init__(self, in_dim, out_dim):
        super().__init__()
        self.w = tf.Variable(tf.random.normal([in_dim, out_dim]))
        self.b = tf.Variable(tf.zeros([out_dim]))
    def __call__(self, x):
        return x @ self.w + self.b

@tf.function
def train_step(x, y):
    with tf.GradientTape() as tape:
        logits = model(x)
        loss = loss_fn(y, logits)
    grads = tape.gradient(loss, model.trainable_variables)
    grads, _ = tf.clip_by_global_norm(grads, 1.0)
    optimizer.apply_gradients(zip(grads, model.trainable_variables))
    return loss
```

- `GradientTape` records operations on watched variables. By default it watches trainable `tf.Variable`s; call `tape.watch(t)` for non-variable tensors or non-trainable variables, and use `persistent=True` if you need multiple `tape.gradient()` calls from one tape.
- `tape.gradient` returns `None` for tensors with no gradient path — filter `None` gradients or guard before clipping/applying.
- `tf.Module` tracks variables and submodules; `module.trainable_variables` feeds the tape and optimizer. Save/load a `tf.Module` with `tf.saved_model.save`/`tf.saved_model.load`; Keras models have a higher-level `.keras` save.
- `tf.function` + `GradientTape` is the standard custom loop; for Keras, prefer `model.fit` unless you need per-step control (then override `train_step` or write the loop with `tf.GradientTape`).

## `tf.data` pipelines

```python
ds = (tf.data.Dataset.from_tensor_slices((x, y))
      .shuffle(10_000, seed=0, reshuffle_each_iteration=True)
      .batch(64, drop_remainder=True)
      .map(preprocess, num_parallel_calls=tf.data.AUTOTUNE)
      .prefetch(tf.data.AUTOTUNE))
```

- **Order matters:** `shuffle` before `batch` (shuffling after `batch` shuffles batches, not examples); `cache()` after parsing/augmentation and before `shuffle` if the dataset fits in memory and you want one decode per epoch; `prefetch(tf.data.AUTOTUNE)` last; `map(..., num_parallel_calls=tf.data.AUTOTUNE)` for CPU-heavy parsing. Expensive vectorized ops can be faster after `batch` (`batch` → `map`); benchmark.
- `shuffle(buffer_size)` only shuffles within the buffer; use a buffer at least as large as the dataset for a true shuffle, trading memory for randomness. For reproducible evaluation use no shuffle (or a fixed seed and `reshuffle_each_iteration=False`).
- `drop_remainder=True` yields fixed batch shapes (good for XLA/`jit_compile`, avoids retracing the last partial batch) at the cost of dropping the final examples. For variable-length sequences use `padded_batch`/`ragged_batch`.
- Keep input pipelines on the host and use `.prefetch(tf.data.AUTOTUNE)` to overlap host preparation with GPU work; avoid Python side effects in `map` (use `tf.py_function` only when necessary, and remember it is not graph-safe/XLA-compatible).
- For pipelines generated in Python, `tf.data.Dataset.from_generator` requires an `output_signature`.
- Keras 3.16 notes zero-copy `tf.data.Dataset` handling on JAX/NumPy backends and multi-process sharding for Torch `DataLoader`/`PyDataset`; dataset-adapter support still depends on the backend, so validate on yours. `keras.utils.PyDataset` is the portable custom data source across backends.

## Keras 3 high-level API

```python
import keras

model = keras.Sequential([
    keras.Input(shape=(32,)),
    keras.layers.Dense(64, activation="relu"),
    keras.layers.Dropout(0.1),
    keras.layers.Dense(10),
])
model.compile(optimizer=keras.optimizers.Adam(1e-3),
              loss=keras.losses.SparseCategoricalCrossentropy(from_logits=True),
              metrics=["accuracy"])
history = model.fit(train_ds, validation_data=val_ds, epochs=10,
                    callbacks=[keras.callbacks.EarlyStopping(patience=3, restore_best_weights=True),
                               keras.callbacks.ModelCheckpoint("best.keras", save_best_only=True)])
```

- Functional API for multi-input/output or branching models: `inputs = keras.Input(...)`, apply layers, `model = keras.Model(inputs, outputs)`. Use `keras.Sequential` for a plain stack.
- `compile` → `fit` → `evaluate` / `predict`. `predict` returns NumPy arrays in batches; don't use it inside a training loop. Common callbacks: `ModelCheckpoint`, `EarlyStopping`, `ReduceLROnPlateau`, `TensorBoard`, `CSVLogger`; `TensorBoard` requires the separately installed `tensorboard` package on TF 2.22 (Keras 3.16's callback can write without TensorFlow via `tensorboardX`).
- **Saving (Keras 3):** full-model save is `.keras` only: `model.save("model.keras")` / `keras.models.load_model("model.keras")`; weights only: `model.save_weights("model.weights.h5")` (must end in `.weights.h5`). `.keras` is a zip of config, H5 weights and metadata ([serialization guide](https://keras.io/guides/serialization_and_saving/)).
- **Custom objects:** define `get_config()` (and `from_config()` when constructor args are objects) and register the class with `@keras.saving.register_keras_serializable(package="MyLayers")`; alternatively pass `custom_objects=` to `load_model`. `.keras` does not store Python source, so loading requires the class definition. `load_model(..., safe_mode=True)` is the default and refuses unsafe `Lambda` deserialization; only set `safe_mode=False` for models you trust (it can execute arbitrary code).
- **Export for inference:** `model.export(path, format=...)` supports `tf_saved_model` (default; reload with `tf.saved_model.load`), `xla_saved_model` (JAX backend), `onnx`, `openvino`, `litert`, and `torch` (ExportedProgram) in Keras 3.16 ([Model.export API](https://keras.io/api/models/model_saving_apis/export/)). Keras 3.16 hardens `.keras` loading (decompression-bomb rejection, restricted dataset unpickling, stricter deserialization).

## Keras 3 multi-backend

```bash
export KERAS_BACKEND="jax"     # or "torch", "tensorflow", "numpy", "mlx", "openvino"
```

```python
import keras
from keras import ops
y = ops.relu(ops.matmul(x, w) + b)   # backend-agnostic ops
```

- The backend is chosen **before** `import keras` (env var `KERAS_BACKEND`, or `~/.keras/keras.json`) and cannot change afterwards. Built-in backends: JAX, TensorFlow, PyTorch, NumPy. In 3.16, OpenVINO moved out of the core package and MLX is recognized as a pluggable backend (`keras-mlx`, `keras-openvino`; install with `pip install "keras[mlx]"` / `"keras[openvino]"`); custom backends follow the `keras_<name>` convention.
- Write custom layers/models with `keras.ops`, `keras.random` and Keras layers, not `tf.*`/`torch.*`, or the code only runs on one backend. `keras.backend.backend()` lets you branch where unavoidable.
- 3.16 breaking changes to know: on JAX/NumPy/PyTorch, 64-bit inputs are capped to 32-bit by default (`x64_mode="off"`); set `keras.config.set_x64_mode("explicit_x64")` or `KERAS_X64_MODE=explicit_x64` to keep int64/float64. TensorFlow is the exception (`explicit_x64` is its default and only mode). Minimum PyTorch is now 2.6.0; `.keras` archives with NPZ weights no longer load; OpenVINO is no longer bundled.
- 3.16 additions: `keras.layers.TernaryDense`/`keras.layers.Mosaic`, `keras.losses.SparseCategoricalFocalCrossentropy`, `keras.ops.grad` (experimental), ternary/int2 packing helpers, `steps_per_execution > 1` on JAX/PyTorch, fewer `torch.compile` graph breaks on the PyTorch backend, and data/model parallel training on the PyTorch backend.
- Keras 3's minimum TensorFlow backend is 2.16.1 ([keras on PyPI](https://pypi.org/project/keras/)); TF 2.22.1 pins `keras >= 3.12.0`. The Keras compatibility matrix still listed `keras==3.15.1` with `tensorflow==2.20.0` at verification, so the exact 3.16.0/2.22.1 pairing is worth a smoke test (`needs-recheck` if you pin both).

## Mixed precision and distributed training

```python
keras.mixed_precision.set_global_policy("mixed_float16")   # before building layers; "mixed_bfloat16" on TPU/Ampere+
model.compile(optimizer=keras.optimizers.Adam(1e-3), loss=..., metrics=[...])
# compile(auto_scale_loss=True) wraps this optimizer for mixed_float16; in a custom loop:
opt = keras.optimizers.LossScaleOptimizer(keras.optimizers.Adam(1e-3))
```

- `keras.mixed_precision.set_global_policy("mixed_float16")` at program start (before building layers). Keep the output layer in `float32` for numerical stability (e.g. `Dense(10, dtype="float32")`).
- **Loss scaling:** `float16` needs dynamic loss scaling; `bfloat16` does not. In Keras 3.16, `model.compile(..., auto_scale_loss=True)` (the default) automatically wraps the optimizer in `LossScaleOptimizer` when the policy is `mixed_float16`; in a custom `GradientTape` loop you must wrap it yourself. Old `tf.keras` mixed-precision guides describe the Keras 2 API (`tf.keras.mixed_precision.*`, `LossScaleOptimizer.get_scaled_loss`) — do not copy them into Keras 3 code.
- **Multi-GPU, TF backend:** use `tf.distribute.MirroredStrategy` and create the model, optimizer and `compile()` **inside** `strategy.scope()`; then `fit` as usual. The batch size you pass is the global batch size. For multi-host use `MultiWorkerMirroredStrategy` with `TF_CONFIG`. Keras 3.16 warns and falls back to `jit_compile=False` when `jit_compile=True` is used under a multi-replica `tf.distribute` strategy.
- **Keras 3 distribution API:** on JAX/PyTorch backends, `keras.distribution` provides `DataParallel`, `ModelParallel`, `LayoutMap`/`DeviceMesh` and `set_distribution(...)`; 3.16 adds data/model parallel support on the PyTorch backend. Use `tf.distribute` for the TensorFlow backend and `keras.distribution` for JAX/Torch — don't mix the two.

## PyTorch vs TensorFlow/Keras: a short decision note

- **Existing TensorFlow codebase, TF Serving, `tf.data`, TFX, TPU-on-TF, or LiteRT edge deployment** → stay on the TensorFlow backend + Keras 3. Migrate Keras 2 code with the [Keras 2→3 migration guide](https://keras.io/guides/migrating_to_keras_3/); use `tf-keras` (`TF_USE_LEGACY_KERAS=1`) only as a temporary escape hatch, not for new code.
- **Research, custom training loops, dynamic control flow, Hugging Face/torchao/ExecuTorch ecosystem, or PyTorch-native infra** → PyTorch (see the `pytorch` note in this domain). Its 2.16 removal of TorchScript makes `torch.export`/`torch.compile`/ExecuTorch the deployment path.
- **Keras ergonomics without a framework lock-in:** Keras 3 + JAX (TPU/large-scale) or Keras 3 + PyTorch. Write layers once with `keras.ops`, switch with `KERAS_BACKEND`.
- **New generative-AI work in 2026:** Google's own TF 2.22 guidance points to Keras 3, JAX and TorchTPU; treat TensorFlow 2.22 as a maintenance-oriented release for existing systems.
- **Deployment:** TensorFlow SavedModel + TF Serving for TF models; `torch.export`/AOTInductor/ExecuTorch or ONNX for PyTorch; LiteRT (not TFLite) for on-device.

## Ecosystem

- **TensorBoard:** separate package now (TF 2.22); `pip install tensorboard`, then `tf.summary` writers or `keras.callbacks.TensorBoard(log_dir=...)`. Run `tensorboard --logdir <dir>`.
- **TF Serving:** [2.22.0](https://github.com/tensorflow/serving/releases/tag/2.22.0) tracks TF 2.22.0; serves SavedModel over gRPC/REST. Export from Keras 3 with `model.export(path, format="tf_saved_model")` (reload with `tf.saved_model.load` and call `.serve(...)`); use `keras.export.ExportArchive` when you need custom serving endpoints — its first endpoint is aliased to `serving_default` for TF Serving.
- **LiteRT (formerly TensorFlow Lite):** Google's on-device runtime. Existing TFLite packages still work, but new features/performance work land only in LiteRT; migration is mostly a package-name change ([LiteRT migration guide](https://developers.google.com/edge/litert/migration)). `tf.lite` is slated for removal from the TF Python package (TF 2.20 notes); Keras 3.16 can export `format="litert"`.
- **KerasHub** (`pip install keras-hub`) for pretrained models/backbones; note it pulls in TensorFlow for `tf.data` preprocessing even when training on another backend. **TFDS** (`tensorflow_datasets`, `tfds.load`) for public datasets.
- **JAX / TorchTPU:** see the TF 2.22 blog's recommendation; JAX is a first-class Keras 3 backend.

## Pitfalls checklist

- **Eager vs graph:** Python `if`/`print`/`.numpy()` work eagerly but not on symbolic tensors; inside `tf.function` use `tf.cond`, `tf.print`, and tensor ops. Debug with `tf.config.run_functions_eagerly(True)`.
- **Python side effects in `tf.function`** run once per trace, not per call; use `tf.print`, `tf.Variable`/`tf.TensorArray`, or `tf.py_function` (graph/XLA-unfriendly).
- **Retracing:** pass tensors, not varying Python values; add `input_signature` and/or `reduce_retracing=True`; never create variables inside the traced function.
- **`tf.data` order:** `shuffle` before `batch`; `cache` before `shuffle`; `prefetch(AUTOTUNE)` last; `drop_remainder=True` for fixed shapes; small shuffle buffers only approximate shuffling.
- **GPU memory:** set `set_memory_growth` before GPU init; it cannot be changed after virtual devices exist. Cap memory explicitly on shared machines.
- **Keras 3 vs old `tf.keras` examples:** in TF ≥ 2.16 `tf.keras` is Keras 3. Old examples using `tf.keras.optimizers.legacy`, `model.save("model.h5")`/SavedModel for full models, `save_weights("x.h5")`, `reset_states` (renamed `reset_state`), or `tf.keras.mixed_precision` break or behave differently. Prefer `import keras`; use `.keras`/`.weights.h5`; check the migration guide.
- **Mixed precision:** `float16` needs loss scaling (`compile` auto-scales in Keras 3.16; custom loops need `LossScaleOptimizer`); `bfloat16` does not. Set the policy before building the model and keep the output head in float32.
- **TensorBoard missing** after installing TF 2.22: install `tensorboard` explicitly.
- **TFLite → LiteRT:** don't start new on-device work on `tf.lite`; use LiteRT or Keras `format="litert"` export.
- **`MirroredStrategy`:** create the model/optimizer/compile inside `strategy.scope()`; batch size is global; `jit_compile=True` falls back under multi-replica strategies in Keras 3.16.

## Related notes

- [NumPy](numpy.md) — array interop (`.numpy()`, `tf.convert_to_tensor`), dtypes and broadcasting.
