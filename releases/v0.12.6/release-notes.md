# Release v0.12.6

**Product:** Universal Download Manager (UDM by Infolopia)
**Version:** `v0.12.6` (`0.12.6.0` MSIX / Windows x64)
**Publisher:** Infolopia ([https://udm.infolopia.com/](https://udm.infolopia.com/)) · [contact@infolopia.com](mailto:contact@infolopia.com)
**Developed By:** [Muhammad Husnain](https://github.com/coder-husnain) & [Zain Nadeem](https://github.com/zainnadeem786)
**License:** Proprietary Freeware (100% Free for End Users · See [`EULA.md`](../EULA.md))

---

### New Features

1. **Automated Chrome Extension & Browser Companion Deployment (`BrowserDeployment`, `Browsers`, `Uvd.nsi`):** Adds deduplicated Chrome Extension, Microsoft Edge, Brave, and Mozilla Firefox profile registration with clear restart/enable guidance across supported browsers.
2. **Event-Driven Release Sync & Browser-Specific Extension Downloads (`.github/workflows/`, `website/`):** Restricts website deployment strictly to published GitHub Releases, removes 5-minute polling cron in favor of event-driven version sync, adds browser-specific extension downloads (Chrome, Edge, Firefox 140+, Brave), and routes desktop update checks through an HMAC-authenticated Hostinger `ETag`/`304` cache with ECDSA P-256 verification and signed GitHub fallback.

### Bug Fixes

1. **Cross-System Download Reliability (`MediaWorker`, `download.py`, `OutputPathPolicy`, `HttpDirectTransfer`, `WorkerLauncher`):** Automatically creates missing staging parent directories before media worker transfers, permits Windows OneDrive Cloud Files reparse tags while continuing to block symlinks/junctions, retries transient antivirus file locks during final file moves, adds IPv4-first multi-address connection fallback, and configures UTF-8 Python worker environment defaults.
2. **YouTube Analysis Speed & Companion Reliability (`extract.py`, `formats.py`, `worker.py`, `desktop-companion-extension/`):** Eliminates unnecessary browser verification prompts on the floating download button by routing analysis through the desktop backend, removes degraded `ANDROID_VR` fallback streams that caused mid-download truncation around 2.1 MB, adds short-lived `.inspect-cache` reuse, separates genuine authentication restrictions from bot-verification challenges, fixes continuous automatic detection across consecutive songs/videos, and ignores non-media webpages while handling invalidated extension contexts safely.
3. **Unique Filename Handling (`OutputPathPolicy`, `StoragePicker`):** Saves duplicate downloads as `file name (1)`, `file name (2)`, etc. instead of blocking with an "already exists" error.
4. **Unsigned Local Test Installer Startup (`IntegrityGuard`):** Keeps signed integrity verification mandatory for official signed builds (`UvdSignedPackage=true`) and any installation with manifest/signature files, while allowing unsigned local test builds to launch without missing-manifest errors.

### Improvements

1. **Liquid-Flow Progress Bar Animation (`Controls.axaml`, `Transfers.axaml`, `TransfersViewModel`):** Upgraded the desktop transfer progress bar with a smooth liquid-flow animation aligned with active, paused, completed, and failed states.
2. **Installer Component Cleanup & Source Protection (`Uvd.nsi`, `MediaInstaller.cs`, `package.ps1`, `Sign-Release.ps1`):** Moves required media tools out of the optional components checklist into a hidden mandatory step showing `"Downloading Source..."` with retry/SHA-256 verification, disables debug symbols (`-p:DebugType=none -p:DebugSymbols=false`), and compiles bundled `Media/*.py` modules into optimized (`-OO`) `.pyc` bytecode while stripping raw `.py` sources and `requirements.lock`.
