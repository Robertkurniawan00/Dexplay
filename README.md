# Dexplay 3.0

A high-performance native Windows desktop audio player, dynamic island widget, and DJ mashup studio built with C# (.NET Framework / Win32 / GDI+) and Windows Media Foundation — featuring the **Dexplay Signature Cyan × Sunset Amber** identity.

---

## What's New in 3.0
- **New Embedded Brand Logo**: Multi-resolution `dexplay.ico` (16–256 px), crisp 512×512 `dexplay_logo.png`, and embedded `dexplay_badge.png` rendered directly inside the Dynamic Island, Vinyl Disc label, Studio header, window icon, and system tray.
- **Redesigned Dynamic Island (540 × 58 px) & Studio Deck (680 × 610 px)**: Two-line title/artist display, compact Prev/Play/Next cluster, reactive dual-tone mini equalizer, radial cyan × amber ambient glass aura, and glowing progress hairline with leading dot.
- **5-Mode Physics Visualizer**: Added **Aurora Ribbon** mode inspired by the new logo, plus smooth attack/release physics and peak-hold floating caps.
- **Branded Vinyl Disc with Tonearm**: Embedded Dexplay logo center label and smooth animated tonearm that parks when paused and engages on playback.
- **Official Audio Search 2.0**: Quick genre/mood suggestion chips (`Lofi Beats`, `Anime OST`, `Acoustic`, `J-Pop`, `EDM Mix`, `Jazz Chill`) and per-row **`+ QUEUE`** button that adds tracks without interrupting playback.
- **Enhanced Synced Lyrics**: Timing offset controls (`-0.5s` / `0.0s` / `+0.5s`), font size scaling (`A-` / `A+`), `FOLLOW`/`MANUAL` auto-scroll toggle, and live prev/current/next preview on the Deck.
- **Queue Manager 2.0**: Automatic duplicate prevention & deduplication, total duration readout, queue count badge on the nav bar, **Shuffle**, per-row Move Up / Move Down / Remove (`×`), and multi-file local audio import.
- **Live EQ Frequency Curve & Visual Theme Studio**: Real-time spline frequency response curve above the 5-band Graphic EQ, clickable visual theme gallery swatches (7 themes including **Dexplay Signature**), 4 glass clarity levels (84% / 92% / 97% / 100%), **Sleep Timer** (`OFF` / `15m` / `30m` / `60m`), tempo preset chips (`0.75x`, `1x`, `1.25x`, `1.5x`), and saved window position.
- **Bug Fixes & Persistence**: Fixed `EqBands`, `TempoSpeed`, `RepeatMode` (Off/All/One), `IsShuffling`, `FavoriteIds`, lyric sync settings, and window coordinates persistence; fixed Repeat vector icon arrowheads; unified UI status strings to English.

---

## Overview

Dexplay is a lightweight desktop audio workstation and player engineered as a standalone Windows process with zero dependencies on web runtimes, Chromium, Electron, or background servers. It combines a minimalist, top-anchored dynamic island notch with an expanded studio deck featuring visualizers, synchronized lyrics, queue controls, and an integrated dual-deck Pro Mashup Studio.

### Core Highlights
- **Zero Web Runtime Overhead**: Built using pure Win32 APIs, GDI+ vector rendering, and Windows Media Foundation (`MediaPlayer` + `IMFSourceReader`). Typical working set memory remains under 35–45 MB.
- **Crystal Clear Glassmorphic Design**: Custom vector-drawn translucent surfaces, multi-stop linear gradients, specular highlights, and adjustable glass clarity.
- **Windows 10/11 Smart App Control (SAC) & High-DPI Ready**: Standardized application manifest (`app.manifest`) with `PerMonitorV2` DPI awareness and Windows 10/11 execution compatibility.
- **Native Audio Interop**: Direct P/Invoke integration with C99 (`title_cleaner.dll`) and C++20 audio inspection (`audio_probe.exe`).
- **Safe MP4/M4A Container Repair**: Walks MP4 box headers to neutralize `edts` atoms in-place (`edts` → `free`) without shifting chunk offsets, validates `stco`/`co64` tables against `mdat` bounds, and auto-repairs legacy shift-corrupted cached streams before playback.
- **Resilient Audio Engine & Recovery**: Verifies `HasAudio`, detects premature EOF decode stalls, propagates real `MediaFailed` diagnostics to `widget_error.log`, auto-recovers corrupted caches, and detects `node` availability for `yt-dlp` extraction.

