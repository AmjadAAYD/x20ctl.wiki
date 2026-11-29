# EasySMX X10 Native Guide

Introduced in **V0.027**, **X10 Native** brings full bidirectional **KRLY Bluetooth LE GATT** hardware configuration to the **EasySMX X10**, with post-write read-back verification.

> [!NOTE]
> Special thanks to [Edgard (`edgardmessias`)](https://github.com/edgardmessias/easygamepad) for decoding the EasySMX X10 KRLY Bluetooth protocol.

---

## Supported Native X10 Features

Select **EasySMX X10** in Controller Zone (with PC Mode off) and open the **`X10 Native`** tab alongside Buttons, Curves, Macros, and Vibration:

| Feature | Wire Command / Details |
|---|---|
| **Button Remapping** | Native front/shoulder button remapping written directly to X10 memory. |
| **Stick & Trigger Curves** | Inner deadzones, outer limits, and **X / Y axis inversion** per stick/trigger. |
| **Rear Paddle Macros (`M1` / `M2`)** | Multi-step macro sequences via `0x3A`, passthrough single-button remapping, or explicit 7-byte disable. |
| **Dual Motor Vibration & Live Test** | Configure dual-motor strength and fire a live **500 ms hardware pulse test (`0x45`)**. |
| **Hardware Turbo (`0x37`)** | Configure onboard X10 hardware turbo settings directly. |
| **Calibration (`0x78` / `0x41`)** | Trigger native stick, trigger, and self-calibration routines. |
| **Factory Reset (`0x05`)** | Restore onboard X10 defaults cleanly without flashing firmware. |
| **Read-Back Verification (`0x77` / `0x50` / `0x79`)** | Every apply verifies written records by reading them back from the controller. |

---

## Tips for X10 Owners

- **PC Mode Compatibility:** Flip PC Mode ON anytime if you also want virtual Xbox 360 / DualShock 4 output, 64-key keyboard sequences, SOCD, Rapid-Trigger, or per-game auto-switching.
- **Community Hub Filtering:** In the **Community** tab, select `X10` (`native` or `pc-mode`) to browse and share X10-compatible setups, curves, vibration profiles, and macros.
- **No Firmware Flashing:** Just like X20 and X20 Pro, X10 Native never writes to OTA or firmware regions.
