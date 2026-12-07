# Changelog

All notable releases of **Arus! File Converter** are documented in this file.

## [2.5.0] - 2026-12-07

### Added — 51 Built-In Offline Tools (7 New Pro Tools + Workflow Chaining, Zero Extra Bloat)
- **Workflow Chaining ("Lanjut Proses →"):** 1-click contextual next-step actions inside the completed Job Modal and Dashboard Latest Result Inspector automatically route your finished output directly into the next logical tool (e.g., *Compress PDF → Protect/Sign/PDF→Images*, *Images → Photo Censor/Compress/OCR/PDF*, *Video → Compress/Audio Extract/Subtitle*, *Office → Compress/PDF*, *EPUB → PDF*, or *Any File → AES-256 Vault / Split / Privacy Clean*).
- **Image & Screenshot OCR (`image-ocr`):** Paste any screenshot via **`Ctrl+V`** or load images to extract copyable text completely offline via **Windows WinRT OCR** (with Tesseract fallback), plus batch multi-image OCR export directly to `.txt` or editable Word `.docx`.
- **Office Media Compressor & Extractor (`office-tools`):** Shrink bloated `.docx`, `.pptx`, and `.xlsx` files dramatically by optimizing embedded media without breaking document XML or layout, or extract all embedded photos/media losslessly in 1 click.
- **Photo Censor & Quick Photo Enhance (`photo-censor`):** Interactively drag blur, pixelate mosaic, or solid black censor boxes over faces, plates, or sensitive numbers with live preview, plus batch Auto-Contrast, Brightness, Contrast, Saturation, Sharpness, and Grayscale corrections.
- **Duplicate File Finder & Safe Cleaner (`duplicate-finder`):** Ultra-fast 3-stage (**Size → Partial Hash → Full SHA-256**) local folder scan to pinpoint exact byte-for-byte duplicates, inspect total reclaimable disk space, auto-keep oldest/newest originals, and dispose safely to the **Windows Recycle Bin** (`SHFileOperationW` — never permanently deleting without undo).
- **Audio Studio Pro (`audio-studio`):** Seamlessly merge mixed-format audio clips (`MP3`, `WAV`, `FLAC`, `M4A`, `OGG`, `OPUS`) with optional loudness normalization, or apply ringtone/BGM **Fade-In / Fade-Out**, automatic **Silence Removal** (`silenceremove`), `0.5×–2.5×` speed control, trim, and broadcast loudnorm via bundled FFmpeg.
- **E-Book Converter (`ebook-convert`):** Convert `EPUB` books into clean paginated `PDF`, `TXT`, or `HTML` following the OPF spine order, or package `.md`, `.docx`, `.html`, and `.txt` manuscripts into standards-compliant **EPUB 3** files with custom title & author metadata.
- **AES-256-GCM File Vault & Large File Splitter (`vault-splitter`):** Encrypt any file into a tamper-evident chunked `.arusvault` (**AES-256-GCM + PBKDF2-HMAC-SHA256**), decrypt back to original filenames, and split/rejoin oversized files into `.part001` chunks verified by an automatic `.arusparts.json` **SHA-256** manifest.

### Improved
- **Expanded Windows Explorer Context Menu:** Now registers **36 supported file extensions** (adding `.epub` and `.arusvault`) in per-user `HKCU` with zero Administrator privileges.
- **Zero Extra Dependency Bloat:** All 7 new offline tools were engineered using native Windows WinRT/Shell APIs, Python standard library, bundled FFmpeg, and already-included permissive libraries — keeping the full offline installer lean and fast.

---

## [2.4.0] - 2026-12-07

