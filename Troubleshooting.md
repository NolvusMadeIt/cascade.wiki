# Troubleshooting

---

## The model dropdown is disabled and shows "Add API key in ⚙ Settings"

**Cause:** No API key has been saved for the currently selected provider.

**Fix:**
1. Click **⚙ Settings** → **API Keys**.
2. Paste a key for the active provider and click **Save**.
3. The model list loads automatically after saving.

---

## The key status shows "Not set" even though I added a key

**Cause:** The settings panel shows "Not set" as the default state before it checks. The status updates when you open the settings panel or after saving.

**Fix:** Click **Save** in the settings panel (even without changing anything). The status badges will refresh. If it still shows "Not set" after saving, the key may not have been typed correctly — try pasting it again.

---

## I get a 401 Unauthorized error

**Cause:** Invalid or expired API key.

**Fix:** Generate a new key at your provider's dashboard and update it in Cascade settings:
- OpenRouter: [openrouter.ai/keys](https://openrouter.ai/keys)
- Hugging Face: [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)
- Groq: [console.groq.com/keys](https://console.groq.com/keys)

---

## I get a 403 Forbidden error on Hugging Face

**Cause:** The model is gated and requires accepting a usage agreement.

**Fix:**
1. Open a browser and go to `https://huggingface.co/{model-name}` (e.g. `https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct`).
2. Look for a banner or button to accept the license/terms.
3. Log in if needed and accept the agreement.
4. Wait 1–2 minutes, then try again in Cascade.

---

## I get a 429 Too Many Requests error

**Cause:** You've hit a rate limit on the current provider or model.

**Fix:**
- Wait 30–60 seconds and try again.
- Switch to a different model on the same provider.
- Switch to a different provider (e.g. if OpenRouter is slow, try Groq).
- If this happens consistently with Groq, you may have hit the daily token quota — it resets at midnight UTC.

---

## Responses stop mid-sentence or cut off

**Cause:** The response hit the **Max output tokens** limit.

**Fix:** Increase **Max output tokens** in Settings → Sampling (up to 128,000). Note that very large values may cause slower responses or errors on some models with smaller context windows.

---

## The Apply to File button doesn't appear

**Cause:** The code block's language tag marks it as plain text/output, or file access is disabled.

**Fix:**
- Make sure the code block has a language tag (e.g. ` ```typescript ` not just ` ``` `).
- Enable file access: Settings → Workspace → File access → **Read + Write**.

---

## The Run button doesn't appear on shell code blocks

**Cause:** Terminal access is disabled.

**Fix:** Settings → Workspace → Terminal access → toggle **On**.

---

## My chat history disappeared after updating the extension

**Cause:** Changing the extension's publisher ID (e.g. from `spiritbocs.cascade` to `NolvusMadeIt.cascade`) changes the extension's storage namespace. VS Code uses the extension ID as a key for its globalState storage.

**Fix:** Unfortunately this is a one-time migration loss when the publisher ID changes. Going forward, history will persist correctly between updates as long as the publisher stays `NolvusMadeIt`.

---

## The Cascade sidebar doesn't appear in the Activity Bar

**Cause:** The extension may not be installed or may be disabled.

**Fix:**
1. Open the Extensions sidebar (`Ctrl+Shift+X`).
2. Search for **Cascade**.
3. If it shows **Disabled**, click **Enable**.
4. If it doesn't appear at all, reinstall from VSIX (see [Installation](Installation)).

---

## The extension crashes or the sidebar shows a blank/error screen

**Fix:**
1. Open VS Code Developer Tools: **Help → Toggle Developer Tools**.
2. Check the **Console** tab for error messages.
3. Reload VS Code: `Ctrl+Shift+P` → **Developer: Reload Window**.
4. If the problem persists, [open a GitHub issue](https://github.com/NolvusMadeIt/cascade/issues) and include the console output.

---

## Slow responses from OpenRouter free models

Free models on OpenRouter are shared across all users. During peak hours they can be slower.

**Tips:**
- Switch to Groq for the fastest responses.
- Try different models — some free models have dedicated capacity.
- Use the **↻ Refresh** button to reload the model list — new faster models may have been added.

---

## Next step

[FAQ →](FAQ) | [Contributing →](Contributing)
