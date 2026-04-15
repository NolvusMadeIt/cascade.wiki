# Installation

---

## Option A — Install from VSIX (current method)

Cascade is not yet on the VS Code Marketplace, so you install it manually from the `.vsix` file.

### Step 1 — Download the VSIX

Go to the [Releases page](https://github.com/NolvusMadeIt/cascade/releases) and download the latest `NolvusMadeIt.cascade-x.x.x.vsix` file.

### Step 2 — Install in VS Code

**Via the Command Palette:**
1. Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS).
2. Type `Extensions: Install from VSIX` and press Enter.
3. Browse to the downloaded `.vsix` file and click **Install**.
4. Click **Reload Now** when prompted.

**Via the Extensions sidebar:**
1. Click the Extensions icon in the Activity Bar.
2. Click the `…` menu (top-right of the Extensions panel).
3. Choose **Install from VSIX…**
4. Select the file and reload.

**Via the terminal:**
```bash
code --install-extension NolvusMadeIt.cascade-1.0.0.vsix
```

### Step 3 — Find Cascade

After reloading, the Cascade icon (a small flame/diamond) appears in the Activity Bar on the left. Click it to open the sidebar.

---

## Option B — Marketplace *(coming soon)*

Once published, you'll be able to install directly from VS Code:

1. Click the Extensions icon in the Activity Bar.
2. Search for **Cascade**.
3. Click **Install**.

Or from the command line:
```bash
code --install-extension NolvusMadeIt.cascade
```

---

## System requirements

| Requirement | Minimum |
|---|---|
| VS Code | 1.80.0 or newer |
| Operating system | Windows, macOS, or Linux |
| Internet connection | Required for AI responses |

---

## Uninstalling

1. Open the Extensions sidebar.
2. Find **Cascade — Free AI Models**.
3. Click the gear icon → **Uninstall**.

Your API keys (stored in VS Code Secret Storage) and chat history (stored in VS Code globalState) are removed when the extension is uninstalled.

---

## Next step

[Getting Started →](Getting-Started)
