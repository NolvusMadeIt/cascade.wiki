# FAQ

---

### Is Cascade really free?

Yes. Cascade itself is free and open source. The AI models it uses through OpenRouter, Hugging Face, and Groq all have free tiers that cost $0/token. You don't need a credit card to get started.

The only cost scenario is if you use OpenRouter with paid models (which requires turning off the "Free models only" filter and having an OpenRouter balance). By default, Cascade only shows free models.

---

### Does Cascade send my code to Anthropic or any third party?

No. Cascade has no backend server. The only data sent anywhere is the messages you type (and any files you explicitly attach), which go directly to the AI provider you chose (OpenRouter, Hugging Face, or Groq). Nothing is sent to the extension developer (NolvusMadeIt) or to Anthropic.

---

### Where are my API keys stored?

In VS Code's built-in **Secret Storage** — the same encrypted vault used by GitHub Copilot, Azure extensions, and other trusted extensions. Keys are never written to `settings.json`, `keybindings.json`, or any file that could end up in git.

---

### Why does the key field always show blank even after I save a key?

This is intentional security behaviour. Cascade never displays a key once it's been saved — if it did, anyone who glanced at your screen while you had the settings open could read your key. The **Connected** / **Not set** badge tells you the current status without revealing the key itself.

---

### Can I use multiple providers at the same time?

You can have keys saved for all three providers simultaneously. You can only chat with one provider at a time (selected by the provider dropdown), but you can switch instantly between them. The **Fallback provider** setting lets you automatically retry a second provider if the first one fails.

---

### What is the Progress panel?

When Cascade handles a multi-step request, it starts its response with a plan listing the steps it intends to take. Cascade captures this plan and displays it in a collapsible **Progress** panel at the top of the chat. Each step shows a number badge while in progress and a blue ✓ checkmark when the response finishes.

---

### Why does the model dropdown sometimes show "Add API key in ⚙ Settings"?

No API key is saved for the currently selected provider. Go to Settings → API Keys, paste a key, and click Save. The model list will load immediately after saving.

---

### Can I use Cascade with paid models?

Yes, on OpenRouter. Turn off **Free models only** in Settings → Models. Any model you use that charges per token will bill your OpenRouter account balance. Cascade itself does not add any markup.

Hugging Face and Groq have their own billing for models outside the free tier; consult their documentation for details.

---

### Does Cascade support images or vision models?

Not yet in the current release. Image attachment support is on the [roadmap](https://github.com/NolvusMadeIt/cascade/blob/main/ABOUT.md). For now, Cascade works with text and code only.

---

### Can I run Cascade offline / with a local model?

Not in the current version. All three supported providers require an internet connection. Local model support (via Ollama or LM Studio) is something being considered for a future release.

---

### My session history disappeared after reinstalling the extension

Chat history is stored in VS Code's globalState under the extension's ID. If you reinstall the same version it should persist. If the extension ID changed (e.g. due to a publisher rename), the history would be in a different namespace and not visible to the new version.

---

### How do I completely reset Cascade (clear everything)?

1. Settings → Privacy → **Delete all chat history** — clears all sessions.
2. Settings → Privacy → **Clear all API keys** — removes all saved keys.
3. Or uninstall the extension entirely from the Extensions sidebar, which removes all stored data.

---

### Can I export my chat history?

Not directly from the UI yet, but it's on the roadmap. In the meantime, you can copy individual messages by selecting the text in the chat.

---

### How do I report a bug or request a feature?

Open an issue on GitHub: [github.com/NolvusMadeIt/cascade/issues](https://github.com/NolvusMadeIt/cascade/issues)

Please include:
- Your VS Code version
- Cascade version (Settings → About)
- The provider and model you were using
- Steps to reproduce (for bugs)
- What you'd like to see (for features)

---

### Can I contribute to Cascade?

Absolutely! See the [Contributing](Contributing) wiki page or the [CONTRIB.md](https://github.com/NolvusMadeIt/cascade/blob/main/CONTRIB.md) file in the repo for full instructions.