### Added — 44 Built-In Offline Tools (8 New Pro Tools + Watch Folder Automation)
- **Automatic Watch Folder (`watch-folder`):** Monitor local folders in real time — newly dropped files are automatically converted/compressed in the background (with copy-completion stability checks) into a clean output subfolder using 8 built-in presets (*Photos → WebP*, *Compress ≤ 200 KB*, *HEIC → JPG*, *WhatsApp Video ≤ 15 MB*, *Media → MP3*, *Compress PDF*, *Strip EXIF/GPS Metadata*, *Office → PDF*) with live activity logs.
- **Compare 2 PDFs (`pdf-compare`):** Compare two PDF revisions offline with highlighted red visual pixel diffs, side-by-side comparison, line-by-line text diffs, and full visual diff PDF report export.
- **PDF N-Up Handout, Booklet & Page Size Standardizer (`pdf-nup`):** Vector-preserving (`Form XObject`) imposition for 2/4/6/9-up handouts, duplex saddle-stitch Booklets, and page size standardization to **A4, F4/Folio, Letter, Legal, or A3**.
- **Flatten PDF Forms & Annotations (`pdf-flatten`):** Permanently bake interactive form fields, comments, stamps, and signatures into non-editable flat PDFs in batch mode with optional metadata stripping.
- **ID Photo & 4R/A4 Print Sheet Studio (`photo-id-studio`):** Precision framing for `2×3`, `3×4`, `4×6`, `3.5×4.5` (Passport), and `5×5` (Visa), smart solid-backdrop replacement (Official Red `#DB1514`, Blue `#0090FF`, White), single portal export (`≤ 200 KB`), or automatic 300 DPI **4R / A4 print sheets** with cut guides.
- **Long Screenshot Stitcher & Photo Collage Grid (`image-stitch`):** Seamlessly stitch screenshots vertically or horizontally, or compose crisp `2×2`–`5×5` grid collages with custom spacing, padding, rounded corners, and background colors.
- **Offline QR / QRIS / Barcode Scanner & Product Barcode Generator (`barcode-studio`):** Decode QR, Indonesian QRIS (with merchant name extraction), EAN-13, Code 128, UPC, PDF417, and DataMatrix directly from files or instant **`Ctrl+V` clipboard screenshots** (`zxing-cpp`), plus generate single/batch `Code128`, `EAN-13`, `EAN-8`, `UPC-A`, `Code39`, and `ISBN-13` labels in `PNG`/`JPG`/`SVG`.
- **Video Quick Editor & Frame Grabber (`video-editor`):** Rotate/flip sideways videos, adjust `0.25×–4×` speed with synchronized audio tempo, multi-clip trim, grab HD frames, or render timestamped **Thumbnail Contact Sheets**.

### Improved
- **Razor-Sharp HiDPI 2× Installer Wizard Graphics:** Redesigned `nsis-sidebar.bmp` (`328×628`), `nsis-header.bmp` (`300×114`), and WiX MSI wizard bitmaps using 4× supersampled rendering with timeless Arus! branding (eliminating blurry scaling on Windows 11 125%–200% DPI screens and removing stale version text).

---

## [2.3.0] - 2026-12-07

### Added — 1-Click SHA-256 Verified In-App Auto-Updater
- **Native Rust In-App Updater:** Update **Arus! File Converter** directly inside the app via **Help → Check for Updates (In-App)** or **Settings** — no browser downloads and no manual installer clicking required.
- **Strict Cryptographic Verification:** Streams official installers exclusively from `https://github.com/baharida/arus-file-converter/releases/download/`, fetches `SHA256SUMS.txt` from the matching release, and verifies the 64-character **SHA-256** digest in Rust before launching installation.
- **Live Progress, Cancel & Seamless Auto-Relaunch:** Real-time download progress (`%`, `MB/MB`, `MB/s`), Windows Taskbar progress sync, instant cancellation, clean local engine shutdown, passive in-place NSIS upgrade (`/P /R /UPDATE` preserving settings & pinned tools), automatic app relaunch, and automatic temp cleanup on next startup.
- **In-App Release Notes Viewer & Opt-In Startup Check:** Preview full *What's New* release notes before updating, plus an optional **Check for updates on launch** toggle in Settings (strictly **OFF** by default to preserve 100% offline zero-network behavior).
- **Status Bar Update Pill:** Subtly surfaces an `Update vX.Y.Z` button right on the bottom Status Bar whenever a new release is detected or downloading.

