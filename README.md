<p align="center">
  <img src="assets/banner.png" alt="Arus! File Converter" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/baharida/arus-file-converter/releases/latest"><img src="https://img.shields.io/github/v/release/baharida/arus-file-converter?style=flat-square&color=0284C7&label=Latest%20Release" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1D4ED8?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Offline-059669?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Tools-51%20Built--in-0EA5E9?style=flat-square" alt="51 Built-in Offline Tools" />
  <img src="https://img.shields.io/badge/Language-EN%20%2F%20ID-334155?style=flat-square" alt="Bilingual English and Indonesian" />
  <a href="https://github.com/baharida/arus-file-converter/releases/latest"><img src="https://img.shields.io/github/downloads/baharida/arus-file-converter/total?style=flat-square&color=2563EB&label=Downloads" alt="Total Downloads" /></a>
</p>

<p align="center">
  <strong>Arus! File Converter</strong> is a fast, clean, 100% offline file conversion, compression, and automation workbench for Windows (64-bit) powered by a lightweight <strong>Rust (Tauri v2)</strong> native desktop shell and a self-contained local processing engine with <strong>bundled FFmpeg</strong> — covering <strong>PDF Pro (Compare, N-Up/Booklet, Flatten, Redact, OCR), Office Compress/Extract &amp; E-Book EPUB, Image/Screenshot OCR (<code>Ctrl+V</code>), Photo Censor/ID/Collage, Audio Studio Pro &amp; Video/Subtitles, Data/Excel/SVG, Duplicate Finder, AES-256-GCM File Vault &amp; Splitter, Privacy/Hash Audit, QR/QRIS/Barcode, Automatic Watch Folders, and 1-Click Workflow Chaining</strong> with zero cloud uploads and zero subscriptions.
</p>

<p align="center">
  <a href="https://github.com/baharida/arus-file-converter/releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Windows%20(x64)-0284C7?style=for-the-badge" height="38" alt="Download Arus! File Converter for Windows (64-bit)" /></a>&nbsp;&nbsp;<a href="https://github.com/baharida/arus-download-manager"><img src="https://img.shields.io/badge/Also%20Try%20Arus!%20Download%20Manager-13795B?style=for-the-badge" height="38" alt="Arus! Download Manager" /></a>
</p>

> **Closed-Source Notice:** This repository hosts official documentation, release binaries (via **GitHub Releases**), changelogs, and issue tracking for **Arus! File Converter**. Source code is proprietary and is not published in this repository.

---

## Interface Preview

Built with a crisp native Windows 11 desktop workbench featuring seamless **Light** and **Dark** themes, switchable **Grid** and **Table** views, built-in **English** and **Indonesian** localization, **1-Click Workflow Chaining ("Next Step →")**, a keyboard **Command Palette (`Ctrl+K`)**, a quick-reference **Feature Guide (`F1`)**, a non-blocking **Background Job Queue** with Windows Taskbar progress, and **1-Click SHA-256 Verified In-App Updates**.

### Light Mode (Compact Grid View)
<p align="center">
  <img src="assets/preview-light.png" alt="Arus! File Converter v2.5 - Light Mode" width="100%" />
</p>

### Dark Mode (Detailed Table View)
<p align="center">
  <img src="assets/preview-dark.png" alt="Arus! File Converter v2.5 - Dark Mode" width="100%" />
</p>

---

## Key Capabilities (51 Built-In Offline Tools)

### 1. Photo, Print, Video, Audio & Subtitle Multimedia Suite (13 Tools — Bundled FFmpeg)

