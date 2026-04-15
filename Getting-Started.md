# Getting Started

This page walks you through adding your first API key and sending your first message.

---

## 1. Open Cascade

Click the Cascade icon in the VS Code Activity Bar. If you don't see it, make sure the extension is installed (see [Installation](Installation)).

The sidebar opens showing the empty chat view with a status bar at the top.

---

## 2. Add an API key

Cascade needs at least one API key before it can fetch models or send messages.

1. Click the **⚙** (Settings) button in the Cascade header.
2. The Settings panel opens on the **API Keys** page by default.
3. Paste your key into the field for any one provider:
   - OpenRouter → `sk-or-…`
   - Hugging Face → `hf_…`
   - Groq → `gsk_…`
4. Click **Save**.

> **Don't have a key yet?** See [API Keys](API-Keys) for step-by-step signup instructions. All three providers are free.

Once you save a key, the model dropdown in the header loads automatically. The status badge next to each provider changes from grey **Not set** to green **Connected**.

---

## 3. Choose a provider and model

Use the two dropdowns in the Cascade header:

- **Left dropdown** — provider (OpenRouter / HuggingFace / Groq)
- **Right dropdown** — model for that provider

The default model for each provider is a well-tested free option:

| Provider | Default model |
|---|---|
| OpenRouter | `meta-llama/llama-3.3-70b-instruct:free` |
| Hugging Face | `Qwen/Qwen2.5-Coder-32B-Instruct` |
| Groq | `llama-3.3-70b-versatile` |

You can change the model any time without restarting.

---

## 4. Send your first message

Type anything in the composer at the bottom and press **Enter** (or click ↑).

Try something like:

```
Explain what a closure is in JavaScript with a simple example.
```

Cascade streams the response token by token. For multi-step tasks, a **Progress** panel appears at the top of the chat showing each planned step.

---

## 5. Try the different modes

The three buttons in the composer toolbar control how Cascade approaches your request:

| Mode | Best for |
|---|---|
| **Agent** | Writing, editing, or creating files; multi-step tasks |
| **Ask** | Questions, explanations, code review |
| **Plan** | Breaking a feature into steps before coding it |

---

## 6. Attach context

Click **+ Context** to attach:

- **Active file** — the file you have open in the editor
- **Open editors** — pick from your currently open tabs
- **File from workspace** — browse any file in the workspace
- **Upload file** — attach a file from anywhere on disk
- **Problems** — attach VS Code diagnostics (errors & warnings)

Attached files appear as chips above the composer. Click **×** on a chip to remove it.

---

## 7. Start a new chat

Click the **+** button in the header to start a fresh session. Your previous sessions are saved and accessible via the **☰** (History) button.

---

## Next steps

- [API Keys](API-Keys) — get free keys for all three providers
- [Models](Models) — see what models are available
- [Features](Features) — explore progress tracking, code actions, and more
- [Settings](Settings) — customize Cascade to your workflow
