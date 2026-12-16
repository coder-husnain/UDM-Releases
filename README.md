# UDM – Universal Download Manager

**Publisher:** [Infolopia](https://udm.infolopia.com/) · [https://udm.infolopia.com/](https://udm.infolopia.com/)  
**Support:** [contact@infolopia.com](mailto:contact@infolopia.com)  
**Developed By:**
- [Muhammad Husnain](https://github.com/coder-husnain) – https://github.com/coder-husnain
- [Zain Nadeem](https://github.com/zainnadeem786) – https://github.com/zainnadeem786

**Copyright © 2026 Infolopia · Proprietary Freeware (Free for End Users)**

---

## Download UDM for Windows (64-bit)

> **[Download UDM for Windows (64-bit) — UDM-Setup-x64.exe](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Setup-x64.exe)**
>
> **Browser Extensions (Standalone + Optional Desktop):** [`UDM-Chrome-Extension.zip`](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Chrome-Extension.zip) · [`UDM-Edge-Extension.zip`](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Edge-Extension.zip) · [`UDM-Firefox-Extension.zip`](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Firefox-Extension.zip)
>
> **Microsoft Store (`UDM by Infolopia`, Store ID `9NTM9CF21P15`):** *Coming Soon (Pending Store Certification)*
>
> Release Checksums (`SHA-256`): [`checksums.txt`](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/checksums.txt) · [`latest.yml`](latest.yml) · [`EULA.md`](EULA.md)

---

## Overview

**UDM (Universal Download Manager)** is a fast, local-first Windows desktop download manager and browser companion for downloading videos, adaptive media streams, and general files reliably. All downloads, queue state, history, and preferences stay locally on your Windows PC.

### Key Highlights

- **Automatic Windows Startup:** Enabled by default on install (`Start UDM automatically when Windows starts` in **Settings**) with single-instance background tray launch (`--startup`).
- **Crash & Network Auto-Recovery:** Safely verifies and resumes interrupted downloads automatically after Wi-Fi/internet drops or unexpected Windows shutdowns without duplicating jobs or corrupting partial files.
- **Universal & Adult Website Media Compatibility:** Combines HTML5 DOM, blob MSE network sniffing, HLS (`.m3u8`) / DASH (`.mpd`) manifest detection, `yt-dlp` extraction, and FFmpeg merging across supported general and adult video websites (*subject to website architecture, permissions, session auth, and non-DRM availability*).
- **Reliable YouTube & Media Engine:** Resumable HTTP byte-range chunking, CDN rotation handling, transient failure retries, and verified FFmpeg video+audio merging.
- **Direct On-Video Player Button & Browser Popup:** Both the YouTube/HTML5 video player download button and the toolbar popup trigger full video quality analysis and one-click queuing into UDM Desktop.
- **Smart Webpage Media Detection:** Identifies actual progressive MP4/WebM streams and HLS/DASH manifests without treating ordinary webpages or `blob:` handles as broken file URLs.
- **General File Downloads:** Intercepts downloadable installers, archives, and documents (`.zip`, `.exe`, `.msi`, `.pdf`, `.rar`, `.7z`, `.docx`, `.xlsx`, `.pptx`, `.txt`, and more) while automatically ignoring image files (`PNG`, `JPG`, `GIF`, `WebP`, `SVG`, `BMP`, `ICO`).
- **System Tray & Background Operation:** Closing the main window minimizes UDM cleanly to the Windows system tray while active transfers keep running.
- **Compact Frosted-Glass Notifications:** Bottom-right progress and alert cards stay lightweight and unobtrusive (up to two simultaneous toasts; alerts dismiss after 3 seconds).
- **Cryptographically Verified Automatic Updates:** Checks ECDSA P-256 signed release metadata, verifies installer SHA-256 checksums before applying silent updates, and enforces a 5-day update window (or immediate patch mode for critical security releases).

---

## Installation & Setup

### 1. Windows Application

1. Download **`UDM-Setup-x64.exe`** directly from GitHub Releases above (packaged with LZMA solid compression for fast downloads).
2. Verify its SHA-256 hash against **`checksums.txt`** if desired (`Get-FileHash UDM-Setup-x64.exe`).
3. Run **`UDM-Setup-x64.exe`**: **FFmpeg & FFprobe** and your **detected browsers (Chrome, Edge, Brave, Firefox)** are pre-selected by default. Uninstalling later preserves user downloads, history, settings, and the original `UDM-Setup-x64.exe` untouched.

### 2. Browser Extension (Chrome, Edge, Brave, Firefox)

1. Native messaging is registered automatically for all existing and future user profiles on setup.
2. Open **Browsers** in UDM Desktop to view detected profiles, click **Extensions** (copies the folder path and opens `chrome://extensions` / `edge://extensions` / `brave://extensions` / `about:debugging`), and load the extension folder once, then click **Verify all**.

---

## Automatic Updates & Security

- UDM automatically checks [`updater/update-metadata.json`](updater/update-metadata.json) over HTTPS.
- Every release package and metadata record is signed with **ECDSA P-256** and verified against **SHA-256** before installation.
- **5-Day Update Policy:** When a new stable release is published, users receive in-app update notifications with a 5-day grace period (with countdown). Once the deadline expires—or immediately for critical security updates—an in-app mandatory update screen ensures the update is installed safely while preserving downloads, history, and settings.
- Application startup performs runtime binary/script integrity verification (`uvd.integrity.json` + `.sig`).

---

## System Requirements

| Component | Requirement |
| --- | --- |
| **Operating System** | Windows 10 or Windows 11 (64-bit / x64) |
| **Storage** | ~600 MiB for UDM, embedded runtimes, and FFmpeg tools, plus storage for downloads |
| **Network** | HTTPS internet connection for transfers and signed update verification |
| **Browsers (Optional)** | Google Chrome, Microsoft Edge, or Mozilla Firefox 140+ |

---

## Publisher, Support & Developer Credits

- **Publisher:** [Infolopia](https://infolopia.com) · https://infolopia.com
- **Support:** [contact@infolopia.com](mailto:contact@infolopia.com)

**Developed By:**
- [Muhammad Husnain](https://github.com/coder-husnain) – https://github.com/coder-husnain
- [Zain Nadeem](https://github.com/zainnadeem786) – https://github.com/zainnadeem786

**Copyright © 2026 Infolopia**  
Licensed under the **Apache License, Version 2.0**. See [LICENSE](LICENSE) for complete license terms. Third-party components are attributed inside the `Notices` directory installed alongside UDM.
