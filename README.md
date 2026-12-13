<div align="center">

# WRAITH Privacy Browser (`v3.0.0`)

**Zero-dependency Windows privacy browser forged in native C# (`.NET Framework 4.8`) — packing a hardened WebView2 shell, 1,311+ built-in adblock rules (140k-rule 5-source updater), surgical anti-fingerprinting, Chaos Goblin hardware trolling, a plausible-deniability AES/ChaCha20 Vault, Grabify zero-packet firewall, Chrome & Firefox MV3 extensions, offline arcade, and a zero-ping offline updater into ~1 MB (`518 KB` Setup).**

[![Version v3.0.0](https://img.shields.io/badge/Version-v3.0.0%20Hardened-10B981?style=for-the-badge)](RELEASE_NOTES_v3.0.md)
[![Installer 518 KB](https://img.shields.io/badge/Setup-WraithBrowserSetup.exe%20%28518%20KB%29-10B981?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser/releases)
[![Pentest Audit](https://img.shields.io/badge/Pentest%20Audit-11%2F11%20Fixed%20%26%20Verified-34D399?style=for-the-badge)](RELEASE_NOTES_v3.0.md)
[![Offline Updater](https://img.shields.io/badge/Updates-Zero--Ping%20Offline%20Dropper-10B981?style=for-the-badge)](HOW_WE_UPDATE.md)
[![Platform](https://img.shields.io/badge/Windows-x64-0078D6?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser)
[![Runtime](https://img.shields.io/badge/.NET%20Framework-4.8%20Native%20COM-512BD4?style=for-the-badge)](docs/ARCHITECTURE.md)
[![Tests](https://img.shields.io/badge/VerifyWraith-496%2F496%20PASS-10B981?style=for-the-badge)](docs/BENCHMARKS_AND_TESTING.md)
[![Deps](https://img.shields.io/badge/External%20Deps-Zero%20NuGet%20%2F%20Zero%20npm-F59E0B?style=for-the-badge)](docs/BUILD_AND_INSTALLER.md)

[**Release Notes (`v3.0.0`)**](RELEASE_NOTES_v3.0.md) · [**Changelog**](CHANGELOG.md) · [**How We Update (`Zero-Ping`)**](HOW_WE_UPDATE.md) · [**Security Policy**](SECURITY.md) · [**Architecture**](docs/ARCHITECTURE.md) · [**Shields & AdBlock**](docs/SHIELDS_AND_ADBLOCK.md) · [**Anti-Fingerprinting**](docs/ANTI_FINGERPRINTING.md) · [**Tools & Vault**](docs/TOOLS_AND_VAULT.md) · [**Extensions**](docs/EXTENSIONS_GUIDE.md)

</div>

---

## What's New in `v3.0.0` (Security Hardening + Built-In Pentest Report)

> Evolved from its **Priva Browser** roots through `v1.0.0` and `v2.0.0` (Persona Forge, Persistent Logins, Multi-Provider CAPTCHA Coherence, Chaos Goblin, and AdBlock Overhaul), **`v3.0.0`** completes a full penetration-test hardening pass across the entire browser boundary and puts the audit right inside the app.

- **Built-In Legal Center Pentest Report (`wraith://pentest` / `!pentest`):** Filterable `H-01`–`L-03` audit matrix (`All`, `High`, `Medium`, `Low`), plain-English scope breakdown, live config security posture table, Print/PDF export, and direct links from **Policies & Transparency**, **Settings**, and **Security Model**.
- **Token-Authenticated WebView2 Bridge & Scheme Isolation (`H-01`, `L-03`):**
  - Per-tab CSPRNG `@W:<token>|` authentication (verified in constant time) on internal shield probes (`WRAITH_CHALLENGE_DETECTED`, `WRAITH_PROBE:`, `WRAITH_CON:`, `WRAITH_AUDIO:`, `WRAITH_HOVER:`).
  - `window.__wraithDisarmChallenge` locked non-configurable/non-writable behind a separate SHA-256 disarm secret (`ComputeDisarmToken`), single-use Zapper nonces (`_zapNonce`), `HasSameTopOrigin` checks, and `wraith://` / `file://` cross-scheme navigation & popup blocking from external web origins.
- **SSRF, IPv4-Mapped IPv6, CGNAT & SOCKS Fail-Closed Guards (`H-02`, `H-04`, `M-04`):** Blocks loopback, link-local metadata (`169.254.169.254`), `[::ffff:127.0.0.1]`, CGNAT (`100.64.0.0/10`), and unsafe DNS resolutions across C# **Zero-JS Reader Mode**, **Hover Unshortener**, **Clean Downloads**, and custom **FilterUpdater** lists—refusing direct clearnet fallbacks whenever a SOCKS/Tor proxy is configured.
- **Reader XSS Sanitizer, Strict CSP & Zero-Script Mode (`H-04`):** Fixed-point multi-pass tag stripping (`<scr<script>ipt>`), slash/whitespace event scrubbing, decoded `http`/`https`/`#` `href` allowlisting, `10 MB` cap, strict `<meta http-equiv="Content-Security-Policy">` (`default-src 'none'`; `base-uri 'none'`), and forced `IsScriptEnabled(0)`.
- **Offline Updater CLI Confinement & Signature Parity (`H-03`):** Confined `--cleanup-old=` / `--self-install-to=` helper args, added Win32 `WinVerifyTrust` Authenticode parity checks + `v2+` publisher metadata validation + explicit SHA-256 confirmation for unsigned builds.
- **UI Escape Hardening, Proxy Switch Guards, Download MOTW & Zip-Bomb Limits (`M-01`–`M-04`, `L-01`, `L-02`):** Escaped `<`/`>`/`&` in JSON & backdrop CSS, migrated HTML card handlers to `data-*` attributes, added `TryValidateProxyServer` against Chromium CLI switch injection, bounded Clean Downloads (`64 MB`) with NTFS `:Zone.Identifier` (`ZoneId=3`), capped `.zip`/`.crx`/`.xpi` archives (`64 MB`, `2,500` entries, `32 MB`/entry, `128 MB` total), guarded `window.SharedWorker`, and composed Dark + Grayscale + High-Contrast filters cleanly without washing out light websites.

---

## Why Wraith Exists

Most "lightweight" browsers ship `200 MB`+ Electron shells, silent background updaters, crash telemetry, synced ad-IDs, and bloated chrome.

**Wraith flips the table:**
- **Tiny footprint, zero bloat:** `WraithBrowser.exe` is **`1,049.5 KB`** (`1,074,688` bytes) and `WraithBrowserSetup.exe` is **`518.0 KB`** (`530,432` bytes). Zero NuGet packages, zero Node/npm bundles, zero background services.
- **Hardened Win32 COM WebView2 core:** Drives Windows' built-in `EmbeddedBrowserWebView.dll` with `--disable-component-update`, `--force-webrtc-ip-handling-policy=disable_non_proxied_udp`, `--dns-over-https-mode`, and Privacy Sandbox/telemetry features stripped at launch.
- **Ephemeral by default, opt-in Persistent Logins when wanted:** Runs in `--inprivate` `%TEMP%\Wraith_<12hex>` folders shredded on close via `ShredDirectory`, or opt into **Keep Cookies & Saved Logins (`PersistSessionData`)** under `%LOCALAPPDATA%\WraithBrowser\PersistentSession` with full anti-tracker, adblock, and Grabify shields intact.
- **Unbroken Web Compatibility:** Blocks YouTube midroll/ad-break JSON, snoop scripts, and ad exchanges without breaking BotGuard (`jnn-pa.googleapis.com`), `googlevideo` streaming, OAuth popups, Dedicated Challenge Workers, or CAPTCHAs (Cloudflare Turnstile, reCAPTCHA, GeeTest, AWS WAF, Vercel, Arkose, hCaptcha).
- **Power-User & Chaos Playground:** Custom Persona Forge, Named Persona Containers, Live Fingerprinting Radar HUD, Spy X-Ray, Vim Navigation & Link Hints, Safe Location & Ad-ID Cookie Poisoning, 40+ Absurd Chaos Goblin trolls, a Dual-Compartment `WRV2` Obsidian Vault, Offline Tools, and 10 Secret Easter Eggs.

---

## Core Feature Matrix

| Area | Highlights in `v3.0.0` | Guide |
|---|---|---|
| **Shields & AdBlock** | **1,311 built-in rules** (`1,207` hosts + `104` patterns + `44` exceptions) + **5-source FilterUpdater** (`140,000`-rule cap across uAssets, Peter Lowe, OISD Small, HaGeZi Multi PRO), IMDb/Amazon SafeFrame & `apstag` hardening, YouTube Zen & SponsorBlock, Visual Element Zapper | [docs/SHIELDS_AND_ADBLOCK.md](docs/SHIELDS_AND_ADBLOCK.md) |
| **Anti-Fingerprinting & Poisoning** | 5 presets (**Everyday**, **Banking**, **Paranoia**, **Unhinged**, **Custom**), Custom Persona Forge (12 archetypes), Named Containers (`Burner`, `Shopping`, `Work`, `Anon`, `Obsidian`), Canvas/WebGL/Audio/Font/Rect/TZ spoofing, **Chaos Goblin**, safe Location & Ad-ID Cookie/Storage/Beacon poisoning | [docs/ANTI_FINGERPRINTING.md](docs/ANTI_FINGERPRINTING.md) |
| **Grabify & Leak Defense** | Zero-packet IP-Grabber firewall + offline **Forensic Bait Dossier**, SOCKS/Tor-safe Hover Unshortener, LAN/loopback/IPv6/CGNAT `BlockLanScanning`, Proxy/Tor TCP + DoH latency self-audit (`wraith://audit`) | [docs/TRANSPARENCY_AND_STORAGE.md](docs/TRANSPARENCY_AND_STORAGE.md) |
| **Obsidian Vault & Offline Tools** | **`WRV2` Obsidian Cascade** (`32,776`-byte flat dual-compartment file with Hidden Ghost Slot 1, 100k PBKDF2-SHA512 + 8 MB ARX KDF, 4-layer cipher cascade, Poly1305 + HMAC-SHA512, Shamir `WSH1`, `WRF2`/`WRT2` file/text sealing) + **6-tab `wraith://tools`** (Luhn, TOTP, EXIF Scrubber, SHA-256/512, QR Art, JWT, Contrast/Regex/Dice) | [docs/TOOLS_AND_VAULT.md](docs/TOOLS_AND_VAULT.md) |
| **Extensions Engine** | Chrome `.crx` (CRX2/CRX3), `.zip`, unpacked folders, and Firefox MV3 `.xpi` with Zip-Slip + Zip-Bomb bounds (`64 MB` / `2,500` entries) & Gecko compatibility shims | [docs/EXTENSIONS_GUIDE.md](docs/EXTENSIONS_GUIDE.md) |
| **Fun, Arcade & Ergonomics** | `wraith://fun` (10 themes, 8 accents, 9 backdrops, YouTube Zen), `wraith://arcade` (5 RAM mini-games + Konami Triple Laser), Split View, Vertical Tabs, Vim + Link Hints, Mouse Gestures, Boss Key / Idle Lock, EXIF-clean Screenshots | [docs/FUN_AND_ARCADE.md](docs/FUN_AND_ARCADE.md) |
| **Offline Updater & Legal Center** | Zero-ping local `.exe` / `.wrf2` updater (`wraith://update`) with Authenticode parity & SHA-256 verification + 9-tab Policy & Transparency Center including live flags & **Pentest Report (`wraith://pentest`)** | [HOW_WE_UPDATE.md](HOW_WE_UPDATE.md) |

---

## Built-In Command Universe (`wraith://` & `!Bangs`)

Pop any of these into the omnibox, New Tab search, or the **3-dot menu (`⋮`)**:

| Route / `!Bang` | Page Name | What It Does |
|---|---|---|
| `wraith://home` / `!home` | **New Tab** | Clean search, collapsible `!Bangs` drawer, pinned tiles, **Vibe & Layout**, Unified Bottom Dock |
| `wraith://welcome` / `!setup` | **Setup Guide** | Interactive 6-step onboarding + privacy quiz + live probe diagnostics |
| `wraith://settings` / `!settings` | **Settings** | 3 clean groups (Start & Look, Privacy & Shields, Media/Safety/Data), Presets, DoH, SOCKS/Tor proxy, Chaos Lab, Updater |
| `wraith://pentest` / `!pentest` | **Pentest Report** | Full `11 / 11` security audit matrix (`H-01`–`L-03`), severity filters & live session posture check |
| `wraith://security` / `!security` | **Security Model** | `WRV2` cascade crypto spec, token-authenticated IPC architecture & threat model boundaries |
| `wraith://transparency` / `!transparency` | **Transparency Audit** | Exact Chromium CLI flags, live config receipt, Cookie/Storage poisoning telemetry & exemptions |
| `wraith://audit` / `!audit` / `!leak` | **Network & Leak Audit** | Live Proxy/Tor TCP + DoH latency self-test & WebRTC/LAN/Grabify verification |
| `wraith://identity` / `!forge` | **Custom Persona Forge** | Hardware/OS spoofing generator, 12 archetypes, randomizers & live DOM probe inspector |
| `wraith://tools` / `!tools` | **Privacy Toolbox** | Offline Burner IDs, Password/TOTP, Lossless EXIF Scrubber, QR Art, File/Text AES Seal, Contrast & Regex Lab |
| `wraith://vault` / `!vault` | **Obsidian Vault** | PIN + optional Keyfile + PC Hardware-locked dual-compartment encrypted bookmarks, notes & TOTP |
| `wraith://extensions` / `!ext` | **Extensions** | Install and manage Chrome `.crx`/`.zip`, Firefox `.xpi`, or unpacked MV3 extensions |
| `wraith://update` / `!update` | **Offline Updater** | Zero-ping local `.exe` / encrypted `.wrf2` verifier & atomic self-updater |
| `wraith://fun` / `!fun` | **Fun & Feel Studio** | Themes, animated backdrops, Micro-Userscripts, Domain Matrix, YouTube Zen, Custom `!Bangs` |
| `wraith://arcade` / `!arcade` | **Breakroom Arcade** | 5 offline mini-games + `[KONAMI TRIPLE LASER]` |
| `wraith://secrets` / `!secrets` | **Classified Eggs** | Hub for 10 secret offline routes (`!priva`, `!dino`, `!teapot`, `!furby`, `!matrix`, `!42`, `!cake`, `!rick`, `!bsod`) |

---

## How We Update (Zero-Ping Offline Updater)

**Wraith never phones home or checks servers in the background.** Updates happen 100% under your control via our built-in dropper (`HOW_WE_UPDATE.md`):

> **Grab a release -> Open `wraith://update` (or `!update`) -> Drop `WraithBrowserSetup.exe`, `WraithBrowser.exe`, or an encrypted `.wrf2` package -> Inspect SHA-256 & Authenticode status -> Click *Apply Update & Relaunch*.**

- `--disable-component-update` stays enforced; zero background update requests ever leave your machine.
- Verifies x64 PE32+ GUI & `.NET` metadata, `v2+` Wraith publisher metadata, Win32 `WinVerifyTrust` Authenticode anti-downgrade parity, and SHA-256 hashes locally before touching disk, and preserves your `wraith.vault`, config, and extensions.

---

## Quick Start & Build from Source

### Option A: Run / Install Prebuilt Binaries
- Download **`WraithBrowserSetup.exe`** (`518.0 KB`) or standalone portable **`WraithBrowser.exe`** (`1,049.5 KB`) from [**Releases**](https://github.com/omfghello/wraith-privacy-browser/releases).
- Requires Windows 10/11 (x64) with Microsoft Edge WebView2 Runtime installed.

### Option B: Build from Source in Seconds (No Visual Studio Needed)
Requires only Windows' built-in `.NET Framework 4.8` C# compiler (`csc.exe`):

```powershell
# Build standalone portable bin\WraithBrowser.exe (1,049.5 KB)
powershell -ExecutionPolicy Bypass -File .\build.ps1

# Build both bin\WraithBrowser.exe and compressed bin\WraithBrowserSetup.exe (518.0 KB)
powershell -ExecutionPolicy Bypass -File .\build_setup.ps1

# Launch Wraith (optionally pass a URL or wraith:// route)
.\bin\WraithBrowser.exe
```

Run the full automated unit + crypto + live WebView2 verification harness:

```powershell
$csc = "C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe"
$srcs = @(Get-ChildItem src\*.cs | ForEach-Object { $_.FullName }) + "$PWD\tests\VerifyWraith.cs"
& $csc /nologo /platform:x64 /target:exe /main:VerifyWraith /warn:4 /optimize+ /out:bin\VerifyWraith.exe /r:System.dll /r:System.Core.dll /r:System.Drawing.dll /r:System.IO.Compression.dll /r:System.Net.Http.dll /r:System.Windows.Forms.dll $srcs
.\bin\VerifyWraith.exe
```

---

## Verified `v3.0.0` Numbers

Measured directly on Windows x64 (`.NET CLR 4.0.30319.42000`, `WebView2 159.0.4402.55`) and logged in `tests/logs/verify-wraith-latest.log`:

- **`496 / 496` `VerifyWraith` assertions passing** (`Failed=0`, `19` sections, `96` async WebView2 polls with `0` timeouts, `26.864 s`) covering:
  - RFC 8439 ChaCha20 & Poly1305 vectors, RFC 6238 TOTP vectors, dual-slot `32,776`-byte `WRV2` vault isolation & 3-pass shredding, Shamir 3-of-5 recovery, and `WRF2`/`WRT2`/`WRC2` sealing
  - All `11 / 11` Penetration-Test regression checks (token IPC auth, `ComputeDisarmToken`, cross-scheme blocking, IPv4-mapped IPv6/CGNAT/loopback SSRF, SOCKS fail-closed guards, Reader multi-pass XSS/CSP, proxy CLI injection validation, ZIP-bomb entry caps, updater CLI confinement & `WinVerifyTrust`, Dark+Grayscale+HighContrast filter composition)
  - Live WebView2 DOM probes: `wraith://pentest`, `wraith://legal?section=pentest`, `sec-probe.test`, Cloudflare Worker & `__CF$cv$params` coherence, cookie/storage poisoning (`ck-mock.test`), YouTube multi-layer BotGuard (`ad-mock.test` script abort / `noopjs` / baits / 3P fetch rejection), and Chrome `.crx` / Firefox `.xpi` extensions
- **Adblocker gauntlet (`v2.0+` engine):** `100%` (`37/37`) on `adblocktesters.com`, `83%` (`53/53` ads, `42/42` telemetry, `8/8` control) built-in offline on `blockmeter.io/de/`, `100%` Edge/Server (`9/9`) + `100%` Cosmetic (`15/15`) + `63%` (`20/32`) sample on `whox.com/ad-blocker-test`
- **Binaries (`v3.0.0`):** `WraithBrowser.exe` = **`1,074,688` bytes (`1,049.5 KB`)**, `WraithBrowserSetup.exe` = **`530,432` bytes (`518.0 KB`)**

---

## Repository Docs & Guides

- [**Release Notes (`v3.0.0`)**](RELEASE_NOTES_v3.0.md) · [**`v2.0.0`**](RELEASE_NOTES_v2.0.md) · [**`v1.0.0`**](RELEASE_NOTES_v1.0.md) · [**Changelog (`CHANGELOG.md`)**](CHANGELOG.md)
- [**How We Update — Zero-Ping Offline Updater (`HOW_WE_UPDATE.md`)**](HOW_WE_UPDATE.md)
- [**Architecture & COM Internals (`docs/ARCHITECTURE.md`)**](docs/ARCHITECTURE.md)
- [**Shields, AdBlock & YouTube Defense (`docs/SHIELDS_AND_ADBLOCK.md`)**](docs/SHIELDS_AND_ADBLOCK.md)
- [**Anti-Fingerprinting & Personas (`docs/ANTI_FINGERPRINTING.md`)**](docs/ANTI_FINGERPRINTING.md)
- [**Fun Studio, Ergonomics & Breakroom Arcade (`docs/FUN_AND_ARCADE.md`)**](docs/FUN_AND_ARCADE.md)
- [**Offline Toolbox & Obsidian Vault (`docs/TOOLS_AND_VAULT.md`)**](docs/TOOLS_AND_VAULT.md)
- [**Chrome `.crx` & Firefox `.xpi` Extensions (`docs/EXTENSIONS_GUIDE.md`)**](docs/EXTENSIONS_GUIDE.md)
- [**Transparency, Hardening Flags & Storage (`docs/TRANSPARENCY_AND_STORAGE.md`)**](docs/TRANSPARENCY_AND_STORAGE.md)
- [**Benchmarks & Verification Suite (`docs/BENCHMARKS_AND_TESTING.md`)**](docs/BENCHMARKS_AND_TESTING.md) · [**Score Progression Log**](BENCHMARK_PROGRESSION.md)
- [**Build Pipeline & Installer (`docs/BUILD_AND_INSTALLER.md`)**](docs/BUILD_AND_INSTALLER.md) · [**FAQ (`docs/FAQ_AND_TROUBLESHOOTING.md`)**](docs/FAQ_AND_TROUBLESHOOTING.md)
- [**Contributing**](CONTRIBUTING.md) · [**Security Policy**](SECURITY.md) · [**Code of Conduct**](CODE_OF_CONDUCT.md)
