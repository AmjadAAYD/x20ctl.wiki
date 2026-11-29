# Community Hub & Chat

Introduced in **V0.027**, the **Community Hub** lets EasySMX owners share, visually inspect, test-drive, and 1-click install setups directly inside X20CTL, plus talk in real time in a built-in Discord-style **Chat** tab. A read-only web showcase is also live at **[x20ctl-workshop.aaydamjad.workers.dev](https://x20ctl-workshop.aaydamjad.workers.dev)**.

---

## 1. Community Browser (`Browse`, `Saved & Mine`, `Requests`, `Leaderboard`)

- **Strict Hardware & Mode Filtering:** Choose any controller model (`X20 Pro`, `X20`, `X10`, `D10`, `X15`, `X05 Pro`, `Dune 8K`, `Generic XInput`) and mode (`Native` or `PC Mode`). Only compatible categories appear (for example, `Screen Art` and `RGB Lighting` appear for Native `X20 Pro`).
- **Categories:** `Full Setups`, `Analog Curves`, `Screen Art`, `RGB Lighting`, `Vibration`, `Macros`, and `Curated Packs`.
- **Filters & Sorting:** Search by keyword, filter by **All Makers** or **Watching**, click 1-click **Game Tags** (`Apex Legends`, `Valorant`, `Rocket League`, `CoD`), and sort by `Trending`, `Installs`, `Top Rated`, or `Newest`.
- **Community Signals:** Upvote items, track total installs, click **Works Great** to verify hardware compatibility, bookmark favorites in **Saved & Mine**, or publish `v2` updates to your own uploads.
- **Setup Requests:** Post a request for a specific game or controller setup; makers who fulfill requests earn the **Request Solver** badge.
- **Leaderboard:** Top-3 podium ranked by `Karma`, `Most Installed`, or `Most Watched`.
- **Owner Notes, Polls & Challenges:** Official pinned announcements, community votes, and challenges right at the top of the feed, plus an **Alerts Bell** drawer for unread notifications.

---

## 2. Rich Visual Inspect & Compare (5-Second Live Test)

Clicking **Inspect** (or **Compare & 5s Live Test**) renders a category-specific interactive preview instead of plain text:

| Category | What Visual Inspect Shows |
|---|---|
| **Screen Art (`160x80`)** | Mounts the static PNG or animated GIF inside an interactive **Black X20 Pro** / **White X20 Pro** hardware frame, plus a **`2x` Pixel View** (`320x160`) toggle. |
| **RGB Lighting** | Renders animated **dual moving grip LED strips** (`Left Grip Strip` & `Right Grip Strip`) with active mode, hex color, and brightness chips. |
| **Analog Curves** | Plots the full response curve, inner deadzone band, outer cap, control points, stick deadzone ring, anti-deadzone, SOCD, and axis inversion flags. |
| **Full Setups / Packs** | Side-by-side breakdown of all 4 stick & trigger channels (`TUNED` vs `STOCK`), button remaps, vibration motor bars, and active macro slots. |
| **Vibration & Macros** | Motor intensity envelopes and step-by-step macro timelines. |

**Compare & Cherry-Pick Diff Drawer:** Preview exact differences against your current draft and run a **5-second live sandbox test** before committing an install.

---

## 3. Discord-Style Chat Tab, DMs & Live Roster

Switch to the **Chat** sub-tab for a full 3-column Discord-style layout:

- **Left Sidebar (Channels & DMs):**
  - Public text channels: `#general`, `#setups-help`, `#screen-art`, and `#announcements` (owner-posted drops).
  - **Direct Messages:** 1-on-1 private conversations with any claimed member.
- **Center Feed:** Messages with inline replies, emoji reactions (`🔥`, `❤️`, `🎮`, `⚡`, `👍`), pinned messages, slowmode indicator, and role-colored handles + equipped badges.
- **Right Sidebar (Online / Offline Claimed Roster):** Live list of every claimed member grouped into **Online** and **Offline**. Click any member (or click the top-bar **Online counter**) to view their profile, inspect their uploads, follow/watch them, or start a DM.

---

## 4. 3-Layer Permanent Handle & Identity Vault

When you claim a handle in X20CTL, the app generates an **ECDSA P-256** keypair (`X20-XXXX-XXXX` UID + `X20K1.` recovery key) locally on your PC. To guarantee your handle never disappears when you update, uninstall, or redownload X20CTL, the vault is automatically mirrored across **3 independent layers**:

1. `%LocalAppData%\X20CTL\community-identity.json`
2. `%AppData%\X20CTL-Vault\community-identity.json` (`Roaming`)
3. Windows Registry: `HKCU\Software\X20CTL\IdentityVault`

Uninstallers intentionally preserve the vault. If any single copy is missing on launch, X20CTL silently restores your identity from the surviving layers. You can also copy your `X20K1.` Recovery Key from your profile dialog to move your handle to another PC.

---

## 5. Achievement Badges, OG Badges & Supporter Perks

X20CTL includes **27 unique achievement emblems** across `Common`, `Rare`, `Epic`, `Legendary`, `Mythic`, and `Owner` tiers, complete with animated unlock toasts.

### Early-Adopter Mythic Badges
| Badge | How to Unlock | Rarity |
|---|---|---|
| **OG V0.026** (`og-v0026`) | Claim a handle during the Community Hub launch window | Mythic (locked once window closes) |
| **Founding 100** (`founding-100`) | Be one of the **first 100 registered makers** to claim a handle | Mythic (locked permanently after 100) |

### Role Tiers & In-App Perks
| Role Tier | Unlocked By | Chat Color | Animated GIF Avatar | Upload Cooldown | Chat Limit & Slowmode |
|---|---|---|---|---|---|
| **Verified Owner** | `amjad-verified` | Amber (`#F59E0B`) | Yes (`64x64` GIF) | `0s` + Instant Publish | `1000` chars / `0s` slowmode |
| **Supporter** | `supporter` | Purple (`#C084FC`) | Yes (`64x64` GIF) | `0s` + Instant Publish | `800` chars / `0s` slowmode |
| **Legend Maker** | `Hall of Fame`, `Legend Status` (500+ karma), or `Challenge Winner` | Gold (`#FBBF24`) | Static `64x64` PNG | Up to `30s` cap | `550` chars / `5s` slowmode |
| **Master Maker** | `Master Crafter`, `Community Pillar`, `Bundle Curator`, or `Crowd Favorite` | Sky Blue (`#38BDF8`) | Static `64x64` PNG | Up to `60s` cap | `500` chars / `8s` slowmode |
| **Pro Contributor** | `Bug Hunter`, `Request Solver`, `Pro Tuner`, or `Verified Tester` | Emerald (`#34D399`) | Static `64x64` PNG | Up to `90s` cap | `450` chars / `10s` slowmode |
| **OG Maker** | `OG V0.026` or `Founding 100` | Orange (`#FB923C`) | Static `64x64` PNG | Up to `120s` cap | `450` chars / `12s` slowmode |
| **Member** | Claimed handle | Slate (`#E2E8F0`) | Static `64x64` PNG | Standard trust tier | `400` chars / `15s` slowmode |

### Earnable Auto Badges
`First Drop` (1+ upload), `Curve Architect` (3+ curves), `Screen Smith` (3+ screen arts), `Macro Wizard` (2+ macros), `Light Sculptor` (2+ RGB/vibe), `Bundle Curator` (2+ packs), `Pro Tuner` (5+ uploads), `Master Crafter` (10+ uploads), `Crowd Favorite` (100+ installs), `Hall of Fame` (1,000+ installs), `Rising Spark` (10+ karma), `Community Pillar` (100+ karma), `Legend Status` (500+ karma), `Watched Maker` (10+ watchers), `Remix Spark` (remixed by another maker), `Remix Artist` (3+ remixes), `Verified Tester` (5+ Works Great checks), `Request Solver` (fulfilled request), `Night Owl` (drop after midnight UTC), `Lounge Regular` (5+ chat posts), and `Zero Deadzone` (0% linear curve preset).

> [!TIP]
> Want to go completely offline? Enable **Tools -> Offline mode** to pause Community requests, presence heartbeats, and Chat polling immediately.
