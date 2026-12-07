# Keyboard Shortcuts & Mouse Controls

All keyboard shortcuts and mouse interactions across **Preview Overlay Mode** (Quick Preview, Explorer Peek `[Beta]`, and Grid Peek) and **Full-Window Mode** are listed below.

---

## 1. Preview Overlay Mode

### Windows File Explorer (`--background` Daemon [Beta])
| Input | Action |
| :--- | :--- |
| `Space` / `Ctrl+Space` | Open frameless **Explorer Peek** on the selected file, switch to a newly selected file, or dismiss if the same file is open (automatically ignored while typing in search/address/rename inputs) |

### Standalone Quick Preview / Frameless Explorer Peek Window
| Key / Shortcut | Scope | Action |
| :--- | :--- | :--- |
| `Esc` / `Ctrl+Space` | All | Exit fullscreen (if active) or close Quick Preview / Peek window |
| `Enter` / `O` | All | **Open in Lens Pro** (launches full window and resumes video/audio position) |
| `Left Arrow` / `Right Arrow` | All | Previous / Next media file in the current folder |
| `F11` | All | Toggle Fullscreen |
| `Space` | Video & Audio | Play / Pause playback |
| `M` | Video & Audio | Mute / Unmute audio |
| `Up Arrow` / `Down Arrow` | Video & Audio | Increase / Decrease volume (`±5%`, range `0%–130%`) |
| `.` / `,` | Video | Step forward / backward 1 frame |
| `[` / `]` | Video & Audio | Playback speed `-0.25x` / `+0.25x` (`0.25x–4.0x`) |
| `Backspace` | Video & Audio | Reset playback speed to `1.0x` |
| `Z` / `X` | Video | Subtitle sync delay `-100 ms` / `+100 ms` |
| `L` | Video & Audio | Cycle A–B Loop (`Set Point A` → `Set Point B` → `Off`) |
| `R` | Images | Rotate 90° clockwise |

### In-App Spacebar Peek Modal (Opened from Library Grid)
| Key / Shortcut | Scope | Action |
| :--- | :--- | :--- |
| `Space` / `Esc` | All | Close Peek modal |
| `Enter` | All | Promote to Full-Window Viewer |
| `Left Arrow` / `Right Arrow` | All | Previous / Next item in current filtered grid |
| `M` | Video & Audio | Mute / Unmute audio |

### Preview Overlay Mouse Controls
| Mouse Action | Scope | Control |
| :--- | :--- | :--- |
| **Scroll Wheel** | Video & Audio | Adjust volume (`±5%`) with live OSD feedback |
| **Scroll Wheel** | Photos / RAW / SVG / HDR | Zoom in / out (`5%–2400%`) |
| **Left-Click + Drag** | Photos / RAW / SVG / HDR | Pan zoomed image |
| **Double-Click** | Photos / RAW / SVG / HDR | Toggle between `1:1` (`100%`) and `Fit` |
| **Double-Click** | Video & Audio | Toggle Fullscreen |
| **Drag Top Header Bar** | Frameless Explorer Peek | Move Peek window across screens |

---

## 2. Full-Window Mode

### Library Grid & Inspector
| Key / Shortcut | Action |
| :--- | :--- |
| `Ctrl+F` | Focus search bar (closes Viewer or Peek overlay if open) |
| `Space` | Open In-App Peek Modal on selected item |
| `Enter` | Open selected item in Full-Window Viewer |
| `I` | Toggle Details Inspector panel |
| `S` | Toggle Favorite on selected item |
| `0`–`5` | Set `0`–`5` star rating on selected item |
| `Delete` | Move selected item to Windows Recycle Bin (with confirmation) |
| `F5` | Force fresh folder rescan |

### Full-Window Viewer (Photos, RAW, Vector, HDR & Animated)
| Key / Shortcut | Action |
| :--- | :--- |
| `Esc` | Exit fullscreen or close Viewer back to Library Grid |
| `F11` | Toggle Fullscreen |
| `Left Arrow` / `Right Arrow` | Previous / Next item |
| `Space` | Advance to Next item (when viewing static or animated images) |
| `R` | Rotate 90° clockwise |
| `0` | Zoom to Fit window |
| `1` | Zoom to `100%` (`1:1` actual pixels) |
| `S` | Toggle Favorite |
| `F5` | Start / Stop Slideshow |

### Full-Window Video & Audio Player Controls
| Key / Shortcut | Scope | Action |
| :--- | :--- | :--- |
| `Space` | Video & Audio | Play / Pause playback |
| `J` / `K` | Video & Audio | Seek `-5s` / `+5s` |
| `Shift+Left` / `Shift+Right` | Video & Audio | Seek `-5s` / `+5s` |
| `.` / `,` | Video | Step forward / backward 1 frame |
| `[` / `]` | Video & Audio | Decrease / Increase playback speed (`0.25x–4.0x` in `0.25x` steps) |
| `Backspace` | Video & Audio | Reset playback speed to `1.0x` |
| `Z` / `X` | Video | Subtitle sync delay `-100 ms` / `+100 ms` |
| `Ctrl+Z` / `Ctrl+X` | Video & Audio | Audio sync delay `-100 ms` / `+100 ms` |
| `L` | Video & Audio | Cycle A–B Loop (`Point A` → `Point B` → `Off`) |
| `M` | Video & Audio | Mute / Unmute |
| `+` / `-` | Video | Video Zoom In / Out (`±0.25` log zoom) |
| `0` | Video & Audio | Reset video zoom, pan, and speed |

### Full-Window Mouse & Drag-and-Drop Controls
| Mouse / Pointer Action | Scope | Behavior |
| :--- | :--- | :--- |
| **Hover >250 ms + Move Horizontally** | Grid Video & Audio Cards | Live video keyframe hover-scrubbing / waveform preview bar |
| **Double-Click Card** | Library Grid | Open item in Full-Window Viewer |
| **Right-Click Card** | Library Grid | Context menu (Open, Peek, Favorite, Rating, Album, Copy, Wallpaper, Rename, Recycle) |
| **Scroll Wheel** | Viewer Image Canvas | Smooth cursor-centered zoom (`10%–1600%`, pixel grid at `>=400%`) |
| **Scroll Wheel** | 2-Up Compare Canvas | Synchronized zoom across both comparison images |
| **Scroll Wheel** | Bottom Filmstrip | Scroll thumbnails horizontally |
| **Scroll Wheel** | Video & Audio Stage | Adjust volume (`±5%`) |
| **`Ctrl` + Scroll Wheel** | Video Stage | Zoom video in / out |
| **Left-Click + Drag** | Zoomed Image / Video / 2-Up Compare | Pan viewport |
| **Double-Click** | Image Canvas | Toggle `1:1` (`100%`) vs `Fit` |
| **Double-Click** | Video & Audio Stage | Toggle Fullscreen |
| **Drag-and-Drop File onto Window** | Video Stage / Library | Load external `.srt`/`.ass`/`.ssa`/`.vtt`/`.sub` subtitle into active video, or open dropped folder/file |
