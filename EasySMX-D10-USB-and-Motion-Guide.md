# EasySMX D10 USB & Motion Guide

Introduced in **V0.027**, **D10 Motion** brings Direct USB (`WinUSB`) support and a 6-axis IMU motion DSP stack to the **EasySMX D10**, built on the open-source protocol work from **[Murphy605/PadLab](https://github.com/Murphy605/PadLab)** (GPL-3.0).

> [!IMPORTANT]
> **2.4 GHz Wireless Motion Requirement:** Wireless 6-axis motion over the 2.4 GHz receiver (`C0/5A` and `C0/5C` vendor requests) requires **[PadLab's](https://github.com/Murphy605/PadLab) modified receiver firmware**. X20CTL itself does not flash controller or receiver firmware.

> [!NOTE]
> **RGB Note:** Native RGB LED control is **not** supported on the EasySMX D10 (`D10Wire` covers input reports, 6-axis IMU + extra buttons, and rumble output). Native RGB Studio is exclusive to the EasySMX X20 Pro.

---

## 1. Direct USB (`WinUSB`) Driver Switcher & Recovery

The **`D10 Motion`** tab includes a built-in **WinUSB Driver Switcher & Recovery** panel:
- Automatically detects your D10 over **Wired USB (`045E:028E`, endpoints `EP81` / `EP83` / `EP02`)** or the **2.4 GHz Wireless Receiver (`2345:E062`, vendor requests `C0/5A` + `C0/5C`)**.
- Lets you switch cleanly to `WinUSB` so X20CTL can read the raw 6-axis IMU and extra rear-button packets, and includes one-click recovery back to the default Windows driver whenever you want.

---

## 2. 6-Axis Motion Fusion & DSP Pipeline

| Stage | What It Does |
|---|---|
| **Complementary 6-Axis Fusion** | Combines gyroscope + accelerometer data into smooth **Steering**, **Gyro Aim**, or **Gyro Mouse** output. |
| **Trajectory Gating** | Rejects sudden spurious spikes and holds clean continuous motion trajectories. |
| **18-45 Hz Motor Harmonic Cancellation** | Filters out rumble-motor vibration bleed so heavy game haptics do not shake your gyro aim. |
| **Mid-Range Boost** | Enhances subtle mid-speed gyro micro-corrections without making fast flicks twitchy. |
| **Resting + 15-Pose 3-Axis Ellipsoid Calibration** | Guided resting bias capture plus optional 15-pose 3-axis ellipsoid fit for accurate gravity/scale alignment across wired and 2.4 GHz links. |

---

## 3. Rear Paddles, Quick Slots & Watchdogs

- **Direct `M1` / `M2` Routing:** Bind `M1` and `M2` directly to macros, keyboard keys, or mouse actions.
- **`M + D-Pad` Quick Slots:** Short-press or long-press `M + D-Pad` (`Up`, `Right`, `Down`, `Left`) to switch motion profiles or toggle gyro on the fly, complete with **haptic confirmation pulses**.
- **Per-Game Auto-Switching Profiles:** Automatically load different D10 Motion profiles (for example, Steering for racing games and Gyro Aim for shooters) based on the active foreground game.
- **Safety Watchdogs:** Built-in stuck-rumble and disconnect watchdogs zero motors immediately if the wireless link drops.
