# Models

---

## How models work in Cascade

When you select a provider, Cascade fetches the current model list from that provider's API and populates the dropdown. This means you always see the latest available models — not a hardcoded list.

**You must have an API key saved for a provider before its model list will load.** If the dropdown shows "— Add API key in ⚙ Settings —", head to Settings → API Keys first.

---

## Switching models

1. Use the provider dropdown (left) to choose OpenRouter, HuggingFace, or Groq.
2. Use the model dropdown (right) to pick a specific model.
3. Changes take effect immediately on the next message.

To refresh the model list (useful if a new model has been added), click the **↻** (Refresh) button next to the header dropdowns.

---

## OpenRouter models

OpenRouter hosts models from many labs under a single API. Cascade defaults to showing only **free ($0/token) models**.

### Toggle free-only filter
Settings → Models → **Free models only** (on by default)

Turn this off to see all models including paid ones. Note that paid models will charge your OpenRouter account balance.

### Top free models (as of early 2026)

| Model | Context | Good for |
|---|---|---|
| `meta-llama/llama-3.3-70b-instruct:free` | 128k | General coding, chat, reasoning |
| `deepseek/deepseek-r1:free` | 64k | Complex reasoning, math, debugging |
| `deepseek/deepseek-chat-v3-0324:free` | 64k | Fast, capable general assistant |
| `google/gemma-3-27b-it:free` | 128k | Instruction following, coding |
| `microsoft/phi-4-reasoning:free` | 16k | Compact, strong reasoning |
| `qwen/qwen3-30b-a3b:free` | 40k | Coding and multilingual |
| `mistralai/mistral-7b-instruct:free` | 32k | Fast, lightweight tasks |

> Model availability and context lengths change as providers update their offerings. Check [openrouter.ai/models](https://openrouter.ai/models?order=newest&supported_parameters=free) for the latest.

---

## Hugging Face models

Cascade uses the Hugging Face Inference API, which hosts open-weight models that support OpenAI-compatible streaming.

### Built-in models

| Model | Good for |
|---|---|
| `Qwen/Qwen2.5-Coder-32B-Instruct` | Code generation and completion |
| `meta-llama/Llama-3.3-70B-Instruct` | General reasoning and chat |
| `deepseek-ai/DeepSeek-R1` | Chain-of-thought reasoning |
| `Qwen/Qwen2.5-72B-Instruct` | Large general-purpose model |
| `google/gemma-3-27b-it` | Instruction following |
| `mistralai/Mistral-7B-Instruct-v0.3` | Fast lightweight model |
| `HuggingFaceH4/zephyr-7b-beta` | Helpful chat model |

### Gated models
Some models (like Llama 3.3) require you to accept a usage license on the HuggingFace model page before the API will respond. Visit the model's page on [huggingface.co](https://huggingface.co) and click **Agree and access repository** if you get a 403 error.

---

## Groq models

Groq's LPU hardware delivers some of the lowest latency inference available. Great for quick questions and fast iteration.

### Available models

| Model | Context | Good for |
|---|---|---|
| `llama-3.3-70b-versatile` | 128k | All-purpose, very fast |
| `deepseek-r1-distill-llama-70b` | 128k | Reasoning with speed |
| `llama-3.1-8b-instant` | 128k | Ultra-fast lightweight tasks |
| `gemma2-9b-it` | 8k | Compact instruction following |
| `mixtral-8x7b-32768` | 32k | MoE architecture, good at variety |
| `llama3-70b-8192` | 8k | Strong general model |
| `llama3-8b-8192` | 8k | Fastest, most lightweight |

---

## Fallback provider

If your active provider fails (network error, rate limit, no key), Cascade can automatically retry with a fallback provider.

Set this in **Settings → Models → Fallback to**.

---

## Context depth

The **Chat history depth** setting (Settings → Sampling) controls how many previous messages are included in each request. Default is 20 messages. Reduce this if you hit context window limits on smaller models.

---

## Next step

[Providers →](Providers) | [Settings →](Settings)