| Tool | Description |
|---|---|
| **Convert Images (inc. iPhone HEIC)** | Batch convert `PNG`, `JPG`, `WebP`, **native iPhone `HEIC/HEIF`**, `AVIF`, `BMP`, `TIFF`, `ICO`, and `GIF` with EXIF auto-orientation, smart resizing, and alpha flattening. |
| **Compress Photos + Live Before/After Slider** | Shrink photos with presets or **Exact Target KB** search (e.g., `≤ 200 KB` for portals/e-KYC), complete with an **interactive Before/After slider**. |
| **Photo Watermark & Aspect Ratio Studio** | Batch stamp text or PNG logo watermarks and frame/crop/blur-pad photos to `1:1`, `4:5`, `9:16`, or `16:9` for marketplaces and social media. |
| **Photo Censor & Quick Photo Enhance** | Interactively drag **Gaussian Blur**, **Pixelate Mosaic**, or **Black Box** censors over faces, license plates, or IDs with live preview, plus batch Auto-Contrast, Brightness, Contrast, Saturation, Sharpness, and Grayscale tuning. |
| **ID Photo & 4R/A4 Print Sheet Studio** | Precision framing for `2×3`, `3×4`, `4×6`, `3.5×4.5` (Passport), and `5×5` (Visa), smart Red/Blue/White backdrop swap, `≤ 200 KB` portal export, or automatic 300 DPI **4R/A4 print sheets** with cut guides. |
| **Long Screenshot Stitch & Photo Collage** | Stitch multiple screenshots vertically/horizontally into one clean strip, or build `2×2`–`5×5` grid collages with custom spacing, padding, and rounded corners. |
| **Convert & Extract Audio** | Batch transcode `MP3`, `WAV`, `FLAC`, `AAC/M4A`, `OGG`, and `Opus` (`64k`–`320k`) with loudness normalization, or extract crisp audio tracks from any video. |
| **Audio Studio Pro (Merge, Fade & Silence Trim)** | Merge mixed-format audio clips seamlessly, apply ringtone/BGM **Fade-In / Fade-Out**, auto-remove dead silence (`silenceremove`), adjust `0.5×–2.5×` speed, trim, and normalize loudness. |
| **Convert Video, Lossless Remux & GIF** | Transcode `MP4 (H.264/H.265)`, `MKV`, `MOV`, `WebM`, `AVI`, perform instant **Lossless Remux (`-c copy`)**, trim clips, or render palette-optimized **Animated GIFs**. |
| **Compress Video + Target MB** | Shrink heavy videos with smart CRF presets (**WhatsApp**, **Social Media**, **Compact**) or **2-Pass Exact Target MB** (`8 MB`, `15 MB`, `25 MB`, `50 MB`, or custom). |
| **Video Merge, Audio Dub & Audio Trim** | Merge multiple videos losslessly (or auto-normalize), replace/mix/mute video audio tracks, and trim or denoise/normalize voice recordings. |
| **Video Quick Editor & Frame Grabber** | Rotate/flip sideways videos, adjust `0.25×–4×` speed with synchronized audio, multi-clip trim, grab HD frames, or render timestamped **Thumbnail Contact Sheets**. |
| **Subtitle Studio (Hardsub / Softsub)** | Burn Hardsubs or mux lossless Softsubs into video, extract embedded subtitles from MKV/MP4, and convert or time-shift `SRT ↔ VTT ↔ TXT`. |

### 2. PDF Organization, Compare, Print Layout, Redaction & Security (16 Tools)

| Tool | Description |
|---|---|
| **Merge, Split, Organize & Rotate PDF** | Combine PDFs with drag-and-drop ordering, split by ranges/intervals, visually reorder/duplicate/delete pages, or permanently rotate pages. |
| **PDF N-Up Handout, Booklet & Page Resize** | Vector-preserving (`Form XObject`) 2/4/6/9-up handout layouts, duplex saddle-stitch Booklets, and page standardization to **A4, F4/Folio, Letter, Legal, or A3**. |
| **Compare 2 PDFs (Visual & Text Diff)** | Compare two PDF revisions offline with highlighted red pixel diffs, side-by-side preview, line-by-line text diffs, and visual diff PDF report export. |
| **Compress & Repair PDF** | Shrink single or batch PDFs locally (**Lossless**, **Balanced**, **Extreme**) with savings telemetry, or recover structurally damaged PDFs. |
| **Watermark, Page Numbers, Visual Sign & Crop** | Stamp text/logo watermarks, automatic page numbers, handwritten/PNG signatures, or trim page margins & clean metadata. |
| **Redact, Flatten, Protect & Unlock PDF** | Burn permanent black redactions (destroying underlying text), permanently **Flatten** interactive forms/annotations, encrypt with **AES-256**, or unlock authorized PDFs. |

