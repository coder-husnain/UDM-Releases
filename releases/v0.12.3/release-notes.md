# Release v0.12.3

**Product:** Universal Download Manager (`UDM by Infolopia`)  
**Version:** `v0.12.3` (`0.12.3.0` MSIX / Windows x64)  
**Publisher:** [Infolopia](https://udm.infolopia.com/) · [contact@infolopia.com](mailto:contact@infolopia.com)  
**Developed By:** [Muhammad Husnain](https://github.com/coder-husnain) & [Zain Nadeem](https://github.com/zainnadeem786)  
**License:** Infolopia Proprietary Freeware (`EULA.md`)

### New Features & Remediation in v0.12.3

- **Priority P0 — Cross-Platform Release Verification & Atomic Publication (`.github/workflows/release.yml`, `scripts/Sign-Release.ps1`, `scripts/verify-checksums.mjs`):**
  - Resolved Run `#56` `publish` failure caused by `Sign-Release.ps1` writing CRLF line endings alongside `cut -d' ' -f1 checksums.txt` passing all 6 multi-line digests into `sha256sum --check` for `verified-setup.exe`.
  - Standardized strict UTF-8 no-BOM LF `checksums.txt`, pruned stale internal archive references from `UDM-SHA256.txt`, and reordered publication so anonymous public asset download/SHA-256 verification completes **before** publishing release promotion and updater metadata (`latest.yml`, `update-metadata.json`, `extension-metadata.json`).
- **Priority P1 — Fully Independent Chrome Extension, Segmented Downloader & Media Engine (`extensions/src/`):**
  - **Segmented Multi-Connection HTTP Downloader (`segmentedEngine.ts` + `opfsStore.ts`):** Probes HTTP `Range: bytes=0-0` support, streams 1–8 parallel connections directly to disk-backed Origin Private File System (OPFS) per-segment files, enforces `If-Range` / strong `ETag` / `Last-Modified` / `Content-Range` consistency, calculates live throughput and ETA, supports pause/resume across MV3 Service Worker suspension and browser restarts, falls back seamlessly to `chrome.downloads` on non-Range servers, and exports assembled files via a MV3 `BLOBS` offscreen document (`offscreen.html`).
  - **Standalone Non-DRM HLS / Static DASH & Pure TypeScript Container Muxer (`hlsEngine.ts` + `mediaMuxer.ts`):** Parses unprotected `.m3u8` master/media playlists (MPEG-TS & `#EXT-X-MAP` fMP4) and static `.mpd` `SegmentTemplate` streams, merges separate audio/video tracks into progressive `.mp4`, extracts `.m4a`/`.aac`/PCM `.wav` locally with **zero external WASM/CDN fetches and zero bundled GPL code**, while strictly refusing DRM (`#EXT-X-KEY` / `<ContentProtection>`) and private-IP SSRF playlist URLs.
  - **Four Clear Engine Modes (`popup.html`, `popup.ts`, `background.ts`):** `Automatic` (Browser Advanced + Desktop), `Browser Advanced (Multi + HLS)`, `Browser Direct (chrome.downloads)`, and optional `UDM Desktop`, with configurable connection counts (`1×`–`8×`).
- **Preserved Microsoft Store MSIX Integration:** Preserves assigned identity `Infolopia.UDMbyInfolopia` (`9NTM9CF21P15`, `0.12.3.0`) cleanly without touching prior `v0.12.2` release history or assets.
