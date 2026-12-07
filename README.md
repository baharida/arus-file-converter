<p align="center">
  <img src="assets/banner.png" alt="Arus! File Converter" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/baharida/arus-file-converter/releases/latest"><img src="https://img.shields.io/github/v/release/baharida/arus-file-converter?style=flat-square&color=0284C7&label=Latest%20Release" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1D4ED8?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Offline-059669?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Tools-26%20Built--in-0EA5E9?style=flat-square" alt="26 Built-in Offline Tools" />
  <img src="https://img.shields.io/badge/License-Proprietary%20Freeware-334155?style=flat-square" alt="Proprietary Freeware" />
  <a href="https://github.com/baharida/arus-file-converter/releases/latest"><img src="https://img.shields.io/github/downloads/baharida/arus-file-converter/total?style=flat-square&color=2563EB&label=Downloads" alt="Total Downloads" /></a>
</p>

<p align="center">
  <strong>Arus! File Converter</strong> is a fast, clean, 100% offline file conversion and compression suite for Windows (64-bit) powered by a lightweight <strong>Rust (Tauri v2)</strong> desktop shell and a self-contained local processing engine with <strong>bundled FFmpeg</strong> — covering <strong>PDF, Microsoft Office, OCR, Images, Audio, and Video</strong> with zero cloud uploads and zero subscriptions.
</p>

<p align="center">
  <a href="https://github.com/baharida/arus-file-converter/releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Windows%20(x64)-0284C7?style=for-the-badge" height="38" alt="Download Arus! File Converter for Windows (64-bit)" /></a>&nbsp;&nbsp;<a href="https://github.com/baharida/arus-download-manager"><img src="https://img.shields.io/badge/Also%20Try%20Arus!%20Download%20Manager-13795B?style=for-the-badge" height="38" alt="Arus! Download Manager" /></a>
</p>

> **Closed-Source Notice:** This repository hosts official documentation, release binaries (via **GitHub Releases**), changelogs, and issue tracking for **Arus! File Converter**. Source code is proprietary and is not published in this repository.

---

## Key Capabilities (26 Built-In Offline Tools)

### 1. PDF Organization, Editing & Security (11 Tools)

| Tool | Description |
|---|---|
| **Merge & Split PDF** | Combine multiple PDFs with drag-and-drop ordering, or split by custom page ranges, fixed intervals, or individual pages. |
| **Organize Pages** | Visual page reordering, 90°/180°/270° rotation, and selective page deletion. |
| **Compress PDF** | Shrink PDF size locally with **Lossless**, **Balanced**, and **Extreme** presets plus live before/after savings metrics. |
| **Watermark, Page Numbers & Visual Sign** | Stamp custom text watermarks (opacity/angle/color), flexible page numbering, or handwritten/PNG signatures onto exact coordinates. |
| **Crop & Metadata Cleaner** | Trim page margins cleanly and strip hidden author/producer metadata for privacy. |
| **Protect, Unlock & Repair PDF** | Encrypt sensitive PDFs with strong **AES-256** passwords, remove passwords from authorized files, or recover structurally damaged PDFs. |

### 2. Office, Web & Offline OCR Conversions (9 Tools)

| Tool | Description |
|---|---|
| **Images ↔ PDF** | Convert `JPG`, `PNG`, `WebP`, `BMP`, and `TIFF` into crisp multi-page PDFs (A4/Letter/Fit), or export PDF pages to high-DPI images. |
| **Word / Excel / PowerPoint → PDF** | Accurate local conversion of `.docx`, `.xlsx`, and `.pptx` using your local Microsoft Office or LibreOffice engine — completely offline. |
| **PDF → Word, Excel, PowerPoint & Text** | Extract editable `.docx`, structured `.xlsx` tables, slide decks (`.pptx`), or clean `.txt` directly from PDFs. |
| **HTML & Markdown → PDF** | Render `.html` and `.md` documents into clean, print-ready PDFs via local headless Chromium/Edge rendering. |
| **OCR Searchable PDF** | Turn scanned PDFs into selectable, searchable documents using **Windows Built-in WinRT OCR** or local Tesseract OCR. |

### 3. Photo, Audio & Video Multimedia Suite (6 Tools — All-in-One Bundled FFmpeg)

