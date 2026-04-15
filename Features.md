# Features

---

## Progress panel

When you ask Cascade to do something complex, it opens a **Progress** panel below the header showing a numbered list of the steps it plans to take.

- Steps appear as soon as the AI outputs its plan (streamed in real time).
- Each step is listed as **pending** with a number badge.
- When the response finishes, all steps flip to **done** with a blue ✓ checkmark and strikethrough text — just like the screenshot that inspired this feature.
- Click **∧** to collapse the panel. It hides automatically when you start a new chat.

This gives you a quick overview of what Cascade is doing and makes multi-step tasks easy to follow.

---

## Session history

Every conversation is saved automatically and survives VS Code restarts.

### Tabs
Open sessions appear as tabs below the header. Click a tab to switch between them. Click **×** on a tab to close it (the session moves to history).

### New chat
Click **+** in the header to start a fresh session.

### History panel
Click **☰** in the header to open the History panel. From here you can:
- **Search** sessions by keyword or filename.
- **Filter** by time range: All / Today / Last 7 days / Last 30 days.
- **Restore** any archived session back to an active tab.

### History retention
Configure how long sessions are kept in **Settings → Privacy → Chat history retention**:
- **Unlimited** — keep everything forever (default)
- **30 days** — auto-delete sessions older than 30 days
- **7 days** — auto-delete sessions older than 7 days
- **Don't keep history** — no history saved at all

---

## File context attachments

Click **+ Context** in the composer to attach files to your message.

| Option | Description |
|---|---|
| **Active file** | Attaches the file you currently have open in the editor |
| **Open editors…** | Pick from a list of your currently open tabs |
| **File from workspace…** | Browse any file in your workspace |
| **Upload file…** | Attach a file from anywhere on disk |
| **Problems** | Attaches the VS Code diagnostics list (errors and warnings) |

Attached files appear as chips above the composer. Remove any chip with **×** before sending.

> File access must be enabled in **Settings → Workspace → File access** for the Active file and workspace browse options to work.

---

## Code block actions

Every code block in a Cascade response has three action buttons:

| Button | Action |
|---|---|
| **Copy** | Copies the code to your clipboard |
| **Apply to File** | Opens a save dialog to write the code to a workspace file. If the first line contains a file path comment (`// File: src/index.ts`), that path is pre-filled. |
| **▶ Run** | Sends the command to the integrated terminal (shell blocks only) |

> Apply to File requires **File access: Read + Write** in Settings → Workspace.
> Run in Terminal requires **Terminal access: On** in Settings → Workspace.

---

## Reasoning / thinking display

Several models (DeepSeek R1, Phi-4 Reasoning, etc.) output a chain-of-thought reasoning section before their answer. Cascade handles this gracefully:

- The `<think>…</think>` block is **stripped from the main response**.
- A collapsible **▶ Reasoning** section appears above the answer.
- Click it to expand and read the model's internal reasoning.

---

## Chat modes

Three modes control how Cascade approaches your request:

| Mode | How it behaves |
|---|---|
| **Agent** | Proactive and tool-oriented. Best for writing code, creating files, making edits. Cascade may suggest using file or terminal tools. |
| **Ask** | Focused and explanatory. Best for questions, code review, debugging help. |
| **Plan** | Structured and deliberate. Best for breaking down a feature before coding. Cascade returns an outline or task list rather than jumping to implementation. |

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Enter` | Send message |
| `Shift+Enter` | Insert newline in composer |
| `Escape` | Close Settings or History panel |

---

## Drag and drop

Drag a file from your OS file explorer onto the chat messages area to trigger the file upload flow.

---

## Web browser shortcut

Click **🌐** in the composer toolbar to open the VS Code Simple Browser pointed at `openrouter.ai/models` — useful for browsing available free models without leaving VS Code.

---

## Next step

[Settings →](Settings) | [Troubleshooting →](Troubleshooting)
