# Lens Pro — Usage Guide

**Lens Pro** by **BAS1C VISUALS** supports two fast workflows: **Explorer Quick Preview** for instant single-file viewing directly from Windows File Explorer, and **Full-Window Mode** for library browsing, multi-file editing, comparison, and media inspection.

---

## 1. Windows File Explorer Preview Modes

### A. Right-Click & "Open With" Quick Preview (`--quick`) — Recommended
1. During installation (or inside **Settings → Windows Explorer Integration**), enable **Explorer Right-Click Context Menu**.
2. In Windows File Explorer, right-click any video, audio file, photo, RAW image, GIF, or SVG and select **Quick Preview with Lens Pro** (or open a file with **Lens Pro**).
3. A lightweight standalone popup opens immediately without scanning your entire media library:
   - **Videos & Audio:** Start playing right away with seek controls, volume wheel, subtitles, frame stepping, speed control, and A–B loop.
   - **Photos, RAW, SVG & HDR:** Decode natively with wheel zoom, drag pan, `1:1` zoom toggle, and 90° rotation.
   - **Folder Siblings:** Use `Left` / `Right` arrows to step through adjacent media files in the same folder.
4. Click **Open in Lens Pro** (or press `Enter` / `O`) whenever you want full editing adjustments, Inspector metadata, Filmstrip browsing, or 2-Up comparison—preserving your active playback timestamp.

### B. Background Explorer Hotkey Mode (`--background`) — **[Beta]**
> **Beta Notice:** The `--background` tray daemon and File Explorer keyboard hook are marked **Beta**. While active, File Explorer right-click and **Open With** remain available as reliable alternatives.

1. Start the background service in one of two ways:
   - Toggle **Background Explorer Peek & Tray Daemon (Beta)** to **Running** inside **Settings → Windows Explorer Integration**, or
   - Launch `LensPro.exe --background` (or tick the optional startup task in the installer).
2. A **Lens Pro** icon appears in the Windows notification area (system tray). Right-click the tray icon to:
   - Open the full **Lens Pro** window
   - Pause or resume **Explorer Peek [Beta]**
   - Toggle **Start with Windows (`--background`) [Beta]**
   - Quit the background service completely
3. Select any supported media file in Windows File Explorer or on the Desktop (ensure the file list has focus and you are not typing in search/address/rename fields) and press **`Space`** or **`Ctrl+Space`**:
   - A standalone, frameless **Explorer Peek** window opens cleanly over Explorer.
   - Press **`Esc`**, **`Ctrl+Space`**, or click **`×`** to dismiss it immediately while keeping the background tray service alive.
   - Click **Open in Lens Pro** (`Enter` / `O`) to promote into the full-window workspace.

---

## 2. Full-Window Mode (Library, Viewer & Editor)

1. **Library & Folders:**
   - **Folders & Smart Views** in the left sidebar let you browse **All Media**, **Photos**, **Camera RAW**, **Videos**, **Audio**, **Design & Vector**, **GIFs & Animated**, **Favorites**, and **Find Duplicates**.
   - Click **+ Add Folder** (or **Open Any Folder...**) to index folders into the local SQLite WAL catalog with optional live folder watching.
2. **Grid Browsing & Video Hover Scrub:**
   - Adjust card zoom with the toolbar slider and switch between **Square**, **Aspect**, and **Masonry** layouts, or sort/group by Date Modified, Date Taken, Name, Size, Type, or Star Rating (`0–5`).
   - Hover the mouse cursor over any video card for **>250 ms** and move horizontally left-to-right to scrub keyframes without opening a separate player.
3. **Full Viewer & Spacebar Grid Peek:**
   - Press **`Space`** on any selected grid item to open the in-app **Peek Modal**, or double-click / press **`Enter`** to enter the **Full-Window Viewer** with bottom **Filmstrip** navigation.
   - **Audio Stage:** Audio files render embedded album cover art (`APIC`), ID3/Vorbis tags, and a PCM waveform alongside transport controls.
   - **Live GPU Adjustments:** Click **Adjust** (`ViewerAdjustBtn`) to tune Exposure, Contrast, Saturation, Gamma (including debounced HDR re-tonemapping on `.exr`/`.hdr`/`.pfm`), and Temperature, inspect the live RGB histogram, and **Save / Export** edited images as PNG or JPG.
   - **2-Up Side-by-Side Compare:** Select two items in the grid (or click **Compare** in the toolbar) to pan and zoom them in sync.
   - **Details Inspector (`I`):** View resolution, codec, FPS, HDR format (`PQ`/`HLG`), active video render path (`GPU interop` vs `Software`), sample rate/bit depth, EXIF camera info, file path, and quick actions (Copy Image, Set Wallpaper, Reveal in Explorer, Rename, Move to Recycle Bin).

