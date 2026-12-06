# Changelog

All notable changes to **Wraith Privacy Browser** are documented here.

---

## `[1.0.0]` — 2026-12-06 (Initial Public v1.0 Release)

### Fixed & Polished for Launch
- **First-Launch Blank Screen Fix**: Fixed `CreateTabInternal` in `MainForm.cs` skipping initial navigation when `wrappedReady` was passed to `BrowserTab`; verified first-run `wraith://welcome` (`SetupPage`) and standard `wraith://home` (`WraithStartPage`) render full DOM immediately on cold startup.
- **Calm Navigation Architecture**: Decluttered the New Tab top bar down to **Vibe & BG** and **Settings**, routing **Fun Studio**, **Arcade**, **Setup Guide**, **Extensions**, **Toolbox**, and **Policies** cleanly into the **3-dot menu (`⋮`)** (`Vibe & New Tab Backdrop` + `Tools, Fun & Checks`).
- **Cleaner UI Copy**: Removed broken/unwanted visible shortcut key tags across menus, tooltips, modals, Shield Popup, Toolbox, Fun Studio, Settings, Vault, Boss Screen, and DevTools, turning Tools Tab 5 into clickable **1-Click Workspace Actions**.

### Added
- **Fun & Feel Studio (`wraith://fun` / `!fun`)**: 10 browser themes, 8 accent colors, 9 New Tab backdrops (including live *Starfield*, *Synth Rain*, *Radar Sweep*, and *CRT Wave* canvases), Layout & Gestures, Decoys & Locks, Web Audio synth FX, Comfort Page Typography, Clutter-Cutter, and Custom `!Bangs` Studio.
- **Breakroom Arcade (`wraith://arcade` / `!arcade`)**: 5 zero-network offline mini-games (*Tracker Invaders*, *Neon Snake*, *Cipher 2048*, *Minesweeper*, *Privacy WPM Race*) + toggleable synth FX.
- **Desktop Workspace Ergonomics**:
  - Side-by-side **Split View** with draggable divider
  - **Vertical Tabs Sidebar** rail with container badges & burn countdowns
  - Non-focus-stealing **Tab Hover Preview Card**
  - Auto-hiding **Audio Deck** toolbar pill
  - **Right-Click Drag Mouse Gestures** (opt-in)
  - **Clean Viewport Screenshot** (live `CapturePreview` -> RAM `ExifScrubber.ScrubBytes` -> Clipboard + `Pictures\Wraith Screenshots\*-clean.png`)
  - **Undo Last Zap**, **Page Highlighter Pen**, **Per-Site RAM Notes**, **Zero-JS C# Reader** button, **YouTube Playback Speed + A-B Loop + De-Clickbait + Auto-Theater**, multi-skin **Boss Key** (4 skins) & **Idle Lock** (3 skins), and dramatic **Panic Nuke** flash banner.
- **Toolbox & Identity Enhancements**:
  - **Identity Page**: Interactive **Decoy Persona Spin Wheel** roulette.
  - **Tools Page**: **QR Art Tint** selector + **Tab 6 (`Color, Dev & Dice`)** featuring WCAG Contrast & Gradient Lab, Unix Epoch & Regex Tester, WebCrypto Dice & Coin flipper, and offline Password Crack-Time Estimator.
- **Start Page Enhancements**: Emoji/badge tile support (`Title|URL|Badge`) + tile reorder controls, optional **Pomodoro Focus Timer**, and **Session Snoops Swatted Leaderboard & Milestones**.
- **Extensions Manager (`wraith://extensions` / `!ext`)**: Full Chrome MV3 (`.crx`, `.zip`, unpacked folders) and Firefox MV3 (`.xpi`) adapter (`ExtensionManager.cs`) with WebView2 `AreBrowserExtensionsEnabled` integration.
- **Core Privacy & Hardening Foundation**:
  - `AdBlockEngine.cs` (`25,520+` rule engine + CDP injection + YouTube/BotGuard/OAuth/CAPTCHA coherence + SponsorBlock)
  - `AntiFingerprint.cs` (`Standard` / `Aggressive` / `Nuclear`, Chaos Mode, Strict Fonts, WebRTC/LAN Scan Guard)
  - `VaultStore.cs` (`WRV1` PBKDF2-HMAC-SHA256 + AES-256-CBC + HMAC-SHA256 bookmark store)
  - `ExifScrubber.cs` (lossless JPEG & PNG metadata stripper for files and byte buffers)
  - `HardenedRuntime.cs` (ephemeral `%TEMP%\Wraith_*` shredding, SSD Saver caches, `EmptyWorkingSet` trimmer)
  - Full built-in `wraith://devtools`, `wraith://shield`, `wraith://compare`, `wraith://transparency`, `wraith://security`, `wraith://storage`, `wraith://features`, and `wraith://legal`.
- **Single-File Binary & Installer**: `MakeAssets.cs` string packer + `build.ps1` (`576.0 KB` app) + `build_setup.ps1` (`384.0 KB` setup executable).
