# API Keys

All three providers Cascade supports offer a **completely free tier** with no credit card required. Here's how to sign up for each one.

---

## OpenRouter

OpenRouter is the recommended starting point. One key gives you access to dozens of free-tier models from different labs.

### Sign up
1. Go to [openrouter.ai](https://openrouter.ai) and create an account (GitHub/Google login supported).
2. Navigate to [openrouter.ai/keys](https://openrouter.ai/keys).
3. Click **Create Key**, give it a name, and copy the key.
4. Key format: `sk-or-v1-…`

### Free model access
OpenRouter marks models with a `:free` suffix when they cost $0/token. In Cascade, enable **Free models only** (Settings → Models) to filter the list down to only these.

### Rate limits
Free models on OpenRouter typically allow 20–200 requests per minute depending on the model. If you hit a limit you'll see a `429` error — just wait a moment and try again.

---

## Hugging Face

Hugging Face's Inference API gives direct access to open-weight models hosted on their infrastructure.

### Sign up
1. Go to [huggingface.co](https://huggingface.co) and create an account.
2. Navigate to [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).
3. Click **New token**, choose **Read** access, and copy the token.
4. Key format: `hf_…`

### Notes
- Some models may require you to accept a usage agreement on the model's page before the API will respond.
- If a model returns a `403` or `401`, visit the model page on huggingface.co and accept any gated terms.
- The free tier has rate limits — if you're hitting them regularly, OpenRouter or Groq may serve you better.

---

## Groq

Groq provides the fastest inference of the three providers thanks to their custom LPU (Language Processing Unit) hardware. Responses often arrive nearly instantly.

### Sign up
1. Go to [console.groq.com](https://console.groq.com) and create an account.
2. Navigate to [console.groq.com/keys](https://console.groq.com/keys).
3. Click **Create API Key**, give it a name, and copy the key.
4. Key format: `gsk_…`

### Notes
- Groq's free tier has daily token limits per model. Heavy use may require waiting until the daily reset.
- Groq is excellent for quick back-and-forth questions where latency matters.

---

## Key security

Cascade stores all API keys using VS Code's built-in **Secret Storage** — the same encrypted store used by GitHub Copilot and other extensions. This means:

- Keys are **never** written to `settings.json`.
- Keys are **never** committed to git.
- Keys are **never** sent to any server except the AI provider you're talking to.

To clear all keys at once: Settings → Privacy → **Clear all API keys**.

---

## Adding, updating, and removing keys

### Add or update a key
1. Open Settings → API Keys.
2. Type or paste the new key in the relevant field.
3. Click **Save**.

The field is always blank when you open settings — for security, Cascade doesn't display keys you've already stored. If you see **Connected** next to a provider, a key is already saved for it.

### Remove a single key
Currently the quickest way is to save an empty key for that provider... or use Settings → Privacy → **Clear all API keys** to remove all three at once.

---

## Next step

[Getting Started →](Getting-Started) | [Models →](Models)
