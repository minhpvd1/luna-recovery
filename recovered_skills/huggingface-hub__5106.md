---
name: huggingface-hub
description: >
  HuggingFace hf CLI: search/download/upload models, datasets, and Spaces.
  Modern replacement for huggingface-cli. Triggers on 'huggingface', 'hf cli',
  'download model', 'upload model', 'hf search'.
version: 1.1.0
lifecycle: active
tags: [huggingface, ml, models, datasets, cli]
related_skills: [serving-llms-vllm, llama-cpp, whisper]
tier: 3
priority: 50
pinned: false---

# Hugging Face CLI (`hf`) Reference Guide

The `hf` command is the modern CLI for interacting with the Hugging Face Hub.

> **IMPORTANT:** `hf` replaces the deprecated `huggingface-cli` command.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: huggingface hub


## Quick Start

```bash
# Install
curl -LsSf https://hf.co/cli/install.sh | bash -s

# Or via pip
pip install huggingface_hub

# Login
hf login  # or huggingface-cli login

# Help
hf --help
```

## Core Commands

### Search

```bash
# Search models
hf search "text generation" --sort downloads --limit 10

# Search datasets
hf search "squad" --type dataset

# Search Spaces
hf search "chatbot" --type space
```

### Download

```bash
# Download model
hf download meta-llama/Llama-3-8B --local-dir ./models/llama3-8b

# Download specific files
hf download meta-llama/Llama-3-8B config.json tokenizer.json

# Download dataset
hf download squad --repo-type dataset --local-dir ./data/squad

# Resume interrupted download
hf download meta-llama/Llama-3-8B --local-dir ./models/llama3-8B --resume-download
```

### Upload

```bash
# Upload model
hf upload my-model ./model-dir --repo-type model

# Upload dataset
hf upload my-dataset ./data-dir --repo-type dataset

# Upload with commit message
hf upload my-model ./model-dir -m "Update model weights"
```

### Cache Management

```bash
# List cached models
hf cache list

# Clear cache
hf cache delete

# Show cache location
hf cache dir

# Clean specific model from cache
hf cache delete meta-llama/Llama-3-8B
```

## Model Info

```bash
# Model details
hf model info meta-llama/Llama-3-8B

# Dataset details
hf dataset info squad

# Check model files
hf repo info meta-llama/Llama-3-8B --files
```

## Authentication

```bash
# Login with token
hf login --token $HF_TOKEN

# Login interactively
hf login

# Check login status
hf whoami

# Logout
hf logout
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `HF_TOKEN` | Authentication token |
| `HF_HOME` | Cache directory (default: `~/.cache/huggingface`) |
| `HF_HUB_CACHE` | Hub cache directory |
| `TRANSFORMERS_CACHE` | Transformers cache (legacy) |

## Common Workflows

### Download and Use Model

```bash
# 1. Download
hf download meta-llama/Llama-3-8B --local-dir ./models/llama3-8b

# 2. Use with transformers
python3 -c "
from transformers import AutoModelForCausalLM, AutoTokenizer
model = AutoModelForCausalLM.from_pretrained('./models/llama3-8b')
tokenizer = AutoTokenizer.from_pretrained('./models/llama3-8b')
print('✅ Model loaded')
"
```

### Fine-tune and Upload

```bash
# 1. Fine-tune (using your script)
python3 train.py

# 2. Upload fine-tuned model
hf upload my-finetuned-model ./output --repo-type model -m "Fine-tuned on custom data"
```

## Pitfalls

1. **Disk space** — LLMs are large (7B = ~14GB, 70B = ~140GB). Check `df -h` before downloading.
2. **Download resume** — use `--resume-download` for large models. Interrupted downloads can be resumed.
3. **Cache duplication** — model may exist in both cache and local dir. Use `--local-dir` to control where it goes.
4. **Token required for gated models** — Llama, Mistral, etc. require accepting license + HF token. `hf login` first.
5. **Rate limiting** — HF API has rate limits. For bulk downloads, add delays between requests.
6. **Legacy commands** — `huggingface-cli` still works but `hf` is the modern replacement. Use `hf`.
7. **Python version** — `hf` CLI requires Python 3.8+. Check with `python3 --version`.
- **GPU memory leak** — clear cache between runs. Monitor with nvidia-smi.
- **Model version mismatch** — pin exact versions in requirements. Test inference after training.

## Verification

```bash
# Check hf installed
which hf 2>/dev/null && echo "✅ hf: $(hf --version 2>&1)" || echo "⚠️ hf: not installed"

# Check login
hf whoami 2>/dev/null && echo "✅ logged in" || echo "⚠️ not logged in (run 'hf login')"

# Check cache
hf cache dir 2>/dev/null && echo "✅ cache: $(hf cache dir 2>/dev/null)" || echo "⚠️ no cache"

# Quick download test
hf download gpt2 --local-dir /tmp/hf_test 2>/dev/null && echo "✅ download: working" || echo "⚠️ download: failed"
rm -rf /tmp/hf_test 2>/dev/null
```


## Examples

```bash
# Trigger: skill_view(name='huggingface-hub')
# Category: mlops
# Follow numbered steps, verify after each major step
```

## Cross-References

- serving-llms-vllm — serve downloaded models with vLLM
- llama-cpp — run models locally with llama.cpp
- whisper — speech recognition model

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

