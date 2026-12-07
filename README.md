<p align="center">
  <img src="assets/banner.png" alt="Arus! File Converter" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/baharida/arus-file-converter/releases/latest"><img src="https://img.shields.io/github/v/release/baharida/arus-file-converter?style=flat-square&color=0284C7&label=Latest%20Release" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1D4ED8?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Offline-059669?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Tools-36%20Built--in-0EA5E9?style=flat-square" alt="36 Built-in Offline Tools" />
  <img src="https://img.shields.io/badge/Language-EN%20%2F%20ID-334155?style=flat-square" alt="Bilingual English and Indonesian" />
  <a href="https://github.com/baharida/arus-file-converter/releases/latest"><img src="https://img.shields.io/github/downloads/baharida/arus-file-converter/total?style=flat-square&color=2563EB&label=Downloads" alt="Total Downloads" /></a>
</p>

<p align="center">
  <strong>Arus! File Converter</strong> is a fast, clean, 100% offline file conversion, compression, and utility workbench for Windows (64-bit) powered by a lightweight <strong>Rust (Tauri v2)</strong> native desktop shell and a self-contained local processing engine with <strong>bundled FFmpeg</strong> — covering <strong>PDF, Microsoft Office, OCR, iPhone HEIC/Photos, Audio, Video, Subtitles, Data/Excel, SVG, AES-256 Archives, Privacy/Hash Audit, and QR Codes</strong> with zero cloud uploads and zero subscriptions.
</p>

<p align="center">
  <a href="https://github.com/baharida/arus-file-converter/releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Windows%20(x64)-0284C7?style=for-the-badge" height="38" alt="Download Arus! File Converter for Windows (64-bit)" /></a>&nbsp;&nbsp;<a href="https://github.com/baharida/arus-download-manager"><img src="https://img.shields.io/badge/Also%20Try%20Arus!%20Download%20Manager-13795B?style=for-the-badge" height="38" alt="Arus! Download Manager" /></a>
</p>

> **Closed-Source Notice:** This repository hosts official documentation, release binaries (via **GitHub Releases**), changelogs, and issue tracking for **Arus! File Converter**. Source code is proprietary and is not published in this repository.

---

## Interface Preview

Built with a crisp native Windows 11 desktop workbench featuring seamless **Light** and **Dark** themes, switchable **Grid** and **Table** views, built-in **English** and **Indonesian** localization, a keyboard **Command Palette (`Ctrl+K`)**, a quick-reference **Feature Guide (`F1`)**, and a non-blocking **Background Job Queue** with Windows Taskbar progress.

### Light Mode (Compact Grid View)
<p align="center">
  <img src="assets/preview-light.png" alt="Arus! File Converter v2.2 - Light Mode" width="100%" />
</p>

### Dark Mode (Detailed Table View)
<p align="center">
  <img src="assets/preview-dark.png" alt="Arus! File Converter v2.2 - Dark Mode" width="100%" />
</p>

---

## Key Capabilities (36 Built-In Offline Tools)

### 1. Photo, Audio, Video & Subtitle Multimedia Suite (8 Tools — Bundled FFmpeg)

| Tool | Description |
|---|---|
| **Convert Images (inc. iPhone HEIC)** | Batch convert `PNG`, `JPG`, `WebP`, **native iPhone `HEIC/HEIF`**, `AVIF`, `BMP`, `TIFF`, `ICO`, and `GIF` with EXIF auto-orientation, smart resizing, and alpha flattening. |
| **Compress Photos + Live Before/After Slider** | Shrink photos with presets or **Exact Target KB** search (e.g., `≤ 200 KB` for portals/e-KYC), complete with an **interactive Before/After slider** and technical specs. |
| **Photo Watermark & Aspect Ratio Studio** | Batch stamp text or PNG logo watermarks and automatically frame/crop/blur-pad photos to `1:1`, `4:5`, `9:16`, or `16:9` for marketplaces and social media. |
| **Convert & Extract Audio** | Batch transcode `MP3`, `WAV`, `FLAC`, `AAC/M4A`, `OGG`, and `Opus` (`64k`–`320k`) with optional loudness normalization, or extract crisp audio tracks from any video. |
| **Convert Video, Lossless Remux & GIF** | Transcode `MP4 (H.264/H.265)`, `MKV`, `MOV`, `WebM`, `AVI`, perform instant **Lossless Remux (`-c copy`)**, trim clips, or render palette-optimized **Animated GIFs**. |
| **Compress Video + Target MB** | Shrink heavy videos with smart CRF presets (**WhatsApp**, **Social Media**, **Compact**) or **2-Pass Exact Target MB** (`8 MB`, `15 MB`, `25 MB`, `50 MB`, or custom). |
| **Video Merge, Audio Dub & Audio Trim** | Merge multiple videos losslessly (or auto-normalize), replace/mix/mute video audio tracks, and trim or denoise/normalize voice recordings. |
| **Subtitle Studio (Hardsub / Softsub)** | Burn Hardsubs or mux lossless Softsubs into video, extract embedded subtitles from MKV/MP4, and convert or time-shift `SRT ↔ VTT ↔ TXT`. |

