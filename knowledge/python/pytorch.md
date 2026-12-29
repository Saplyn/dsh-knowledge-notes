# PyTorch

> Last verified: 2026-12-30 · Applies to: PyTorch 2.16.0, Python >= 3.11 · Status: verified
> Sources: [PyTorch 2.16 Release Blog](https://pytorch.org/blog/pytorch-2-16-release-blog/), [PyTorch 2.16.0 release notes](https://github.com/pytorch/pytorch/releases/tag/v2.16.0), [Get Started Locally](https://pytorch.org/get-started/locally/), [Serialization semantics (2.16)](https://docs.pytorch.org/docs/2.16/notes/serialization.html), [torch.amp docs](https://docs.pytorch.org/docs/2.16/amp.html), [FSDP2 / fully_shard docs](https://docs.pytorch.org/docs/2.16/distributed.fsdp.fully_shard.html)

PyTorch is an eager-first tensor/autograd framework with a separate compile and export stack (`torch.compile`, `torch.export`, ExecuTorch). 2.16.0 (released 2026-12-17) is the current stable release and requires Python >= 3.11.

## 2.16 at a glance

- **TorchScript frontend is gone.** `torch.jit.script`, `trace`, `load`, `save`, `freeze` and related APIs raise `AttributeError`; loading TorchScript archives with `torch.load` raises `RuntimeError`. Migrate to `torch.compile` (Python speedups), `torch.export` (capture/deploy) or ExecuTorch (mobile/edge). `state_dict` checkpoints still load. ([release notes](https://github.com/pytorch/pytorch/releases/tag/v2.16.0))
- **Ahead-of-time serving:** `torch.compiler.precompile` captures whole programs with DynamoTracer (spanning graph breaks and multiple calls) and can ship frozen compiled kernels; AOTInductor models gain CUDA-graph replay via `run_with_lazy_cuda_graphs`. Opt-in C++ FakeTensor (`torch._dynamo.config.use_cpp_fake_tensor = True` or `CPP_FAKETENSOR=1`) is ~22x faster per operator and cuts compile time up to 30%. These are new/evolving APIs — check the 2.16 docs first.
- **Distributed:** public `torch.distributed.functional_collectives` (autograd, per-collective NCCL config); Python process-group backends via `dist.BackendBase`; TLS for TCPStore rendezvous and NCCL TCP; Mooncake transport backend; FSDP2 improvements for MoE/expert parallelism. Legacy `nccl-legacy` backend is removed; `torch.distributed.nn.functional` is deprecated.
- **Platforms:** default CUDA 13.2 wheels alongside CUDA 13.4 and 13.5; ROCm 10.1 and 10.2; native Metal kernels for attention/LSTM/FFT on Apple Silicon; Windows CUDA wheels now use NVIDIA PyPI runtime packages; oneDNN in macOS wheels.
- **Other breaking changes:** `torch.load(..., weights_only=True)` rejects legacy non-zipfile checkpoints (re-save trusted files); NNPACK and the legacy TCPStore backend are removed; float64→float16/bfloat16/float8 casts now round once instead of twice; out-of-range optimizer/scheduler hyperparameters raise `ValueError`; MAGMA is deprecated; `Storage` repr is metadata-only.

## Install

- Pick the **exact** install command from the official selector: <https://pytorch.org/get-started/locally/>. It asks for OS, package manager, Python and compute platform and emits the matching index URL (for example `pip install torch --index-url https://download.pytorch.org/whl/<platform>`). Do not hardcode a CUDA wheel index from a blog or an old project; CUDA/ROCm wheels are platform- and driver-specific.
- With uv, install the selector's build into the project environment (`uv add torch`, or configure the selector's index URL) and run with `uv run python train.py`; verify with `python -c "import torch; print(torch.__version__, torch.cuda.is_available())"`.

## Tensors

```python
import numpy as np, torch

x = torch.tensor([1.0, 2.0, 3.0], dtype=torch.float32)     # default dtype is float32
y = torch.from_numpy(np.zeros(3, dtype=np.float32))        # shares CPU memory, no autograd
z = x.to("cuda", dtype=torch.float16)                      # returns a new tensor; assign it
a = x.view(-1)                                             # view: fails if x is non-contiguous
b = x.reshape(-1)                                          # copies only when a view is impossible
```

- `float32` is the default; set `torch.set_default_dtype(torch.float64)` if you need double. Index tensors are `torch.long` (int64); masks are `torch.bool`. `from_numpy`/`.numpy()` share memory with NumPy on CPU, so `.detach().cpu().numpy()` is the safe conversion from a tensor that may require grad or live on an accelerator; `.item()` works only on scalars.
- `view`/`transpose`/`permute`/slicing return views; in-place writes to a view mutate the base tensor. `reshape` avoids the contiguity error at the cost of a possible copy; avoid in-place `relu`/`clamp` variants on leaf tensors that require grad. `.contiguous()` materializes a contiguous copy when needed.
- Device-agnostic code: `device = torch.device("cuda" if torch.cuda.is_available() else "mps" if torch.backends.mps.is_available() else "cpu")`.

## Autograd

```python
w = torch.randn(4, 3, requires_grad=True)
loss = (w @ x).pow(2).mean()
loss.backward()            # populates w.grad; accumulates into existing .grad
with torch.no_grad():      # graph is not recorded
    pred = w @ x
with torch.inference_mode():  # faster, stricter; results cannot be used in autograd later
    pred = w @ x
w_detached = w.detach()    # shares data, no history
```

- Call `backward()` on a scalar (or pass `gradient=` for non-scalars); gradients accumulate until zeroed. `.grad` is populated on leaves by default — `torch.autograd.grad(loss, inputs)` returns gradients without touching `.grad`.
- `torch.no_grad()` vs `torch.inference_mode()`: use `inference_mode` for pure inference (tensors created inside it cannot be used in autograd later); use `no_grad` when the result feeds a training graph.

## `nn.Module`, parameters and buffers

```python
class MLP(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc = nn.Linear(3, 2)
        self.register_buffer("scale", torch.tensor(1.0))  # saved in state_dict, moved by .to()
    def forward(self, x):
        return self.fc(x) * self.scale

model = MLP()
model.parameters()        # trainable Parameters
model.named_buffers()     # persistent=False buffers are excluded from state_dict
model.train(); model.eval()  # toggles dropout / BatchNorm behaviour
```

- Submodules assigned as attributes are registered automatically; use `nn.ModuleList`/`nn.ModuleDict` for dynamic lists, not plain Python lists.
- `state_dict()` contains parameters **and** buffers; `load_state_dict(..., strict=True)` is the default. If you load a checkpoint with mismatched keys, use `strict=False` only with the returned `missing_keys`/`unexpected_keys` checked.
- Move the model to the device **before** constructing the optimizer (or keep the same `Parameter` objects); assigning new parameters after optimizer creation silently disconnects them from the optimizer.

## Minimal training / validation loop

- `nn.CrossEntropyLoss` takes raw logits plus integer class indices (no softmax); `nn.BCEWithLogitsLoss` takes raw logits plus float targets; `nn.MSELoss` for regression. Common optimizers: `torch.optim.AdamW(model.parameters(), lr=3e-4, weight_decay=0.01)` and `torch.optim.SGD(..., lr=0.1, momentum=0.9)`.
- Zero gradients every step **before** `backward()`: `opt.zero_grad(set_to_none=True)`; forgetting this accumulates gradients across steps.
- Per-step schedulers: `opt.step()` then `sched.step()`; pass validation loss to `ReduceLROnPlateau.step(val_loss)`. 2.16 raises `ValueError` for out-of-range hyperparameters (e.g. non-integer `StepLR.step_size`, negative `weight_decay`, NaN `lr`).

```python
model = MLP().to(device)
opt = torch.optim.AdamW(model.parameters(), lr=3e-4, weight_decay=0.01)
epochs, steps = 10, len(train_loader)
sched = torch.optim.lr_scheduler.CosineAnnealingLR(opt, T_max=epochs * steps)
loss_fn = nn.CrossEntropyLoss()

for epoch in range(epochs):
    model.train()
    for xb, yb in train_loader:
        xb = xb.to(device, non_blocking=True)
        yb = yb.to(device, non_blocking=True)
        opt.zero_grad(set_to_none=True)
        with torch.autocast(device_type=device.type, dtype=torch.bfloat16):
            loss = loss_fn(model(xb), yb)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        opt.step()
        sched.step()

    model.eval()
    total, correct = 0, 0
    with torch.inference_mode():
        for xb, yb in val_loader:
            logits = model(xb.to(device))
            pred = logits.argmax(dim=1)
            correct += (pred == yb.to(device)).sum().item()
            total += yb.numel()
    print(f"epoch {epoch}: val_acc={correct / total:.3f} lr={sched.get_last_lr()[0]:.2e}")
```

For `float16`, add loss scaling (`bfloat16` needs none): `scaler = torch.amp.GradScaler("cuda")`; `scaler.scale(loss).backward()`; `scaler.unscale_(opt)`; clip grads; `scaler.step(opt)`; `scaler.update()`.

**Gradient accumulation** (small GPUs): divide the loss by `accum_steps`, call `backward()` on each micro-batch, and step every `accum_steps` micro-batches.

## Data: `Dataset`, `DataLoader`, collation

```python
from torch.utils.data import Dataset, DataLoader

class XY(Dataset):
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __len__(self):
        return len(self.x)
    def __getitem__(self, i):
        return self.x[i], self.y[i]

train_loader = DataLoader(
    XY(x_train, y_train), batch_size=64, shuffle=True, num_workers=4,
    pin_memory=torch.cuda.is_available(), persistent_workers=True,
    drop_last=True, generator=torch.Generator().manual_seed(0),
)
```

- The default collate stacks equal-shaped tensors with `torch.stack`; for variable-length sequences (text, detection boxes) pass a custom `collate_fn` that pads and returns a mask.
- `num_workers > 0` uses **spawn** on Windows and macOS: put the training entry point under `if __name__ == "__main__":` and keep the `Dataset`, `collate_fn` and transforms as importable top-level callables (no lambdas or local classes), because workers receive them by pickling.
- `pin_memory=True` only helps when the next copy goes to a CUDA device; combine with `non_blocking=True` and synchronize before reading results to CPU.
- PyTorch seeds each worker's torch RNG from the sampler seed, but **not** `numpy.random`/`random`; pass a `worker_init_fn` if your `__getitem__` uses those. Use `drop_last=True` with `BatchNorm` or fixed-shape compiled graphs.

## Saving, loading and checkpointing

```python
torch.save(model.state_dict(), "weights.pt")
model.load_state_dict(torch.load("weights.pt", map_location="cpu", weights_only=True))

ckpt = {"epoch": epoch, "model": model.state_dict(), "opt": opt.state_dict(),
        "sched": sched.state_dict(), "rng": torch.get_rng_state()}
tmp = "train.pt.tmp"
torch.save(ckpt, tmp)
os.replace(tmp, "train.pt")        # atomic replace: never leave a half-written checkpoint
```

- `weights_only` defaults to `True` (since 2.6) and restricts unpickling to tensors, primitives, dicts and types registered with `torch.serialization.add_safe_globals()`. Store plain dicts of tensors/numbers in checkpoints so `weights_only=True` works; do not store arbitrary classes or `argparse.Namespace` objects.
- **2.16 change:** `weights_only=True` now rejects legacy, non-zipfile checkpoints (pre-1.6, or saved with `_use_new_zipfile_serialization=False`). For a trusted legacy file: `torch.save(torch.load("legacy.pt", weights_only=False), "legacy.pt")`.
- **Never** load untrusted `.pt`/`.pth` files with `weights_only=False`: pickled callables execute arbitrary code. Downloading a checkpoint from a hub is the same trust decision as running its code. Prefer `safetensors` for weights-only artifacts where available.
- For resuming training, save/restore optimizer + scheduler state and the RNG state; for inference, `state_dict` + `map_location` is enough. `torch.load(..., map_location="cpu")` also avoids loading a GPU checkpoint on a CPU-only machine.

## Scaling and performance

- **`torch.compile`**: `model = torch.compile(model)` (default), `mode="reduce-overhead"` or `mode="max-autotune"`. The first call compiles; new input shapes cause recompilation, so pad/bucket variable shapes or use `dynamic=True`. Use `fullgraph=True` to fail on graph breaks while debugging, and `torch._dynamo.explain`/`TORCH_LOGS=graph_breaks` to find them. Start with the default mode and measure.
- **DDP** (single- or multi-node, `torchrun`):

```bash
torchrun --standalone --nproc_per_node=4 train.py
```

```python
import os, torch.distributed as dist
local_rank = int(os.environ["LOCAL_RANK"]); torch.cuda.set_device(local_rank)
dist.init_process_group("nccl")                 # 2.16 removed the legacy nccl backend
model = torch.nn.parallel.DistributedDataParallel(model.to(local_rank), device_ids=[local_rank])
# train; use DistributedSampler + sampler.set_epoch(epoch); only rank 0 checkpoints; dist.destroy_process_group()
```

- **FSDP2** shards parameters per-parameter: `from torch.distributed.fsdp import fully_shard; fully_shard(model)` and `fully_shard(model.blocks[i])` for each block. 2.16 adds native copies for `Shard(1)`/`Shard(2)`, uneven sharding on non-zero dimensions, and lower memory for expert-parallel groups (blog labels these APIs unstable). See the [FSDP2 docs](https://docs.pytorch.org/docs/2.16/distributed.fsdp.fully_shard.html).
- **OOM tactics, in order:** reduce batch size or sequence length; gradient accumulation; `torch.autocast` (bf16/fp16); activation checkpointing (`torch.utils.checkpoint.checkpoint(fn, x, use_reentrant=False)`); then FSDP/CPU offload. `torch.cuda.empty_cache()` only releases unused cached blocks — it cannot free live tensors. Diagnose with `torch.cuda.max_memory_allocated()` and `torch.cuda.memory_summary()`. Allocator options (e.g. `expandable_segments:True`) are configured via `PYTORCH_ALLOC_CONF`; `PYTORCH_CUDA_ALLOC_CONF` is a backward-compatibility alias. Available options are version-sensitive — check the 2.16 CUDA notes before copying into a Dockerfile.
- `torch.compile` + DDP: the DDP notes say to wrap with `DistributedDataParallel` *then* compile so DDPOptimizer can bucket graph breaks; the compiler guide instead recommends compiling the inner module for distributed wrappers. Both patterns exist — follow the 2.16 docs for your setup and profile before stacking optimizations; with FSDP2 compile per module.

## Export and deployment

- **`torch.export`**: `ep = torch.export.export(model, (example,))` captures an `ExportedProgram` restricted to tensor computation; `torch.export.save(ep, "model.pt2")` / `torch.export.load("model.pt2")`. This is the replacement for TorchScript export; for cross-framework inference use `torch.onnx.export` and validate numerics/opset support. Check the docs for dynamic-shape constraints and the stability level of your target path.
- **AOTInductor / precompile:** 2.16 adds Dynamo-based precompile capture and CUDA-graph replay for AOTInductor models (`run_with_lazy_cuda_graphs`); artifacts carry their compiled kernels and can serve with `precompile.no_compilation()`. New in 2.16 — treat the APIs as evolving and follow the release blog/docs.
- **ExecuTorch** is the mobile/edge path: export with `torch.export`, optionally quantize, lower to a `.pte` program, then run on device with kernel libraries/delegates ([ExecuTorch docs](https://docs.pytorch.org/executorch/); 1.6.x line at verification — check the current release).
- **Quantization:** `torchao` is the current quantization library (`pip install torchao`; `from torchao.quantization import quantize_, Int4WeightOnlyConfig; quantize_(model, Int4WeightOnlyConfig(group_size=32))`), covering int4/int8 weight-only and lower-precision schemes. `torchao` APIs move quickly — copy configs from the docs matching your version ([torchao docs](https://docs.pytorch.org/ao/stable/)). For PT2E/`torch.export`-based quantization, follow the PyTorch quantization docs rather than the legacy eager `torch.ao.quantization` flow for new work.

## Pitfalls checklist

- **Forgetting `zero_grad`** → gradients accumulate across steps (loss looks worse, gradients explode). Zero before `backward()`, not after `step()`.
- **Forgetting `model.eval()` / `torch.inference_mode()`** → dropout and BatchNorm run in training mode during validation; metrics are noisy and BatchNorm running stats drift.
- **Device mismatch** → model, inputs, labels, masks and index tensors must all be on the same device; create new tensors with `device=x.device` or move them. `map_location` on load; `non_blocking=True` only for pinned memory.
- **DataLoader workers** → spawn pickling failures (lambdas, local classes, open file handles), missing `if __name__ == "__main__":`, unseeded NumPy RNG in workers, and too many workers causing CPU/IO thrash. `persistent_workers=True` avoids respawning per epoch.
- **2.16 numerical changes** → float64→half/fp8 casts, CPU vector norms/`nansum`, and CUDA `median` changed; re-baseline bit-exact regression tests.

## Reproducibility

```python
import random, numpy as np, torch
seed = 0
random.seed(seed); np.random.seed(seed)
torch.manual_seed(seed); torch.cuda.manual_seed_all(seed)
torch.backends.cudnn.benchmark = False
torch.backends.cudnn.deterministic = True
torch.use_deterministic_algorithms(True)   # raises on nondeterministic ops; warn_only=True to warn
```

- For CUDA >= 10.2, `torch.use_deterministic_algorithms(True)` requires `CUBLAS_WORKSPACE_CONFIG=:4096:8` (or `:16:8`) to be set **before** CUDA initializes; some ops have no deterministic implementation and will raise. Determinism costs performance — use it for tests/debugging, not necessarily production training.
- Seed `DataLoader` with a `generator=` and a `worker_init_fn`; for exact restart, checkpoint the RNG state and sampler epoch. Full guidance: [Reproducibility notes](https://docs.pytorch.org/docs/2.16/notes/randomness.html).

- [NumPy](numpy.md) — array/tensor interoperability (`from_numpy`, `.numpy()`), dtypes and views.
