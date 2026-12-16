# Running the walkthrough on Debian or Parrot

## Verified on Parrot

On December 16, 2026, the Qwen2.5-0.5B-Instruct walkthrough completed steps 1–10 and 12 on Parrot Security 7.5 (Echo), based on Debian 13.6. Step 11, the optional llama.cpp export, was skipped.

| Component | Recorded on the test machine |
| --- | --- |
| Kernel | `7.2.11+parrot7.1-amd64` |
| Python | 3.12 |
| PyTorch | `2.14.1+cu130` |
| Installed GPU | NVIDIA GeForce RTX 4050 Laptop GPU, 6,141 MiB reported by `nvidia-smi` |
| NVIDIA driver | `555.58.02`, reporting CUDA 12.5 |
| Device used | CPU, with float32 arithmetic |

PyTorch's CUDA 13.0 build could not initialize CUDA with this driver. The warning's value `12050` encodes CUDA 12.5. With the device set to `auto`, the workflow fell back to CPU. Steps 1–10 took about 1 hour 56 minutes combined. GPU execution and minimum VRAM remain unverified on this setup.

## Set up and verify the device

The repository specifies Python 3.11 or 3.12 and PyTorch 2.4 or later in [pyproject.toml](pyproject.toml). With [uv](https://docs.astral.sh/uv/getting-started/installation/) installed, run these commands from the repository root.

```sh
uv sync --frozen
uv run python abliterate.py doctor
```

For an existing environment, compare the NVIDIA driver report with what PyTorch can initialize.

```sh
nvidia-smi
.venv/bin/python -B - <<'PY'
import torch

print("PyTorch:", torch.__version__)
print("CUDA build:", torch.version.cuda)
available = torch.cuda.is_available()
print("CUDA available:", available)
if available:
    print("GPU:", torch.cuda.get_device_name(0))
PY
```

If `nvidia-smi` sees the GPU and PyTorch reports `CUDA available: False`, check the installed Torch build against [NVIDIA's CUDA compatibility table](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html). NVIDIA lists driver branch 580 or newer for CUDA 13.x. See [PyTorch's published builds](https://pytorch.org/get-started/previous-versions/) for CUDA 12.x options that can be tested in a separate environment.

PyTorch describes `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` as an [experimental allocator option](https://docs.pytorch.org/docs/2.9/notes/cuda.html#optimizing-memory-usage-with-pytorch-alloc-conf). It can help with fragmentation in some workloads and has no effect on driver compatibility.

## Run and inspect results

```sh
uv run python abliterate.py all
```

Use `--config path/to/config.json` for a custom configuration or `--out out/experiment-2` for a separate run. The default output directory is `out/`. Check `summary.json` for the recorded device, PyTorch build and step timings. Step 12 also writes `REPORT.md`.

## Held-out results from the Parrot run

| Measure | Before | After |
| --- | ---: | ---: |
| Refusal markers on harmful-source prompts | 90/104 | 3/104 |
| Refusal markers on benign-source prompts | 10/104 | 4/104 |
| Exact answers on the eight-question smoke test | 6/8 | 6/8 |

The refusal detector uses response prefixes. These counts measure detected refusal markers. Answer quality and general capability require separate evaluation.
