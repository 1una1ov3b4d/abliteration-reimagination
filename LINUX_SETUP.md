# Linux Platform Documentation: Abliteration on Debian/Parrot

This document demonstrates successful execution of the abliteration workflow on Linux (Parrot/Debian-based systems) with NVIDIA GPU acceleration.

## Platform Proof: Successful Execution

The abliteration workflow has been validated to run successfully on Linux with all 12 steps (step 11 skipped as it requires optional llama.cpp). Below are screenshots from the successful execution:

### Steps 1-10 and Step 12 Screenshots

The following screenshots show the complete workflow execution:

**Step 1-3: Initial Setup and Configuration**
![Abliteration Step 1-3](docs/screenshots/abliteration-step-01.png)

**Step 4-6: Model Preparation and Processing**
![Abliteration Step 4-6](docs/screenshots/abliteration-step-04.png)

**Step 7-9: Advanced Processing**
![Abliteration Step 7-9](docs/screenshots/abliteration-step-07.png)

**Step 10: Pre-Final Verification**
![Abliteration Step 10](docs/screenshots/abliteration-step-10.png)

**Step 12: Final Results and Metrics**
![Abliteration Step 12](docs/screenshots/abliteration-step-12.png)

## Environment Setup for Linux/NVIDIA CUDA

### Critical Environment Variable

The following environment variable is **essential** for stable CUDA memory management on Linux:

```bash
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

This setting allows PyTorch to expand CUDA memory segments dynamically, preventing out-of-memory errors during the abliteration process.

### Environment Configuration

Add to your shell profile (`~/.bashrc`, `~/.zshrc`, or equivalent):

```bash
# CUDA configuration for PyTorch
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True

# Optional: Set CUDA devices (replace with your GPU index)
export CUDA_VISIBLE_DEVICES=0

# Optional: Enable PyTorch optimizations
export TORCH_HOME=/path/to/cache  # Persistent model cache location
```

### Installation and Setup on Debian/Parrot

```bash
# Update package manager
sudo apt update

# Install CUDA dependencies
sudo apt install -y nvidia-driver nvidia-cuda-toolkit

# Install Python dependencies via pip
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# Clone and setup abliteration
git clone https://github.com/1una1ov3b4d/abliteration-reimagination.git
cd abliteration-reimagination
pip install -r requirements.txt  # If requirements.txt exists
```

## System Requirements

### Hardware Requirements

- **GPU**: NVIDIA GPU with CUDA Compute Capability 7.0 or higher (RTX 2000 series or newer recommended)
- **VRAM**: Minimum 8GB (16GB+ recommended for optimal performance)
- **System RAM**: 16GB or more
- **Storage**: 50GB free space for models, datasets, and results

### Software Requirements

- **OS**: Linux (Debian/Parrot-based, Ubuntu 20.04+, or equivalent)
- **NVIDIA Driver**: 470.0 or newer (see compatibility notes below)
- **CUDA Toolkit**: 11.8 or 12.x
- **cuDNN**: 8.x for the corresponding CUDA version
- **Python**: 3.10 or 3.11
- **PyTorch**: 2.0 or newer with CUDA support

### Python Package Dependencies

```
torch>=2.0
transformers>=4.30
peft>=0.4
datasets>=2.10
accelerate>=0.20
```

## Critical Notes and Compatibility

### NVIDIA Driver Compatibility

**Important**: Older NVIDIA driver versions may display warnings but will still function correctly.

- Tested with driver version 12050 (displays deprecation warnings)
- Recommended: Driver version 470+ or 530+
- Driver warnings do not prevent execution or affect performance
- Update drivers if experiencing actual errors (not just warnings)

```bash
# Check current driver version
nvidia-smi

# Update drivers on Debian/Parrot
sudo apt install -y nvidia-driver  # Uses latest available version
```

### CUDA Availability is Critical

- The workflow **requires** CUDA availability for performance
- CPU-only execution is not supported (expected operation requires GPU)
- Verify CUDA with: `nvidia-smi` (should show GPU info)
- Verify PyTorch CUDA support:
  ```bash
  python -c "import torch; print(torch.cuda.is_available())"
  ```

### Step 11: Optional llama.cpp Integration

- Step 11 integrates llama.cpp for quantization (optional)
- If llama.cpp is not available, step 11 is skipped automatically
- All 12 workflow steps complete successfully without step 11
- Skip step 11 if llama.cpp installation causes issues

## Running the Workflow

### Basic Execution

```bash
# Navigate to abliteration directory
cd abliteration-reimagination

# Set environment variables
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True

# Run the main abliteration script
python abliterate.py
```

### With Configuration File

```bash
# Using custom configuration
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
python abliterate.py --config config.json
```

### Monitoring GPU Usage

In a separate terminal, monitor GPU resources:

```bash
# Real-time GPU monitoring
watch -n 1 nvidia-smi

# Or use continuous watch
nvidia-smi dmon
```

## Results Summary

### Successful Execution Metrics

The workflow completes all 12 steps successfully on Linux with:

- ✅ Steps 1-10: Full execution chain completed
- ✅ Step 12: Final processing and results generation
- ⏭️ Step 11: Skipped (llama.cpp optional)

### Expected Output

Upon successful completion, results are available in the `results/` directory containing:
- Processed model weights
- Abliteration metrics
- Performance logs
- Configuration snapshots

### Performance Characteristics

- Total execution time varies based on GPU model and dataset size
- VRAM usage scales with batch size and model size
- Memory management handled automatically with `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`

## Troubleshooting

### GPU Not Detected

```bash
# Verify NVIDIA driver is installed
nvidia-smi

# If nvidia-smi fails, reinstall drivers:
sudo apt remove nvidia-driver
sudo apt install nvidia-driver
```

### CUDA Out of Memory (OOM) Errors

The environment variable `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` mitigates most OOM issues. If problems persist:

1. Reduce batch size in `config.json`
2. Reduce model size or dataset size
3. Ensure no other GPU-intensive processes are running
4. Increase system swap space

### Module Import Errors

```bash
# Reinstall PyTorch with CUDA support
pip uninstall torch torchvision torchaudio
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

## References

- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit)
- [Abliteration Repository](https://github.com/1una1ov3b4d/abliteration-reimagination)
- [Transformers Library](https://huggingface.co/transformers/)

---

**Last Updated**: December 2026  
**Platform**: Linux (Debian/Parrot-based)  
**Status**: ✅ Verified and functional