---

## Features

### 1. Interface Modes
- **Compact Dynamic Island Notch (460 × 46 px)**:
  - Top-anchored or freely draggable floating island widget.
  - Vector glass controls: Play/Pause, Search, Deck Toggle, Window Pin, and Close.
  - Real-time animated mini spectrum equalizer bars.
- **Expanded Command Deck (550 × 480 px)**:
  - **DECK**: Visualizer selection (Spectrum Analyzer, Stereo Mirror, Oscilloscope, Dot Matrix), rotating vinyl album art, smooth scrub bar with drag preview, repeat modes, and volume slider.
  - **SEARCH**: YouTube Music query engine filtered for official studio releases (`- Topic` and verified artist channels).
  - **LYRICS**: Real-time synchronized lyrics via LRCLIB with automatic smooth scrolling and click-to-seek playback.
  - **QUEUE**: Drag-free track management with instant track remove (`×`), batch queue clear (`CLEAR`), keyboard deletion, and right-click context menu.
  - **EQ**: 5-band graphic equalizer (60Hz, 250Hz, 1kHz, 4kHz, 12kHz), acoustic bass boost, playback speed control (0.5x – 1.5x), theme selector, and glass clarity slider.
  - **MASHUP**: Professional dual-deck DJ mashup studio with audio decoding, autocorrelation BPM detection, interactive waveform scrubbing, dynamic vocal ducking, and studio WAV export.

---

### 2. Pro Mashup Studio Engine

Dexplay includes an in-app dual-deck mashup workstation designed for real-time live mixing and offline studio rendering:

- **Hardware-Accelerated Decoding**: Utilizes `mfreadwrite.dll` (`IMFSourceReader`) to decode formats (MP3, M4A, AAC, WAV) into uncompressed 16-bit 44.1 kHz stereo PCM buffers.
- **Dual-Deck Architecture**:
  - **Deck A (Instrumental / Base Track)**: Independent gain, mute, cue point detection, and transport controls.
  - **Deck B (Acapella / Vocal Track)**: Independent gain, mute, cue point detection, and transport controls.
- **Waveform Analysis & Visualization**: Generates 140-bin interactive peak waveforms with real-time playhead scrubbing and cue markers (Intro, Drop, Outro).
- **Autocorrelation BPM Detection**: Estimates track tempos (BPM) and provides a 1-click **SYNC TO DECK A** tempo-matching mechanism.
- **Professional Crossfader**: Supports 4 mixing curves:
  - *Linear* (Gradual linear transition)
  - *Equal-Power* (Constant acoustic loudness across center mix)
  - *S-Curve* (Smooth exponential transition)
  - *DJ Hard Cut* (Instant trigger cut for live drops)
- **Dynamic Sidechain Ducking**: Automatically attenuates Deck A volume when Deck B audio energy exceeds threshold to keep vocals clear and punchy.
- **Studio Mixdown WAV Export**: Renders the complete multi-track crossfaded arrangement to a 16-bit 44.1 kHz stereo PCM `.wav` file with a non-linear `tanh` soft-clip limiter to eliminate digital clipping.

---

### 3. Glassmorphism & UI Themes

Dexplay features a fully procedural GDI+ design system with customizable glass clarity (86% – 100% opacity) and 6 built-in themes:

