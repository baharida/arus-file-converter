# Changelog

All notable releases of **Arus! File Converter** are documented in this file.

## [2.1.0] - 2026-12-07

### Added — Pro Native Windows 11 Workbench & Productivity Suite
- **Complete Native Desktop UI Overhaul:** Custom theme-synced Windows 11 titlebar, classic desktop Menu Bar (`File`, `Tools`, `View`, `Help`), quick Action Toolbar, collapsible framed Category Tree with pinned favorites (`★`), dual **Compact Grid** & **Detailed Table** views, bottom **Latest Result Inspector**, and a live bottom telemetry **Status Bar**.
- **Bilingual Localization (`ID` / `EN`):** 1-click switch between Indonesian and English across the entire workbench, toolbar, categories, tool descriptions, modals, and Settings.
- **Default Output Folder & Auto-Naming Policy:** Global Settings option to save files alongside originals or into a dedicated custom folder, with optional custom filename suffix and `_YYYYMMDD-HHMM` anti-overwrite timestamps across all 26 tools.
- **Non-Blocking Job Queue Drawer & Windows Taskbar Progress:** Minimize running conversions to the background queue drawer while keeping full access to the app, with live progress reflected on the Status Bar and Windows Taskbar icon.
- **1-Click Quick Presets:** Instant workflow recipes (*WhatsApp Video ≤ 15 MB*, *Portal / ID Photo ≤ 200 KB*, *Email-Ready PDF*, *Podcast Audio MP3 128k*, *Fast WebP 82%*) accessible from the Dashboard and Command Palette.
- **Interactive Before/After Photo Compression Slider & Rich Media Inspector:** Drag-to-compare live original vs compressed preview with exact real byte savings before exporting, plus detailed technical media badges (resolution, FPS, video/audio codecs, bitrate, color mode, megapixels).
- **Instant Copy Output File to Clipboard:** Copy finished files directly to the Windows Clipboard for immediate `Ctrl+V` pasting into WhatsApp Desktop, Telegram, Discord, or File Explorer.
- **Keyboard Productivity & Opt-In Update Check:** Command Palette (`Ctrl+K`), Quick File Picker (`Ctrl+O`), Job History (`Ctrl+H`), Feature Guide (`F1`), and strictly manual opt-in GitHub Release update checking in Settings.

### Fixed
- **Window Auto-Centering on Launch:** Window now launches dead-center on the primary display with zero top-left jump and zero light-to-dark startup theme flash.
- **Branded Installer Icon & Wizard Graphics:** Embedded the native Arus! File Converter icon directly into NSIS `.exe` installer/uninstaller binaries along with custom NSIS & WiX wizard sidebar and header artwork.

---

## [2.0.0] - 2026-12-07

### Added — Multimedia Conversion & Compression Suite (All-in-One Offline)
- **Bundled FFmpeg 9.1 Engine:** Self-contained audio and video processing with zero external downloads required.
- **Convert Image Format, Compress Photo (Target KB), Convert/Extract Audio, Convert Video/Remux/GIF, and Compress Video (Target MB).**
- **Expanded Windows Explorer Context Menu:** 1-click right-click shortcut for 26 file extensions (per-user HKCU).
- **Brand Identity & Asset Pack:** Native squircle app icon, multi-size Windows `.ico`, Light/Dark horizontal logos, and GitHub showcase artwork.

---

## [1.0.0] - 2026-12-06

### Added — Core Document, Office & OCR Foundation (20 Offline Tools)
- Native Tauri v2 (Rust) shell, PDF Organize/Optimize/Edit/Security tools, Office ↔ PDF bridge, HTML/Markdown → PDF, and offline WinRT/Tesseract OCR.
