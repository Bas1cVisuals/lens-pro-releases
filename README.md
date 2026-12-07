# Lens Pro

**By BAS1C VISUALS** — **Lens Pro** is a self-contained, 100% offline Windows media player, photo/RAW/vector/HDR viewer, library organizer, and File Explorer quick-preview utility.

**[Download v1.0.2 (Latest)](https://github.com/Bas1cVisuals/lens-pro-releases/releases/latest)** · **[Usage Guide](docs/usage.md)** · **[Keyboard Shortcuts & Mouse Controls](docs/shortcuts.md)** · **[Installation](#installation)**

All decoding, thumbnailing, video/audio playback, and metadata extraction run natively inside the app—with zero external codecs, Windows Media Foundation, or internet access required.

---

## Core Features

- **Hardware-Accelerated Video & Audio Playback:** Smooth D3D11 rendering with automatic HDR-to-SDR (`BT.2390`) tone-mapping, stylized `.ass`/`.ssa` & `.srt` subtitle rendering, frame-by-frame stepping, playback speed (`0.25x–4.0x`), A–B looping, multi-track audio/subtitle switching, and cover-art + PCM waveform audio playback.
- **Instant Explorer Quick Preview & `--background` Daemon (Beta):** Open any video, audio track, photo, RAW, SVG, or GIF instantaneously in a compact preview popup from Windows File Explorer—then click **Open in Lens Pro** whenever you want the full workspace.
- **Smart Offline Thumbnailing & Hover Scrubbing:** Samples non-black video keyframes (`10%`, `25%`, `45%`), extracts embedded audio/video cover art, and lets you scrub videos directly on grid cards after hovering for >250 ms.
- **GPU Image Viewer & Live Adjustments:** High-DPI zoom (`10%–1600%`), pixel grid inspection (`>=400%`), real-time Exposure, Contrast, Saturation, Gamma, and Temperature controls, live RGB histogram, 2-Up side-by-side comparison, and visual duplicate detection.
- **Universal Offline Support:** Handles standard video/audio/images plus Camera RAW (`.dng`, `.cr3`, `.nef`, `.arw`, `.raf`, etc.), Vector (`.svg`, `.svgz`), layered PSD/PSB, multi-page TIFF, and HDR (`.exr`, `.hdr`, `.pfm`).
- **Built-In Auto-Updater (`v1.0.2+`):** Checks GitHub Releases asynchronously on startup (or manually in **Settings → Updates & About**), verifies the installer's **SHA-256** checksum, and applies seamless in-place updates.

---

## Documentation

- **[Usage Guide](docs/usage.md)** — File Explorer quick-preview (`--background` Beta daemon & context menu), full-window viewer workflows, and complete supported media formats.
- **[Keyboard Shortcuts & Mouse Controls](docs/shortcuts.md)** — Full shortcut tables for preview overlays, full-window mode, playback controls, and mouse actions.

---

## Installation

1. Go to the **[GitHub Releases](https://github.com/Bas1cVisuals/lens-pro-releases/releases/latest)** page and download the Windows installer:
   - **Latest release (`v1.0.2`):** **`LensPro-v1.0.2-Setup.exe`** *(adds built-in in-app auto-updater)*
   - Previous releases: `LensPro-v1.0.1-Setup.exe` (`v1.0.1`), `LensPro-v1.0.0-Setup.exe` (`v1.0.0`)
2. Double-click the downloaded installer and follow the setup wizard (installs per-user to `%LOCALAPPDATA%\Programs\LensPro` with no administrator prompt required).
3. Select optional setup tasks:
   - **Create a Desktop shortcut**
   - **Add *"Quick Preview with Lens Pro"* to Explorer right-click menu** (recommended)
   - **Register Explorer Peek [Beta] (`--background`) daemon to start with Windows** (optional experimental background tray hotkey)
4. Launch **Lens Pro** from the Start Menu or Desktop shortcut, or right-click any media file in File Explorer to preview it immediately.

> **Windows SmartScreen Note:** Because the installer is currently unsigned, Windows may display *"Windows protected your PC"* on first launch. Click **More info → Run anyway** after verifying the installer's **SHA-256** checksum posted on the release page.

### Automatic Updates (`v1.0.2+`)
- Starting in **`v1.0.2`**, Lens Pro automatically checks for newer releases on startup (can be toggled in **Settings → Updates & About → Auto-Check**, or triggered anytime with **Check for Updates**).
- When you confirm an update, Lens Pro downloads `LensPro-vX.X.X-Setup.exe` to `%TEMP%`, validates its SHA-256 digest, installs silently, and exits the running instance cleanly.
- If you are running **`v1.0.0`** or **`v1.0.1`**, install **`LensPro-v1.0.2-Setup.exe`** once manually to enable automatic updates.

---

## System Requirements

- **Operating System:** Windows 10 (1809 / Build 17763 or later) or Windows 11 (**64-bit x64**)
- **Memory:** 4 GB RAM minimum (8 GB+ recommended for 4K HDR playback and large RAW folders)
- **Graphics:** Direct3D 11 compatible GPU recommended (automatic CPU software fallback included)
- **Runtime Dependencies:** None — 100% self-contained

---

Copyright (c) 2026 **BAS1C VISUALS**. All rights reserved.