| Theme | Description | Accent Color |
| --- | --- | --- |
| **Crystal Clear** *(Default)* | Frosted ice glass with cyan neon highlights | `#00E5FF` |
| **Cyber Neon** | High-contrast synthwave aesthetic | `#00FFA3` |
| **Royal Violet** | Deep ultraviolet glass with magenta accents | `#BD00FF` |
| **Emerald Forest** | Refined dark jade and mint glow | `#00E676` |
| **Rose Gold** | Warm champagne and rose titanium | `#FF4081` |
| **Midnight Dark** | Pure OLED minimalist carbon finish | `#64B5F6` |

---

## Keyboard Shortcuts

### Global Hotkeys
| Shortcut | Action |
| --- | --- |
| `Ctrl + Alt + Space` | Play / Pause |
| `Ctrl + Alt + Right` | Next Track |
| `Ctrl + Alt + Left` | Previous Track |
| `Ctrl + Alt + Up` / `Down` | Volume Up / Down |
| `Ctrl + Alt + E` | Open Equalizer & Settings |
| `Ctrl + Alt + T` | Cycle Color Themes |
| `Ctrl + Alt + B` | Toggle Acoustic Bass Boost |

### In-App Shortcuts (when search is not focused)
| Shortcut | Action |
| --- | --- |
| `Space` | Play / Pause |
| `Left` / `Right` | Seek −5s / +5s |
| `Up` / `Down` | Volume +5% / −5% |
| `M` | Mute / Unmute |
| `S` | Toggle Shuffle |
| `R` | Cycle Repeat (Off / All / One) |
| `Ctrl + F` | Open Search |
| `Ctrl + 1` … `Ctrl + 6` | Jump to Deck / Search / Lyrics / Queue / Mashup / Studio |

### Queue Shortcuts
| Shortcut | Action |
| --- | --- |
| `Delete` / `Backspace` | Remove selected item from queue |
| `Right Click` on item | Open Context Menu (Play Now, Remove, Clear Queue) |

---

## Project Structure

```
MUSIC WIDGET/
├── assets/
│   ├── app.manifest           # Windows 10/11 compatibility & PerMonitorV2 DPI manifest
│   ├── dexplay.ico            # High-resolution application icon
│   └── dexplay_logo.png       # Vector-aligned project logo
├── native/
│   ├── audio_probe.cpp        # C++20 audio metadata & container inspector
│   ├── audio_probe.exe        # Compiled inspection utility
│   ├── title_cleaner.c        # C99 track title & artist string sanitizer
│   └── title_cleaner.dll      # Native interop DLL
├── scripts/
│   ├── build_pure_widget.ps1  # Automated build script with manifest & signing support
│   └── Launch_Widget.ps1      # Launcher with Smart App Control (SAC) diagnostics
├── src/
│   └── Dexplay.cs             # Core application source (.NET / Win32 / GDI+)
├── Dexplay.exe                # Precompiled standalone binary
├── settings.json              # Local persistent user preferences
└── README.md                  # Documentation
```

---

## Getting Started

### Prerequisites
- Windows 10 (version 1803+) or Windows 11.
- Built-in Microsoft .NET Framework 4.7.2+ (included by default on Windows 10 and 11).

### Running Dexplay
Run the standalone executable directly:
```cmd
Dexplay.exe
```
Or launch via the diagnostic PowerShell runner:
```powershell
powershell -ExecutionPolicy Bypass -File scripts\Launch_Widget.ps1
```

### Building from Source
To compile `src\Dexplay.cs` with the embedded `app.manifest` and icon:
```powershell
powershell -ExecutionPolicy Bypass -File scripts\build_pure_widget.ps1
```

*(Optional)* Sign with an Authenticode certificate for enterprise or strict Smart App Control environments:
```powershell
powershell -ExecutionPolicy Bypass -File scripts\build_pure_widget.ps1 -CertThumbprint "<THUMBPRINT>"
# or
powershell -ExecutionPolicy Bypass -File scripts\build_pure_widget.ps1 -PfxPath "cert.pfx" -PfxPassword "pass"
```

---

## License
Dexplay is distributed for personal and developer desktop audio usage. Built with native Windows engineering standards.
