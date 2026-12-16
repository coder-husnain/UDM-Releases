# Release v0.12.4

**Product:** Universal Download Manager (`UDM by Infolopia`)  
**Version:** `v0.12.4` (`0.12.4.0` MSIX / Windows x64)  
**Publisher:** Infolopia ([https://udm.infolopia.com/](https://udm.infolopia.com/)) · [contact@infolopia.com](mailto:contact@infolopia.com)  
**Developed By:** [Muhammad Husnain](https://github.com/coder-husnain) & [Zain Nadeem](https://github.com/zainnadeem786)  
**License:** Proprietary Freeware (100% Free for End Users · See [`EULA.md`](../EULA.md))

---

### New Features & Fixes in v0.12.4

1. **Strict Two-Path Runtime Isolation — Chrome Extension, Edge & Firefox (`extensions/src/{protocol,background,popup,content,overlay}.ts`):**
   - **Browser Path (`Download in Browser` / `Select Quality`):** Tagged explicitly `owner: "browser"`, runs exclusively inside the browser (`chrome.downloads`, 1–8x OPFS HTTP `Range` segmentation, non-DRM HLS/DASH pure TypeScript muxing), never invokes Native Messaging (`Uvd.BrowserHost.exe`) or UDM Desktop, and always saves to browser Downloads history.
   - **Desktop Path (`Send to UDM Desktop` / Webpage Floating Video Button):** Tagged explicitly `owner: "desktop"`, enabled/shown **only** after a verified Native Messaging handshake (`desktopStatus` -> `connected`) and respecting the user setting (`floatingButtonEnabled`), immediately hidden when Desktop disconnects, and never falls back silently to browser downloads.
   - Removed legacy `auto` ambiguous engine routing and silent `chrome.downloads` interception/cancellation so terminating `Uvd.Desktop.exe` never cancels or disrupts active browser downloads.
   - Added active-playback ranking (`scanActivePlayback()` filtering tiny/ad elements and extracting duration, poster thumbnail, and resolution label) plus SPA navigation cache clearing (`playbackChanged`).

2. **IDM-Grade Desktop Background Lifecycle (`src/Core/DownloadSettings.cs`, `src/Desktop/`):**
   - Added configurable **`CloseToTray`** (`DownloadSettings.CloseToTray = true`), Settings UI toggle, richer `TrayService` active-queue status, graceful confirmation + transfer pause/checkpoint saving on explicit exit or close when disabled, and preserved single-instance tray wake/IPC continuity (`BrowserBridge` shutdown cancellation guard + HTTP/HTTPS wire validation).

3. **Adaptive Multi-Connection Parallel Range Engine (`src/Core/Engines/HttpDirectTransfer.cs`):**
   - Added 4-worker parallel `HTTP 206` Range transfer with bounded lookahead temp chunks merged strictly sequentially into verified monotonic partial prefix (`file.Length == bytes == partialSha256`) and automatic fallback to the already-open single connection stream on `200 OK` non-Range servers.
