# Changelog

> **Plain-English Summary:** Every major jump from `v1.0.0` (single-file zero-dependency release) to `v2.0.0` (Custom Persona Forge, Opt-In Persistent Logins & Cookie Poisoning) to **`v3.0.0`** (11-finding Penetration-Test Hardening, Built-In `wraith://pentest` Report & `497 / 497` automated verification) is documented below in plain, transparent detail.
>
> **Our Commitment to Users:** Wraith only grows stronger through honest security audits, verified fixes, and features users actually ask for—never silent bloat or background telemetry.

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
- **Dark + Grayscale + High-Contrast CSS Fix (`FunFeaturesHelper.cs`)**: Fixed a contrast collision spotted against a live local privacy tester (`ForceDarkMode` + `ClutterGrayscaleReading` + `ClutterHighContrastText` + `ClutterKillPaywallBlur`) so `html` filters compose (`invert(0.92) hue-rotate(180deg) grayscale(1)`), media double-inversion stays intact, and text ink adapts cleanly to page background luminance.
- **Extreme-Depth Test Logging & Regression Suite (`tests\VerifyWraith.cs`)**: Added Section 18 regression checks + live `sec-probe.test` and `wraith://pentest` WebView2 probes plus `tests\logs\verify-wraith-latest.log` forensic telemetry reporting.
- Bumped assembly, installer (`WraithBrowserSetup.exe`), updater (`OfflineUpdater.CurrentVersion`), Legal Center, and tests to **`3.0.0`** (`WraithBrowser.exe` `1,056.5 KB` / `1,081,856` bytes; `WraithBrowserSetup.exe` `521.5 KB` / `534,016` bytes; `497 / 497` `VerifyWraith` checks passing).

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

---

See also: [README](README.md) · [How We Update](HOW_WE_UPDATE.md) · [Security Policy & Audit](SECURITY.md) · [Benchmarks & Testing](BENCHMARKS_AND_TESTING.md) · [FAQ & Troubleshooting](FAQ_AND_TROUBLESHOOTING.md)
