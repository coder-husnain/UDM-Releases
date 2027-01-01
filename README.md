# UDM – Universal Download Manager (Public Releases & Documentation)

**Publisher:** [Infolopia](https://infolopia.com/) · https://infolopia.com  
**Support:** [contact@infolopia.com](mailto:contact@infolopia.com)  
**Developed By:**
- [Muhammad Husnain](https://github.com/coder-husnain) – https://github.com/coder-husnain
- [Zain Nadeem](https://github.com/zainnadeem786) – https://github.com/zainnadeem786

**Copyright © 2026 Infolopia · Apache License 2.0**

---

## Official Downloads on GitHub Releases

> **[Download UDM for Windows (64-bit) — UDM-Setup-x64.exe](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Setup-x64.exe)**
>
> **Standalone Browser Extension Packages (No Desktop App Required):** [`UDM-Chrome-Extension.zip`](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Chrome-Extension.zip) · [`UDM-Edge-Extension.zip`](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Edge-Extension.zip) · [`UDM-Firefox-Extension.zip`](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Firefox-Extension.zip)
>
> **Microsoft Store (`UDM by Infolopia`, Store ID `9NTM9CF21P15`):** *Coming Soon (Pending Store Certification)*
>
> Release Checksums (`SHA-256`): [`checksums.txt`](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/checksums.txt) · [`latest.yml`](latest.yml) · [`EULA.md`](EULA.md)

---

## Overview

**UDM (Universal Download Manager)** offers two independent ways to download videos, adaptive media streams, audio tracks, and general files cleanly and privately:

1. **UDM Standalone Browser Extension (Independent — Starting at `v0.12.0`):**  
   Works **100% independently inside Google Chrome, Microsoft Edge, Brave, and Mozilla Firefox 140+** with its own locally packaged extraction, multi-connection downloader, OPFS 24-hour file retention, and pure TypeScript MP4 + WebM audio/video muxer—**without installing UDM Desktop**.
2. **UDM Desktop Application for Windows (`UDM-Setup-x64.exe`) + Desktop Companion Extension:**  
   Native Windows x64 download manager (`Uvd.Desktop.exe`) paired with its dedicated **UDM Desktop Companion** extension (whose version always matches the UDM Desktop release), adding an in-player video download button, `yt-dlp` + FFmpeg merging/conversion, DPAPI-encrypted SQLite history, and crash/reboot auto-recovery.

---

## Standalone Browser Extension: Download & Install Without Desktop App

Users who only want the browser extension do **not** need to download or install `UDM-Setup-x64.exe`.

### Step 1: Download from GitHub Releases

1. Visit the repository's **Releases** page on GitHub (or use the direct links at the top of this README).
2. Download the `.zip` archive for your browser:
   - **Google Chrome or Brave:** `UDM-Chrome-Extension.zip`
   - **Microsoft Edge:** `UDM-Edge-Extension.zip`
   - **Mozilla Firefox (140+):** `UDM-Firefox-Extension.zip`
3. Extract the `.zip` file into a permanent folder on your computer (for example, `Documents\UDM-Extension\`). Keep this folder in place so the browser can continue loading the extension.

### Step 2: Install in Your Browser

| Browser | Simple Installation Steps |
| --- | --- |
| **Google Chrome / Brave** | Open `chrome://extensions` (or `brave://extensions`), enable **Developer mode**, click **Load unpacked**, and select the extracted folder containing `manifest.json`. |
| **Microsoft Edge** | Open `edge://extensions`, turn on **Developer mode**, click **Load unpacked**, and select the extracted folder containing `manifest.json`. |
| **Mozilla Firefox (140+)** | Open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on…**, and select `manifest.json` inside the extracted folder. |

4. Refresh any open video tabs and click the **UDM – Universal Download Manager** icon in your browser toolbar.

### Standalone Extension Key Features

- **Zero Desktop Dependency:** Downloads and saves files directly in your browser using `Auto`, `Browser Advanced` (1–8 HTTP `Range` connections), or `Browser Direct` (`chrome.downloads`).
- **Media & Quality Detection:** Detects HTML5 `<video>`, `<audio>`, shadow DOM media, HLS (`.m3u8`), static DASH (`.mpd`), and supported platform streams (including YouTube quality & audio selection where technically permitted), showing only actually available resolutions and formats.
- **Local Audio + Video Merging:** Combines separate adaptive video and audio streams locally into playable MP4 or WebM files while preserving original aspect ratio and validating tracks.
- **URL Refresh & Recovery:** Automatically refreshes expired temporary stream URLs on supported sources and preserves pause/resume/retry behavior.
- **Dedicated View Downloads Modal & 24-Hour Persistence:** Keeps Standalone extension downloads isolated from unrelated Chrome downloads, separates **Active** vs. **Completed** transfers, and retains completed files in browser storage for **24 hours** so you can click **Save Again** multiple times without re-downloading.
- **Light / Dark / System Themes:** Built-in theme toggle synchronized across the popup and download manager modal.
- **Optional Desktop Detection:** Shows **Open Desktop App** if UDM Desktop is installed, or **Get Desktop App** pointing to `https://udm.infolopia.com/downloads`—without ever requiring Desktop.

---

## Independent Version Management & Website Synchronization

UDM keeps its **Standalone Extension** and **Desktop / Companion** release lifecycles strictly separated:

| Component | Version Management |
| --- | --- |
| **Standalone Browser Extension** (`extensions/`) | Independent versioning starting at **`v0.12.0`** (`v0.12.0`, `v0.12.1`, `v0.13.0`, etc.), published via dedicated GitHub release tags in the Standalone Extension's public repository. |
| **UDM Desktop & Desktop Companion** (`src/Desktop` + `desktop-companion-extension/`) | Synchronized together under the UDM Desktop software version (for example `v0.12.5` in `Directory.Build.props`). Standalone Extension tags never change Desktop/Companion versions, and Desktop releases never overwrite the Standalone Extension version. |

- **Automatic Website Version Sync:** The official UDM website (`https://udm.infolopia.com/`) automatically polls the Standalone Extension public repository's GitHub release tags/releases on a scheduled workflow (with conditional `ETag` caching and graceful fallback to the most recently synchronized version if GitHub is temporarily unavailable), updating the displayed Standalone Extension version automatically without manual code edits or manual deployments.

---

## UDM Desktop Application (Windows 64-bit) & Desktop Companion Setup

### 1. Windows Application (`UDM-Setup-x64.exe`)

1. Download **`UDM-Setup-x64.exe`** from GitHub Releases above (packaged with LZMA solid compression).
2. Verify its SHA-256 hash against **`checksums.txt`** if desired (`Get-FileHash UDM-Setup-x64.exe`).
3. Run **`UDM-Setup-x64.exe`**: **FFmpeg & FFprobe** and your **detected browsers (Chrome, Edge, Brave, Firefox)** are pre-selected by default. Uninstalling later preserves user downloads, history, settings, and the original `UDM-Setup-x64.exe` untouched.

### 2. Desktop Companion Extension (Installed With UDM Desktop)

1. Native messaging (`com.alkaism.uvd.companion`) is registered automatically for existing and future user profiles during setup.
2. Open **Browsers** in UDM Desktop to check detected browser profiles, copy the `Browsers\companion\<browser>` path, and load it once in Chrome, Edge, Brave, or Firefox (`Verify & Repair all` checks readiness).
3. Both the **Standalone Extension** and **Desktop Companion** can run side by side without interfering with each other.

### Desktop Highlights

- **Automatic Windows Startup & System Tray:** Starts cleanly in the background at Windows sign-in (`--startup`) and continues active transfers when minimized to the system tray.
- **Crash, Network & Shutdown Recovery:** Preserves partial files, `ETag`, `Last-Modified`, and SHA-256 checkpoints in DPAPI-encrypted SQLite; enters a 90-second automatic reconnection countdown on network loss and recovers interrupted tasks after unexpected shutdowns.
- **Universal Media Engine & Multi-Format Export:** Combines `yt-dlp`, FFmpeg, and FFprobe for `MP4`, `MKV`, `WebM`, `MP3`, `M4A`, `WAV`, `FLAC`, and `Opus` exports across non-DRM public sites.
- **Cryptographically Verified Auto-Updates:** Validates ECDSA P-256 signed metadata (`updater/update-metadata.json`) and installer SHA-256 digests before silent updates.

---

## Usage Limitations & Content Restrictions

- **No DRM Bypass:** Encrypted DRM streams (Widevine / EME `mediaKeys`, DASH `<ContentProtection>`, HLS `SAMPLE-AES`) are intentionally respected and cannot be downloaded.
- **Login & Access Restrictions:** Private, paywalled, or region/account-gated streams require legitimate access and are not bypassed.
- **Browser & Network Limits:** In the Standalone Extension, cross-origin (`CORS`) headers, short-lived signed URLs, or Firefox temporary add-on session resets can restrict certain streams where UDM Desktop's native downloader may still be preferred.

---

## System Requirements

| Component | Requirement |
| --- | --- |
| **Standalone Browser Extension** | Google Chrome, Microsoft Edge, Brave, or Mozilla Firefox **140+** (Windows, macOS, or Linux) |
| **UDM Desktop Application** | Windows 10 or Windows 11 (64-bit / x64), ~600 MiB disk space, HTTPS internet connection |

---

## Publisher, Support & Developer Credits

- **Publisher:** [Infolopia](https://infolopia.com/) · https://infolopia.com
- **Support:** [contact@infolopia.com](mailto:contact@infolopia.com)

**Developed By:**
- [Muhammad Husnain](https://github.com/coder-husnain) – https://github.com/coder-husnain
- [Zain Nadeem](https://github.com/zainnadeem786) – https://github.com/zainnadeem786

**Copyright © 2026 Infolopia**  
Licensed under the **Apache License, Version 2.0**. See [LICENSE](LICENSE) for complete license terms and [EULA.md](EULA.md) for distribution notices. Third-party components are attributed inside the `Notices` directory installed alongside UDM.
