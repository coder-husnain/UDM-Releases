# Release v0.12.2

**Product:** Universal Download Manager (`UDM by Infolopia`)  
**Version:** `v0.12.2` (`0.12.2.0` MSIX / Windows x64)  
**Publisher:** Infolopia ([https://udm.infolopia.com/](https://udm.infolopia.com/))  
**Support:** [contact@infolopia.com](mailto:contact@infolopia.com)  
**Developed By:** [Muhammad Husnain](https://github.com/coder-husnain) & [Zain Nadeem](https://github.com/zainnadeem786)

### New Features & Changes in v0.12.2

- **Independent Browser & Chrome Extension Engine (Chrome, Edge, Firefox):**
  - Functions completely standalone without UDM Desktop or Native Messaging via browser-native `chrome.downloads` / `downloads` management (direct HTTP/HTTPS transfers, live progress polling, pause/resume/cancel/retry, open file/show in folder, completion/failure notifications, and persistent MV3 history across service-worker restart).
  - Adds an explicit **Download Engine Mode** selector (`Automatic`, `Browser only`, `UDM Desktop`) with safe desktop-to-browser fallback and strict duplicate-interception prevention.
  - Clearly distinguishes browser-only capabilities from desktop-enhanced features (`yt-dlp` extraction, FFmpeg remuxing, multi-connection/chunked desktop transfers) and adds privacy-respecting error states.
- **Official Microsoft Store MSIX Integration (`Infolopia.UDMbyInfolopia`):**
  - Adds Store-compatible MSIX packaging (`AppxManifest.xml`, `scripts/package-msix.ps1`, visual assets, Store `0.12.2.0` versioning) preserving side-by-side compatibility with the standalone NSIS installer.
  - Adds runtime distribution-channel detection (`DistributionChannel`: `Msix`, `Nsis`, `Portable`) to automatically disable self-updating and HKCU `Run` registry mutations under Microsoft Store MSIX packages.
- **GitHub Release Pipeline & Checksum Completeness:**
  - Eliminated CI `NETSDK1004` error annotations during release metadata signing by restoring `Uvd.Core` cleanly before `--no-restore` builds.
  - Publishes complete `checksums.txt` across `UDM-Setup-x64.exe`, `UDM-Chrome-Extension.zip`, `UDM-Edge-Extension.zip`, `UDM-Firefox-Extension.zip`, `EULA.md`, and `LICENSE`, verified both pre-flight and post-publication, alongside isolated MSIX Store CI artifacts.
- **Proprietary Freeware Licensing & Third-Party Audit:**
  - Transitioned product licensing from Apache-2.0 to Infolopia Proprietary Freeware (`EULA.md`, `LICENSE`) while maintaining complete third-party open-source attribution (`docs/Third-Party-Notices.md`, `docs/THIRD_PARTY_LICENSE_AUDIT.md`, `docs/SBOM.json`) and strict unbundled boundaries for external optional GPL tools (FFmpeg, aria2).
