# Lens Pro

**By BAS1C VISUALS** — **Lens Pro** is a fast, 100% offline Windows media player, photo/RAW/vector/HDR viewer, library organizer, and File Explorer quick-preview utility. All video, audio, image, and metadata engines are built directly into the app with zero external codecs or cloud dependencies required.

---

## Download & Install

1. Download **`LensPro-v1.0.1-Setup.exe`** from the **[Latest Release](https://github.com/Bas1cVisuals/lens-pro-releases/releases/latest)**.
2. Run the installer (`%LOCALAPPDATA%\Programs\LensPro` — no administrator privileges required).
3. Optional installer checkboxes:
   - **Desktop Shortcut**
   - **Explorer Right-Click Integration** (*"Quick Preview with Lens Pro"*)
   - **Background Explorer Peek (`--background`) [Beta]** — optional experimental tray service that lets you press `Space` or `Ctrl+Space` on files in File Explorer to open an instant frameless Peek popup.

> **Windows SmartScreen Note:** If Windows shows *"Windows protected your PC"* on first launch because the installer is not EV code-signed yet, click **More info → Run anyway** (verify the SHA-256 hash on the Release page).

---

## Key Features

- **Hardware-Accelerated Video & Audio Playback:** Smooth D3D11 playback with automatic HDR-to-SDR (`BT.2390`) tone-mapping, `.ass`/`.ssa`/`.srt` subtitle rendering, frame-by-frame stepping (`.` / `,`), `0.25x–4.0x` playback speed, A–B looping, multi-track audio/subtitle switching, and cover-art + PCM waveform audio playback.
- **Explorer Quick Preview & Background Peek [Beta] (`--background`):** Preview videos, music, photos, RAWs, SVGs, and GIFs instantaneously via Explorer right-click *"Quick Preview with Lens Pro"* / *"Open with"* (or via the optional Beta `--background` tray daemon)—then click **Open in Lens Pro** whenever you want editing adjustments, side-by-side comparison, or gallery tools.
- **Smart Offline Thumbnailing & Scrubbing:** Extracts smart non-black video thumbnails, cover art, and PCM waveforms into a local cache without touching Windows Explorer thumbnail caches, with hover-scrubbing right on grid cards.
- **GPU Photo Viewer & Live Adjustments:** High-DPI zoom (`10%–1600%`), pixel grid inspection, real-time Exposure / Contrast / Saturation / Gamma / Temperature tuning, RGB histogram, 2-Up Compare, and duplicate finder.

---

## Supported Formats

| Category | Supported Formats |
| :--- | :--- |
| **Video** | `.mp4`, `.m4v`, `.mkv`, `.webm`, `.mov`, `.avi`, `.wmv`, `.flv`, `.f4v`, `.3gp`, `.3g2`, `.ogv`, `.ts`, `.mts`, `.m2ts`, `.vob`, `.mpg`, `.mpeg`, `.mxf`, `.divx`, `.rmvb`, `.asf`, `.braw`, `.r3d` |
| **Audio** | `.flac`, `.mp3`, `.m4a`, `.aac`, `.ogg`, `.opus`, `.wav`, `.wma`, `.aiff`, `.alac`, `.ape`, `.wv`, `.mka`, `.ac3`, `.dts`, `.mid`, `.midi` |
| **Images** | `.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`, `.heic`, `.heif`, `.jxl`, `.tiff`, `.tif`, `.bmp`, `.ico`, `.tga`, `.jp2`, `.dds` |
| **Animated** | `.gif`, `.apng`, `.gifv` |
| **Camera RAW** | `.dng`, `.cr2`, `.cr3`, `.crw`, `.nef`, `.nrw`, `.arw`, `.srf`, `.sr2`, `.raf`, `.rw2`, `.orf`, `.pef`, `.dcr`, `.3fr`, `.srw`, `.x3f`, `.iiq` |
| **Vector, Design & HDR** | `.svg`, `.svgz`, `.psd`, `.psb`, `.exr`, `.hdr`, `.pfm`, `.dpx` |

---

## System Requirements

- **OS:** Windows 10 (version 1809 / build 17763 or later) or Windows 11 (**64-bit x64**)
- **RAM:** 4 GB minimum (8 GB+ recommended for 4K HDR video & large RAW libraries)
- **GPU:** Direct3D 11 capable GPU recommended (automatic CPU software fallback included)
- **Dependencies:** None — 100% self-contained installer

---

Copyright (c) 2026 **BAS1C VISUALS**. All rights reserved.
