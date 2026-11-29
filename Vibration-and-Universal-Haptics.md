# Vibration & Universal Haptics

<p align="center">
  <img src="https://raw.githubusercontent.com/AmjadAAYD/x20ctl/main/docs/screenshots/vibration.webp" alt="X20CTL Vibration Studio" width="90%">
</p>

X20CTL combines direct 4-motor hardware vibration controls with a built-in, 100% offline **Universal Haptics Engine** that turns game audio, cinema, racing, and music into real-time grip and trigger feedback.

> [!IMPORTANT]
> Universal Haptics always starts **OFF** on every launch until you enable it from the Vibration tab, the system tray, or the global **`Ctrl+Alt+H`** shortcut. It is locked automatically while **Eco Mode** is active.

---

## 1. Bento Workspace & 3D Kinetic Acoustic Orb

- **Left Visual Stage:** Real-time **3D Kinetic Acoustic Orb**, dual orbital rings, and 4 separated segmented VU meters (`Left Grip`, `Right Grip`, `Left Trigger`, `Right Trigger`) that rest cleanly at `STANDBY 0%` when idle.
- **Right Squares Bento Layout:**
  - **Active Mode:** Switch between `Games`, `Racing`, `FPS`, `Cinema`, and `Music`.
  - **Mood & Comfort:** Pick **Comfort Tiers** (`Feather`, `Balanced`, `Full Punch`) and **Music Mode Sub-Presets** (`Chill`, `Vocals`, `Club`).
  - **Quick Check + Open Advanced:** Instant tactile motor pulse test and toggle for the expandable Advanced Lab drawer.
  - **Master Intensity Slider:** Full-width master output control.

---

## 2. Universal Haptics Engine (Offline Pure-C#)

- **Neural Audio Classifier (`<0.2 ms` inference, 0% GPU):** Pure-C# weights trained on real multitrack studio stems (`MUSDB18`) and environmental/game SFX (`ESC-50`), fused with 50 Hz XInput button/stick/trigger polling (`A`, `B`, `X`, `Y`, `LB`, `RB`, `LT`, `RT`) even behind fullscreen games.
- **Foreground Auto-Detection:** Recognizes **115+ built-in games and media apps** automatically and recovers seamlessly if your Windows WASAPI audio output device hot-switches.
- **Game Physics & Menu Suppression:** Uses Right-Grip-first micro-taps (`walk`, `grass`, `jump`, `dash`, `light attack`) while reserving Left Grip and `LT`/`RT` triggers for heavy impacts, gunshots, ABS braking, and peaks. Automatically suppresses menus (`OS cursor`), dialogue cutscenes, and background music themes.
- **Music Mode (`0.34` loudness anchor):** Rolling baseline subtraction with a neural vocal gate keeps quiet song intros whisper-light on the Right Grip while vocals drive expressive trigger feedback.
- **Extras:** Per-app **Surface & Combat Calibration (`0-150%`)**, **Accessibility Stereo Cues** (directional Left/Right audio rumble), **Weapon Recoil Trigger Feel** (`Default`, `Pistol`, `SMG`, `Shotgun`, `Sniper`), and `.x20hap` profile import/export.

---

## 3. Advanced Lab: Motors, Trigger Setup & Pattern Composer

Open the **Open Advanced** drawer for deep control:

- **Individual 4-Motor Tiles:** Independent sliders and isolated hardware tests for Left Grip, Right Grip, Left Trigger, and Right Trigger, plus PC Mode game rumble blending/amplification up to `200%`.
- **8-Band Audio Roles:** Map specific 1024-pt FFT frequency bands (`SUB` to `AIR` + `VOCAL`) directly to individual grip or trigger motors.
- **Custom Pattern Composer:** Choose from **8 built-in signature waves** or build your own in the **8-step x 4-motor sequencer (`50-400 ms`)** with smooth or crisp waveforms and local saved patterns.

### Enabling Trigger Haptics (`LT` / `RT`)
- **Over 2.4 GHz Dongle or Wired USB:** Open **Trigger Setup (`M + Back`)** in the Vibration tab and hold **`M + BACK`** on your controller to toggle hardware trigger vibration ON.
- **Over Bluetooth (`Screen -> Mode -> BT`):** Enables independent 4-motor trigger control directly.
- *(X20CTL also whitelists WebView2 inside HidHide automatically so audio/haptics views keep receiving trigger feedback.)*
