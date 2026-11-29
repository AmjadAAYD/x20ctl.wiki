<p align="center">
  <img src="https://raw.githubusercontent.com/AmjadAAYD/x20ctl/main/assets/readme/bg/hero.svg" alt="X20CTL V0.027" width="100%">
</p>

<p align="center">
  <a href="https://github.com/AmjadAAYD/x20ctl/releases/latest"><img src="https://img.shields.io/github/v/release/AmjadAAYD/x20ctl?style=flat-square&color=3B82F6&label=Latest%20Release" alt="Latest release"></a>
  <a href="https://github.com/AmjadAAYD/x20ctl/releases"><img src="https://img.shields.io/github/downloads/AmjadAAYD/x20ctl/total?style=flat-square&color=22C55E&label=Downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20Linux-1E293B?style=flat-square" alt="Windows and Linux">
  <a href="https://x20ctl-workshop.aaydamjad.workers.dev"><img src="https://img.shields.io/badge/Community%20Hub-Live%20Showcase-F59E0B?style=flat-square" alt="Community Hub"></a>
  <a href="https://ko-fi.com/x20ctl"><img src="https://img.shields.io/badge/Support-Ko--fi-FF5E5B?style=flat-square" alt="Ko-fi"></a>
</p>

Welcome to the official **X20CTL Wiki** (updated for **V0.027**).

**X20CTL** is an open-source, console-style desktop studio for EasySMX controllers on **Windows (.NET 10 WPF + native C++ engine)** and **Linux (Avalonia)**. Configure onboard hardware settings without a phone app, run per-game virtual PC Mode profiles, share and inspect community setups, drive 4-motor Universal Haptics and reactive RGB, customize the X20 Pro `160x80` screen, or run full native EasySMX X10 BLE and D10 Direct USB 6-axis gyro support.

> [!NOTE]
> **Independent Open-Source Project:** EasySMX Kiin and Team EasySMX supplied an EasySMX X20 Pro to help build and test X20CTL, but X20CTL is independent GPL-3.0 open-source software and is not made, endorsed, or supported by EasySMX.

---

## Quick Navigation

| Section | What You Will Find |
|---|---|
| **[Getting Started](Getting-Started)** | Windows installer vs portable `.exe` vs USB `./data` mode, Linux packages, Controller Zone, themes, languages, auto-updater |
| **[Supported Controllers](Supported-Controllers)** | Full capability matrix across all 7 EasySMX models (`X20 Pro`, `X20`, `X10`, `D10`, `X15`, `X05 Pro`, `Dune 8K`) + Generic XInput |
| **[Community Hub & Chat](Community-Hub-and-Chat)** | In-app Community Browser, Visual Inspect mockups, Discord-style Chat & DMs, 3-layer Handle Vault, OG Badges & Supporter perks |
| **[Studio: Dashboard, Buttons & Macros](Studio-Dashboard-Buttons-and-Macros)** | Eco Mode lockout, offline multi-launcher Game Shelf, button remaps, rear paddles (`M1-M6`), macro timeline & quick presets |
| **[Curves & Analog Studio](Curves-and-Analog-Studio)** | 10-point curves, full-screen Analog Studio, cubic splines, deadzones, gate morphing, snapback detector & `X20C1.` share codes |
| **[RGB & Screen Art (X20 Pro)](RGB-and-Screen-Art)** | 2-strip RGB diffuser, Audio FFT reactive lighting, Ambient Screen Sync, dongle + BLE sync, `160x80` images/GIFs & USB upload |
| **[Vibration & Universal Haptics](Vibration-and-Universal-Haptics)** | 3D Kinetic Acoustic Orb, offline audio-to-haptics engine (Games/Racing/FPS/Cinema/Music), 4-motor sequencer & trigger setup |
| **[PC Mode, Keyboard & Mouse](PC-Mode-Keyboard-and-Mouse)** | Virtual Xbox 360 / PS4 pads, SOCD, Rapid-Trigger, Sniper Curve, Aim Trainer, OBS Overlay, Radial Wheel, Standalone Mouse |
| **[EasySMX X10 Native Guide](EasySMX-X10-Native-Guide)** | Full bidirectional KRLY BLE GATT setup for buttons, curves, macros, turbo, dual motors, calibration & factory reset |
| **[EasySMX D10 USB & Motion Guide](EasySMX-D10-USB-and-Motion-Guide)** | Built-in WinUSB driver switcher, wired + 2.4 GHz Direct USB, 6-axis gyro fusion, 15-pose calibration & quick slots |
| **[Agent XCTL](Agent-XCTL)** | 100% offline handheld assistant inside your controller frame, 3,048 phrases, live Check-up audits, safe writes & multi-step Undo |
| **[Diagnostics, Hardware Lab & Controller Check](Diagnostics-Hardware-Lab-and-Controller-Check)** | Health Score, circularity/drift/chatter tests, Raw HID sniffer, jitter histogram, noise-floor finder & scan reports |
| **[Linux Studio Guide](Linux-Studio-Guide)** | AppImage, Flatpak, glibc/musl tarballs, one-time `/dev/uinput` udev rule & Linux troubleshooting |
| **[Protocol & Safety](Protocol-and-Safety)** | KeyLinker 20-byte BLE GATT framing, CRC-8, read-back verification, zero firmware flashing & privacy guarantees |
| **[Shortcuts, FAQ & Troubleshooting](Shortcuts-FAQ-and-Troubleshooting)** | Every keyboard & controller shortcut, answers to common questions, DInput `STK-7024X` fix & crash recovery |

---

## How X20CTL Fits Together

```mermaid
flowchart LR
    Pad["Physical Controller (USB / 2.4G / BLE)"] --> Zone["Controller Zone (Up to 4 Players)"]
    Zone --> Native["Native Hardware Mode (X20 / X20 Pro / X10 / D10)"]
    Zone --> PC["PC Mode Engine (Virtual Xbox 360 / DualShock 4)"]
    Zone --> Hub["Community Hub (Browse / Visual Inspect / Chat & DMs)"]
    Native --> Verify["Read-Back Verified Hardware Writes"]
    PC --> Games["Games & Apps (Per-Game Auto-Switch + Overlays)"]
    Zone --> Agent["100% Offline Agent XCTL + Hardware Lab"]
```

---

## Core Design Guarantees

- **Zero firmware flashing:** X20CTL never touches OTA firmware services.
- **Verified writes only:** Native hardware edits read the current record first, back up a local checkpoint, write once, and verify by reading the record back.
- **Local-first & no forced account:** Everything in Studio, Agent XCTL, PC Mode, and the Game Shelf runs locally on your PC. The Community Hub is completely optional and can be paused anytime under **Tools -> Offline mode**.
- **Permanent handle preservation:** If you do claim a Community handle, your ECDSA key is mirrored across 3 local layers (`LocalAppData`, `Roaming\X20CTL-Vault`, and Windows Registry) so updating or reinstalling never loses your handle.
