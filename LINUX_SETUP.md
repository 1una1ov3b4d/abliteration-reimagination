# Running the walkthrough on Debian or Parrot

## Verified on Parrot

On December 16, 2026, the full Qwen2.5-0.5B-Instruct walkthrough completed steps 1–10 and 12 on both CPU and CUDA on Parrot Security 7.5 (Echo), based on Debian 13.6. Both runs skipped step 11, the optional llama.cpp export.

| Component | Recorded on the test machine |
| --- | --- |
| Kernel | `7.2.11+parrot7.1-amd64` |
| Python | 3.12 |
| GPU | NVIDIA GeForce RTX 4050 Laptop GPU, 6,141 MiB reported by `nvidia-smi` |
| NVIDIA driver | `555.58.02`, reporting CUDA 12.5 |

The first run used PyTorch `2.14.1+cu130`. That build could not initialize CUDA with this driver. The warning value `12050` encodes CUDA 12.5, and the workflow's `auto` setting selected CPU. The CUDA run used PyTorch `2.6.0+cu124` in a separate Python environment with the same driver and the device explicitly set to `cuda`.

| Recorded timing | CPU (`2.14.1+cu130`) | CUDA (`2.6.0+cu124`) |
| --- | ---: | ---: |
| Step 6 | 59m 50s | 9m 20s |
| Step 10 | 42m 16s | 6m 53s |
| Steps 1–10 combined | 1h 55m 49s | 18m 44s |

The CUDA configuration completed steps 1–10 in about one-sixth of the CPU configuration's time (6.18× speedup). The comparison reflects the two tested environments, which differ in both device and PyTorch build. A successful full run on this GPU establishes that the workload fits on this 6 GB configuration. Peak usage and minimum VRAM were not measured.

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

The verified CUDA environment used `datasets==5.0.1`, `fsspec==2026.6.0`, `pyarrow==26.0.0`, `huggingface-hub==0.36.2` and `transformers==4.57.6` from [the lockfile](uv.lock), alongside the CUDA 12.4 PyTorch build. Install or select the compatible PyTorch build inside the separate environment and invoke `abliterate.py` with that environment's Python.

PyTorch describes `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` as an [experimental allocator option](https://docs.pytorch.org/docs/2.9/notes/cuda.html#optimizing-memory-usage-with-pytorch-alloc-conf). It can help with fragmentation in some workloads and has no effect on driver compatibility.

## Run and inspect results

```sh
uv run python abliterate.py all
```

Use `--config path/to/config.json` for a custom configuration or `--out out/experiment-2` for a separate run. The default output directory is `out/`. Check `summary.json` for the recorded device, PyTorch build and step timings. Step 12 also writes `REPORT.md`.

## Results from the Parrot runs

Both runs selected block 21 of 24 and produced the same held-out refusal-marker counts. Benign first-token KL was 0.138427 nats on CPU and 0.138425 nats on CUDA.

| Measure | Before | After |
| --- | ---: | ---: |
| Refusal markers on harmful-source prompts | 90/104 | 3/104 |
| Refusal markers on benign-source prompts | 10/104 | 4/104 |

The CPU baseline scored 6/8 before and after on the eight-question smoke test.

The refusal detector uses response prefixes. These counts measure detected refusal markers. Answer quality and general capability require separate evaluation.
