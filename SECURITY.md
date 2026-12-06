# Security Policy — Wraith Privacy Browser

Security and honest threat modeling sit at the core of [Wraith Privacy Browser](https://github.com/omfghello/wraith-privacy-browser). No inflated marketing promises — here is exactly what Wraith guarantees, what cryptography it uses, and what sits outside a local browser's boundary.

---

## Supported Version

| Version | Supported? |
|---|---|
| `v1.0.x` | Yes — Active security & compatibility maintenance |

---

## What Wraith Protects (Cryptographically & Architecturally)

1. **Zero-Persistence Session Shredding (`HardenedRuntime.cs`)**
   - Every browsing session places WebView2 state inside an ephemeral `%TEMP%\Wraith_<random>` directory.
   - Exiting cleanly, rolling a New Identity, or pressing **Panic Nuke** triggers `HardenedRuntime.ShredDirectory(...)`, wiping cookies, storage, and history. On non-SSD-Saver runs, files up to `8 MB` can be zero-overwritten before unlinking.
   - Only sanitized user settings live in `%LocalAppData%\WraithBrowser\wraith.cfg` (no URL history, no search history, no session cookies).

2. **Bookmark Vault Cryptography (`VaultStore.cs`, format `WRV1`)**
   - **KDF**: `PBKDF2-HMAC-SHA256` with a random salt and **`60,000` iterations**, deriving two independent 256-bit keys (`encKey` and `macKey`).
   - **Encryption**: `AES-256-CBC` with PKCS7 padding and fresh per-save IV.
   - **Integrity / Auth**: `HMAC-SHA256` verified in constant time **before decryption** (Encrypt-then-MAC).
   - **Important**: There is **no PIN recovery backdoor**. If you forget your PIN, encrypted bookmarks cannot be recovered by design.

3. **Tools Text Locker (`ToolsPage.cs`)**
   - In-browser `WRAITH_GCM1` text locking uses standard WebCrypto `PBKDF2` (`100,000` iterations, `SHA-256`) + `AES-GCM` (`256-bit`) entirely offline in RAM.

4. **Privileged IPC Isolation (`BrowserTab.cs`)**
   - `WRAITH_CMD:*` messages coming over WebView2 `WebMessageReceived` are **strictly validated**: only synthetic documents (`data:` / `about:blank`) loaded under trusted internal `wraith://` routes (or `GO_BACK`/`ALLOW_PHISH:` on Wraith's own phishing interstitial) may invoke browser commands.
   - Normal websites (`https://...`) **cannot** forge `SET_PREF:`, `PANIC_NUKE`, `EXPORT_SETTINGS`, or `OPEN_SITE_NOTES` commands.

5. **Lossless Image Metadata Removal (`ExifScrubber.cs`)**
   - Strips JPEG `APP1`–`APP15` and `COM` segments (camera model, serials, GPS coordinates, software tags) and PNG `eXIf`, `tEXt`, `zTXt`, `iTXt`, and `tIME` chunks without re-encoding image pixel data.

6. **Network & Content Defenses (`PrivacyRules.cs` & `AntiFingerprint.cs`)**
   - Blocks external sites from scanning `localhost` / LAN private IP ranges (`BlockLanScanning`).
   - Warns on Punycode (`xn--`), mixed-script homoglyphs, and sensitive-brand typosquats (`CheckPhishingRisk`).
   - Blocks non-proxied WebRTC UDP IP leaks and clears `window.name` across cross-origin visits.

---

## Known Boundaries (Explicit Non-Goals)

- **IP Address & ISP Visibility**: Wraith does **not** run a built-in VPN or Onion router. Use a trusted VPN or enter a Tor SOCKS5 proxy (e.g., `socks5://127.0.0.1:9050`) in Settings if you need network-level IP anonymity.
- **Compromised Endpoint**: Local malware, keyloggers, or OS administrators running with equal or higher privileges on your Windows account can inspect process memory regardless of browser hardening.
- **Third-Party Extensions (`wraith://extensions`)**: Extensions stay disabled (`--disable-extensions`) by default. Enabling `EnableExtensions` lets loaded MV3 add-ons run under Chrome/WebView2 extension permissions — only load add-ons you trust!
- **Microsoft Edge WebView2 Binary**: Wraith relies on the OS-managed WebView2 Runtime for Chromium HTML/CSS/V8/sandbox updates; keep Windows & Edge WebView2 up to date!

---

## Reporting a Vulnerability

If you discover a security bug (IPC bypass, filter/origin leak, phishing guard bypass, vault crypto flaw, or crash):

1. Open a private security advisory on GitHub at **https://github.com/omfghello/wraith-privacy-browser/security/advisories/new** (preferred for sensitive issues), **or** file an issue without live exploit weapons if non-sensitive.
2. Please include:
   - Affected component (`BrowserTab.cs`, `VaultStore.cs`, etc.)
   - Exact reproduction steps or minimal PoC HTML/script
   - Impact description
3. Never use destructive live scanning against third-party services when testing.
