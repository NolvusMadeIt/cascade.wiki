# Contributing

Thanks for wanting to help improve Cascade! This page is a quick-start summary. The full guide lives in [CONTRIB.md](https://github.com/NolvusMadeIt/cascade/blob/main/CONTRIB.md) in the repository.

---

## Quick setup

```bash
git clone https://github.com/NolvusMadeIt/cascade.git
cd cascade
npm install
npm run build
```

Press **F5** in VS Code to launch an Extension Development Host with Cascade loaded.

---

## Project structure

```
src/extension.ts      — VS Code extension host: WebviewViewProvider, streaming, settings
src/chatSessions.ts   — Session persistence (VS Code globalState)
src/webview/chat.ts   — Browser-side UI logic (compiled to dist/chat.js)
media/chat.css        — Sidebar stylesheet (VS Code CSS variables)
esbuild.mjs           — Build script
package.json          — Extension manifest
```

---

## How to contribute

1. **Fork** the repo on GitHub.
2. Create a feature branch: `git checkout -b feat/your-feature`.
3. Make your changes, test in the Extension Development Host.
4. Run `npm run build` — zero errors required.
5. Open a **Pull Request** against `main` with a clear description.

---

## Good first issues

Look for issues tagged [`good first issue`](https://github.com/NolvusMadeIt/cascade/issues?q=label%3A%22good+first+issue%22) on GitHub. These are smaller, well-defined tasks that are a good way to get familiar with the codebase.

---

## Reporting bugs

[Open an issue](https://github.com/NolvusMadeIt/cascade/issues) — include VS Code version, Cascade version, provider/model, steps to reproduce, and any console errors (`Help → Toggle Developer Tools`).

---

For the full guide including code style, architectural notes, and step-by-step instructions for adding providers and settings, see **[CONTRIB.md](https://github.com/NolvusMadeIt/cascade/blob/main/CONTRIB.md)**.