### 3. Document, Office, E-Book, Scanner & Offline OCR Conversions (13 Tools)

| Tool | Description |
|---|---|
| **Images → PDF + Document Scanner** | Pack `JPG`, `PNG`, `WebP`, and **iPhone `HEIC`** photos into A4/Letter PDFs with built-in **Clean Scan** & **Black-and-White** document filters. |
| **Image & Screenshot OCR (`Ctrl+V` → Text / DOCX)** | Paste screenshots directly from clipboard or batch-scan photos offline via **Windows WinRT OCR** / Tesseract, copy text instantly, or export to `.txt` / editable `.docx`. |
| **PDF → Images & Extract Embedded Images** | Render PDF pages to high-DPI PNG/JPG (up to 300 DPI) **or** extract original embedded raster photos directly from PDF at native lossless quality. |
| **Word / Excel / PowerPoint → PDF** | Accurate local batch conversion of `.docx`, `.xlsx`, and `.pptx` via Microsoft Office or LibreOffice bridge — completely offline. |
| **Compress & Extract Office Media (`.docx/.pptx/.xlsx`)** | Shrink oversized Word, PowerPoint, and Excel files by optimizing embedded media without breaking document XML/layout, or extract all embedded photos & assets losslessly. |
| **PDF → Word, Excel, PowerPoint & Text** | Extract editable `.docx`, structured `.xlsx` tables, slide decks (`.pptx`), or clean `.txt` with instant clipboard preview. |
| **E-Book Converter (`EPUB ↔ PDF / TXT / HTML / MD / DOCX`)** | Convert `EPUB` books to clean paginated `PDF`, `TXT`, or `HTML`, or package `.md`, `.docx`, `.html`, and `.txt` manuscripts into valid **EPUB 3** books with title & author metadata. |
| **HTML / Markdown → PDF & Offline PDF OCR** | Render `.html`/`.md` into print-ready PDFs via local headless Edge/Chromium, and turn scanned PDFs into searchable text via **Windows WinRT OCR** or Tesseract. |

### 4. Pro Offline Utilities, Security Vault, Automation & Data Studio (9 Tools)

| Tool | Description |
|---|---|
| **Automatic Watch Folder** | Monitor local folders in real time — newly arriving files are automatically converted/compressed in the background using 8 built-in presets with live activity logs. |
| **Duplicate File Finder & Safe Cleaner (SHA-256)** | Ultra-fast 3-stage (**Size → Partial Hash → Full SHA-256**) local folder scan to pinpoint exact byte-for-byte duplicates and dispose safely to the **Windows Recycle Bin** with undo protection. |
| **AES-256-GCM File Vault & Large File Splitter** | Encrypt any file into a tamper-evident `.arusvault` (**AES-256-GCM + PBKDF2-HMAC-SHA256**), decrypt back to original filenames, and split/rejoin large files into `.part001` chunks with `.arusparts.json` **SHA-256** verification. |
| **Power Batch File Rename** | Bulk rename any files with prefix/suffix, find & replace, case/slug formatting, padded numbering, live Before→After collision checks, and safe atomic renaming. |
| **Data & Vector Studio (`CSV/XLSX/JSON/SVG`)** | Convert `CSV ↔ Excel (.xlsx) ↔ JSON`, merge multiple Excel/CSV spreadsheets into 1 sheet or multi-sheet workbooks, and render `SVG → PNG/JPG/WebP/ICO`. |
| **Archive & AES-256 ZIP Tools** | Pack files into standard or **AES-256 password-encrypted `.zip`** archives, and safely extract `.zip` / `.tar.gz` with built-in Zip-Slip protection. |
| **Privacy Cleaner & Checksum Inspector** | Audit hidden EXIF/GPS, PDF XMP, Office author tags, and FFmpeg tags; verify **SHA-256 / MD5** hashes; and strip metadata in batch with 1 click. |
| **Offline QR Code Generator** | Generate URL/Text, Wi-Fi Auto-Connect, or batch QR codes with live preview, custom colors, optional center logo overlay, and `PNG`/`JPG`/`SVG` export. |
| **QR / QRIS / Barcode Scanner & Generator** | Decode QR, Indonesian QRIS, EAN-13, Code 128, and UPC from images or **`Ctrl+V` clipboard screenshots** offline, and generate `Code128`/`EAN-13`/`ISBN-13` product labels in `PNG`/`SVG`. |

