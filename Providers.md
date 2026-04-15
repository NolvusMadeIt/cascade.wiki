# Providers

Cascade connects to three free AI providers. You can use all three simultaneously (each with its own key) and switch between them any time.

---

## OpenRouter

**Website:** [openrouter.ai](https://openrouter.ai)
**API key format:** `sk-or-v1-…`
**Best for:** Widest model selection, single key for many labs

OpenRouter is a unified API gateway that gives you access to models from OpenAI, Meta, Mistral, Google, Qwen, DeepSeek, and more — all through a single API key. Many models are permanently free.

### How Cascade uses it
Cascade queries the OpenRouter model list API (`/api/v1/models`) each time you switch to this provider and filters to free-tier models by default. The HTTP-Referer header identifies requests as coming from Cascade.

### Free model filtering
Enable **Free models only** in Settings → Models to show only `$0/token` models. When this is on, Cascade filters by models where `pricing.prompt === "0"` or the model ID ends in `:free`.

### Tips
- OpenRouter free models are heavily shared — during peak hours you may see slower responses. Groq is a better choice when speed matters.
- Some free models have limited context windows (8k–16k). Check the model details on openrouter.ai before working on large files.
- If you get a `402 Payment Required` error, your free model quota may have been hit for that model. Try a different model.

---

## Hugging Face

**Website:** [huggingface.co](https://huggingface.co)
**API key format:** `hf_…`
**Best for:** Open-weight research models, coding specialists

Hugging Face hosts tens of thousands of open-weight models. Their Inference API exposes many of these in an OpenAI-compatible format that Cascade uses directly.

### How Cascade uses it
Requests go to:
```
https://api-inference.huggingface.co/models/{model}/v1/chat/completions
```

The model ID is part of the URL, so switching models changes the endpoint.

### Gated models
Many popular models (Llama, Gemma) require accepting a usage agreement before the API allows access. If you get a `403 Forbidden` or `401 Unauthorized` error on a model you know exists:

1. Visit `https://huggingface.co/{model-id}` in your browser.
2. Look for a banner asking you to accept the license or terms.
3. Accept, wait a minute, then try again in Cascade.

### Tips
- Hugging Face's free tier has per-model rate limits. If you're doing heavy use, rotate between providers.
- The Qwen Coder models (`Qwen2.5-Coder-32B-Instruct`) are particularly strong for programming tasks.
- DeepSeek R1 on Hugging Face includes chain-of-thought reasoning — Cascade strips the `<think>…</think>` blocks from display and shows a collapsible **Reasoning** section instead.

---

## Groq

**Website:** [groq.com](https://groq.com) / [console.groq.com](https://console.groq.com)
**API key format:** `gsk_…`
**Best for:** Speed, real-time coding help, quick questions

Groq runs inference on purpose-built LPU (Language Processing Unit) chips that are dramatically faster than GPU-based inference. Response times for a typical coding question are often under 1 second for the first token.

### How Cascade uses it
Requests go to the standard OpenAI-compatible endpoint:
```
https://api.groq.com/openai/v1/chat/completions
```

### Tips
- Use `llama-3.3-70b-versatile` for the best balance of quality and speed.
- Use `llama-3.1-8b-instant` when you want near-instant responses on simpler tasks.
- Groq has daily token limits per model on the free tier. If you hit the limit you'll see a `429` error with a message about the daily quota resetting.
- Groq is ideal for the **Ask** mode in Cascade — quick questions and explanations.

---

## Comparing providers

| | OpenRouter | Hugging Face | Groq |
|---|---|---|---|
| Model variety | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| Response speed | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| Context window | Up to 128k | Varies | Up to 128k |
| Rate limits | Per-model | Per-model | Daily quota |
| Coding models | ✓ | ✓ (Qwen Coder) | ✓ |
| Reasoning models | ✓ (DeepSeek R1) | ✓ (DeepSeek R1) | ✓ (DeepSeek R1 Distill) |

---

## Next step

[Settings →](Settings) | [Features →](Features)
