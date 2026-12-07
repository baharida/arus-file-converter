# Changelog

All notable releases of **Arus! File Converter** are documented in this file.

## [2.0.0] - 2026-12-07

### Added — Multimedia Conversion & Compression Suite (All-in-One Offline)
- **Bundled FFmpeg 9.1 Engine:** Self-contained audio and video processing with zero external downloads required.
- **Convert Image Format:** Batch convert between `PNG`, `JPG`, `WebP`, `BMP`, `TIFF`, `ICO`, `GIF`, and `HEIC`/`AVIF` (with EXIF auto-orientation and transparency flattening).
- **Compress Photo & Target KB:** Smart quality + resize compression including exact **Target File Size (KB)** binary search — ideal for CPNS/ASN, e-KYC, and web upload limits.
- **Convert Audio Format:** Batch convert between `MP3`, `WAV`, `FLAC`, `AAC`/`M4A`, `OGG`, and `Opus` with customizable bitrates (`64k`–`320k`).
- **Extract Audio from Video:** Strip crisp audio tracks (`MP3`, `WAV`, `FLAC`, `M4A`) directly from any video file.
- **Convert Video, Lossless Remux & Animated GIF:** Convert between `MP4 (H.264/H.265)`, `MKV`, `MOV`, `WebM`, `AVI`, perform instant **Lossless Remux (`-c copy`)**, or render palette-optimized **Animated GIFs**.
- **Compress Video & Target MB:** Fast CRF presets (WhatsApp, Social Media, Small/Balanced/High Quality) plus **2-Pass Exact Target MB** compression (`8 MB`, `16 MB`, `25 MB`, `50 MB`, or custom).
- **Expanded Windows Explorer Context Menu:** 1-click right-click shortcut (`"Buka di Arus! File Converter"`) now supports 26 file extensions across documents, images, audio, and video (per-user HKCU, no Admin rights required).
- **Brand Identity & Asset Refresh:** New native squircle app icon, multi-size Windows `.ico`, crisp Light/Dark logos, and GitHub showcase assets.

### Changed
- Optimized single-binary FFmpeg media probing to reduce final NSIS installer size to ~71 MB while keeping all 26 offline tools intact.

---

## [1.0.0] - 2026-12-06

### Added — Core Document, Office & OCR Foundation (20 Offline Tools)
- **Native Rust Desktop Shell (Tauri v2):** Lightweight Windows 10/11 (x64) desktop interface with Light & Dark themes, Universal Drag-and-Drop, live SSE job progress, and Job History.
- **PDF Organization & Optimization:** Merge, Split, Organize (reorder/rotate/delete), Compress (Lossless / Balanced / Extreme), and Repair corrupted PDFs.
- **PDF Editing & Security:** Text Watermark, Page Numbers, Digital Visual Signature, Crop & Metadata Cleaner, AES-256 Password Protection, and PDF Unlock.
- **Document & Office Conversions:** Images ↔ PDF, Word/Excel/PowerPoint ↔ PDF (via local MS Office / LibreOffice bridge + structured fallback), PDF to Plain Text, and HTML/Markdown to PDF.
- **Offline OCR:** Convert scanned PDFs into searchable PDFs using Windows built-in WinRT OCR or local Tesseract OCR.
