# Qwen3-ASR 0.6B Local Test

This repo is for local Qwen3-ASR 0.6B experiments using `uv`.

The setup follows the official Qwen3-ASR README direction:

- use a fresh Python 3.12 environment
- install the minimal `qwen-asr` package for the Transformers backend
- avoid vLLM and FlashAttention for the first Windows laptop test

## Current Laptop Target

- CPU: Intel Core i9-13900H
- RAM: about 32 GB
- GPU: NVIDIA RTX 3050 Laptop GPU, 4 GB VRAM

Use batch size 1 and short audio first. Close GPU-heavy apps before running.

## Setup With uv

Create and sync the environment yourself with:

```powershell
$env:UV_CACHE_DIR = Join-Path (Get-Location) ".uv-cache"
uv sync
```

If Windows TLS certificate validation fails with `UnknownIssuer`, fix the certificate/proxy trust first and rerun `uv sync`. I did not bypass TLS during setup.

## Notebook

Start Jupyter when you are ready:

```powershell
$env:UV_CACHE_DIR = Join-Path (Get-Location) ".uv-cache"
uv run jupyter lab
```

Open `notebooks/qwen3_asr_0_6b_test.ipynb`, set `audio_path`, then run the cells.

Notes:

- `--language` is optional. Omit it for language auto-detection.
- Start with `float16` on the RTX 3050 if `bfloat16` fails.
- Keep `max_new_tokens` at `256` for short tests.
- The first inference run will download model weights unless they are already cached.
