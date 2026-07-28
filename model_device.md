# Model & Device Options

These arguments control which AI model is used and how it runs on your hardware.

## Arguments
| Flag            | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| `--model_source`| AI model backend (`whisper`, `fasterwhisper`, `openvino`). Default: `whisper`. |
| `--ram`         | Model size (choices: `1gb`, `2gb`, `3gb`, `6gb`, `7gb`, `11gb-v2`, `11gb-v3`). Default: `2gb`. |
| `--ramforce`    | Force the script to use the selected RAM/VRAM model.                        |
| `--fp16`        | Enable FP16 mode for faster inference (may reduce accuracy slightly).        |
| `--compute_type`| Quantization of model while loading (`default`, `int8`, `float16`, etc.).   |
| `--device`      | Select device for inference (`auto`, `cpu`, `cuda`, `intel-igpu`, `intel-dgpu`, `intel-npu`).                              |
| `--cuda_device` | Select CUDA device index (default: 0).                                      |
| `--model_dir`   | Directory to store/download models.                                          |
| `--intelligent_mode` | Automatically switch to a larger model if transcription confidence is below threshold (only works with `--makecaptions`). |

## Details & Examples

### `--model_source`
Choose AI model backend for transcription:
- `whisper`: OpenAI's original implementation (slowest, most compatible)
- `fasterwhisper`: Optimized C++ implementation (fastest, recommended)
- `openvino`: Intel optimization for Intel hardware (good for Intel CPUs/GPUs)

Example:
```python
python synthalingua.py --model_source fasterwhisper
```

### `--ram` & `--ramforce`
Choose a model size that fits your hardware. For example:
```python
python synthalingua.py --ram 6gb
```
Model sizes and descriptions:
- `1gb`: tiny (fastest, least accurate)
- `2gb`: base (good balance)
- `3gb`: small
- `6gb`: medium
- `7gb`: turbo (fast large model)
- `11gb-v2`/`11gb-v3`: large (most accurate, slowest)

Use `--ramforce` to override automatic checks (use with caution).

### `--fp16`
Enables half-precision mode for faster processing on supported GPUs.

### `--compute_type`
Controls quantization of model while loading. Options include:
- `default`: Automatic selection
- `int8`, `int8_float32`, `int8_float16`, `int8_bfloat16`: 8-bit integer variants
- `int16`: 16-bit integer
- `float16`, `bfloat16`: 16-bit floating point variants
- `float32`: 32-bit floating point

### `--device` & `--cuda_device`
Selects processing device for AI model inference:
- `auto`: Automatically selects best available device
- `cuda`: NVIDIA GPU (fastest)
- `cpu`: Processor (universally compatible)
- `intel-igpu`: Intel integrated graphics
- `intel-dgpu`: Intel discrete GPU
- `intel-npu`: Intel Neural Processing Unit

**Device Priority (OpenVINO)**:
When using OpenVINO model source, devices are selected in this priority order:
1. **NPU** (Neural Processing Unit) - Fastest, most efficient
2. **dGPU** (Discrete GPU) - High performance
3. **iGPU** (Integrated GPU) - Good performance
4. **CPU** - Fallback option

**Multi-GPU Selection**:
When multiple CUDA devices are available, you can select which GPU to use:
- `--cuda_device 0`: First GPU
- `--cuda_device 1`: Second GPU
- And so on...

The system will display available GPUs with their VRAM amounts to help you choose.

**VRAM Display**:
When multiple GPUs are detected, you'll see output like:
```
Available CUDA devices:
  [0] NVIDIA GeForce RTX 3080 (10GB VRAM)
  [1] NVIDIA GeForce RTX 3090 (24GB VRAM)
Select CUDA device [0-1]:
```

Example:
```python
python synthalingua.py --device cuda --cuda_device 1
```

### `--model_dir`
Change where models are stored/downloaded. Example:
```python
python synthalingua.py --model_dir "C:/models"
```

### `--condition_on_previous_text`
Use previous transcription output as context for the next audio window to improve consistency and flow. When enabled, transcription is more coherent across segments but may get stuck repeating errors. When disabled, each segment is processed independently — more resilient to errors but may have inconsistent terminology. Recommended for longer conversations or presentations.

### `--intelligent_mode`
If enabled, the system will automatically determine if the current output is below accuracy threshold and switch to a larger model for improved transcription quality. Only works with `--makecaptions` mode.

---
[Back to Index](./home)
