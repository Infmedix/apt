# InfLLM

**Infmedix LLM**

## Supported Models

- **Gemma 4 / Gemma 4 MoE** (`gemma-4-31B-it`, `gemma-4-E4B-it`, `gemma-4-26B-A4B-it`, `medgemma-2-e4b`, `medgemma-2-26b-a4b`, including multimodal image input)
- **Gemma 3** (`medgemma-27b`, `translategemma-12b`, `gemma-3`)
- **Qwen** (`Qwen2`, `Qwen2.5`, `Qwen3`, `Qwen3-Embedding`, `Qwen3-Reranker`, `Qwen3.5`, `Qwen3.5-397B-A17B-NVFP4`, `Qwen3.6-35B-A3B`, `Qwen3.8-27B`, `Qwen3.8-Flash-Next`, `Qwen4-35B-A3B-FP8`)
- **GLM** (`GLM-5.3-Flash-NVFP4`)
- **GPT-OSS** (`gpt-oss-20b`, `gpt-oss-120b`)
- **Llama / Mistral** (`Llama-3`, `Mistral`)
- **Multi-GPU Tensor Parallelism** (`--tensor-parallel-size N`)

## Installation

### pip (PyPI)

```bash
pip install infllm
infllm --version
```

### uv

```bash
uv tool install infllm
uvx infllm --version
```

### APT (Ubuntu / Debian, amd64)

```bash
curl -fsSL https://infmedix.github.io/apt/gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/infmedix.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/infmedix.gpg] https://infmedix.github.io/apt stable main" | sudo tee /etc/apt/sources.list.d/infmedix.list
sudo apt update && sudo apt install infllm
```

### Docker

```bash
docker run --gpus all -p 8000:8000 \
  -v /path/to/models:/models \
  ghcr.io/infmedix/infllm:latest \
  serve --model /models/your-model
```

### Cargo (Binary)

```bash
cargo binstall infllm-server
```

## Quickstart

### Start an OpenAI-Compatible Server

```bash
infllm serve \
  --model /path/to/model \
  --served-model-name my-model \
  --host 0.0.0.0 \
  --port 8000
```

### Chat Completions (`curl`)

```bash
curl http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "my-model",
    "messages": [{"role": "user", "content": "Hello!"}],
    "max_tokens": 128,
    "temperature": 0.7,
    "stream": true
  }'
```

### Python (`openai` SDK)

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8000/v1", api_key="unused")
resp = client.chat.completions.create(
    model="my-model",
    messages=[{"role": "user", "content": "Hello!"}],
    max_tokens=128,
)
print(resp.choices[0].message.content)
```

### Common CLI Options

| Option | Default | Description |
|---|---|---|
| `--model <PATH>` | (required) | Path to HuggingFace SafeTensors model directory |
| `--served-model-name <NAME>` | directory name | Model ID exposed via `/v1/models` |
| `--host <ADDR>` | `0.0.0.0` | HTTP bind address |
| `--port <PORT>` | `8000` | HTTP port |
| `--gpu-memory-utilization <FLOAT>` | `0.90` | Fraction of GPU memory reserved for KV cache |
| `--max-num-seqs <N>` | `64` | Maximum concurrent sequences |
| `--max-num-batched-tokens <N>` | `2048` | Maximum tokens per batch step |

### Endpoints

- `GET /health`
- `GET /v1/models`
- `POST /v1/chat/completions` (streaming & non-streaming, image inputs, `response_format` `json_object`/`json_schema`, `n`, `logprobs`/`top_logprobs`, `stream_options.include_usage`, `chat_template_kwargs.enable_thinking`, `tools`)
- `POST /v1/messages` (Anthropic Messages API, streaming & non-streaming, image inputs, `thinking`, `tools`)
- `POST /v1/responses` (OpenAI Responses API, streaming & non-streaming, image inputs, structured output, `tools`)
- `POST /v1/completions`
- `POST /v1/embeddings`
- `POST /v1/rerank` / `POST /score`
- `GET /metrics`
