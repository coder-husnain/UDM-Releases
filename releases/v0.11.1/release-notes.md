## v0.11.1 · Windows x64 Release

### What's New and Fixed in v0.11.1

- **Automatic Windows Startup (`StartupService`, Settings):** Added per-user Windows login auto-start (`Start UDM automatically when Windows starts`), enabled by default for new installations, synced cleanly without UAC prompts or duplicate entries, and configurable anytime in **Settings**.
- **Reliable Download Recovery & Automatic Resume (`RecoveryService`, `HttpDirectTransfer`, `MainViewModel`):**
  - Fixed false **Restart needed** errors on zero-byte interrupted direct downloads when staging folders already exist.
  - Persists resolved URLs, range/validator capability, and structured failure codes across crashes, unexpected shutdowns, and Windows reboots, automatically resuming eligible downloads when internet connectivity returns (**Connection lost** → **Resuming**).
- **Advanced Universal & Adult Media Compatibility (`extensions/`, `src/Media/`, `BrowserBridge`):**
  - Expanded inline player configuration extraction (`video_url`, `hls_url`, `mediaDefinitions`), signed CDN `.m3u8`/`.mpd` query sniffing, and supported adult website permalink coverage.
  - Fixed Python pipe `referrer` allowlisting (`protocol.py`), added HLS resolution fallback parsing (`formats.py`), and surfaced structured `DRM protected`, `Sign-in required`, and `Expired` diagnostics without bypassing DRM or site authentication.

---