| Tool | Description |
|---|---|
| **Convert Image Format** | Batch convert between `PNG`, `JPG`, `WebP`, `BMP`, `TIFF`, `ICO`, `GIF`, `HEIC`, and `AVIF` with EXIF auto-orientation and clean background flattening. |
| **Compress Photo + Target KB** | Reduce photo sizes with quality sliders, max-width scaling, or **Exact Target KB** binary search (e.g., `< 200 KB` for portals, e-KYC, or CPNS/ASN uploads). |
| **Convert Audio Format** | Batch transcode `MP3`, `WAV`, `FLAC`, `AAC/M4A`, `OGG`, and `Opus` with selectable bitrates (`64k`–`320k`) and sample rates. |
| **Extract Audio from Video** | Rip crisp `MP3`, `WAV`, `FLAC`, or `M4A` audio tracks directly from `MP4`, `MKV`, `MOV`, `WebM`, or `AVI` videos. |
| **Convert Video, Lossless Remux & GIF** | Transcode between `MP4 (H.264/H.265)`, `MKV`, `MOV`, `WebM`, `AVI`, perform instant **Lossless Remux** without re-encoding, or create smooth palette-optimized **Animated GIFs**. |
| **Compress Video + Target MB** | Shrink heavy videos with smart CRF presets (**WhatsApp**, **Social Media**, **Compact**, **Balanced**) or **2-Pass Exact Target MB** (`8 MB`, `16 MB`, `25 MB`, `50 MB`, or custom). |

---

## Desktop Experience Highlights

- **1-Click Windows Explorer Context Menu:** Toggle **"Buka di Arus! File Converter"** directly from Settings for 26 supported extensions (per-user `HKCU` registry — no Administrator rights required).
- **Universal Dropzone:** Drop any PDF, Office file, photo, audio, or video onto the home screen and Arus! immediately recommends the most relevant tools.
- **Native Rust Performance & Themes:** Crisp **Light** and **Dark** themes, real-time progress streaming, cancellable background jobs, and a persistent **Job History** with 1-click folder reveal.

---

## Installation

1. Visit the **[Latest Release](https://github.com/baharida/arus-file-converter/releases/latest)** page.
2. Choose your preferred **Full Offline Installer** (everything including FFmpeg is bundled inside):
   - **`Arus! File Converter_2.0.0_x64-setup.exe` (Recommended — NSIS Installer, ~71 MB):** Fastest, smallest download, installs cleanly per-user without requiring Administrator privileges.
   - **`Arus! File Converter_2.0.0_x64_en-US.msi` (MSI Enterprise Package, ~95 MB):** Standard Windows Installer package for IT / Group Policy / silent deployment.
3. Run the installer and launch **Arus! File Converter**.

> **Windows SmartScreen Note:** If Windows displays *"Windows protected your PC"* when opening the installer, click **More info** → **Run anyway**. This notice appears for independently published freeware without a paid Extended Validation (EV) code-signing certificate. Every release includes **`SHA256SUMS.txt`** so you can verify file integrity before installing.

### System Requirements
- **OS:** Windows 10 (1809+) or Windows 11 (64-bit / x64)
- **WebView2 Runtime:** Built into Windows 11 (and auto-handled by installer on Windows 10)
- **Optional:** Microsoft Office or LibreOffice for native Office-to-PDF conversion; Windows OCR Language Pack for offline scanned PDF OCR.

---

## Architecture & Privacy

- **100% Local Loopback Processing:** The Rust desktop shell spawns an isolated local processing engine on `127.0.0.1` protected by a per-session cryptographically random token.
- **Zero Internet Required:** Works completely air-gapped — no cloud queues, no file size paywalls, no watermarks, and no telemetry.
- **Automatic Cleanup:** All temporary working directories are wiped automatically when tasks finish or when the app closes.

---

## Support the Project

**Arus! File Converter** is independently built and completely **free — no ads, no file limits, and no tracking**. If Arus! saves you time in your daily workflow, your support helps keep development and updates going strong:

<p align="center">
  <a href="https://ko-fi.com/baharida"><img src="https://img.shields.io/badge/Ko--fi-Support%20on%20Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" height="36" alt="Support on Ko-fi" /></a>&nbsp;&nbsp;<a href="https://saweria.co/baharida"><img src="https://img.shields.io/badge/Saweria-QRIS%20(Indonesia)-D97706?style=for-the-badge" height="36" alt="Support via Saweria (Indonesia QRIS)" /></a>
</p>
