# Shortcuts, FAQ & Troubleshooting

<p align="center">
  <img src="https://raw.githubusercontent.com/AmjadAAYD/x20ctl/main/assets/readme/header-faq.svg" alt="X20CTL FAQ" width="100%">
</p>

---

## 1. Master Shortcut Reference

### Keyboard Shortcuts
| Shortcut | Action |
|---|---|
| **`Ctrl + Alt + H`** | Toggle **Universal Haptics** ON / OFF globally |
| **`Ctrl + Alt + T`** | Toggle **Tournament / Clean Mode** ON / OFF |
| **`Ctrl + Alt + O`** | Toggle click-through **OBS Input Overlay** |
| **`Esc`** | Skip opening intro |
| **`M`** | Mute opening intro |
| **`Tab`** (in Agent XCTL) | Autocomplete command / phrase |

### Controller Shortcuts
| Combo | Action |
|---|---|
| **`View + Menu`** (hold 1s) | Pause or resume **PC Mode** mid-game |
| **`View + Y`** (hold) | Toggle **Standalone Mouse Mode** ON / OFF (works even with PC Mode off) |
| **`View + LB` + Right Stick** | Open the 8-slice **Radial Shortcut Wheel** (`Mic Mute`, `Save Clip`, `App Vol +/-`, `Play/Pause`, `Tournament`, `Eco`, `OBS Overlay`) |
| **`LB` / `RB`** (in X20CTL UI) | Step left / right across Studio navigation tabs |
| **`M + BACK`** (hold, X20 Pro 2.4G/USB) | Toggle hardware `LT`/`RT` trigger vibration ON / OFF |
| **`M + D-Pad`** (D10 Motion) | Short/long press to switch D10 Motion quick slots with haptic confirmation |
| **`Hold M` while plugging USB** (X20 Pro off) | Enter White Flash Mode (`VID_EEEF&PID_268A`) for `160x80` screen upload |
| **`Hold C` for 5 seconds** (X20 / X20 Pro) | Hardware factory reset on the controller |

---

## 2. Frequently Asked Questions

### Why use X20CTL instead of KeyLinker on a phone?
No phone pairing needed, plus PC-only features KeyLinker cannot do: Ambient Screen Sync, `160x80` GIF screen uploads over USB, Universal Haptics audio-to-vibration, 100% offline Agent XCTL, per-game PC Mode profiles, 64-key macros, Standalone Mouse Mode, D10 6-axis gyro, and the in-app Community Hub.

### Is X20CTL safe? Does it flash firmware?
Yes. X20CTL **never flashes firmware** and never touches OTA services. Native hardware writes read the current record first, back up a local checkpoint, write once, and verify by reading back.

### Will I lose my Community handle if I update or uninstall X20CTL?
No. Since **V0.027**, your ECDSA identity and handle are mirrored across 3 local layers (`LocalAppData`, `Roaming\X20CTL-Vault`, and `HKCU\Software\X20CTL\IdentityVault`), and uninstallers preserve the vault.

### Why does Windows SmartScreen warn on first run?
Free open-source code signing through the [SignPath Foundation](https://signpath.org/) is pending. Until active, releases are unsigned; verify downloads with `SHA256SUMS.txt` on the Releases page instead of disabling antivirus.

### Is PC Mode safe for online games?
Standard button remaps and stick curves behave like a normal gamepad, but **macros and turbo can violate anti-cheat rules in online competitive games**. Use **Tournament / Clean Mode (`Ctrl+Alt+T`)** to turn off macros/turbo in one click before playing competitive multiplayer.

---

## 3. Troubleshooting

<p align="center">
  <img src="https://raw.githubusercontent.com/AmjadAAYD/x20ctl/main/assets/readme/header-troubleshoot.svg" alt="Troubleshooting" width="100%">
</p>

| Problem | Fix |
|---|---|
| **No input in Tester / pad shows as `STK-7024X` (`0079:181C`)** | Your pad is in DirectInput mode. Switch the physical controller back to **XInput mode**, use a data-capable USB cable or direct PC USB port, and disable **Steam Input** for that game while testing PC Mode. |
| **App still running after clicking `X`** | X20CTL minimizes to the **system tray** to keep PC Mode and Universal Haptics active. Right-click the tray icon -> **Quit** to close completely and release the virtual pad. |
| **X20 Pro RGB won't update on 2.4 GHz dongle** | Turn on **PC Bluetooth** (no manual Windows Bluetooth pairing needed) so simultaneous `413D:2131` dongle + unpaired BLE sync can push RGB updates. |
| **Screen upload (`160x80`) fails or stalls** | Unplug USB, make sure the X20 Pro is **off**, hold **`M`**, plug USB back in until the white light comes on (`VID_EEEF&PID_268A`), close competing apps (KeyLinker / official software), and retry. |
| **Saved-profile error popup** | X20CTL preserves damaged JSON files instead of overwriting them. Click **Reset selected profile** (or move the broken file out of `%LocalAppData%\X20CTL` / `~/.config/x20ctl`) and re-save. |
| **Native write fails on X20 / X20 Pro / X10** | Move closer to the PC Bluetooth adapter (or re-pair in **Tools -> Bluetooth manager**), close competing apps locking GATT, and make sure **PC Mode is off** when writing to onboard hardware. |
| **Startup crash `0x80131506` on Windows 11 21H2 (`Build 22000.194`)** | Fixed in **V0.027** (`<CETCompat>false</CETCompat>`). Update to `V0.027` or newer from [Releases](https://github.com/AmjadAAYD/x20ctl/releases/latest). |
| **Need help with a bug or unsupported pad?** | Open **Diagnostics -> Copy report** (or **Agent XCTL -> Check-up**), review for any private notes, and post in **Feedback** or [GitHub Issues](https://github.com/AmjadAAYD/x20ctl/issues). |
