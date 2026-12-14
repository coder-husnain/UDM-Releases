## v0.11.0 · Windows x64 Release

### Download Windows Installer

- **Windows x64 Setup:** [UDM-Setup-x64.exe](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Setup-x64.exe)
- **Checksums:** [checksums.txt](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/checksums.txt)

---

### What's New and Fixed in v0.11.0

#### 1. Download Engine Reliability & YouTube Completion Fixes
- Fixed false **Interrupted** failures near the end of YouTube and multi-stream downloads (`src/Media/download.py`):
  - Fixed resume handling when a video stream (`transfer.part`) was already complete while the audio stream (`audio.part`) resumed across rotated YouTube CDN URLs (`googlevideo.com`), preserving strong HTTP `ETag`/`Last-Modified` and exact `Content-Range` validation without triggering unnecessary `RestartRequired`.
  - Added bounded 2 MiB `Range` chunking for range-capable and `googlevideo.com` streams to eliminate non-ranged CDN throttling and mid-stream TCP disconnects.
  - Added automatic in-worker transient retry + resume handling for `RequestError`, `TimeoutError`, `ConnectionError`, `http.client.HTTPException`, `ssl.SSLError`, and premature EOF while preserving committed checkpoints.
  - Added HLS (`m3u8` / `m3u8_native`) and DASH (`http_dash_segments`) extraction/download support inside the sandboxed media worker, while prioritizing progressive streams when available so byte totals and ETAs remain accurate.
  - Added FFmpeg `-max_muxing_queue_size 4096` and failed render cleanup in `src/Media/processing.py`.
- Added built-in managed HTTP(S) direct transfer engine (`HttpDirectTransfer`) in `src/Core/Engines/HttpDirectTransfer.cs` with public-IP DNS/socket verification, `If-Range` 206 resume, bandwidth pacing, and SHA-256 verification so general file downloads work out of the box alongside `NativeTransfer`.

#### 2. Browser Extension Improvements (Chrome, Edge, Firefox)
- **Unified Video Analysis Workflow:** Both the on-video player download button (`overlay.ts`) and toolbar popup (`popup.ts`) now route through the same `background.ts` inspection/review pipeline. Fixed SPA navigation URL mismatches (`sender.tab.url` vs `sender.url`) on YouTube, added YouTube navigation event hooks (`yt-navigate-finish`), and configured clicking the player button to automatically analyze and open the stream/quality selector panel.
- **Improved Webpage Video URL Extraction:** `mediaDetection.ts` now extracts actual media URLs (`src`, `currentSrc`, `<source>`, `data-*`, OpenGraph) and dynamically JS-loaded streams (via `performance.getEntriesByType('resource')` and passive `webRequest.onHeadersReceived` MIME observation), supporting direct video URLs as well as HLS (`.m3u8`) and DASH (`.mpd`) streams while avoiding raw `blob:` download attempts and avoiding unnecessary full-page scans when media URLs are found.
- **General File Download Interception:** Added `downloads` listener and `fileDetection.ts` to detect `.zip`, `.exe`, `.msi`, `.pdf`, `.rar`, `.7z`, `.doc`/`.docx`, `.xls`/`.xlsx`, `.ppt`/`.pptx`, `.txt`, and other downloadable formats via `Content-Type` (`mime`), `Content-Disposition` (`filename`), and URL metadata, handing them directly to UDM Desktop while strictly ignoring image files (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, `.bmp`, `.ico`, `image/*`) and normal browser navigation.

#### 3. Windows System Tray & Compact Glass Toast Notifications
- **System Tray (`TrayService.cs`, `App.axaml.cs`, `MainWindow.axaml.cs`):**
  - Configured explicit shutdown mode so closing the main window hides UDM cleanly to the Windows taskbar notification area while keeping all active transfers running.
  - Registered the UDM tray icon directly from `Assets/Uvd.ico` via `TrayIcon.SetIcons`.
  - Left-clicking the tray icon restores and focuses the main window; right-clicking provides **Open UDM**, queue toggle, and **Exit UDM** (with confirmation warning if active downloads are running).
- **Compact Glassmorphism Toast Notifications (`NotificationService.cs`):**
  - Redesigned active progress and alert toasts to a compact 316px frosted-glass style (`AcrylicBlur`/`Blur` translucent backdrop with rounded corners), preserving the 2-window maximum limit, persistent active progress cards, and 3-second auto-dismissal for alerts.

