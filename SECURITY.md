# Security & Privacy Policy

## 100% Offline Guarantee
**Arus! File Converter** processes every document, image, audio track, and video **entirely on your local Windows machine**:
- **Zero Cloud Uploads:** Your files never leave your computer.
- **Zero Telemetry & Zero Analytics:** No usage tracking, crash reporting servers, or ad SDKs.
- **Isolated Local Engine:** The local processing engine listens strictly on loopback (`127.0.0.1`) with an ephemeral per-session random authentication token and rejects unauthenticated requests.
- **Automatic Temp Cleanup:** Temporary conversion artifacts are automatically purged when jobs finish or when the application exits.

## Verifying Official Downloads
Every official GitHub Release includes a **`SHA256SUMS.txt`** file. Before running an installer, you can verify its integrity in PowerShell:

```powershell
Get-FileHash .\Arus! File Converter_2.0.0_x64-setup.exe -Algorithm SHA256
```

## Reporting a Vulnerability
If you discover a security issue in an official release of **Arus! File Converter**, please open a private security advisory on GitHub Security Advisories or contact the maintainer before public disclosure.
