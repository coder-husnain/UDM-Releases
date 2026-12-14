# Release v0.11.2

**Release Date:** 2026-12-15  
**Version:** `v0.11.2` (Windows x64)

## New Features
- **Video & Audio Thumbnails in Download List (`ThumbnailService`, `Transfers.axaml`, `formats.py`):**
  - Automatically retrieves and caches actual video thumbnails and audio artwork for analyzed media downloads initiated from both the Desktop app and Browser Extensions (`BrowserBridge` + `MediaWorker`).
  - Falls back automatically to FFmpeg local frame/cover extraction for completed direct media files (`VID` / `AUD`) when remote metadata did not supply artwork, and smoothly displays the clean file-type icon whenever no thumbnail exists.
- **Dynamic About Version & Release Notes (`About.axaml`, `About.axaml.cs`):**
  - Replaced static build labels in the **About** window with the live build version synchronized from `AssemblyInformationalVersion` plus embedded per-version release notes (`releases/v0.11.2.md`).
- **Per-Version Release Documentation & Automated Main-Merge Tagging:**
  - Introduced individual historical release files (`releases/v0.11.0.md`, `releases/v0.11.1.md`, `releases/v0.11.2.md`) verified by CI.
  - Updated GitHub Actions (`publish`) to automatically apply annotated version tags matching `Directory.Build.props` on `main` merges without duplicate tags or conflicts.

## Bug Fixes
- Fixed stale hardcoded `0.11.0-rc.1` version string inside the **About** window so the UI matches the running build and Git tag automatically.
- Prevented missing thumbnail hosts or slow thumbnail endpoints from stalling transfer list scrolling or competing with active download slots.
- Fixed an early-exit process leak in `App.axaml.cs` where closing the splash screen on failure, early cancel, or single-instance handoff left a headless `Uvd.Desktop.exe` process holding locks in `%LOCALAPPDATA%\Programs\UDM\app` without holding `desktop.lock`.
- Hardened the Windows NSIS installer (`Uvd.nsi`) to clear unlocked orphaned `Uvd.Desktop.exe` processes during preflight, clean failed staging temp folders (`RMDir /r "$Stage"`), and report accurate file-in-use diagnostics instead of a misleading disk space error when replacing `$INSTDIR\app`.

## Performance Optimizations
- Thumbnail loading runs off the UI thread with `SemaphoreSlim(4)` bounded concurrency, in-memory LRU caching (max 128 bitmaps), disk caching under `%LOCALAPPDATA%\Alkaism\UVD\thumbnails`, 8-second timeouts, and 2 MiB maximum remote fetch caps.

## Security Changes
- Extended [ThumbnailService.cs](src/Desktop/Services/ThumbnailService.cs) and [formats.py](src/Media/formats.py) with strict public-IP HTTP(S) `UrlPolicy` validation (blocking private/loopback/link-local SSRF targets, cookies, proxies, non-image MIME types, and symlink cache paths).
- IPC schemas ([media.schema.json](contracts/media.schema.json), [MessageValidator.cs](src/Ipc/MessageValidator.cs)) strictly validate optional `thumbnail` URLs before reaching the UI.

## Known Limitations
- Websites or direct raw file servers that omit thumbnail/artwork metadata only display extracted thumbnails after local video/audio download completes (or show the standard file-type icon when FFmpeg tools are not installed).
