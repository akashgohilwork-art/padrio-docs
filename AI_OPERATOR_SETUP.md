# Padrio AI Operator — PC MCP Setup Guide

**Applies to:** Padrio (`com.padrio`, `AI Operator` Workspace Mode) + Desktop Bridge (`padrio` v2.2.0)  
**Supported Host OS:** Windows 10 & Windows 11 (64-bit)  
**Support Contact:** akashgohil.work@gmail.com

---

## What This Guide Sets Up

**Padrio** on your Android phone (and optional Wear OS watch) executes real Bluetooth Classic HID keystrokes, mouse movements, and safety approvals. Because Android cannot screenshot your PC desktop or list Windows application titles remotely, your computer runs the lightweight, open-source **Padrio MCP Server** (`padrio`, Apache-2.0) locally and talks to your phone over USB or Wireless ADB (`127.0.0.1:8765`).

> **100% Local Loopback:** Commands travel strictly between your AI client (Claude Desktop, Claude Code, Cursor) -> local `adb forward tcp:8765 tcp:8765` -> Padrio on your phone -> Bluetooth HID to your computer.

---

## Step 1: Prepare Your Android Phone

1. Pair your Android phone with your Windows PC over **Bluetooth** inside **Padrio -> Devices** and verify manual trackpad/keyboard input works.
2. Enable **Developer Options -> USB Debugging** (or **Wireless Debugging**) on your Android phone.
3. Open **Padrio -> Profile Menu -> Workspace Mode** and select **AI Operator** *(included in Padrio Ultra on Google Play)*.

---

## Step 2: Install ADB & the Padrio PC Package

Open **PowerShell** on Windows 10/11:

```powershell
# 1. Install Android Platform-Tools (ADB) if not already installed
winget install Google.PlatformTools

# 2. Install Padrio CLI & MCP Server (recommended via Python 3.10+ or uv)
pip install padrio

# Optional: add OpenCV support only if using an external USB webcam or HDMI capture card
pip install "padrio[vision]"
```

*(Alternatively, with `uv` installed, run `uvx padrio mcp` with zero permanent install.)*

---

## Step 3: Verify & Generate Your MCP Config

Connect your phone via USB (accept the **Allow USB debugging** prompt on screen) or Wireless ADB, then run:

```powershell
padrio setup --uvx
padrio doctor
```

* **`padrio setup --uvx`** forwards `tcp:8765`, verifies `AI Operator` status, and prints ready-to-paste JSON for your AI client.
* **`padrio doctor`** checks all 4 layers: ADB binary, authorized phone connection, `:8765` port forwarding, and `mcp_enabled: true`.

### Claude Desktop Config (`%APPDATA%\Claude\claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "padrio": {
      "command": "uvx",
      "args": ["padrio", "mcp"],
      "env": {
        "PADRIO_PORT": "8765"
      }
    }
  }
}
```

*(If you installed via `pip install padrio` instead of `uvx`, set `"command": "padrio-mcp"` and omit `"args"`.)*

### Claude Code / Cursor

```powershell
# Claude Code (CLI)
claude mcp add padrio -- uvx padrio mcp
```

In **Cursor Settings -> Features -> MCP -> Add New MCP Server**, choose type `command` and enter `uvx padrio mcp` (or `padrio-mcp`).

---

## Safety & Human-in-the-Loop Controls

* **Workspace Mode Gate:** Switching your phone back to **Remote** or **Power** immediately pauses `:8765` automation until you explicitly switch back to **AI Operator**.
* **Watch & Phone Confirmations:** Sensitive prompts invoke `padrio_request_approval`, displaying an **Allow Once / Stop AI** prompt on your phone and paired Wear OS smartwatch (expiring safely if ignored).
* **Emergency Stop:** Tap **Stop AI** on your phone or Wear OS watch (or run `padrio stop` on PC) at any moment to abort queued actions and release held modifiers/buttons.

---

## Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| `AI_OPERATOR_REQUIRED` / `mcp_enabled: false` | Open Padrio -> Profile Menu -> switch Workspace Mode to **AI Operator**. |
| `Device unauthorized` in `padrio doctor` | Unlock your phone screen and tap **Allow USB debugging**. |
| `adb: command not found` | Install Platform-Tools via `winget install Google.PlatformTools` and open a new terminal. |
| Multiple phones/emulators attached | Find serial via `adb devices`, then add `"PADRIO_DEVICE": "<serial>"` under `"env"`. |

---

## Related Links

* [Padrio Legal & Privacy Policies](./PRIVACY_POLICY.md)
* [Padrio Terms of Service](./TERMS_OF_SERVICE.md)
* [Padrio Host Open Source Repository](https://github.com/akashgohilwork-art/padrio-host)
