<div align="center">

# TrackpadControl

**Turn your MacBook trackpad into haptic edge sliders & a full 4×3 numpad with a Liquid Glass HUD.**

[![Latest Release](https://img.shields.io/github/v/release/IkyGit/trackpadcontrol-releases?style=flat-square&color=2563EB)](https://github.com/IkyGit/trackpadcontrol-releases/releases/latest)
[![Platform](https://img.shields.io/badge/macOS-Apple%20Silicon-111827?style=flat-square&logo=apple)](https://github.com/IkyGit/trackpadcontrol-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/IkyGit/trackpadcontrol-releases/total?style=flat-square&color=16A34A)](https://github.com/IkyGit/trackpadcontrol-releases/releases)

[Download Latest (`.dmg`)](https://github.com/IkyGit/trackpadcontrol-releases/releases/latest/download/TrackpadControl.dmg) · [All Releases](https://github.com/IkyGit/trackpadcontrol-releases/releases) · [Report a Bug](https://github.com/IkyGit/trackpadcontrol-releases/issues)

</div>

---

## Features

- **4 Haptic Edge Sliders** — Slide along the edges of your trackpad for instant control with live system levels:
  - **Left Edge (`↑↓`)** — Display Brightness (`BRI %`)
  - **Right Edge (`↑↓`)** — Volume (`VOL %` / `MUTE`)
  - **Top Edge (`←→`)** — Keyboard Backlight (`BACKLIGHT %`)
  - **Bottom Edge (`←→`)** — Media Scrubber (`MEDIA m:ss / m:ss`) for Apple Music, Safari, and Google Chrome
- **Full 4×3 Numpad** — iPhone-style layout (`1–9`, `,`, `0`, `.`) mapped across the entire trackpad surface with instant haptic feedback on touch.
- **Two-Finger Tap = Backspace** — Quick two-finger tap sends Delete/Backspace while suppressing accidental digit input.
- **Force Click Passthrough** — Force Click to select, click, or drag screen content without leaving control mode or triggering Quick Look.
- **Liquid Glass HUD Overlay** — Minimal translucent overlay that illuminates only the active key or slider rail (can be toggled off from the menu bar).
- **Clear Menu Bar States** — Shows live status: Ready, Active (Hold), Active (Locked), Accessibility Required, or Restart Required.
- **Built-In Auto-Updater** — Checks GitHub Releases every 6 hours (or via **Check for Updates...**), verifying SHA-256 checksum, bundle ID, and code signature with automatic rollback.
- **Copy Diagnostics** — One-click clipboard summary of version, architecture, permissions, and recent logs for quick troubleshooting.

---

## Controls

| Action | Behavior |
| :--- | :--- |
| Hold **`Control + Option`** | Temporarily activate Numpad + Edge Sliders (**Hold Mode**) |
| Double-tap **`Control + Option`** | Toggle **Locked Mode** on / off |
| **`Esc`** | Exit Locked Mode |
| **Slide edges** | Brightness (left) · Volume (right) · Backlight (top) · Media seek (bottom) |
| **Single-finger tap** | Type numpad key (`1–9`, `,`, `0`, `.`) |
| **Two-finger tap** | Backspace / Delete |
| **Force Click** | Clean left click (supports drag & double/triple click) |
| **`Control + Option + Q`** | Quit TrackpadControl |

---

## Requirements

- **Apple Silicon Mac** (M1 / M2 / M3 / M4 or newer)
- Built-in or compatible Apple **Force Touch Trackpad**

---

## Installation

1. Download **`TrackpadControl.dmg`** from the [latest release](https://github.com/IkyGit/trackpadcontrol-releases/releases/latest/download/TrackpadControl.dmg).
2. Open the `.dmg` and drag **`TrackpadControl.app`** into **`Applications`**.
3. Open **TrackpadControl** from Applications.
   - If blocked by Gatekeeper (self-signed app), click **Done** → **System Settings → Privacy & Security** → scroll down → click **Open Anyway**.
4. Grant **Accessibility** permission in **System Settings → Privacy & Security → Accessibility**.
   - If the menu shows **Restart Required**, quit and reopen TrackpadControl once.
5. *(Optional)* Enable **Launch at Login** from the menu bar icon.

### Optional: Browser Media Scrubbing
To seek video progress in browsers using the bottom `MEDIA` rail:
- **Safari:** `Settings → Advanced → Show features for web developers`, then enable `Develop → Allow JavaScript from Apple Events`.
- **Google Chrome:** Enable `View → Developer → Allow JavaScript from Apple Events`.
- **Apple Music:** Click **Allow** when macOS asks for Automation permission (or check `System Settings → Privacy & Security → Automation`).

> **Updating:** Existing users do **not** need to re-download the `.dmg`. Click the menu bar icon → **Check for Updates...**

---

## Troubleshooting

- **Accessibility granted but still inactive:** Quit and reopen TrackpadControl once.
- **Need to report a bug:** Click the menu bar icon → **Copy Diagnostics**, then paste it into a [GitHub Issue](https://github.com/IkyGit/trackpadcontrol-releases/issues).
- **Update failed:** Check `/tmp/trackpadcontrol_updater.log` or grab the latest `.dmg` from [Releases](https://github.com/IkyGit/trackpadcontrol-releases/releases).

---

## Distribution Notes

This repository hosts compiled release artifacts only (`.dmg` and `.zip`). Source code is kept private. `TrackpadControl.zip` is used exclusively by the built-in auto-updater; new users should download `TrackpadControl.dmg`.
