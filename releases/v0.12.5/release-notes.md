# Release v0.12.5

**Product:** Universal Download Manager (UDM by Infolopia)
**Version:** `v0.12.5` (`0.12.5.0` MSIX / Windows x64)
**Publisher:** Infolopia ([https://udm.infolopia.com/](https://udm.infolopia.com/)) · [contact@infolopia.com](mailto:contact@infolopia.com)
**Developed By:** [Muhammad Husnain](https://github.com/coder-husnain) & [Zain Nadeem](https://github.com/zainnadeem786)
**License:** Proprietary Freeware (100% Free for End Users · See [`EULA.md`](../EULA.md))

---

### New Features

1. **Zero-Dependency Desktop & Chrome Extension Integration:** The standalone browser extension (Chrome Extension, Microsoft Edge, and Firefox) now distinguishes an installed Desktop host from a missing one—automatically enabling the webpage floating video button and desktop actions when Desktop is installed, while displaying a **Get Desktop App** button (`https://udm.infolopia.com/downloads`) when uninstalled, with zero desktop dependency for standalone browser downloads.
2. **Dedicated View Downloads Modal & 24-Hour Persistent Saving:** Replaced inline extension download lists with a **View Downloads** modal separating **Active** and **Completed** transfers, displaying file type badges, speed, ETA, and 24-hour OPFS retention so completed files can be saved again anytime within 24 hours without re-downloading.
3. **Extension Light / Dark / System Theme Selector:** Added header theme switching aligned with the UDM Desktop color palette and persisted across browser sessions.
4. **Intelligent Automatic Engine Selection (`EngineSelector` & `MAIN`-World Stream Hook):** Added automatic URL, header, and playback-request analysis across Desktop (`HttpDirectTransfer`, `NativeTransfer`, `Aria2Transfer`, `MediaWorker`) and Extension (`auto` mode + `mainHook.ts` + generic HLS/DASH manifest fallback), respecting DRM and website authentication policies.
5. **Individual Removal in Desktop Needs Attention:** Added per-item **Remove** buttons with confirmation to failed, interrupted, and restart-required entries without disturbing unrelated files or download records.

### Improvements

1. **Rich What's New Presentation (`ReleaseNotesView`):** Upgraded release notes rendering across **About** and update modals with structured typography, section badges, metadata cards, and clickable links.

### Bug Fixes

1. **Background & Connection Interruption Recovery:** Fixed stale byte tracking in `DownloadCoordinator`, added a 30-second per-read stall timeout in `HttpDirectTransfer`, added segmented HLS/DASH resume checkpoints, fixed tray/hidden window inspection flows, and introduced an automatic **2-minute internet connection recovery window** that resumes from verified byte positions instead of failing immediately.
