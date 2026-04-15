# Settings

Open the Settings panel by clicking **⚙** in the Cascade header, or running the command `Cascade: Open Settings` from the VS Code Command Palette.

---

## API Keys

| Control | Description |
|---|---|
| OpenRouter key field | Paste your `sk-or-…` key |
| Hugging Face key field | Paste your `hf_…` key |
| Groq key field | Paste your `gsk_…` key |
| 👁 button | Toggle visibility of the key field |
| Status badge | **Connected** (green) = key is saved · **Not set** (grey) = no key |

Keys are stored in VS Code Secret Storage — encrypted, never in `settings.json`, never committed to git.

**The key field is always blank when you open Settings.** This is intentional for security. If the badge says **Connected**, a key is already saved. You only need to fill the field if you want to update or replace the key.

---

## Models

| Setting | Default | Description |
|---|---|---|
| **Free models only** | On | Filter the OpenRouter model list to $0/token models only. Turn off to see all models (paid models will charge your OpenRouter balance). |
| **Fallback to** | None | If the active provider fails or has no key, automatically retry with this provider. |

---

## Sampling

Controls how the AI generates text. These settings apply to all providers.

| Setting | Default | Range | Description |
|---|---|---|---|
| **Temperature** | 0.2 | 0 – 2 | Controls randomness. 0 = focused and deterministic. 2 = highly creative. For coding, keep this low (0.1–0.3). |
| **Max output tokens** | 4096 | 256 – 128000 | Maximum number of tokens in the response. Larger values allow longer responses but may hit provider limits. |
| **Top P** | 1 | 0.01 – 1 | Nucleus sampling threshold. 1 = use all tokens. Lower values narrow the output distribution. Leave at 1 unless you know what you're changing. |
| **Chat history depth** | 20 | 2 – 50 | How many previous messages to include in each request as context. Higher = more context but more tokens used per call. |

---

## Workspace

Controls what Cascade is allowed to do in your workspace.

### Approval mode

| Value | Behaviour |
|---|---|
| **Normal — approve each action** | Cascade asks for confirmation before writing files or running terminal commands. |
| **Auto-accept edits** | File writes happen immediately without a confirmation dialog. |
| **Chat only (no file edits)** | Cascade can suggest code but cannot apply it to files. |

### File access

| Value | What Cascade can do |
|---|---|
| **Off** | No file reading or writing. Attachments that require file access are disabled. |
| **Read only** | Cascade can read files for context but cannot write. |
| **Read + Write** | Cascade can both read and write files (unlocks **Apply to File** on code blocks). |

### File scope

| Value | Description |
|---|---|
| **Workspace only** | File access is restricted to the current workspace folder. |
| **Anywhere on disk** | File access is allowed anywhere on the file system. |

### Terminal access

Toggle **On** to allow Cascade to run shell commands via the **▶ Run** button on shell code blocks. You'll be asked to confirm each command unless Approval mode is **Auto-accept edits**.

### Git operations

Toggle **On** to allow Cascade to run `git status`, `git diff`, `git commit`, and `git push` on the current workspace. (This is used by the Agent mode for git-aware suggestions — Cascade does not push automatically without your confirmation.)

---

## Profile

| Setting | Description |
|---|---|
| **Your name** | Cascade uses this to address you personally in responses. Optional. |
| **Custom system prompt** | Text appended to Cascade's default system prompt. Use this to set coding style preferences, language, tone, or persona overrides. |

**Example custom system prompts:**
- `Always use TypeScript. Prefer functional style. Avoid classes unless necessary.`
- `Reply in Spanish. Use concise, direct language.`
- `You are a senior Rust engineer. Prioritize safety and performance.`

---

## Privacy

| Setting / Button | Description |
|---|---|
| **Chat history retention** | How long to keep sessions: Unlimited / 30 days / 7 days / Don't keep history |
| **Clear all API keys** | Deletes all stored API keys from Secret Storage immediately |
| **Delete all chat history** | Wipes all sessions from global state immediately |

---

## About

Shows the current version, publisher (NolvusMadeIt), and links to provider sign-up pages.

---

## VS Code settings (advanced)

Cascade settings are also accessible via VS Code's standard settings UI (`Ctrl+,` → search "Cascade"). Changes made here sync automatically to the extension.

Key paths:
```
cascade.provider
cascade.model
cascade.temperature
cascade.maxTokens
cascade.topP
cascade.contextLength
cascade.fileAccess
cascade.fileScope
cascade.terminalAccess
cascade.approvalMode
cascade.gitAccess
cascade.openRouterFreeOnly
cascade.fallbackProvider
cascade.userName
cascade.systemPrompt
cascade.historyRetention
```

---

## Next step

[Features →](Features) | [Troubleshooting →](Troubleshooting)
