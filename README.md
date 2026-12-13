<div align="center">

# WRAITH Privacy Browser (`v1.0.0`)

**Zero-dependency Windows privacy browser — forged in native C# (`.NET Framework 4.8`), packing a 25,500+ rule adblocker, surgical anti-fingerprinting, ephemeral storage shredding, a zero-ping offline updater, Chrome & Firefox MV3 extensions, and its own offline arcade into `< 600 KB`.**

[![Download v1](https://img.shields.io/badge/Download-WraithBrowserSetup.exe%20%28384%20KB%29-10B981?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser/releases/download/browser/WraithBrowserSetup.exe)
[![Offline Updater](https://img.shields.io/badge/Updates-Zero--Ping%20Offline%20Dropper-10B981?style=for-the-badge)](HOW_WE_UPDATE.md)
[![Release v1](https://img.shields.io/badge/Release-v1%20Notes-34D399?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser/releases/tag/browser)
[![Platform](https://img.shields.io/badge/Windows-x64-0078D6?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser)
[![Runtime](https://img.shields.io/badge/.NET%20Framework-4.8%20Native%20COM-512BD4?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser/blob/main/ARCHITECTURE.md)
[![Tests](https://img.shields.io/badge/Verified%20Checks-346%2F346%20PASS-10B981?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser/blob/main/BENCHMARKS_AND_TESTING.md)
[![Deps](https://img.shields.io/badge/External%20Deps-Zero%20NuGet%20%2F%20Zero%20npm-F59E0B?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser/blob/main/BUILD_AND_INSTALLER.md)

[Download Installer (384 KB)](https://github.com/omfghello/wraith-privacy-browser/releases/download/browser/WraithBrowserSetup.exe) · [**How We Update (Zero-Ping)**](HOW_WE_UPDATE.md) · [Release Notes v1](https://github.com/omfghello/wraith-privacy-browser/releases/tag/browser) · [Architecture](https://github.com/omfghello/wraith-privacy-browser/blob/main/ARCHITECTURE.md) · [Shields & AdBlock](https://github.com/omfghello/wraith-privacy-browser/blob/main/SHIELDS_AND_ADBLOCK.md) · [Anti-Fingerprinting](https://github.com/omfghello/wraith-privacy-browser/blob/main/ANTI_FINGERPRINTING.md) · [Fun Studio & Arcade](https://github.com/omfghello/wraith-privacy-browser/blob/main/FUN_AND_ARCADE.md) · [Tools & Vault](https://github.com/omfghello/wraith-privacy-browser/blob/main/TOOLS_AND_VAULT.md) · [Extensions Guide](https://github.com/omfghello/wraith-privacy-browser/blob/main/EXTENSIONS_GUIDE.md)

</div>

---

## How We Update (Zero-Ping Offline Updater)

**Wraith never phones home or checks servers in the background.** Updates happen 100% under your control via our built-in offline dropper:

> **Grab a new release -> Open `wraith://update` (or `!update` / Settings -> Offline Updater) -> Drag & drop `WraithBrowserSetup.exe` or `WraithBrowser.exe` -> Review the SHA-256 checksum & click *Apply Update & Relaunch*.**

- **Zero Telemetry / Zero Polling**: `--disable-component-update` stays enforced and zero update requests ever leave your PC.
- **Verified Before Swap**: Inspects x64 PE32+ GUI & `.NET` metadata headers, checks authentic Wraith payload markers, and verifies SHA-256 locally before touching disk.
- **Keeps Your Vault & Settings Safe**: Updates either installed copies (`--silent --launch --wait-pid`) or portable EXEs (`rename-while-locked` + auto-cleanup) without wiping your encrypted `WRV1` bookmarks, config, or extensions.

**[Read the full How We Update Guide (`HOW_WE_UPDATE.md`) ->](HOW_WE_UPDATE.md)**

---

# Changelog

All notable changes to **Wraith Privacy Browser** are documented here.

---

## `[3.0.0]` — 2026-12-12 (Security Hardening, Built-In Pentest Report & Verification Audit)

### Security Hardening (All 11 Pentest Findings Remediated)
- **Token-Authenticated WebView2 IPC & Scheme Boundaries (`H-01`, `L-03`)**: Bound per-tab CSPRNG `@W:<_ipcToken>|` authentication (checked via constant-time comparison) to `WRAITH_CHALLENGE_DETECTED`, `WRAITH_PROBE:`, `WRAITH_CON:`, `WRAITH_AUDIO:`, and `WRAITH_HOVER:`; locked `window.__wraithDisarmChallenge` non-configurable/non-writable behind a separate SHA-256 `ComputeDisarmToken`; gated Zapper with single-use `_zapNonce` and CSS allowlists; enforced `HasSameTopOrigin`, exact URL matching on interstitial overrides, `about:blank`/`data:` origin checks on `AuxHostPanel`, and cross-scheme navigation/popup blocking from web pages toward `wraith://` or `file://`.
- **SSRF, Loopback, IPv4-Mapped IPv6, CGNAT & SOCKS Fail-Closed Guards (`H-02`, `H-04`, `M-04`)**: Extended `PrivacyRules.IsPrivateOrLanHost` to unwrap IPv4-mapped IPv6 (`[::ffff:127.0.0.1]`) and block CGNAT (`100.64.0.0/10`); added `HasSocksProxy` and `IsUnsafeHttpFetchTarget` across `TextReaderEngine`, Cookie-free Hover Unshortener (`UnshortenCookieFreeAsync`), `StartCleanDownload`, and custom `FilterUpdater` URLs; enforced manual redirect-hop checks and zero-packet Grabify extraction.
- **Reader Mode XSS Sanitizer & Strict CSP (`H-04`)**: Upgraded `TextReaderEngine.SanitizeHtml` with multi-pass fixed-point tag stripping (`<scr<script>ipt>`), slash/whitespace event-handler removal, decoded `http`/`https`/`#` link allowlisting, `10 MB` read cap, strict `<meta http-equiv='Content-Security-Policy'>` (`default-src 'none'`; `base-uri 'none'`), and forced `_settings.put_IsScriptEnabled(0)` in `LoadTextOnlyAsync`.
- **Offline Updater CLI & Authenticode Parity (`H-03`)**: Restricted `--cleanup-old=` to `.old` files beside the active binary and `--self-install-to=` to existing `WraithBrowser.exe` folders; added Win32 `WinVerifyTrust` Authenticode inspection with anti-downgrade signature matching, `Major >= 2` Wraith publisher metadata checks, and explicit SHA-256 confirmation for unsigned updates.
- **UI Escape Hardening, Proxy Validation, Clean Downloads & Extensions (`M-01`, `M-02`, `M-03`, `M-04`, `L-01`, `L-02`)**: Escaped `<`/`>`/`&` in `PrivacyTelemetry.JsonString` and Legal audit receipts, sanitized custom backdrop CSS in `WraithStartPage`, converted local inspector/popup buttons to HTML-encoded `data-*` attributes, added `TryValidateProxyServer` across settings and Chromium CLI flags, bounded Clean Downloads (`64 MB`) with NTFS `:Zone.Identifier` (`ZoneId=3`), capped extension archives (`64 MB` file, `2,500` entries, `32 MB`/entry, `128 MB` total), rejected malformed ABP rule hosts, and guarded `window.SharedWorker` under `BlockServiceWorkers`.

### Added & Updated
- **Built-In Pentest Report (`wraith://pentest`, `wraith://legal?section=pentest`, `!pentest`, `!hardening`)**: Added an organized **Pentest Report** tab inside the Legal Center featuring KPI summary cards, plain-English scope breakdown, severity-filterable `H-01`–`L-03` findings matrix, live config security posture table, and verification links across Settings and Policies menu.
- **Extreme-Depth Test Logging & Regression Suite (`tests\VerifyWraith.cs`)**: Added Section 18 regression checks + live `sec-probe.test` and `wraith://pentest` WebView2 probes plus `tests\logs\verify-wraith-latest.log` forensic telemetry reporting.
- Bumped assembly, installer (`WraithBrowserSetup.exe`), updater (`OfflineUpdater.CurrentVersion`), Legal Center, and tests to **`3.0.0`** (`WraithBrowser.exe` `1,048.5 KB` / `1,073,664` bytes; `WraithBrowserSetup.exe` `517.5 KB` / `529,920` bytes; `495 / 495` `VerifyWraith` checks passing).

---

## `[2.0.0]` — 2026-12-09 (Persona Forge, Persistent Logins & Power-User Update)

### Added
- **Opt-In Persistent Logins & Cookie Keep-Alive (`PersistSessionData`)**: Added `Settings -> Session -> Keep Cookies & Saved Logins Across Restarts` (default `false` / ephemeral `--inprivate` `%TEMP%\Wraith_*`). When toggled ON, Wraith omits `--inprivate`, stores session cookies/logins in `%LOCALAPPDATA%\WraithBrowser\PersistentSession`, preserves logins across exits, identity rotations (`NEW_IDENTITY`), preset switches, and Panic (`Ctrl+Shift+X`), and provides an explicit **Wipe Saved Logins** control (`CLEAR_PERSISTENT_SESSION`).
- **Custom Persona Forge & Hardware Generator (`wraith://identity` / `!forge` / `!persona`)**: 12 archetypes, custom OS/Vendor/CPU/RAM/Touch/DPR/Screen/WebGL/Timezone/User-Agent overrides, 3 randomizer dice modes, and raw spec import/export synced across HTTP headers and JS probes.
- **Color-Coded Named Persona Containers**: `Burner`, `Shopping`, `Work`, `Anon`, and `Obsidian` containers with tab badges, colored status dots, and isolated persona/seed overrides.
- **Live Fingerprinting Radar HUD & Spy X-Ray (`LiveFingerprintRadar`, `SpyXRayOverlay`, `Ctrl+Shift+U`)**: Real-time probe & Chaos decoy toast (auto-disarms cleanly on verification challenges) plus hidden `1x1` pixel/iframe/ping highlighter.
- **Vim Navigation & Link Hints (`VimNavigationEnabled`, `Ctrl+Shift+H`)**: Keyboard scrolling (`j`/`k`/`d`/`u`/`gg`/`G`/`H`/`L`) and `f`/`F` letter-badge link hints.
- **Per-Domain Auto-Preset Matrix (`DomainPresetRules`)**: Per-host automatic preset/shield switching (`host=Preset|Mode`) without mutating global defaults.
- **Custom Micro-Userscripts & Per-Site CSS (`CustomUserscripts`)**: Persistent `@match`/`@css`/`@js` snippets via `wraith://fun`, guarded against challenge/CAPTCHA pages.
- **Proxy / Tor & Leak Self-Audit Dashboard (`wraith://audit` / `!leak` / `!proxy` / `!circuit`)**: Async proxy/Tor TCP reachability + DoH latency probe paired with live WebRTC/LAN/Grabify self-tests.
- **Absurd Chaos Lab (40+ Controls), YouTube Zen & 10 Secret Easter Egg Routes**: Expanded Chaos Goblin decoys, YouTube distraction filters, `wraith://priva` heritage exhibit, playable `wraith://dino`, `wraith://teapot`, `wraith://furby`, `wraith://matrix`, `wraith://secrets` (7-tap logo unlock), live omnibox pranks (`!roll`, `!flip`, `!party`), and Arcade Konami Triple Laser (`[KONAMI TRIPLE LASER]`).

### Updated & Verified
- **Safe Location & Ad-ID Cookie, Storage & Beacon Poisoning (`PoisonLocationAndAdCookies`)**: Added selective HTTP `Cookie` header (`PrivacyRules.PoisonCookieHeader`), JS `Document.prototype.cookie`, `Storage.prototype` (`localStorage`/`sessionStorage`), and same-origin `navigator.sendBeacon` poisoning for location keys (`lat`, `lon`, `zip`, `city`, embedded JSON/query payloads) and ad-IDs (`_ga`, `_fbp`, `_gcl_*`, `idfa`, `gaid`, `ajs_anonymous_id`), with strict auth/OAuth/CSRF/JWT/cart/route/theme safety guards.
- **Multi-Provider CAPTCHA & Cloudflare Engine Coherence**: Added CDP `Emulation.setUserAgentOverride` (`userAgentMetadata`) in `BrowserTab` so Web Workers, iframes, and Window share native Chrome `NavigatorUAData` (`instanceof NavigatorUAData`, zero Edge/WebView2 brands); forced Chrome UA & high-entropy Client Hints across `ShouldForceChromeIdentity` / marked challenge pages; expanded allowlists & disarm to cover Google reCAPTCHA, GeeTest, AWS WAF, Vercel Security, Arkose, and hCaptcha alongside Cloudflare (`__CF$cv$params`, `#challenge-form`, `#challenge-running`, inherited `about:blank` child frames); and added generation-tracked `ShieldAddCallback` registration in `BrowserTab.SyncShieldScript`.
- Streamlined the `wraith://home` Start Page (collapsed `Quick !Bangs & Pages` drawer, uniform tiles, unified **Bottom Dock**) and reorganized `wraith://settings` into 3 clean sidebar groups with collapsible `<details class='adv'>` drawers and 3-column search selection.
- **Cloudflare Real-World Coherence & Native Restoration**: Matched real Chromium GREASE brand (`Not/A)Brand` v`8` on `159`), full runtime build (`159.0.4402.55`), and OS `platformVersion`, synchronized CDP User-Agent/Timezone overrides before challenge triggers, scoped third-party Client-Hint stripping and `FunFeaturesHelper` / `__wraithFx` cleanup away from challenge frames, preserved/restored native `RTCPeerConnection`, `Clipboard`, `console`, and `HTMLElement.prototype.style` on disarm, and kept `speechSynthesis` enabled outside Ghost/UltraLight modes.
- **IMDb / Amazon Adblock Hardening**: Fixed wildcard matching for IMDb/Amazon creative & SafeFrame paths (`/*`), added `apstag` non-blocking safe stub and CNAME/ad-host rules without blocking Next.js bundles or movie posters, and added IMDb DOM/`:has()` container-collapse selectors.
- **Adblocker Overhaul & 5-Source FilterUpdater (`AdBlockEngine`, `WebView2Interop`, `AntiFingerprint`, `FilterUpdater`, `LegalPage`)**: Expanded built-in coverage to `1,311` network rules (`1,207` hosts + `104` patterns + `44` exceptions via compact `AddHostPack` UTF-8 packs) spanning global ad exchanges, native/video/popunder networks, CNAME trackers, edge telemetry (`mPulse`, `Fastly`, `Quantum Metric`, `SpeedCurve`, Vercel/Datadog/New Relic RUM), analytics URI paths (`/g/collect`, `/matomo.php`, `/piwik.php`, `/_vercel/*`), and device telemetry; kept `$third-party` SaaS services (`sentry.io`, `segment.com`, `trustarc.com`, `plausible.io`) and `amazon-adsystem.com` (`apstag.js` `noopjs`) out of blanket CDP aborts while enforcing 3P `fetch`/`XHR` rejection in `AntiFingerprint` and `AbortedBlockStream` (`onerror`) for non-redirect `Script` blocks; expanded cosmetic ad baits (`div.ad`, `div.ads`, `div.sponsor`, `.advert`, `.google-ad`, `.banner-728x90`, `.textAd`, `#ad-300x250`, etc.); upgraded `FilterUpdater` to 5 deduped upstream lists (`uAssets` Quick Fixes + Privacy, Peter Lowe, OISD Small, HaGeZi Multi PRO, `140,000`-rule cap); verified `100%` (`37/37`) on `adblocktesters.com`, `83%` (`53/53` ads, `42/42` telemetry, `8/8` control) built-in offline on `blockmeter.io/de/`, and `100%` Edge/Server (`9/9`) + `100%` Cosmetic (`15/15`) + `63%` (`20/32`) random sample on `whox.com/ad-blocker-test`.
- Bumped assembly, installer, and updater versions to `2.0.0` (`WraithBrowser.exe` `1,022.5 KB` / `1,047,040` bytes, Shannon entropy `6.375`; `WraithBrowserSetup.exe` `498.0 KB` / `509,952` bytes; `455 / 455` `VerifyWraith` assertions passing).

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


## Why Wraith Exists

Most "lightweight" browsers ship `200 MB`+ Electron shells, silent background updaters, crash telemetry, synced ad-IDs, and cluttered chrome.

**Wraith flips the table:**
- **Tiny footprint, zero bloat**: The full compiled desktop browser (`WraithBrowser.exe`) weighs **`592.0 KB`** (`576.0 KB` on `v1` Release), and the standalone installer ([`WraithBrowserSetup.exe`](https://github.com/omfghello/wraith-privacy-browser/releases/download/browser/WraithBrowserSetup.exe)) is **`384.0 KB`** (`394.0 KB` with the built-in Offline Updater). Zero NuGet packages, zero Node/npm bundles, zero background services.
- **Uses the WebView2 engine Windows already has**: Direct Win32 COM interop against `EmbeddedBrowserWebView.dll` with aggressive Chromium privacy/telemetry flags stripped and hardened before startup.
- **Sessions vanish on close**: Every tab room runs inside an ephemeral `%TEMP%\Wraith_<id>` directory that gets **shredded automatically** when you close Wraith, roll a new disguise, or smash **Panic Nuke**.
- **Works out of the box without breaking YouTube or logins**: Blocks ads, trackers, Midroll/Ad-Break JSON, cookie nags, and snoop scripts cleanly while keeping BotGuard attestation, OAuth, Google/Cloudflare challenges, and `googlevideo` streaming rock-solid.
- **Actually fun to live in**: 10 custom themes, 8 neon accents, animated live New Tab backdrops, **Vertical Tabs**, **Split View**, a **6-tab Privacy Toolbox**, a **Decoy Persona Spin Wheel**, and a full **5-game Breakroom Arcade** — tucked neatly inside dedicated `wraith://` pages so the toolbar stays calm!

---

## What's Inside v1.0

| Area | Highlights | Guide |
|---|---|---|
| **Shields & AdBlock** | **25,520+ compiled rules** in ~22 ms, ABP/uBO filters (`$script`, `$third-party`, `domain=`, `@@`), YouTube multi-layer ad pruning + SponsorBlock, 45+ tracking param stripper, Visual Element Zapper + Undo | [SHIELDS_AND_ADBLOCK.md](https://github.com/omfghello/wraith-privacy-browser/blob/main/SHIELDS_AND_ADBLOCK.md) |
| **Anti-Fingerprinting** | Session-seeded Canvas / WebGL / Audio noise, **Chaos Mode**, **Strict Font Masking**, **5 Device Personas** + Spin Wheel, WebRTC IP leak blocker, LAN/localhost scan guard (`BlockLanScanning`), smart UTC lock | [ANTI_FINGERPRINTING.md](https://github.com/omfghello/wraith-privacy-browser/blob/main/ANTI_FINGERPRINTING.md) |
| **Extensions Engine** | Load unpacked folders, Chrome **`.crx` / `.zip`**, and **Firefox MV3 `.xpi`** (auto-strips Gecko metadata, merges background scripts into `_wraith_sw.js`, injects `browser.*` -> `chrome.*` shim!) | [EXTENSIONS_GUIDE.md](https://github.com/omfghello/wraith-privacy-browser/blob/main/EXTENSIONS_GUIDE.md) |
| **Tools & AES-256 Vault** | **6-tab `wraith://tools`** (Burner Personas, Password/Luhn/TOTP 2FA, Lossless EXIF Scrubber, SHA-256/512 Hasher, Tintable QR Maker, Batch URL Audit, JWT/Zero-Width Scanner, WCAG/Cron/Regex/Dice Lab) + **WRV1 PBKDF2/AES-256-CBC/HMAC Vault** | [TOOLS_AND_VAULT.md](https://github.com/omfghello/wraith-privacy-browser/blob/main/TOOLS_AND_VAULT.md) |
| **Fun & Ergonomics** | `wraith://fun` studio, `wraith://arcade` (Invaders, Snake, 2048, Minesweeper, Privacy WPM Race), **Split View**, **Vertical Tabs**, **Right-Drag Mouse Gestures**, **4 Boss Key Skins**, **3 Idle Lock Skins**, **Clean EXIF-Free Viewport Screenshots**, **Zero-JS C# Reader** | [FUN_AND_ARCADE.md](https://github.com/omfghello/wraith-privacy-browser/blob/main/FUN_AND_ARCADE.md) |
| **Transparency & RAM** | Zero disk-cache SSD Saver, Ultra-Light RAM trimmer, `EmptyWorkingSet` working-set cleaner, every Chromium flag & compatibility rule auditable live inside `wraith://transparency` & `wraith://compare` | [TRANSPARENCY_AND_STORAGE.md](https://github.com/omfghello/wraith-privacy-browser/blob/main/TRANSPARENCY_AND_STORAGE.md) |

---

## Built-In Command Universe (`wraith://` & `!Bangs`)

Pop any of these straight into the address bar, New Tab search, or open them from the **3-dot menu (`⋮`)**:

| Route / `!Bang` | Page Name | What It Does |
|---|---|---|
| `wraith://home` / `!home` | **New Tab** | Clean search, quick `!Bangs`, emoji-badged pinned tiles, **Vibe & BG** customizer, optional Pomodoro timer & Session Snoops Leaderboard |
| `wraith://welcome` / `!setup` | **Setup Guide** | Interactive 6-step onboarding + privacy quiz + live probe diagnostics |
| `wraith://fun` / `!fun` | **Fun & Feel Studio** | All 10 themes, 8 accents, 9 backdrops, Vertical Tabs, Split View, Gestures, Boss/Lock skins, Sound FX, Page Mods & Custom `!Bangs` |
| `wraith://arcade` / `!arcade` | **Breakroom Arcade** | 5 offline mini-games in pure RAM (*Tracker Invaders*, *Neon Snake*, *Cipher 2048*, *Minesweeper*, *WPM Race*) |
| `wraith://tools` / `!tools` | **Privacy Toolbox** | 6 tabs of offline utilities: IDs, Luhn, TOTP, EXIF, SHA-256, QR Art, JWT, AES-GCM Text Seal, WCAG Contrast, Regex, Dice & Crack-Time Lab |
| `wraith://extensions` / `!ext` | **Extensions** | Install Chrome `.crx` / `.zip`, Firefox `.xpi`, or unpacked folders & manage runtime status |
| `wraith://identity` | **Disguise Lab** | Live probe dashboard + **Decoy Persona Spin Wheel** roulette |
| `wraith://vault` / `!vault` | **Secret Vault** | PIN-encrypted bookmarks (PBKDF2-HMAC-SHA256 + AES-256-CBC + HMAC) |
| `wraith://settings` / `!settings` | **Full Settings** | Granular filter lists, presets, DoH (`Quad9` / `Cloudflare` / `Mullvad`), Tor/SOCKS5 proxy, Eco/SSD Saver |
| `wraith://update` / `!update` | **Offline Updater** | Zero-ping local `.exe` dropzone/picker with PE + SHA-256 verification & instant swap/relaunch |
| `wraith://transparency` / `!transparency` | **Transparency Audit** | Inspect exact Chromium CLI flags and BotGuard/OAuth disclosure policy |
| `wraith://compare` / `!compare` | **Browser Showdown** | Side-by-side matrix comparing Wraith vs Chrome, Edge, Firefox, Brave, LibreWolf & Mullvad |

---

## Quick Start

### Option A: Download the Windows Installer (`v1` Release)
- **Installer (`384 KB`)**: [**Download `WraithBrowserSetup.exe`**](https://github.com/omfghello/wraith-privacy-browser/releases/download/browser/WraithBrowserSetup.exe) directly from [**Release `v1`**](https://github.com/omfghello/wraith-privacy-browser/releases/tag/browser).
- Runs cleanly on Windows 10/11 (x64) with Microsoft Edge WebView2 Runtime installed, sets up `WraithBrowser.exe` (`576.0 KB`), registers optional `wraith://` handler & shortcuts, and includes built-in `--uninstall` / `--wipeuserdata` cleanup ([`BUILD_AND_INSTALLER.md`](https://github.com/omfghello/wraith-privacy-browser/blob/main/BUILD_AND_INSTALLER.md)).

### Option B: Build from Source in 3 Seconds (No Visual Studio Required!)
All you need is Windows' built-in `.NET Framework 4.8` C# compiler (`csc.exe`):

```powershell
# Build standalone portable WraithBrowser.exe (~576 KB)
powershell -ExecutionPolicy Bypass -File .\build.ps1

# Build both WraithBrowser.exe and compressed WraithBrowserSetup.exe (~384 KB)
powershell -ExecutionPolicy Bypass -File .\build_setup.ps1

.\bin\WraithBrowser.exe
```

---

## Verified Numbers (`v1.0.0`)

Every core shield, WebView2 lifecycle, extension adapter, and UI flow is tested continuously in `tests/VerifyWraith.cs` and the live harness suite ([`BENCHMARKS_AND_TESTING.md`](https://github.com/omfghello/wraith-privacy-browser/blob/main/BENCHMARKS_AND_TESTING.md) · [**Score Progression Log**](BENCHMARK_PROGRESSION.md)):

- **`346 / 346` assertions passing** (`PASS=346 FAIL=0`, exit code `0`) including live WebView2 execution & offline updater verification
- **Public privacy & adblock gauntlet**: **`130 / 130`** on TurtleCute (up from `20 / 130`), **`98`** on SuperAdblockTest (`475 / 482`, up from `66`), **Randomized Fingerprint** on EFF Cover Your Tracks (`Paranoia`), **`398 / 431` (`0 Critical`)** on BrowserAudit, **`7 / 6`** strict font leaks on BrowserLeaks (down from `117 / 82`), and **`25.8 ± 1.4`** on Speedometer 3.1 (up from `19.5`)
- **AdBlock compiler**: `25,520` rules compiled in **`22–23 ms`** (`~1.1–1.2 µs` per URL lookup)
- **Anti-Fingerprint script builder**: `~6.2 ms` cold build, **`~0.35 µs` cached read** (`~100 KB` inline guard suite)
- **Host working set trim (`BenchLight`)**: `~62 MB` pre-trim -> **`3 MB`** post-trim native host memory
- **First-launch DOM render verified**: fresh unconfigured startup (`wraith://welcome`) and returning startup (`wraith://home`) verified via real WebView2 automation + visual viewport PNG capture

---

## Explore Every Uploaded File & Guide

- [How We Update — Zero-Ping Offline Updater (`HOW_WE_UPDATE.md`)](HOW_WE_UPDATE.md)
- [Download `WraithBrowserSetup.exe` (`384 KB` — Release `v1`)](https://github.com/omfghello/wraith-privacy-browser/releases/download/browser/WraithBrowserSetup.exe)
- [Version 1.0 Release Notes (`releases/tag/browser`)](https://github.com/omfghello/wraith-privacy-browser/releases/tag/browser)
- [Changelog (`CHANGELOG.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/CHANGELOG.md)
- [Architecture & COM Internals (`ARCHITECTURE.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/ARCHITECTURE.md)
- [Shields, AdBlock & YouTube Defense (`SHIELDS_AND_ADBLOCK.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/SHIELDS_AND_ADBLOCK.md)
- [Anti-Fingerprinting & Personas (`ANTI_FINGERPRINTING.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/ANTI_FINGERPRINTING.md)
- [Fun Studio, Ergonomics & Breakroom Arcade (`FUN_AND_ARCADE.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/FUN_AND_ARCADE.md)
- [Offline Toolbox & AES-256 Vault (`TOOLS_AND_VAULT.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/TOOLS_AND_VAULT.md)
- [Chrome `.crx` & Firefox `.xpi` Extensions (`EXTENSIONS_GUIDE.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/EXTENSIONS_GUIDE.md)
- [Transparency, Hardening Flags & Storage Lifecycle (`TRANSPARENCY_AND_STORAGE.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/TRANSPARENCY_AND_STORAGE.md)
- [Benchmarks & Verification Suite (`BENCHMARKS_AND_TESTING.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/BENCHMARKS_AND_TESTING.md)
- [Full Benchmark Arsenal & Score Progression (`BENCHMARK_PROGRESSION.md`)](BENCHMARK_PROGRESSION.md)
- [Build Pipeline & Installer Packager (`BUILD_AND_INSTALLER.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/BUILD_AND_INSTALLER.md)
- [FAQ & Troubleshooting (`FAQ_AND_TROUBLESHOOTING.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/FAQ_AND_TROUBLESHOOTING.md)
- [Contributing Guide (`CONTRIBUTING.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/CONTRIBUTING.md) · [Security Policy (`SECURITY.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/SECURITY.md) · [Code of Conduct (`CODE_OF_CONDUCT.md`)](https://github.com/omfghello/wraith-privacy-browser/blob/main/CODE_OF_CONDUCT.md)