### Fixed
- **Dynamic Runtime App Version:** UI version badges and update checks now read the exact compiled Rust binary version dynamically via `get_app_version`.
- **Settings Tool Count Copy:** Updated the Default Output Folder note in Settings to accurately reference all 36 built-in offline tools.

---

## [2.2.0] - 2026-12-07

### Added — 36 Built-In Offline Tools (10 New Pro Utilities + Native iPhone HEIC + Document Scanner)
- **Full Native iPhone `.HEIC` / `.HEIF` Support:** Seamlessly inspect, batch convert, compress, watermark, and bundle iPhone photos into PDFs completely offline — zero Windows codec extensions needed.
- **Document Scanner Filter in *Images → PDF*:** Clean smartphone photos of receipts, IDs, and paper documents with **Clean Scan** (white-background contrast boost) or crisp **Black & White** document enhancement.
- **PDF Redact / Permanent Censor (`pdf-redact`):** Visually draw black censor boxes on any PDF page and/or auto-redact sensitive keywords, burning affected pages to high-DPI raster so underlying confidential text is permanently destroyed and cannot be copy-pasted.
- **Extract Native Images from PDF (`pdf-extract-images`):** Pull original embedded raster images (`JPG`/`PNG`) from PDFs at native quality without re-rendering pages.
- **Photo Watermark & Aspect Ratio Studio (`image-studio`):** Batch stamp custom text or PNG logo watermarks and frame/crop/blur-pad photos to `1:1`, `4:5`, `9:16`, or `16:9` for marketplaces and social media.
- **Video Merge, Audio Dub & Audio Cleanup (`media-studio`):** Losslessly merge multiple videos (or auto-normalize mixed codecs), replace/mix/mute video audio tracks, and trim/denoise/normalize voice recordings.
- **Subtitle Studio (`subtitle-studio`):** Burn Hardsubs or mux lossless Softsubs into videos, extract embedded subtitle tracks from MKV/MP4, and convert or time-shift `SRT ↔ VTT ↔ TXT` subtitles.
- **Power Batch File Rename (`batch-rename`):** Bulk rename any files with prefix/suffix, find & replace, case/slug formatting, padded numbering, live Before→After collision preview, and safe two-phase atomic renaming.
- **Data & Vector Studio (`data-convert`):** Convert `CSV ↔ Excel (.xlsx) ↔ JSON`, merge multiple Excel/CSV files (stacked into 1 sheet or multi-sheet workbook), and rasterize `SVG → PNG/JPG/WebP/ICO` at custom resolutions.
- **Archive & AES-256 ZIP Tools (`archive-tools`):** Create password-protected **AES-256** `.zip` archives with adjustable compression levels, and extract `.zip`/`.tar.gz` archives with built-in Zip-Slip path traversal protection.
- **Privacy Cleaner & Checksum Inspector (`privacy-cleaner`):** Inspect hidden EXIF/GPS, PDF XMP/Author, Office `core.xml`, and FFmpeg media tags, compute & verify **SHA-256 / MD5** hashes, and batch-clean metadata in 1 click.
- **Offline QR Code Generator (`qr-generator`):** Generate URL/Text, Wi-Fi Auto-Connect, or batch QR codes with custom colors, optional center logo overlay, live preview, and `PNG`/`JPG`/`SVG` export.
- **Expanded Windows Explorer Context Menu:** Now registers 34 supported file extensions (including `.heic`, `.heif`, `.svg`, `.csv`, `.json`, `.zip`, `.srt`, `.vtt`) in per-user `HKCU` with zero Administrator privileges.

---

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