---

## 3. Automatic In-App Updates (`v1.0.2+`)

1. **Startup Check:** On launch, Lens Pro asynchronously queries the latest release from `Bas1cVisuals/lens-pro-releases` (failing silently if offline).
2. **Settings Control:** Open **Settings → Updates & About** to toggle **Auto-Check** on startup or click **Check for Updates** manually.
3. **Verified Upgrade Flow:** When a newer release is available, Lens Pro displays the version details and release notes. Confirming **Update Now** downloads `LensPro-vX.X.X-Setup.exe` into `%TEMP%`, verifies its SHA-256 checksum, launches the silent installer (`/SILENT /CLOSEAPPLICATIONS /RESTARTAPPLICATIONS`), and exits the active instance.

*(Note: Releases `v1.0.0` and `v1.0.1` do not contain the updater module; upgrade to `v1.0.2` once via the installer to receive automatic updates for future releases.)*

---

## 4. Supported Media Formats

Lens Pro classifies files into three offline tiers so media always opens safely and fast:

### Tier 1 — Native Decode & Full Playback / Viewing
| Category | Supported Extensions |
| :--- | :--- |
| **Video** | `.mp4`, `.m4v`, `.webm`, `.mov`, `.mkv`, `.avi`, `.wmv`, `.flv`, `.f4v`, `.3gp`, `.3g2`, `.ogv`, `.gifv`, `.mxf`, `.mts`, `.m2ts`, `.vob`, `.tod`, `.dv`, `.m2v`, `.mpg`, `.mpeg`, `.mp2`, `.mpe`, `.mpv`, `.asf`, `.rm`, `.rmvb`, `.divx`, `.h264`, `.h265`, `.hevc`, `.avc`, `.r3d`, `.braw`, `.ari`, `.arx`, `.crm` |
| **Audio** | `.flac`, `.mp3`, `.m4a`, `.ogg`, `.opus`, `.wav`, `.aac`, `.wma`, `.aiff`, `.aif`, `.alac`, `.ape`, `.wv`, `.mka`, `.ac3`, `.dts`, `.mid`, `.midi` |
| **Raster Photos** | `.jpg`, `.jpeg`, `.jpe`, `.jfif`, `.png`, `.webp`, `.avif`, `.heic`, `.heif`, `.jxl`, `.tiff`, `.tif`, `.bmp`, `.dib`, `.ico`, `.cur`, `.jp2`, `.j2k`, `.j2c`, `.tga`, `.pcx`, `.dds`, `.pbm`, `.pgm`, `.ppm`, `.pnm`, `.xbm`, `.xpm` |
| **Animated** | `.gif`, `.apng`, `.gifv` |
| **Camera RAW** | `.dng`, `.arw`, `.srf`, `.sr2`, `.cr2`, `.cr3`, `.crw`, `.nef`, `.nrw`, `.raf`, `.rw2`, `.orf`, `.pef`, `.ptx`, `.rwl`, `.3fr`, `.fff`, `.iiq`, `.x3f`, `.gpr`, `.srw`, `.kdc`, `.dcr`, `.mef`, `.mos`, `.mrw` |
| **Vector, Design & HDR** | `.svg`, `.svgz`, `.psd`, `.psb`, `.exr`, `.hdr`, `.pfm`, `.dpx` |

### Tier 2 — Header-Verified Ambiguous Media (512-byte signature check)
Indexed and decoded only after verifying binary media headers (non-media source/text files are ignored):
- `.ts`, `.mod`, `.raw`, `.dat`, `.bin`, `.yuv`, `.rgb`, `.art`

### Tier 3 — Recognized Project & Legacy Assets (Static Badges)
Indexed safely in the catalog with file-type badges and **"Open in Default App"** support without invoking media decoders:
- `.ai`, `.eps`, `.xcf`, `.afphoto`, `.kra`, `.ora`, `.clip`, `.pdn`, `.cdr`, `.prproj`, `.aep`, `.drp`, `.bik`, `.smk`, `.wtv`, `.dvr-ms`, `.ktx`, `.ktx2`, `.dcm`, `.fits`, `.fit`

*(External `.srt`, `.ass`, `.ssa`, `.vtt`, and `.sub` subtitle files can also be dragged directly onto the video stage during playback.)*
