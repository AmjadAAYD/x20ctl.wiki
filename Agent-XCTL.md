# Agent XCTL

<p align="center">
  <img src="https://raw.githubusercontent.com/AmjadAAYD/x20ctl/main/docs/screenshots/agent-xctl.webp" alt="Handheld Agent XCTL" width="90%">
</p>

**Agent XCTL** is X20CTL's built-in **100% offline** handheld assistant, rendered inside your active controller's body and finish right from the Studio title bar. No cloud API, no account, and no downloaded LLM model are required; nothing you type leaves your PC.

---

## Sidebar Sections

| Tab | What It Does |
|---|---|
| **Chat** | Ask questions or issue edits in plain English (`3,048` handwritten phrases with NLU + spelling tolerance), with **Tab** autocomplete and **`+ New chat`** cancellation for in-flight requests. Type `help` to list all commands. |
| **Ideas** | Ready-made tuning suggestions for curves, deadzones, lighting, and game presets. |
| **Setups** | Quickly browse and apply saved local controller setups. |
| **History** | Full action log with **multi-step Undo / Replay**. |
| **Live** | Live stick, trigger, and button state readout inside the handheld frame. |
| **Check-up** | Guided controller health check-up measuring stick drift, range, trigger travel, button input, and receiver/BLE transport status. |
| **Look** | Customize the handheld frame appearance. |

<p align="center">
  <img src="https://raw.githubusercontent.com/AmjadAAYD/x20ctl/main/docs/screenshots/agent-checkup.webp" alt="Agent XCTL Check-up" width="85%">
</p>

---

## Safe Hardware Writes & Interactive Cards

- **Interactive RGB Cards:** Ask Agent XCTL for lighting changes (for example, changing colors or effects on X20 Pro) and apply them right from interactive cards in chat.
- **Safe X20 Pro Writes & Verified Undo:** With PC Mode off, Agent XCTL can offer to write supported remaps and curve settings directly to your X20 Pro. Every write reads back the hardware record to verify it, and Undo automatically refuses to overwrite if the controller record changed since that save.
- **Offline Help Search:** Searches `README.plain.md` and built-in help documentation completely offline.