### 2. PDF Organization, Editing, Redaction & Security (13 Tools)

| Tool | Description |
|---|---|
| **Merge & Split PDF** | Combine multiple PDFs with drag-and-drop ordering, or split by custom page ranges, fixed intervals, or individual pages. |
| **Organize & Rotate Pages** | Visual page reordering, 90°/180°/270° rotation, duplication, and selective page deletion. |
| **Compress & Repair PDF** | Shrink single or batch PDFs locally (**Lossless**, **Balanced**, **Extreme**) with before/after savings metrics, or recover structurally corrupted PDFs. |
| **Watermark, Page Numbers & Visual Sign** | Stamp custom text/logo watermarks, flexible page numbering, or handwritten/PNG signatures onto exact page coordinates. |
| **PDF Redact / Permanent Censor** | Draw visual censor boxes or auto-redact keywords — burns affected pages to raster so underlying confidential text is permanently destroyed and cannot be copied. |
| **Crop, Metadata, Protect & Unlock PDF** | Trim page margins, strip document metadata, encrypt with **AES-256** passwords & permissions, or unlock authorized PDFs. |

### 3. Document, Office, Scanner & Offline OCR Conversions (10 Tools)

| Tool | Description |
|---|---|
| **Images → PDF + Document Scanner** | Pack `JPG`, `PNG`, `WebP`, and **iPhone `HEIC`** photos into A4/Letter PDFs with built-in **Clean Scan** & **Black-and-White** document filters. |
| **PDF → Images & Extract Embedded Images** | Render PDF pages to high-DPI PNG/JPG (up to 300 DPI) **or** extract original embedded raster photos directly from PDF at native lossless quality. |
| **Word / Excel / PowerPoint → PDF** | Accurate local batch conversion of `.docx`, `.xlsx`, and `.pptx` via Microsoft Office or LibreOffice bridge — completely offline. |
| **PDF → Word, Excel, PowerPoint & Text** | Extract editable `.docx`, structured `.xlsx` tables, slide decks (`.pptx`), or clean `.txt` with instant clipboard preview. |
| **HTML / Markdown → PDF & Offline OCR** | Render `.html`/`.md` into print-ready PDFs via local headless Edge/Chromium, and turn scanned PDFs into searchable text via **Windows WinRT OCR** or Tesseract. |

### 4. Pro Offline Utilities & Data Studio (5 Tools — New in v2.2)

| Tool | Description |
|---|---|
| **Power Batch File Rename** | Bulk rename any files with prefix/suffix, find & replace, case/slug formatting, padded numbering, live Before→After collision checks, and safe atomic renaming. |
| **Data & Vector Studio (`CSV/XLSX/JSON/SVG`)** | Convert `CSV ↔ Excel (.xlsx) ↔ JSON`, merge multiple Excel/CSV spreadsheets into 1 sheet or multi-sheet workbooks, and render `SVG → PNG/JPG/WebP/ICO`. |
| **Archive & AES-256 ZIP Tools** | Pack files into standard or **AES-256 password-encrypted `.zip`** archives, and safely extract `.zip` / `.tar.gz` with built-in Zip-Slip protection. |
| **Privacy Cleaner & Checksum Inspector** | Audit hidden EXIF/GPS, PDF XMP, Office author tags, and FFmpeg tags; verify **SHA-256 / MD5** hashes; and strip metadata in batch with 1 click. |
| **Offline QR Code Generator** | Generate URL/Text, Wi-Fi Auto-Connect, or batch QR codes with live preview, custom colors, optional center logo overlay, and `PNG`/`JPG`/`SVG` export. |

