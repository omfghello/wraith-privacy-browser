# Transparency Report, Hardening Flags & Local Storage (`v3.0.0`)

> **Plain-English Summary:** Wraith never dials home, never phones telemetry servers, and never checks for updates in the background. Everything written to your hard drive, every Chromium startup flag, and every narrow exception needed so Google Sign-In or Cloudflare CAPTCHAs still work is listed openly right here—and live inside the browser at **`wraith://transparency`** and **`wraith://storage`**.
>
> **Our Commitment to Users:** You shouldn't need Wireshark to know what your browser saves on disk or sends on the wire. If we make a compatibility tradeoff (like keeping Google OAuth working or letting you opt into Persistent Logins), we document the *exact* filenames, URLs, and risks upfront.

---

## 1. Ephemeral Mode vs. Opt-In Persistent Logins

By factory default (**`PersistSessionData = false`**), Wraith runs like a clean burn room:
* Every session launches WebView2 with `--inprivate` inside a fresh `%TEMP%\Wraith_<12hex>` directory.
* When you close the browser (or hit **`Ctrl+Shift+X` Panic Nuke**), volatile tabs, history, caches, cookies, and temporary profiles are shredded on exit (`HardenedRuntime.ShredDirectory`), overwriting targeted files up to **`8 MB`** with zero-bytes before unlinking.

### Opt-In Persistent Logins (`PersistSessionData = true`)
Many daily users want a hardcore privacy browser *without* re-entering 2FA and logging back into email, GitHub, or YouTube every morning. When you explicitly flip **Keep Logins Between Sessions (Opt-In)** ON in Settings (`wraith://settings`):
1. Wraith omits `--inprivate` and stores browser session state under **`%LOCALAPPDATA%\WraithBrowser\PersistentSession`**.
2. Your first-party logins stay intact cleanly across restarts—even while third-party trackers remain blocked and fingerprinting shields remain active.
3. Normal window closes leave `%LOCALAPPDATA%\WraithBrowser\PersistentSession` untouched; you can selectively wipe it anytime via **Wipe Saved Logins** without deleting your `WRV2` vault or settings.

---

## 2. Complete Local Disk Inventory

Wraith stores **zero telemetry profiles** and **zero cloud-synced history**. Every possible file path touched on Windows is enumerated below:

| File / Folder | Path on Windows | Encryption / Lifetime | Purpose |
| :--- | :--- | :--- | :--- |
| **Settings Config (`wraith.cfg`)** | `%LOCALAPPDATA%\WraithBrowser\wraith.cfg` | Plaintext INI by default, **or** **`WRC2`** encrypted (Mode 1 Passphrase or Mode 2 Hardware-locked) when Shielded | Remembers your shield preset, theme, `!bangs`, and preferences |
| **Obsidian Vault (`wraith.vault`)** | `%LOCALAPPDATA%\WraithBrowser\wraith.vault` | **`WRV2` Obsidian Cascade** (`32,776`-byte fixed Dual-Slot envelope; legacy `WRV1` auto-upgrades) | Bookmarks, Secure Notes, Offline TOTP 2FA codes, Frozen Workspaces (incl. invisible Hidden Slot 1) |
| **Persistent Session (Opt-In)** | `%LOCALAPPDATA%\WraithBrowser\PersistentSession\` | Protected by Windows user profile / NTFS / BitLocker (only created if `PersistSessionData = true`) | Keeps login cookies across restarts when enabled |
| **Community AdBlock Lists** | `%LOCALAPPDATA%\WraithBrowser\community_lists.txt` | Plaintext host/pattern cache refreshed only when missing/`>= 48h` stale (`7` days in SSD Saver) or on manual refresh | Up to `140,000` rules from the `5` built-in sources |
| **IP-Grabber Lists** | `%LOCALAPPDATA%\WraithBrowser\ipgrabber_lists.txt` | Plaintext host additions | Custom + optional DeGrabify additions beyond `153` built-in hosts |
| **Extensions (Opt-In)** | `%LOCALAPPDATA%\WraithBrowser\Extensions\` + `extensions.cfg` | Inert on disk unless `EnableExtensions = true` | Unpacked/adapted `.crx`/`.zip`/`.xpi` MV3 packages |
| **Default Ephemeral Room** | `%TEMP%\Wraith_<12hex>` | Ephemeral (`--inprivate`), shredded via `ShredDirectory` on clean exit | Active WebView2 working space when Persistent Logins are OFF |
| **Clean Downloads** | User-chosen folder / `Downloads\` | Raw bytes written (images EXIF-stripped automatically) + NTFS `:Zone.Identifier` (`ZoneId=3`) | Tracker/cookie-free HTTPS downloads (`64 MB` streaming cap) |

---

## 3. Hardened Chromium Flags (`HardenedRuntime.cs`)

Before initializing WebView2 (`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS`), `HardenedRuntime.BuildChromiumFlags` passes these flags automatically:

* **`--inprivate`** *(when `!PersistSessionData`)* — isolates temporary cookies/storage cleanly
* **`--no-pings`**, **`--disable-background-networking`**, **`--disable-sync`**, **`--disable-breakpad`**, **`--disable-crash-reporter`**, **`--disable-component-update`**, **`--disable-domain-reliability`**, **`--disable-client-side-phishing-detection`**, **`--disable-default-apps`**, **`--metrics-recording-only`** — strips telemetry pings, updater calls, and background telemetry services
* **`--disable-features=msSmartScreenProtection,msEdgeShoppingAssist,AutofillServerCommunication,InterestFeedContentSuggestions,OptimizationHints,MediaEngagementBypassAutoplayPolicies,Prerender2,LoadingPredictor...`** — adds **`BackForwardCache,SpareRendererForSitePerProcess,msEdgeEnableNurturingFramework,msEdgeMiniMenu`** in `LowMemoryMode`, `UltraLightMode`, or `SsdSaverMode`
* **`--disable-speech-api`** — enforced in `Ghost` mode or `UltraLightMode`
* **`--disable-extensions`** — enforced whenever `!EnableExtensions`
* **`--renderer-process-limit=2`** (`--enable-low-end-device-mode`, `--js-flags="--max-old-space-size=768 --optimize-for-size"`) in `UltraLightMode`, or `4` renderers / `1536 MB` heap in `LowMemoryMode`
* **`--disk-cache-size=1 --media-cache-size=1 --disable-gpu-shader-disk-cache --aggressive-cache-discard`** — applied when `SsdSaverMode` is active to eliminate NAND flash cache churn
* **`--force-webrtc-ip-handling-policy=disable_non_proxied_udp`** — enforced when `BlockWebRtc` is active
* **`--dns-over-https-mode=secure --dns-over-https-templates=...`** — enabled when a DoH provider is selected
* **`--proxy-server="<safeProxy>" --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1"`** — validated via `TryValidateProxyServer` to seal DNS leaks outside SOCKS5/HTTP proxies

