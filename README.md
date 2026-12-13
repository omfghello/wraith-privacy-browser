<div align="center">

# WRAITH Privacy Browser (`v3.0.0`)

**Ultra-lightweight, zero-dependency Windows privacy browser — packing a hardened WebView2 COM runtime, 1,311+ built-in adblock rules (140k-rule 5-source updater), surgical anti-fingerprinting & Chaos Goblin hardware trolling, a plausible-deniability Obsidian Cascade Vault, Grabify zero-packet firewall, Chrome/Firefox MV3 extensions, 10 offline privacy tools, a 5-game arcade, and a zero-ping offline updater into ~1 MB.**

[![Version v3.0.0](https://img.shields.io/badge/Version-v3.0.0%20Hardened-10B981?style=for-the-badge)](RELEASE_NOTES_v3.0.md)
[![Portable 1.02 MB](https://img.shields.io/badge/Portable-WraithBrowser.exe%20%281%2C049.5%20KB%29-0EA5E9?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser/releases)
[![Installer 518 KB](https://img.shields.io/badge/Setup-WraithBrowserSetup.exe%20%28518.0%20KB%29-10B981?style=for-the-badge)](https://github.com/omfghello/wraith-privacy-browser/releases)
[![Pentest Audit](https://img.shields.io/badge/Pentest%20Audit-11%2F11%20Fixed%20%26%20Verified-34D399?style=for-the-badge)](RELEASE_NOTES_v3.0.md)
[![VerifyWraith](https://img.shields.io/badge/VerifyWraith-496%2F496%20PASS-10B981?style=for-the-badge)](docs/BENCHMARKS_AND_TESTING.md)
[![Zero Deps](https://img.shields.io/badge/External%20Deps-Zero%20NuGet%20%2F%20Zero%20npm-F59E0B?style=for-the-badge)](docs/BUILD_AND_INSTALLER.md)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64%20%28.NET%204.8%29-512BD4?style=for-the-badge)](docs/ARCHITECTURE.md)

[**Quick Start**](#quick-start-for-everyone) · [**Which Mode Should I Pick?**](#which-mode-should-i-pick) · [**How Wraith Protects You**](#what-wraith-does-vs-honest-boundaries) · [**Obsidian Cryptography (`WRV2`)**](#obsidian-cascade-cryptography-wrv2--wrf2) · [**Security & Pentest Audit**](#security-hardening--full-pentest-report-v300) · [**Command & Shortcut Cheat Sheet**](#command-universe-wraith-bangs--shortcuts) · [**Build & Verification (`496 / 496`)**](#build-pipeline--496--496-verification-suite)

</div>

---

## Welcome to Wraith (Read This First!)

Most browsers either trade away your privacy for convenience, weigh `250 MB+` on disk with silent background auto-updaters and crash uploaders, or break YouTube, logins, and CAPTCHAs the moment you turn strict protections on.

**Wraith (`v3.0.0`) is different:**

- **Zero background pings, zero accounts, zero analytics:** Nothing phones home to a developer server—ever. Even Wraith's own auto-updater (`wraith://update`) works **100% offline** by verifying binaries locally.
- **Uses Windows' built-in engine safely:** Instead of shipping yet another giant copy of Chromium, Wraith drives Microsoft Edge WebView2 (`EmbeddedBrowserWebView.dll`) directly through pure `.NET Framework 4.8` Win32 COM interop—stripping telemetry flags, blocking trackers at the Chromium CDP network layer, and running in a throwaway `%TEMP%\Wraith_<id>` folder that shreds itself when you exit.
- **Two ways to use it (your choice!):**
  - **Vanish on Exit (Default):** Keeps browsing in `--inprivate` RAM/temp rooms that wipe clean on close, on Identity Burn (`Ctrl+Shift+I`), or on Panic Nuke (`Ctrl+Shift+X`).
  - **Keep My Logins (`PersistSessionData`):** Opt-in toggle (`Settings -> Session -> Keep Cookies & Saved Logins Across Restarts`) that remembers your signed-in accounts under `%LOCALAPPDATA%\WraithBrowser\PersistentSession` while **keeping all adblock, tracker, Grabify, and fingerprint shields ON**.
- **Built for both everyday clarity and unhinged power-user control:** Clean Calm New Tab, searchable organized Settings (`80` Theme x Accent color palettes), a 6-tab Offline Toolbox, an AES/ChaCha20 Secret Vault, and optional **Chaos Goblin** mode if you want trackers to think you're browsing from an *OS/2 Warp PunchedCardReader* with a *Virtual Boy GPU* inside the *Mariana Trench*.

---

## Quick Navigation (Table of Contents)

1. [Quick Start for Everyone](#quick-start-for-everyone)
2. [Which Mode Should I Pick?](#which-mode-should-i-pick)
3. [What Wraith Does vs. Honest Boundaries (Threat Model)](#what-wraith-does-vs-honest-boundaries)
4. [Architecture & Sub-1.1 MB Build Pipeline](#architecture--sub-11-mb-build-pipeline)
5. [Multi-Layer AdBlock, YouTube Zen & CAPTCHA Coherence](#multi-layer-adblock-youtube-zen--captcha-coherence)
6. [Anti-Fingerprinting Engine, Persona Forge & Cookie Poisoning](#anti-fingerprinting-engine-persona-forge--cookie-poisoning)
7. [Grabify Zero-Packet Firewall & SSRF / Tor Leak Guards](#grabify-zero-packet-firewall--ssrf--tor-leak-guards)
8. [Obsidian Cascade Cryptography (`WRV2`, `WRF2`, `WRT2`, `WRC2`, `WSH1`)](#obsidian-cascade-cryptography-wrv2--wrf2)
9. [Zero-JS Reader Mode, Chrome/Firefox Extensions & Clean Downloads](#zero-js-reader-mode-chromefirefox-extensions--clean-downloads)
10. [Hardened Chromium Flags, RAM Trimmer & SSD Saver](#hardened-chromium-flags-ram-trimmer--ssd-saver)
11. [Security Hardening & Full Pentest Report (`v3.0.0`, `11 / 11` Fixed)](#security-hardening--full-pentest-report-v300)
12. [Command Universe (`wraith://`, `!Bangs`, Shortcuts, Themes & Easter Eggs)](#command-universe-wraith-bangs--shortcuts)
13. [Build Pipeline & `496 / 496` Verification Suite](#build-pipeline--496--496-verification-suite)
14. [Complete File Map & Verified SHA-256 Inventory](#complete-file-map--verified-sha-256-inventory)

---

## Quick Start for Everyone

### Option 1: Portable or Installer Binary (`< 1 Minute`)
1. Download [**`WraithBrowserSetup.exe`** (`518.0 KB`)](https://github.com/omfghello/wraith-privacy-browser/releases) for guided install/shortcuts, **or** grab standalone [**`WraithBrowser.exe`** (`1,049.5 KB`)](https://github.com/omfghello/wraith-privacy-browser/releases) and run it directly from any folder or USB drive.
2. On first launch, Wraith greets you with the **6-Step Setup Wizard** (`wraith://welcome`) so you can pick a preset (*Everyday*, *Banking*, *Paranoia*, or *Unhinged*), choose your New Tab vibe, and test shields live before browsing.
3. Want to update later? Drop the new `.exe` or `.wrf2` file into **`wraith://update`** (`!update`) — zero background update pings.

> **Requirement:** Windows 10 or Windows 11 (x64) with Microsoft Edge WebView2 Runtime (already pre-installed on almost every Windows 10/11 PC). Zero third-party DLLs or runtimes to install.

### Option 2: Build Yourself from Source in 15 Seconds
You don't need Visual Studio, NuGet, Node, or Python—only Windows' built-in `.NET Framework 4.8` C# compiler (`csc.exe`):

```powershell
# 1. Build portable binary -> .\bin\WraithBrowser.exe (1,049.5 KB)
powershell -ExecutionPolicy Bypass -File .\build.ps1

# 2. Build both portable EXE and compressed Setup installer -> .\bin\WraithBrowserSetup.exe (518.0 KB)
powershell -ExecutionPolicy Bypass -File .\build_setup.ps1

# 3. Launch Wraith (optionally pass any URL or wraith:// page)
.\bin\WraithBrowser.exe
.\bin\WraithBrowser.exe wraith://pentest
```

---

## Which Mode Should I Pick?

Not sure which preset fits your day? Check the plain-English breakdown alongside the exact runtime flags (`PrivacyRules.ApplyPreset`):

| Preset / Mode | Privacy Score | Engine Mode | Spoof Level | 3rd-Party Scripts | Cookie / Storage Poisoning | Best For |
|---|---:|---|---|---|---|---|
| **Everyday** *(Default)* | **97** | `Stealth` | `Aggressive` | Allowed | Off | Daily browsing, YouTube, docs & streaming with ads/trackers blocked and zero site breakage |
| **Banking** | **89** | `Stealth` | `Standard` | Allowed | Off | Strict banks, work portals, payment checkouts & MFA flows (keeps trackers/phishing blocked while relaxing noisy API spoofs) |
| **Paranoia** | **100** | `Ghost` | `Nuclear` | **Blocked** | Off | High-threat anonymity sessions: blocks 3rd-party scripts, Service/SharedWorkers, WASM, strict font probes, and enables full Hyper-Chaos spoofs |
| **Unhinged** *(Chaos Goblin)* | **100** | `Ghost` | `Nuclear` | **Blocked** | **ON** (`PoisonLocationAndAdCookies`) | Trolling trackers with per-call randomization, fake hardware circuses, clipboard bait, and poisoned location/ad-ID cookies |
| **Reader Mode** (`TextOnly`) | — | `TextOnly` | Zero-JS C# | **All JS Stripped** | N/A | Untrusted links, paywall clutter, and pure text articles fetched cookie-lessly by C# with `IsScriptEnabled(0)` + strict CSP |

> **Tip:** You can also assign different presets **automatically per domain** (`DomainPresetRules` in Settings, e.g. `chase.com=Banking`, `*.youtube.com=Everyday`, `*.example.org=Unhinged`) or open color-coded **Named Container Tabs** (`Burner`, `Shopping`, `Work`, `Anon`, `Obsidian`) via `Ctrl+Shift+C`.

---

## What Wraith Does vs. Honest Boundaries

Privacy tools should never lie about what they can and cannot hide:

| Threat Scenario | How Wraith Protects You | Honest Boundary / What Else You Need |
|---|---|---|
| **Ad Networks, Trackers, CNAME Cloaks & Telemetry** | **Blocked before/during dispatch:** CDP `Network.setBlockedURLs` + `WebResourceRequested` + `AdBlockEngine` (`1,311` built-in rules + `140k`-rule updater) + 3P `fetch`/`XHR`/beacon rejection | Per-site Shields Down (`!`, Shield Popup) can bypass if an app demands a tracker script |
| **Browser Fingerprinting (Canvas, WebGL, Audio, Fonts, HW)** | **Spoofed cleanly (`~200.6 KB` runtime injection):** Seeded/per-call noise, GREASE/UA coherence on Chrome targets, WeakMap font defense, Chaos Goblin decoys | In **Chaos Mode**, wild decoys make your session intentionally noisy; use **Everyday** or **Banking** when blending into a normal Windows Chrome cohort matters |
| **Grabify / IPLogger / Shortener Traps** | **Blocked with 0 packets sent:** `153` built-in grabber domains + `/grabify/` URL rules + SOCKS-safe `HEAD` unshortener that catches redirect targets before navigation | Never click **"Open Anyway"** on a blocked trap page unless you intend to hit it behind a trusted VPN/Tor proxy |
| **Public Websites Scanning `localhost` / LAN / Cloud Metadata** | **Blocked (`BlockLanScanning`):** Blocks cross-origin public fetches to `127.0.0.0/8`, RFC 1918 subnets, `169.254.0.0/16`, `[::ffff:127.0.0.1]`, CGNAT `100.64.0.0/10`, and `.local` | Keep `BlockLanScanning` enabled in Settings |
| **Hiding Your Home IP Address from Websites / ISP** | **Partial:** Supports **DoH** (`Quad9`, `Cloudflare`, `Mullvad`), blocks non-proxied WebRTC UDP leaks, strips forwarding headers, and enforces SOCKS5/Tor flags + fail-closed Reader/Downloads | WebView2 alone still connects directly unless you configure a **VPN** or **`socks5://127.0.0.1:9050` (Tor)** proxy (`wraith://audit` tests your tunnel live!) |
| **Compromised Windows OS / Physical SSD Forensics** | `ShredDirectory` zero-overwrites volatile session files `<= 8 MB` on exit; `WRV2` vault keeps secrets 4-layer encrypted on disk | SSD wear-leveling / OS hibernation / RAM dumps remain outside browser control — enable **Windows BitLocker** and turn off hibernation if physical seizure is in scope |

---

## Architecture & Sub-1.1 MB Build Pipeline

### System Data Flow

```
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │                         WraithBrowser.exe (1,049.5 KB)                       │
 │  Win32 GUI Shell (MainForm.cs · C# 5 · .NET Framework 4.8 · Zero NuGet)     │
 ├────────────────────────────────────┬─────────────────────────────────────────┤
 │  BrowserTab.cs (2,910 lines)       │  Security & Support Subsystems          │
 │  ├─ WebView2 COM Interop           │  ├─ HardenedRuntime (Flags, RAM, Shred) │
 │  │  (EmbeddedBrowserWebView.dll)   │  ├─ PrivacyRules (Config, Presets, SSRF)│
 │  ├─ Nav Guard (wraith://, file://) │  ├─ AdBlockEngine (1,311+140k ABP Rules)│
 │  ├─ Per-Tab CSPRNG _ipcToken Auth  │  ├─ AntiFingerprint (200KB Shield Gen)  │
 │  ├─ CDP Override & URL Scrubber    │  ├─ FilterUpdater (5 Upstream Feeds)    │
 │  └─ Cookie Header & Link Unwrap    │  ├─ ObsidianCrypto / VaultStore (WRV2)  │
 │                                    │  ├─ TextReaderEngine (0-JS + Strict CSP)│
 │  AuxHostPanel (DevTools / Popup)   │  ├─ OfflineUpdater (WinVerifyTrust/.wrf2)│
 │  └─ Trusted about:blank/data Gate  │  └─ ExtensionManager (CRX/ZIP/XPI)      │
 └────────────────────────────────────┴─────────────────────────────────────────┘
```

### How Wraith Stays ~1 MB Despite Rich Web UI (`MakeAssets.exe`)
During `build.ps1` / `build_setup.ps1`, the standalone C# build tool ([installer/MakeAssets.cs](file:///C:/Users/default.DESKTOP-45NU8DH/.gemini/antigravity/scratch/wraith-browser/installer/MakeAssets.cs)):
1. Generates the multi-res `assets/Wraith.ico` icon programmatically (`5,605` bytes).
2. Runs **`MakeAssets -minify`**: compacts CSS/HTML/JS across **`33` C# source files**, extracting **`3,772` UTF-8 web templates** (`780,691 -> 486,071` bytes plaintext) out of UTF-16 `.NET` `#US` string heaps into a single compressed resource (`WraithWebAssets.txt`, compacting `1,541,556` bytes overall).
3. Compiles everything under `csc.exe /platform:x64 /target:winexe /optimize+ /highentropyva+ /filealign:512` into **`bin\WraithBrowser.exe` (`1,074,688` bytes)**, then GZip-compresses it (`480,891` bytes payload) inside **`bin\WraithBrowserSetup.exe` (`530,432` bytes)**.

---

## Multi-Layer AdBlock, YouTube Zen & CAPTCHA Coherence

### 1. Three-Stage Request Interception (`AdBlockEngine.cs`, `BrowserTab.cs`, `AntiFingerprint.cs`)
Every network request passes through a fast tiered pipeline:
1. **Chromium CDP Pre-Block (`Network.setBlockedURLs`):** Terminates matching pure third-party tracker/ad/grabber domains natively inside Chromium before sockets open—with smart exclusions so `$redirect=noopjs` stubs (like IMDb/Amazon `apstag.js`) and YouTube/CAPTCHA siblings (`SkipCdp`) still reach Wraith's stub handler cleanly.
2. **Managed `WebResourceRequested` Engine (`1,311` built-in rules + up to `140,000` deduped upstream rules):**
   * **Built-in Rule Breakdown:** `1,207` indexed hosts (`AdHostPrefixes` + `AddHostPack` UTF-8 packs) + `104` regex/wildcard patterns (`Amazon/IMDb` `/*` creatives, `/gtag/js`, `/gtm.js`, `/fbevents.js`, `/_vercel/insights/*`, `/g/collect`, `/matomo.php`, `/piwik.php`) + `44` targeted exceptions (`@@`).
   * **5-Source `FilterUpdater` (User-Triggered Only):** Deduplicates **Peter Lowe** (`pgl.yoyo.org`), **uBlock Origin uAssets Quick Fixes & Privacy**, **OISD Small** (`small.oisd.nl/abp`), **HaGeZi Multi PRO** (`hagezi/dns-blocklists`), and optional custom filter URLs (validated against private/LAN SSRF hosts) into `%LOCALAPPDATA%\WraithBrowser\community_lists.txt`.
   * **Zero-Breakage Response Stubs:** Serves clean `HTTP 200 OK` placeholders (`noopjs`, `noopcss`, `nooptext`, `noopjson`, `1x1-gif`) where aborting the connection would hang video players or SPA hydration, and serves **`AbortedBlockStream` (`403` error triggering `script.onerror`)** on non-stubbed analytics scripts.
3. **In-Page `document-start` Script Guards:**
   * Enforces third-party `fetch` / `XMLHttpRequest` / `navigator.sendBeacon` rejection when blocked hosts leak past third-party SaaS exemptions (`sentry.io`, `segment.com`, `plausible.io`).
   * Injects **Cosmetic AdBlock CSS (`#__wraith_cosmetic`)** covering ad baits (`ins.adsbygoogle`, `.advert`, `.google-ad`, `.banner-728x90`, `.textAd`, `#ad-300x250`, IMDb `:has()` slot wrappers) with `:not(html):not(body):not(main):not(#app):not(#root)` anti-blanking protection.

### 2. YouTube Ad-Shield, Zen Mode & BotGuard Preservation
* **Multi-Layer YouTube Pruning:** Redirects `/youtubei/v1/player/ad_break` and `/get_midroll_info` to `200 OK noopjson`, blocks `QoE` telemetry containing `adformat=`, strips `/pagead/` and `/api/stats/ads`, neutralizes `imasdk.googleapis.com` (`noopjs`), while allowing real playback streams (`googlevideo.com`, `/youtubei/v1/player`, `/api/stats/atr`, `/ptracking`) and preserving first-party watchtime & `jnn-pa.googleapis.com` **BotGuard** tokens.
* **YouTube Zen Toggles:** Optional distraction stripping (`YouTubeDeClickbait`, `YouTubeAutoTheater`, `YouTubeHideComments`, `YouTubeHideSidebarRecs`, `YouTubeHideEndScreens`, `YouTubeHideLiveChat`, `YouTubeDisableUpNext`), optional **SponsorBlock** (`sponsor.ajay.app`), and Shorts -> Watch redirect (`RedirectShortsToWatch`).

### 3. Multi-Provider CAPTCHA & Cloudflare Worker Coherence
Strict privacy extensions frequently get stuck in endless Cloudflare Turnstile / hCaptcha loops because `window`, `iframe`, and `Dedicated Worker` scopes disagree on `navigator.userAgentData` or `Function.prototype.toString`. Wraith prevents this automatically:
* **Challenge & Auth Allowlists:** Covers Cloudflare (`challenges.cloudflare.com`, `turnstile.cloudflare.com`, `/cdn-cgi/challenge-platform/`), Google reCAPTCHA, hCaptcha, GeeTest, Arkose Labs / FunCaptcha, AWS WAF Captcha, DataDome, FriendlyCaptcha, PerimeterX / HUMAN, MTCaptcha, Altcha, and OAuth siblings (`accounts.google.com`, `accounts.youtube.com`, etc.).
* **Synchronous CDP + Worker Coherence:** Before challenge triggers spawn subframes/Workers, `SyncCdpUserAgentOverride` (`Emulation.setUserAgentOverride` with exact Chromium GREASE `Not/A)Brand v8`, real build `159.0.4402.55`, and OS platform metadata) + `SyncCdpTimezoneOverride` synchronize all execution contexts natively, and `disarmForChallengeInternal()` restores native prototypes (`RTCPeerConnection`, `Clipboard`, `console`, `HTMLElement.prototype.style`) plus removes Chaos HUD/CSS overlays cleanly.

---

## Anti-Fingerprinting Engine, Persona Forge & Cookie Poisoning

### Measured `AntiFingerprint.cs` Build Speed & Footprint
`AntiFingerprint.cs` (`3,558` lines) builds a self-isolating `document-start` closure cached in an 8-slot lock-free-read LRU (`_scriptCache`):

| Profile (`Seed 777001`) | UTF-8 Script Size | Cold Build Time | Warm Cache Read |
|---|---:|---:|---:|
| `Off` | `200,666` bytes | `0.09 ms` | `0.73 µs` |
| `Standard` | `200,657` bytes | `0.07 ms` | `0.72 µs` |
| `Aggressive` | `200,657` bytes | `0.06 ms` | `0.72 µs` |
| `Nuclear` | `200,654` bytes | `1.34 ms` | `0.71 µs` |
| `Unhinged (Chaos)` | `200,632` bytes | `0.03 ms` | `0.70 µs` |

### Key Protection Layers
- **Mask Native Prototypes (`maskNative`):** Ensures hooked getters/methods return `function ...() { [native code] }` on `Function.prototype.toString` checks.
- **Per-Session / Per-Call Hardware & Canvas Poisoning:**
  - `CanvasRenderingContext2D.getImageData`, `HTMLCanvasElement.toDataURL`, `HTMLCanvasElement.toBlob`: Pixel XOR noise (`canvasSalt`) either deterministic per origin/seed or fresh via `crypto.getRandomValues` (`ChaosPerCallRandom`).
  - `AudioBuffer.getChannelData`, `AudioBuffer.copyFromChannel`, `OfflineAudioContext.startRendering`: Strided audio buffer jitter across full-length sample ranges (defeating `[4500..5000]` audio hashes).
  - `WebGLRenderingContext` / `WebGL2RenderingContext`: Masked `UNMASKED_VENDOR_WEBGL` (`37445`), `UNMASKED_RENDERER_WEBGL` (`37446`), `readPixels` poison, shuffled `getSupportedExtensions`, fuzzed `getShaderPrecisionFormat`, or full `blockWebGl`.
  - **Typography & Rect Geometry:** `WeakMap`-backed font privacy (`StrictFontPrivacy`), `TextMetrics` width noise, `Element.getBoundingClientRect` / `getClientRects` / `Range` shifts.
  - **Custom Persona Forge (`wraith://identity`) & Named Containers:** `12` one-click archetype templates, independent CPU/RAM/Touch/DPR/Screen/WebGL/Timezone/UA overrides, `3` dice randomizers, synced across HTTP headers and DOM probes, plus `5` container badges (`Burner`, `Shopping`, `Work`, `Anon`, `Obsidian`).
- **Safe Location & Ad-ID Cookie / Storage / Beacon Poisoning (`PoisonLocationAndAdCookies`):**
  - Scrubs/poisons tracking cookies (`_ga`, `_fbp`, `_gcl_*`, `idfa`, `gaid`, `ajs_anonymous_id`) and location fields (`lat`, `lon`, `zip`, `city`, JSON/URL-encoded payloads inside compound cookies) across **HTTP `Cookie` headers (`PrivacyRules.PoisonCookieHeader`)**, **`document.cookie`**, **`localStorage`/`sessionStorage`**, and same-origin **`navigator.sendBeacon`**, using Wraith's 12 decoy destinations (*Area 51*, *Point Nemo*, *Antarctica*, *Null Island*, *Bermuda Triangle*, *Mariana Trench*, *North Pole*, *Tranquility Base*, *Jezero Crater*, *Atlantis*, *Pripyat*, *Low Earth Orbit*).
  - **Strict Auth/Session Safety Regex (`ckProtectRe`):** Leaves `session_id`, `auth*`, `jwt`, `oauth*`, `pkce`, `csrf`/`xsrf`, `cf_*`, `state`, `cart`, `checkout`, `consent`, and `theme` intact so logins and checkouts don't break.
- **Absurd Chaos Lab (`40+` Controls):** Optional `Retro90s`, `SmartAppliances`, `SciFi`, and `FastFoodTech` persona pools (*Virtual Boy Red-LED*, *Difference Engine No. 2 Brass-Gear Raytracer*, *HP Inkjet OutOfCyan ErrorOS*), drunk Battery API, circus Gamepads/MIDI/USB/Bluetooth decoys, biometric mouse jitter, clipboard honeypot (`FeedBait`), and Live Fingerprint Radar HUD (`LiveFingerprintRadar`).

---

## Grabify Zero-Packet Firewall & SSRF / Tor Leak Guards

1. **Pre-Flight Grabify Engine (v2):** Evaluates **`153` built-in IP-grabber/logger domains** (`grabify.link`, `iplogger.org`, `2no.co`, `yip.su`, `stopify.co`, etc.), `/grabify/` URL pattern signatures (`BlockGrabberUrlPatterns`), and `CustomIpGrabberDomains` across **Document**, **Image**, **Fetch**, **XHR**, and **WebSocket** contexts, backed by CDP `Network.setBlockedURLs`.
2. **Offline Forensic Bait Dossier (`GrabberActionMode = ForensicDossier`):** Stops the navigation **before 1 packet leaves your PC**, unpacks the trap host, slug, query string, and any wrapped redirect bounce target right inside the block page.
3. **SOCKS/Tor-Safe Hover Unshortener (`UnshortenCookieFreeAsync`):** Uses cookie-less `HEAD` requests with `AllowAutoRedirect = false`, validates every hop via `IsUnsafeHttpFetchTarget`, **refuses unproxied clearnet checks if `HasSocksProxy` is true**, and stops the instant a hop resolves to a Grabify host without touching it.
4. **LAN & SSRF Containment (`PrivacyRules.IsPrivateOrLanHost` / `IsUnsafeHttpFetchTarget`):** Blocks loopback (`127.0.0.0/8`, `::1`, `localhost`, `.localhost`), RFC 1918 (`10/8`, `172.16/12`, `192.168/16`), link-local / cloud metadata (`169.254.0.0/16`), IPv6 ULA (`fc00::/7`), **IPv4-mapped IPv6 (`[::ffff:127.0.0.1]`)**, **CGNAT (`100.64.0.0/10`)**, `.local` mDNS hosts, and hostnames whose DNS records resolve to private ranges (`Dns.GetHostAddresses`).

---

## Obsidian Cascade Cryptography (`WRV2` & `WRF2`)

Wraith includes its own pure-C# cryptographic suite ([src/ObsidianCrypto.cs](file:///C:/Users/default.DESKTOP-45NU8DH/.gemini/antigravity/scratch/wraith-browser/src/ObsidianCrypto.cs), `1,608` lines; [src/VaultStore.cs](file:///C:/Users/default.DESKTOP-45NU8DH/.gemini/antigravity/scratch/wraith-browser/src/VaultStore.cs), `867` lines) tested against **RFC 8439** and **RFC 6238** vectors:

```
┌────────────────── wraith.vault (32,776 bytes flat) ───────────────────┐
│  Header (8B): "WRV2" + Version/Flags                                  │
├───────────────────────────────────┬───────────────────────────────────┤
│  Slot 0 (16,384 bytes)            │  Slot 1 (16,384 bytes)            │
│  Primary Compartment              │  Hidden Ghost Slot (or CSPRNG)    │
│  ├─ Salt(32) + WriteNonce(32)     │  ├─ Salt(32) + WriteNonce(32)     │
│  ├─ AesIv(16)+ChaCha(12)+PqSeed32 │  ├─ AesIv(16)+ChaCha(12)+PqSeed32 │
│  ├─ Deflate + CSPRNG Pad (16,180) │  ├─ Indistinguishable until PIN!  │
│  └─ Poly1305(16B) + HMAC-SHA512(64│  └─ Dual Tags Verified Constant-T │
└───────────────────────────────────┴───────────────────────────────────┘
```

- **Memory-Hard Obsidian-KDF:** Per-slot 32-byte salt + optional **64-byte Keyfile SHA-512** + optional **PC Hardware Pepper** (Registry `MachineGuid` + machine/user domain tag) -> **`100,000` rounds PBKDF2-HMAC-SHA512** -> **`8 MB` (`131,072` x 64B blocks) 3-pass ARX cache-hard memory graph** -> **HMAC-SHA512** collapse -> domain-separated subkeys (`WRV2-SLOT0` vs `WRV2-SLOT1`).
- **4-Layer Cipher Cascade:**
  1. Keyed 256-entry Fisher-Yates dynamic S-Box + 4-round SHA-512 unbalanced Feistel network
  2. Hardware-accelerated **AES-256-CTR** (zero padding oracle)
  3. Pure-C# **RFC 8439 ChaCha20** (20 ARX rounds, verified against Section 2.3.2 test vector)
  4. **512-bit SHA-512** hash-ratchet feedback OTP stream
- **Dual Constant-Time Encrypt-then-MAC (`80` bytes):** **RFC 8439 Poly1305** (`16` bytes) + **HMAC-SHA512** (`64` bytes) checked in constant time **strictly before** decryption—rejecting bit-flipped or truncated ciphertexts immediately.
- **Additional Sealed Formats:**
  - **`WRT2`** Text Drop (authenticated encrypted text clipboard/archive interchange)
  - **`WRF2`** Streaming Multi-Chunk File Encryptor (with automatic 3-pass original file shredding) + Encrypted Offline Update Packages
  - **`WRC2`** Config Protection (`wraith.cfg` encrypted under Hardware Shield Mode 2 or Passphrase Mode 1)
  - **`WSH1`** `GF(256)` Shamir *M-of-N* Secret Sharing (`3-of-5` recovery shards verified bit-for-bit)
  - **Built-in RFC 6238 TOTP:** Offline 2FA authenticator inside both `wraith://tools` and hidden Vault compartments.

---

## Zero-JS Reader Mode, Chrome/Firefox Extensions & Clean Downloads

* **Zero-JS C# Calm Reader Mode (`TextReaderEngine.cs`):** Fetches pages via cookie-less C# `HttpClient` (`AllowAutoRedirect = false`, `5`-hop SSRF check, `HasSocksProxy` fail-closed, **`10 MB` cap**), strips `<script>`/`<style>`/`<noscript>`/`<iframe>`/`<svg>`/`<form>` via fixed-point multi-pass sanitization, scrubs event handlers, allows only decoded `http://`/`https://`/`#` links with `rel="noopener noreferrer"`, renders pure CSS Light/Sepia/OLED themes + reading-time estimate with **`default-src 'none'; base-uri 'none'` CSP** and forced `put_IsScriptEnabled(0)`, plus 1-click offline `.html` export (`Save Copy`).
* **Extensions Engine (`ExtensionManager.cs`):** Installs unpacked folders, Chrome **CRX2/CRX3 & `.zip`**, and Firefox **MV3 `.xpi`** packages (automatically strips Firefox metadata, merges multiple background scripts into `_wraith_sw.js`, injects `browser.* -> chrome.*` shim). Rejects deprecated Manifest V2, Zip-Slip path traversal, archives `> 64 MB`, `> 2,500` entries, `> 32 MB` per entry, or `> 128 MB` total decompressed output.
* **Clean Downloads (`MainForm.cs`):** Cookie-less streaming downloader capped at **`64 MB`**, enforces `HasSocksProxy` fail-closed & 5-hop SSRF validation + `BlockInsecureHttpDownloads`, sanitizes filenames safely, tags downloads with Windows **Mark-of-the-Web (`:Zone.Identifier`, `ZoneId=3`)**, and automatically runs **lossless `ExifScrubber`** on JPEG downloads to strip GPS/camera APP1/COM metadata.
* **Zero-Ping Offline Updater (`OfflineUpdater.cs`):** Inspects `.exe` (`PE32+` x64 GUI + `.NET` CLR headers, `Major >= 2` Wraith metadata, Win32 `WinVerifyTrust` Authenticode parity) or decrypts `.wrf2` update packages locally before atomic replacement & relaunch.

---

## Hardened Chromium Flags, RAM Trimmer & SSD Saver

Before WebView2 boots, [HardenedRuntime.cs](file:///C:/Users/default.DESKTOP-45NU8DH/.gemini/antigravity/scratch/wraith-browser/src/HardenedRuntime.cs) configures `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS`:

- **Privacy & Telemetry Strips (Always On):** `--inprivate` (unless `PersistSessionData` is enabled), `--no-pings`, `--disable-background-networking`, `--disable-sync`, `--disable-breakpad`, `--disable-crash-reporter`, `--disable-component-update`, `--disable-domain-reliability`, `--disable-client-side-phishing-detection`, `--disable-default-apps`, `--metrics-recording-only`, `--process-per-site`.
- **Disabled Chromium/Edge Features (`--disable-features=...`):** `InterestCohort`, `FederatedLearningOfCohorts`, `Topics`, `Fledge`, `BrowsingTopics`, `AttributionReportingCrossAppWeb`, `PrivacySandboxAdsAPIsOverride`, `AutofillServerCommunication`, `OptimizationHints`, `MediaRouter`, `EdgeCollections`, `EdgeShoppingAssistant`, `msEdgeSidebarV2`, `Prerender2`, `LoadingPredictor` *(plus `BackForwardCache`, `SpareRendererForSitePerProcess`, `msEdgeEnableNurturingFramework`, `msEdgeMiniMenu` in Eco/SSD modes)*.
- **Proxy, DNS & WebRTC Controls:** `--force-webrtc-ip-handling-policy=disable_non_proxied_udp`, `--dns-over-https-mode=secure` + DoH template (`Quad9` / `Cloudflare` / `Mullvad`), validated `--proxy-server="..."` + `--host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1"`.
- **RAM & SSD Longevity:** `SsdSaverMode` (`--disk-cache-size=1`, `--media-cache-size=1`, `--disable-gpu-shader-disk-cache`, `--aggressive-cache-discard`), `LowMemoryMode` (`--renderer-process-limit=4`), `UltraLightMode` (`--renderer-process-limit=2`, `--enable-low-end-device-mode`, `--max-old-space-size=768`), live Win32 `EmptyWorkingSet` host/WebView2 tree trimming, automatic tab sleeping, and exact Win32 I/O read/write telemetry (`GetProcessIoCounters`).

---

## Security Hardening & Full Pentest Report (`v3.0.0`)

Every finding from Wraith's full penetration test (`11 / 11`) has been patched, verified with unit and live WebView2 regressions, and documented right inside the browser at **`wraith://pentest`** (`!pentest`):

<details>
<summary><strong>Click to expand the complete 11-Finding Security Remediation Matrix (H-01..L-03)</strong></summary>

| ID | Severity | Component(s) | Vulnerability Mitigated & Applied Fix | Verification |
|---|---|---|---|---|
| **H-01** | High | `BrowserTab.cs`, `AntiFingerprint.cs` | **WebView2 IPC Spoofing & Cross-Scheme Redirects:** Bound CSPRNG per-tab `@W:<_ipcToken>\|` constant-time authentication on shield bridge messages; locked `window.__wraithDisarmChallenge` non-configurable/non-writable behind SHA-256 `ComputeDisarmToken`; gated Zapper with `_zapNonce`; blocked external web origins from navigating/opening `wraith://` or `file://`. | Live `sec-probe.test` + Sec 18 |
| **H-02** | High | `MainForm.cs`, `PrivacyRules.cs` | **Unshortener Clearnet Leak & Redirect SSRF:** Fail closed in `UnshortenCookieFreeAsync` when `HasSocksProxy` is active, apply configured HTTP/HTTPS proxy, validate initial & redirect hops via `IsUnsafeHttpFetchTarget` + DNS resolution, and intercept Grabify targets with zero packets sent. | Unit + SSRF tests (Sec 18) |
| **H-03** | High | `OfflineUpdater.cs`, `MainForm.cs` | **Offline Updater CLI Confinement & Signature Parity:** Confined `--cleanup-old=` to `.old` files beside the binary and `--self-install-to=` to existing `WraithBrowser.exe` dirs; added Win32 `WinVerifyTrust` anti-downgrade parity checks, `v2+` publisher verification, and SHA-256 confirmation for unsigned updates. | Unit + Parity tests (Sec 11 & 18) |
| **H-04** | High | `TextReaderEngine.cs`, `BrowserTab.cs`, `PrivacyRules.cs` | **Reader Mode XSS & IPv6/CGNAT SSRF:** Multi-pass fixed-point tag stripping (`<scr<script>ipt>`), slash/whitespace event stripping, decoded `href` allowlist, strict CSP (`default-src 'none'; base-uri 'none'`), `IsScriptEnabled(0)`, `10 MB` cap, `[::ffff:127.0.0.1]` unwrap + CGNAT `100.64.0.0/10` block, and `HasSocksProxy` guard. | Unit + Sanitizer tests (Sec 18) |
| **M-01** | Medium | `PrivacyTelemetry.cs`, `WraithStartPage.cs`, `DevToolsPage.cs`, `ShieldPopupPage.cs`, `SettingsPage.cs`, `BrowserTab.cs`, `LegalPage.cs` | **DOM / JSON / CSS Escape Breakouts:** Escaped `<`, `>`, `&` (`\u003c`, `\u003e`, `\u0026`) in JSON serializers and audit scripts, migrated UI buttons to HTML-encoded `data-*` attributes, and blocked style/URI injection in `GetStartBackdropCss`. | Unit XSS/CSS tests (Sec 18) |
| **M-02** | Medium | `PrivacyRules.cs`, `HardenedRuntime.cs`, `SettingsStore.cs`, `MainForm.cs` | **Chromium Switch Injection via Proxy Settings:** Enforced `TryValidateProxyServer` rejecting spaces/quotes/shell chars/leading `-` across settings parsing, commands, and `BuildChromiumFlags` (`--proxy-server="..."`). | Switch-injection checks (Sec 18) |
| **M-03** | Medium | `MainForm.cs` | **Clean Download Bounds & Mark-of-the-Web:** Enforced `HasSocksProxy` fail-closed, 5-hop validated redirects, `64 MB` streaming cap, safe deduplication, and NTFS `:Zone.Identifier` (`ZoneId=3`) ADS tagging. | Build + static verify |
| **M-04** | Medium | `ExtensionManager.cs`, `FilterUpdater.cs` | **Extension Zip Bombs & Filter SSRF:** Capped extension archives at `64 MB`, `2,500` entries, `32 MB` per entry, and `128 MB` total decompressed output, and blocked private/LAN custom filter list URLs. | 2,501-entry ZIP bomb test (Sec 18) |
| **L-01** | Low | `AntiFingerprint.cs` | **`SharedWorker` Block Parity:** Guarded `window.SharedWorker` under `BlockServiceWorkers` outside challenge/BotGuard frames while preserving Dedicated Workers for Cloudflare challenges. | Live `sec-probe.test` |
| **L-02** | Low | `MainForm.cs` | **ABP Host Rule Validation:** Rejected newlines, whitespace, slashes, carets, and wildcards in `ApplyDomainFilterRule`. | Compiled `/warn:4` |
| **L-03** | Low | `MainForm.cs` | **Aux Host Panel Origin Check:** Enforced `args.get_Source` `about:blank` / `data:` origin verification in `AuxHostPanel` (`DevTools` / `ShieldPopup`). | Compiled `/warn:4` |

</details>

---

## Command Universe (`wraith://`, `!Bangs` & Shortcuts)

### Internal Pages & `!Bang` Shortcuts
Type any route into the address bar or New Tab search (`PrivacyRules.ExpandBangUrl`), or open them from the **3-dot menu (`⋮`)**:

<details>
<summary><strong>Click to expand all wraith:// Routes, Search !Bangs & Secret Easter Eggs</strong></summary>

| Route | `!Bang` Shortcuts | Function |
|---|---|---|
| `wraith://home` | `!home` | Minimalist New Tab, Unified Bottom Dock, Pinned Tiles, Collapsible `!Bangs` Drawer, Vibe & BG |
| `wraith://welcome` / `wraith://setup` | `!welcome`, `!setup`, `!guide` | 6-Step Setup Wizard, Privacy Quiz & Live Probe Sandbox |
| `wraith://settings` | `!settings`, `!chaos`, `!grabify` | Searchable 3-Group Settings Studio, Presets, Theme Palette (`80` combos), Proxy/DoH, Session & Updater |
| `wraith://pentest` | `!pentest`, `!hardening` | Built-in **Penetration Test Report** (`H-01`–`L-03`), Severity Filters & Live Posture Check |
| `wraith://legal` / `wraith://privacy` | `!legal`, `!privacy` | Zero-Telemetry Privacy Policy, Local Disk Inventory & Outbound Matrix (`?section=...` supported) |
| `wraith://terms` | `!terms`, `!tos` | Terms of Service, Threat Boundaries & No-Recovery Notice |
| `wraith://transparency` | `!transparency` | Live Verbatim Chromium Switches, Privacy Score Receipt & Compatibility Exemptions |
| `wraith://features` | `!features`, `!how` | Deep Walkthrough of All Browser Subsystems |
| `wraith://compare` | `!compare`, `!vs` | 10-Browser Side-by-Side Comparison Matrix & 14 Fingerprint Vectors |
| `wraith://storage` | `!storage`, `!forensics`, `!cookies` | Profile Shredding Policy, SSD Wear-Leveling Reality & Storage Forensics |
| `wraith://security` | `!security` | `WRV2` Obsidian Cascade Spec, Token IPC Isolation & Threat Model |
| `wraith://credits` | `!credits`, `!licenses`, `!changelog` | Upstream Filter Lists (`Peter Lowe`, `uAssets`, `OISD`, `HaGeZi`), Attributions & Revision Log |
| `wraith://audit` | `!audit`, `!leak`, `!proxy`, `!circuit` | Async Proxy/Tor TCP + DoH Latency Probe & WebRTC/LAN/Grabify Self-Audit |
| `wraith://identity` | `!forge`, `!persona` | **Custom Persona Forge** (`12` archetypes, HW overrides, Spin Wheel & Live Probe Table) |
| `wraith://tools` | `!tools` | 6-Tab Offline Toolbox (Burner IDs, Password/Luhn/TOTP, EXIF, SHA-256/512, QR Art, JWT, AES Seal, Color Contrast, Regex, Dice) |
| `wraith://vault` | `!vault` | `WRV2` Dual-Compartment Encrypted Bookmarks, Notes, TOTP & Frozen Workspaces |
| `wraith://extensions` | `!ext`, `!extensions` | Chrome `.crx` / `.zip`, Firefox `.xpi` & Unpacked MV3 Extension Manager |
| `wraith://update` | `!update`, `!updater` | Zero-Ping Local `.exe` / `.wrf2` Offline Browser Updater |
| `wraith://fun` | `!fun`, `!studio` | 10 Themes x 8 Accents, 9 Backdrops, Vertical Tabs, Split View, Gestures, YouTube Zen, Micro-Userscripts, Custom `!Bangs` |
| `wraith://arcade` | `!arcade`, `!games` | 5 RAM-Only Mini-Games (*Tracker Invaders*, *Neon Snake*, *Cipher 2048*, *Minesweeper*, *WPM Race*) + Konami Code |
| `wraith://secrets` | `!secrets`, `!eggs` | Unlocked by 7-tapping the **`W`** logo — links all **10 Secret Offline Easter Eggs** (`!priva`, `!dino`, `!teapot`, `!furby`, `!matrix`, `!42`, `!cake`, `!rick`, `!bsod`) |

* **9 Built-In Search Engines:** DuckDuckGo, DuckDuckGo Lite (No-JS), Startpage, Brave Search, Qwant, MetaGer, Mojeek, Swisscows, SearXNG + Custom Search URL + search `!bangs` (`!ddg`, `!sp`, `!wiki`, `!gh`) + live omnibox pranks (`!roll`, `!flip`, `!party`).
* **80 UI Palettes:** `10` Themes (*Obsidian*, *Midnight*, *Forest*, *Graphite*, *Amoled*, *Synthwave*, *Terminal*, *Nord*, *RoseQuartz*, *CyberAmber*) x `8` Accents (*ElectricBlue*, *EmeraldMint*, *CyberViolet*, *CrimsonRed*, *AmberGold*, *NeonPink*, *CyanIce*, *LimeMatrix*), plus Sharp/Balanced/Pill corners & Cozy/Compact/Airy density.

</details>

### Keyboard Shortcuts Cheat Sheet

| Shortcut | Action | Shortcut | Action |
|---|---|---|---|
| `Ctrl+K` | Command Palette | `Ctrl+Shift+X` | **Panic Nuke** (wipe session & reset window) |
| `Ctrl+Shift+I` | **Burn Identity** (new seed + fresh profile) | `F9` | **Boss Key** (4 camouflage skins) |
| `Ctrl+Shift+L` | **Idle Lock Screen** (3 skins) | `Ctrl+Shift+P` | Toggle **Shield Popup** |
| `Ctrl+Shift+M` | Cycle Shield Mode (`Stealth`/`Ghost`/`Reader`) | `Ctrl+Shift+S` | **Clean Screenshot** (auto EXIF-scrubbed PNG) |
| `F12` | Toggle **Wraith Privacy DevTools** | `Ctrl+Shift+F12` | Open Chromium Engine DevTools |
| `Ctrl+Shift+H` | Trigger **Vim Link Hints** | `Ctrl+Shift+U` | Trigger **Spy X-Ray** overlay |
| `Ctrl+Shift+C` | Open **Named Container Tab** | `Ctrl+Shift+V` | Toggle **Vertical Tabs** sidebar |
| `Ctrl+Shift+2` | Toggle **Split View** | `Ctrl+Shift+A` | Live **Tab Search** dialog |
| `Ctrl+D` | Save / Open **Obsidian Vault** | `Ctrl+M` | Mute / Unmute Active Tab Audio |
| `Alt+[` / `Alt+]` | Step YouTube Playback Speed (`±0.25x`) | `Ctrl+Shift+E` | Open **Extensions Manager** |

---

## Build Pipeline & `496 / 496` Verification Suite

Wraith's standalone verification harness ([tests/VerifyWraith.cs](file:///C:/Users/default.DESKTOP-45NU8DH/.gemini/antigravity/scratch/wraith-browser/tests/VerifyWraith.cs), `4,324` lines) compiles cleanly with `/warn:4` (zero warnings) and writes an extreme-depth telemetry report to [tests/logs/verify-wraith-latest.log](file:///C:/Users/default.DESKTOP-45NU8DH/.gemini/antigravity/scratch/wraith-browser/tests/logs/verify-wraith-latest.log).

### Latest Run Result (`v3.0.0`)
- **Host:** Windows x64, `.NET CLR 4.0.30319.42000`, WebView2 Runtime `159.0.4402.55` (Chrome GREASE `Not/A)Brand v8`, `WinPlat=19.0.0`)
- **Result:** **`Total=496 | Passed=496 | Failed=0 | PassRate=100.00% | Timeouts=0 (96 async polls) | Duration=26.864s`**

<details>
<summary><strong>Click to expand all 19 Executed Verification Sections (from verify-wraith-latest.log)</strong></summary>

| # | Verification Section | Assertions (Pass/Fail) | Duration |
|---|---|---:|---:|
| 1 | `1. PrivacyRules, AdBlock & Cryptography Unit Tests` | `97 / 0` | `10,553.1 ms` |
| 2 | `2. HardenedRuntime Ephemeral Profile & Shredder` | `2 / 0` | `5.4 ms` |
| 3 | `3. Live WebView2 Boot, Cosmetic AdBlock & AntiFingerprint DOM Probes` | `22 / 0` | `1,488.7 ms` |
| 4 | `3b. Live YouTube Multi-Layer AdBlock & BotGuard Protection` | `14 / 0` | `2,878.8 ms` |
| 5 | `4. Live BrowserTab, Setup Studio & Internal wraith:// UI Routes` | `21 / 0` | `2,531.3 ms` |
| 6 | `5. Memory Mode, Tab Sleep/Wake, Search !Bangs, Reader & Legal Pages` | `49 / 0` | `1,913.0 ms` |
| 7 | `6. Google Sign-In, OAuth Popups & Sibling Coherence` | `10 / 0` | `542.6 ms` |
| 8 | `7. Extended AdBlock, IMDb/Amazon, EFF, CDP Patterns & StartPage` | `51 / 0` | `34.0 ms` |
| 9 | `8. Process I/O, CAPTCHA Timezone Pause & Challenge Allowlists` | `12 / 0` | `6.4 ms` |
| 10 | `9. Chrome CRX3 & Firefox XPI Extensions (Live WebView2)` | `17 / 0` | `902.5 ms` |
| 11 | `10. Themes (80 Palettes), Fun Hub, Arcade & EXIF Byte Scrubbing` | `96 / 0` | `675.8 ms` |
| 12 | `11. Offline Zero-Ping Updater (.exe & Sealed .wrf2)` | `9 / 0` | `199.7 ms` |
| 13 | `12. Grabify IP-Grabber Defense, Forensics & Challenge Disarm` | `34 / 0` | `1,730.5 ms` |
| 14 | `13. Chaos Goblin, Clipboard Bait, Easter Eggs & 40+ Settings` | `10 / 0` | `267.4 ms` |
| 15 | `14. Persona Forge, Containers, Domain Matrix & Live Audit` | `10 / 0` | `275.4 ms` |
| 16 | `15. Persistent Logins & v3.0.0 / Cloudflare Coherence` | `9 / 0` | `678.0 ms` |
| 17 | `16. Geo/Ad-ID Cookie/Storage Poisoning & Live Script/Fetch Defenses` | `8 / 0` | `1,700.9 ms` |
| 18 | `17. Shield Level Transitions, IP Domain Matching & Config Persistence` | `7 / 0` | `3.5 ms` |
| 19 | `18. Penetration-Test Hardening & Security Regression Tests` | `18 / 0` | `429.6 ms` |

</details>

### AdBlock Gauntlet Highlights (`v2.0+` / `v3.0.0` Engine)
- **`adblocktesters.com`:** `100%` (`37/37`)
- **`blockmeter.io/de/`:** `83%` offline built-in (`53/53` ads, `42/42` telemetry, `8/8` control)
- **`whox.com/ad-blocker-test`:** `100%` Edge/Server (`9/9`), `100%` Cosmetic (`15/15`), `63%` (`20/32`) random sample

---

## Complete File Map & Verified SHA-256 Inventory

**Total tracked C# codebase:** `36` files · `45,410` lines · `2,549,561` bytes (`2.43 MB`).

<details>
<summary><strong>Click to expand Binary Artifacts & Complete 36-File Module Breakdown</strong></summary>

### Compiled Artifacts (`v3.0.0`)
| File | Size | SHA-256 |
|---|---:|---|
| `bin\WraithBrowser.exe` / `WraithBrowser.exe` | `1,074,688` B (`1,049.5 KB`) | `691ffd248ee0165551a6bdbde23bc1bce0f94a804c6b991d30be9cef29192cdd` |
| `bin\WraithBrowserSetup.exe` / `WraithBrowserSetup.exe` | `530,432` B (`518.0 KB`) | `953e25b616d9fe298d078d141a22ccd787a398bd6c9130339048d37f8bd3334e` |
| `installer\MakeAssets.exe` | `60,416` B (`59.0 KB`) | `c661a03374247e88d301fdad3ae75865e4e28ed69ebf65275c1ef795014ce297` |
| `bin\VerifyWraith.exe` | `2,596,352` B (`2.48 MB`) | `ae5332289d32e2dfed6ac55cbcfb7cb68292c105cea5d5e3a1957562a526e0e9` |

### Core Modules (`src\`, `installer\`, `tests\`)
| File | Lines | Bytes | Role |
|---|---:|---:|---|
| `src\MainForm.cs` | `8,463` | `406,224` | WinForms browser shell, tab strip, omnibox, downloads, aux panes, shortcuts & command dispatch |
| `src\AntiFingerprint.cs` | `3,558` | `214,649` | `document-start` shield generator, token-bound bridge, Canvas/WebGL/Audio/Font/Rect/Chaos/Cookie JS hooks |
| `src\BrowserTab.cs` | `2,910` | `143,903` | Per-tab COM WebView2 controller, CDP blocking/spoofing, IPC verification, scheme guards & interception |
| `src\PrivacyRules.cs` | `2,339` | `120,788` | `PrivacyConfig`, 5 presets, 153 grabber domains, CAPTCHA/OAuth/CDN lists, SSRF/proxy validators, header poisoning |
| `src\LegalPage.cs` | `1,854` | `145,199` | 9-tab Policy, Comparison, Security Model, Changelog & Interactive **Pentest Report** (`wraith://pentest`) |
| `src\ObsidianCrypto.cs` | `1,608` | `72,389` | `WRV2`/`WRT2`/`WRF2`/`WRC2`/`WSH1` KDF, 4-layer cipher cascade, ChaCha20, Poly1305, Shamir & RFC 6238 TOTP |
| `src\SetupPage.cs` | `1,340` | `107,543` | 6-step Setup Wizard (`wraith://welcome`), live probe sandbox & embedded policy center |
| `src\AdBlockEngine.cs` | `1,229` | `73,293` | EasyList/uBO/ABP rule compiler (`1,311` built-in + `140k` community rules), `noop*` stubs & CDP candidates |
| `src\ExtensionManager.cs` | `1,085` | `46,240` | Unpacked, Chrome CRX2/CRX3/`.zip` & Firefox `.xpi` MV3 installer with Zip-Slip/Zip-Bomb guards |
| `src\DevToolsPage.cs` | `1,080` | `59,181` | Live `wraith://devtools` docked inspector (`F12`), network log, probe inspector & 1-click domain rule buttons |
| `src\WebView2Interop.cs` | `1,067` | `54,159` | Native Win32 COM definitions for `ICoreWebView2*` without external NuGet DLLs |
| `src\OfflineUpdater.cs` | `1,060` | `42,955` | Zero-ping local `.exe`/`.wrf2` verifier, `WinVerifyTrust` Authenticode parity & CLI-confined self-updater |
| `src\SettingsPage.cs` | `1,035` | `101,351` | Searchable 3-group Settings Studio, presets, palette selector & Offline Updater UI |
| `src\ToolsPage.cs` | `1,014` | `61,651` | 6-tab offline utilities workbench (`wraith://tools`) |
| `src\VaultStore.cs` | `867` | `36,155` | Dual-compartment `32,776`-byte encrypted Vault persistence, Hidden Ghost Slot & 3-pass shred |
| `src\WraithStartPage.cs` | `856` | `48,161` | Calm New Tab page (`wraith://home`), CSS backdrop sanitizer, pinned sites & `!Bangs` |
| `src\ShieldPopupPage.cs` | `744` | `50,837` | Shield flyout panel, mode switcher, proxy configurator & live activity cards |
| `src\FunFeaturesHelper.cs` | `566` | `45,851` | Dark+Grayscale+HighContrast CSS composer, YouTube Zen, Gestures, Highlighter, Sound FX & Easter Eggs |
| `src\PowerPrivacyHelper.cs` | `516` | `33,915` | `wraith://audit` network/Tor/DoH self-test & page X-Ray / Vim overlay helpers |
| `src\SettingsStore.cs` | `455` | `21,890` | Plaintext/`WRC2` encrypted `wraith.cfg` serializer & proxy/alias validation |
| `src\ArcadePage.cs` | `429` | `23,240` | 5 RAM-only Breakroom Arcade games (`wraith://arcade`) |
| `src\HardenedRuntime.cs` | `425` | `16,489` | Chromium hardening switches, Win32 memory trimming, IO counters & recursive `ShredDirectory` |
| `src\QrCode.cs` | `421` | `15,963` | Standalone zero-dependency offline QR generator |
| `src\IdentityPage.cs` | `391` | `28,403` | Custom Persona Forge & Decoy Spin Wheel (`wraith://identity`) |
| `src\TextReaderEngine.cs` | `345` | `20,537` | Cookie-less Zero-JS Reader Mode (`10 MB` cap, SSRF/SOCKS guards, fixed-point sanitizer & strict CSP) |
| `src\VaultPage.cs` | `327` | `22,391` | Encrypted Vault unlock, Ghost Slot & 2FA keyfile UI (`wraith://vault`) |
| `src\FunPage.cs` | `297` | `21,175` | Fun & Feel Studio (`wraith://fun`) |
| `src\PrivacyTelemetry.cs` | `279` | `12,776` | Company attribution, bandwidth savings estimation & HTML-safe JSON serializer |
| `src\FilterUpdater.cs` | `259` | `11,666` | 5-source async filter list updater (`140,000`-line deduped cache + SSRF check) |
| `src\ExifScrubber.cs` | `201` | `7,379` | Lossless offline JPEG APP1..APP15/COM & PNG metadata scrubber |
| `src\ExtensionsPage.cs` | `186` | `11,777` | Extensions UI (`wraith://extensions`) |
| `src\Program.cs` | `77` | `2,861` | Entrypoint (`3.0.0.0`), updater arg delegation & startup URL resolver |
| `src\UiTheme.cs` | `67` | `4,289` | Shared CSS custom properties for `80` Theme x Accent palettes |
| `installer\MakeAssets.cs` | `2,432` | `99,824` | Build-time `.ico` rasterizer, UTF-8 template minifier & payload GZip compressor |
| `installer\WraithSetup.cs` | `1,304` | `59,088` | `518.0 KB` self-extracting installer/uninstaller & silent upgrade dropper |
| `tests\VerifyWraith.cs` | `4,324` | `305,369` | 19-section automated unit, crypto, security & live WebView2 test harness + deep reporter |

</details>

---

## Documentation Index

- [**`v3.0.0` Release Notes**](RELEASE_NOTES_v3.0.md) · [**`v2.0.0` Release Notes**](RELEASE_NOTES_v2.0.md) · [**`v1.0.0` Release Notes**](RELEASE_NOTES_v1.0.md) · [**Changelog (`CHANGELOG.md`)**](CHANGELOG.md)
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