---

## Pro Desktop Workflow Highlights

- **1-Click Workflow Chaining ("Next Step →"):** Seamlessly route finished output files from the Job Modal or bottom Latest Result Inspector straight into the next logical tool (e.g., *Compress PDF → Protect/Sign*, *Photos → Censor/OCR/PDF*, *Any File → AES-256 Vault / Split / Privacy Clean*) without re-browsing Explorer.
- **1-Click SHA-256 Verified In-App Auto-Updater:** Update directly inside **Help → Check for Updates (In-App)** or **Settings** — streams official installers from GitHub Releases with live progress & cancel support, strictly verifies `SHA256SUMS.txt`, upgrades silently in place, and relaunches automatically. (Startup auto-check is strictly **OFF** by default.)
- **Non-Blocking Job Queue + Windows Taskbar Progress:** Minimize long encodes to the background queue drawer while live progress animates on the Status Bar and Windows Taskbar icon.
- **1-Click Quick Presets:** Jump straight into popular recipes (*WhatsApp Video ≤ 15 MB*, *Portal / ID Photo ≤ 200 KB*, *Email-Ready PDF*, *Podcast Audio MP3 128k*, *Fast WebP 82%*).
- **Instant Copy File to Clipboard:** Copy any finished output file straight to the Windows Clipboard for instant `Ctrl+V` pasting into WhatsApp Desktop, Telegram, Discord, or Word.
- **Default Output Folder & Auto-Timestamp Policy:** Configure once in Settings to save alongside originals or into a central folder, with optional `_YYYYMMDD-HHMM` anti-overwrite timestamps.
- **1-Click Windows Explorer Context Menu:** Toggle **"Buka di Arus! File Converter"** for **36 supported extensions** in per-user `HKCU` registry — no Administrator rights required.
- **Keyboard-First Productivity:** Command Palette (`Ctrl+K`), Quick File Picker (`Ctrl+O`), Job History (`Ctrl+H`), Feature Guide (`F1`), pinned favorite tools (`★`), and bilingual **English / Indonesian** UI.

---

## Installation

1. Visit the **[Latest Release](https://github.com/baharida/arus-file-converter/releases/latest)** page.
2. Choose your preferred **Full Offline Installer** (everything including FFmpeg, HEIC codec & ZXing barcode engine is bundled inside):
   - **`Arus.File.Converter_2.5.0_x64-setup.exe` (Recommended — NSIS Installer, ~79 MB):** Fast, compact per-user installer with razor-sharp HiDPI Arus! branding — requires no Administrator privileges, upgrades older versions seamlessly in place, and supports **1-click in-app auto-updates**.
   - **`Arus.File.Converter_2.5.0_x64_en-US.msi` (MSI Enterprise Package, ~107 MB):** Standard Windows Installer package for IT / Group Policy / silent deployment.
3. Run the installer and launch **Arus! File Converter**.

> **Already on v2.3.0 or v2.4.0?** Simply open **Help → Check for Updates (In-App)** inside Arus! File Converter and click **Download & Install Update** — it will verify SHA-256, upgrade automatically, and relaunch straight into `v2.5.0`!
>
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