---

## 4. Network Contact Matrix & Documented Exemptions

| Traffic Type | When It Happens | Privacy Control |
| :--- | :--- | :--- |
| **Background Browser Telemetry / Update Checks** | **NEVER (`0` packets)** | Updates are 100% manual offline verification (`wraith://update` / [How We Update](HOW_WE_UPDATE.md)) |
| **Community AdBlock Lists (`5` sources)** | At startup only if missing or stale (`>= 48h` / `7` days in SSD Saver), or when you click *Update Lists* | Non-identifying HTTPS GETs (`WraithBrowser/1.0 FilterUpdater`) with `140,000`-rule limit (`FilterUpdater.cs`) |
| **Hover Unshortener / Reader Mode / Clean Download** | **Only** on your explicit action | Cookie-less HTTP, SSRF-blocked (LAN/loopback/CGNAT/IPv4-mapped IPv6), and **fail-closed (`HasSocksProxy`)** if a SOCKS proxy is set |
| **Google Sign-In / OAuth / YouTube BotGuard** | When signing into Google or playing YouTube | Exempted sibling attestation hosts (`jnn-pa.googleapis.com`, `accounts.google.com`, `oauth2.googleapis.com`, `signaler-pa.googleapis.com`, `waa-pa.googleapis.com`, `IsSameBrandAssetCdn`) preserve login stability cleanly |
| **CAPTCHA & Turnstile Frames** | On sites serving human verification | Exempted across Cloudflare, reCAPTCHA, hCaptcha, AWS WAF, DataDome, Arkose, FriendlyCaptcha, etc. so challenges succeed cleanly |

---

## 5. Honest SSD Wear-Leveling Reality (`wraith://storage`)

Software can scrub temporary files securely (`ShredDirectory` zero-overwrites files up to `8 MB` before deletion), **but no user-space application controls SSD Flash Translation Layer (FTL) wear-leveling blocks** on modern NVMe/SATA drives. For physical adversaries who seize a powered-off drive, Wraith openly recommends combining **`PersistSessionData = false`** + **SSD Saver** (keeping disk writes near zero) + **Windows BitLocker / Full-Disk Encryption** + **`WRV2` (`wraith.vault`)**.

---

See also: [README](README.md) · [Security Policy & Audit](SECURITY.md) · [Tools & Obsidian Vault](TOOLS_AND_VAULT.md) · [Benchmarks & Testing](BENCHMARKS_AND_TESTING.md)
