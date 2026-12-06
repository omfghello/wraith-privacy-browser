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