#### 4. Software Protection, Conversion Optimization, Window Activation, History Bulk Delete & Auto-Updater
- **FFmpeg Conversion Speed & Reliability (`formats.py`, `processing.py`, `worker.py`):** Ranked H.264/M4A copy-compatible streams above VP9/Opus at identical resolution/FPS to enable instant remuxing without unnecessary CPU transcoding, optimized software encoding (`-preset veryfast`, balanced threads, `-movflags +faststart`, `-b:a 192k`), serialized concurrent heavy transcodes, added live `Converting · %` progress reporting, responsive cancellation, and FFmpeg stall watchdog cleanup.
- **Clean Temporary Staging (`TempResourceManager`):** Moved `.uvd-*` partial and conversion workspaces into `%LOCALAPPDATA%\Alkaism\UVD\staging` so the user's download folder stays clutter-free, automatically cleaning completed/cancelled/abandoned temp folders while keeping active and failed recovery data safe.
- **Foreground Activation (`WindowActivator`, `NativeMessaging`):** Automatically restores/brings UDM Desktop (even if minimized, in tray, or behind other apps) to the foreground on extension requests using Win32 foreground handoff and auto-launches `Uvd.Desktop.exe` when closed.
- **Download History Multi-Select (`History.axaml`, `HistoryViewModel`):** Added per-row checkboxes, synchronized **Select All**, selection counter, and **Delete selected** confirmation dialog while protecting active jobs and never deleting downloaded files on disk.
- Added multi-layered Release build hardening (`DebugType=none`, `PathMap`, `PublishReadyToRun=true`, stripped `.pdb` symbols) and startup runtime integrity verification (`IntegrityGuard` checking ECDSA P-256 signed `uvd.integrity.json` + `.sig`).
- Added cryptographically signed automatic updates (`Uvd.Core.Updates`) with 5-day mandatory update enforcement, two-repository GitHub Actions CI/CD (`.github/workflows/release.yml` publishing to `coder-husnain/UDM-Releases`), **Apache License 2.0** (`LICENSE`), and developer credits for **Muhammad Husnain** and **Zain Nadeem**.

#### 5. Installer Reliability, Default Components, Universal Video Detection & Simplified `main` CI/CD
- **Installer Speed, Reinstall Reliability & Zero Lock Popups (`Uvd.nsi`, `MediaInstaller.cs`):** Upgraded NSIS to solid LZMA compression (`SetCompressor /FINAL /SOLID lzma`), added `SafeRename` retries + `__pycache__` / `Uvd.BrowserHost.exe` cleanup so uninstalling never breaks subsequent installs or touches `UDM-Setup-x64.exe`, and suppressed internal `$Backup`/rename dialogs while retaining critical errors.
- **Default Tools & Multi-Browser Profile Support (`Uvd.nsi`, `BrowserDeployment.cs`, `Browsers.axaml.cs`):** Default-checked FFmpeg (reusing verified local binaries) and auto-detected browsers (**Chrome, Edge, Brave, Firefox**) with read-only profile inspection and one-click extensions setup/verification.
- **Universal Video Detection & Referrer Support (`extensions/`, `Ipc/`, `extract.py`, `formats.py`):** Expanded player/DOM/JSON-LD/iframe/network HLS & DASH extraction for universal video sites (including MSE players and xHamster), added validated `Referrer`/`Origin` propagation, stream size estimates, and clean DRM rejection.
- **Simplified Single Permanent Branch Workflow (`.github/workflows/release.yml`):** Standardized on `main` + feature/fix PR branches (PRs/merges build and verify `main`; `v*` tags sign and publish publicly to `coder-husnain/UDM-Releases`).

---

### Install or Upgrade

1. Exit any running instance of UDM using **Exit UDM** in the tray menu or main window.
2. Download and run [`UDM-Setup-x64.exe`](https://github.com/coder-husnain/UDM-Releases/releases/latest/download/UDM-Setup-x64.exe).
3. Keep **FFmpeg and FFprobe** and your detected browsers (**Chrome, Edge, Brave, Firefox**) checked during setup.
4. In your browser, open **Browsers → Extensions** in UDM to load the extension package once if not already loaded, then refresh open tabs.
