# RGB & Screen Art (X20 Pro)

Native **RGB Studio** and **`160x80` Screen Art** are built specifically for the **EasySMX X20 Pro**. Both workspaces automatically lock while **Eco Mode** is turned on.

---

## 1. RGB & Live Effects Studio

<p align="center">
  <img src="https://raw.githubusercontent.com/AmjadAAYD/x20ctl/main/docs/screenshots/rgb-studio.webp" alt="X20CTL RGB Studio" width="90%">
</p>

### Layout & Controls
- **Left Single-Scroll Editor:**
  - **Color & Mode:** Solid colors, native onboard LED modes, brightness, and speed.
  - **Live Effects:** Rainbow, Wave, Pulse, **Audio Studio**, **Ambient Screen Sync** (samples your monitor edges in real time), and **Battery Gauges**.
  - **Quick Syncs:** **Match App Theme** and **Player Color (`P1-P4`)**.
  - **Expandable Advanced Drawer:** Saved RGB presets and foreground per-game automatic RGB switching.
- **Right Preview Stage:** Stacks a live relit X20 Pro controller on top with a synchronized **2-strip optical LED diffuser** (`Left LED Strip` & `Right LED Strip`) underneath.

### Audio Studio (1024-pt FFT Reactive RGB)
<p align="center">
  <img src="https://raw.githubusercontent.com/AmjadAAYD/x20ctl/main/docs/screenshots/rgb-effects.webp" alt="X20CTL Audio Reactive RGB" width="85%">
</p>

- Powered by a **1024-pt Mid-Side FFT** audio engine tracking 8 live spectrum bands (`SUB` to `AIR` plus harmonic `VOCAL` separation) with instant silence decay.
- Includes **6 reactive styles** (including `Auto` vibe detection) and **Beat Flash Boost**.

### Simultaneous 2.4 GHz Dongle + BLE Sync
> [!TIP]
> You can game over the **2.4 GHz wireless receiver (`413D:2131`)** while X20CTL sends live RGB effects, Ambient Screen Sync, and settings over **simultaneous unpaired BLE**. Just leave PC Bluetooth turned on (no manual Windows pairing needed).

---

## 2. Screen Art (`160x80` Display)

<p align="center">
  <img src="https://raw.githubusercontent.com/AmjadAAYD/x20ctl/main/docs/screenshots/screen.webp" alt="X20CTL Screen Tab" width="90%">
</p>

### Creating & Editing Artwork
- **Pure `#000000` Hardware Frame Preview:** Shows your `160x80` image or GIF live inside the X20 Pro screen frame (decoded from the generated asset in display orientation).
- **Supported Inputs:** Drop any PNG, JPEG, BMP, or animated GIF (up to `64 MiB`; large GIFs scale automatically and thin frames if needed to fit the `3 MiB` controller limit).
- **6 Offline Animated Templates:** `Gamertag`, `Retro Grid`, `Acoustic Wave`, `Minimal Emblem`, `Starfield Warp`, and `Plasma Ring` with customizable accent swatches.
- **Adjustments:** Fit/Fill, rotation, zoom, X/Y offset, brightness, contrast, FPS (default `5 FPS`), and frame count.
- **Project & Export Files:** Save editable projects as `.x20screen`, export raw encoded `.bin` assets, or jump straight to **Browse Community** / **Share to Community**.

### How to Upload to the X20 Pro (White Flash Mode)
1. Turn the X20 Pro **completely off**.
2. **Hold `M`** on the controller and plug it into your PC via a data-capable USB cable.
3. The **white light** turns on and Windows enumerates a USB Serial COM port (`VID_EEEF&PID_268A`).
4. Click **Upload** in X20CTL. The app finds the COM port automatically, waits 3 seconds for the screen chip, uploads the asset, and verifies CRCs.

> [!NOTE]
> Screen uploads never flash controller firmware. If a transfer is interrupted, unplug the controller, hold **M**, and plug it back in before retrying.