---

## Pro Desktop Workflow Highlights

- **1-Click SHA-256 Verified In-App Auto-Updater (New in v2.3):** Update directly inside **Help → Check for Updates (In-App)** or **Settings** — streams official installers from GitHub Releases with live progress & cancel support, strictly verifies `SHA256SUMS.txt`, upgrades silently in place, and relaunches automatically. (Startup auto-check is strictly **OFF** by default.)
- **Non-Blocking Job Queue + Windows Taskbar Progress:** Minimize long encodes to the background queue drawer while live progress animates on the Status Bar and Windows Taskbar icon.
- **1-Click Quick Presets:** Jump straight into popular recipes (*WhatsApp Video ≤ 15 MB*, *Portal / ID Photo ≤ 200 KB*, *Email-Ready PDF*, *Podcast Audio MP3 128k*, *Fast WebP 82%*).
- **Instant Copy File to Clipboard:** Copy any finished output file straight to the Windows Clipboard for instant `Ctrl+V` pasting into WhatsApp Desktop, Telegram, Discord, or Word.
- **Default Output Folder & Auto-Timestamp Policy:** Configure once in Settings to save alongside originals or into a central folder, with optional `_YYYYMMDD-HHMM` anti-overwrite timestamps.
- **1-Click Windows Explorer Context Menu:** Toggle **"Buka di Arus! File Converter"** for **34 supported extensions** in per-user `HKCU` registry — no Administrator rights required.
- **Keyboard-First Productivity:** Command Palette (`Ctrl+K`), Quick File Picker (`Ctrl+O`), Job History (`Ctrl+H`), Feature Guide (`F1`), pinned favorite tools (`★`), and bilingual **English / Indonesian** UI.

---

## Installation

1. Visit the **[Latest Release](https://github.com/baharida/arus-file-converter/releases/latest)** page.
2. Choose your preferred **Full Offline Installer** (everything including FFmpeg & HEIC codec is bundled inside):
   - **`Arus.File.Converter_2.3.0_x64-setup.exe` (Recommended — NSIS Installer, ~78 MB):** Fast, compact per-user installer with custom Arus! branding — requires no Administrator privileges, upgrades older versions seamlessly in place, and supports future **1-click in-app auto-updates**.
   - **`Arus.File.Converter_2.3.0_x64_en-US.msi` (MSI Enterprise Package, ~106 MB):** Standard Windows Installer package for IT / Group Policy / silent deployment.
3. Run the installer and launch **Arus! File Converter**.

> **Windows SmartScreen Note:** If Windows displays *"Windows protected your PC"* when opening the installer, click **More info** → **Run anyway**. This notice appears for independently published freeware without a paid Extended Validation (EV) code-signing certificate. Every release includes **`SHA256SUMS.txt`** so you can verify file integrity before installing.

### System Requirements
- **OS:** Windows 10 (1809+) or Windows 11 (64-bit / x64)
- **WebView2 Runtime:** Built into Windows 11 (and auto-handled by installer on Windows 10)
- **Optional:** Microsoft Office or LibreOffice for native Office-to-PDF conversion; Windows OCR Language Pack for offline scanned PDF OCR.

---

## Architecture & Privacy

- **100% Local Loopback Processing:** The Rust desktop shell spawns an isolated local processing engine on `127.0.0.1` protected by a per-session cryptographically random token.
- **Zero Auto-Telemetry & Zero Cloud Uploads:** Works completely air-gapped — update checks in Settings are strictly opt-in/manual.
- **Automatic Cleanup:** All temporary working directories are wiped automatically when tasks finish or when the app exits.

---

## Support the Project

**Arus! File Converter** is independently built and completely **free — no ads, no file limits, and no tracking**. If Arus! saves you time in your daily workflow, your support helps keep development and updates going strong:

<p align="center">
  <a href="https://ko-fi.com/baharida"><img src="https://img.shields.io/badge/Ko--fi-Support%20on%20Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" height="36" alt="Support on Ko-fi" /></a>&nbsp;&nbsp;<a href="https://saweria.co/baharida"><img src="https://img.shields.io/badge/Saweria-QRIS%20(Indonesia)-D97706?style=for-the-badge" height="36" alt="Support via Saweria (Indonesia QRIS)" /></a>
</p>
