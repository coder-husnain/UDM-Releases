# Release v0.12.1

**Release Date:** 2026-12-15  
**Publisher:** Infolopia (https://infolopia.com · contact@infolopia.com)  
**Version:** `v0.12.1` (Windows x64)

## New Features
- **Chrome Extension Stabilization & Store-Ready Packaging (`extensions/`, `Uvd.BrowserHost`, `Uvd.Ipc`):**
  - Eliminated unwanted desktop launches during passive webpage `<video>`/`<audio>` inspection (`passive: true`), added single-instance launch synchronization (`Local\UDM.Launch.Guard`), and distinguished `host_missing`, `closed`, `starting`, and `disabled` states.
  - Added `chrome.storage.session` persistence so detected tab/iframe streams survive Manifest V3 service worker suspension, plus popup file-interception toggle (`#intercept`) and `Content-Disposition` filename enrichment.
  - Added signed ECDSA P-256 Chrome extension update checking (`extension-metadata.json`), SemVer anti-downgrade validation, trusted URL & extension ID verification, and clean Chrome Web Store package output (`UDM-Chrome-Extension.zip`).
- **Official Infolopia Publisher Identity & Developer Attribution:**
  - Standardized **Infolopia** (`https://infolopia.com`, `contact@infolopia.com`) across the Windows desktop UI, NSIS installer, extension manifests/popup, privacy policy, website, and documentation, alongside developer credits for **Muhammad Husnain** and **Zain Nadeem**.

## Bug Fixes
- Fixed cross-thread UI inspection in `MainWindow.ReviewAsync` by dispatching `DataContext` checks safely onto `Dispatcher.UIThread` while awaiting startup recovery completion.
- Normalized extension popup sender verification so extension pages in tabs and popups authenticate cleanly without opening web-page origins.
- Removed stale `UvdNative.dll` user prompts and deprecated the unshipped `src/Native` C++ module in consumer documentation.

## Security Changes
- Added DNS-resolution socket `ConnectCallback` public-IP SSRF enforcement and stricter batch-path character filtering in `UpdateService.cs`.
- Expanded `IntegrityGuard` (`uvd.integrity.json`) to cover `Media/protocol.py`, `Media/requirements.lock`, packaged Python 3.14 runtime binaries, and all `Browsers/**/*` extension assets.
- Hardened `scripts/Sign-Release.ps1` and `.github/workflows/release.yml` with `-RequireAuthenticode`, `-ExpectedPublisherSubject`, ephemeral `Cert:\CurrentUser\My` thumbprint signing (avoiding CLI password exposure), RFC 3161 timestamp checks, and zero-SHA extension metadata refusal.

## Known Limitations
- Windows executables and `UDM-Setup-x64.exe` remain unsigned (`Unknown Publisher` prompt) until trusted OV/EV or SignPath/MSIX signing credentials are provisioned.
- Consumer Chrome Web Store auto-updates await Chrome Web Store Dashboard submission and Google review.
