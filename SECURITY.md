# Security Policy — Wraith Privacy Browser (`v3.0.0`)

> **Our Core Promise:** Real security comes from **verifiable code, honest boundaries, zero hidden telemetries, and aggressive containment**—not vague slogans. Everything in Wraith can be inspected directly in source, audited live inside `wraith://pentest`, `wraith://security`, and `wraith://transparency`, and verified locally with `VerifyWraith.exe` (`497 / 497` checks).

---

## Supported Releases

| Version | Status | Notes |
|---|---|---|
| **`v3.0.x`** | **Supported (Active)** | Full security-hardened release (`11 / 11` pentest fixes implemented + `VerifyWraith` Section 18) |
| **`v2.0.x` / `v1.0.x`** | End-of-Life (Upgrade) | Drop `v3.0.0` into `wraith://update` (`!update`) to upgrade with `0` telemetry |

---

## 1. Plain-English Threat Model: What Wraith Stops (and What It Doesn't)

1. **What Wraith stops on your PC:**
   * Ads, analytics beacons, cookie consent overlays, session-replay scripts, and known tracker domains (`1,311` built-in rules + up to `140,000` deduped community rules).
   * Grabify / IPLogger traps (`153` built-in grabber domains + `/grabify/` heuristics) stopped **before sending 1 packet**, including cookie-less hover unshortening that refuses to connect when a SOCKS5/Tor proxy is active.
   * Browser fingerprinting across Canvas, WebGL, AudioContext, Font metrics, ClientRects, Hardware/Memory, Battery, MediaDevices, WebRTC UDP, Sensors, XR, Timers, and Clipboard snoops.
   * Public websites attempting SSRF/port-scans against `127.0.0.1`, `localhost`, RFC 1918 LAN IPs, IPv4-mapped IPv6 (`[::ffff:127.0.0.1]`), CGNAT (`100.64.0.0/10`), and cloud metadata (`169.254.169.254`).
   * Untrusted web pages attempting to forge internal WebView2 commands (`WRAITH_CMD:`, `WRAITH_CHALLENGE_DETECTED`), disarm shields (`__wraithDisarmChallenge`), or redirect tabs/popups to `wraith://` or `file://`.
2. **Honest Non-Goals (Use Defense-in-Depth When Needed):**
   * **Your IP Address:** Wraith is **not** a VPN or Onion router. Use a trusted VPN or enter your local Tor SOCKS5 proxy (`socks5://127.0.0.1:9050`) in Settings, then test it inside `wraith://audit`.
   * **OS / Physical Forensics:** `ShredDirectory` cannot wipe flash blocks remapped by SSD Flash Translation Layers (FTL) or Windows memory paged to `pagefile.sys` / `hiberfil.sys`. Use **Windows BitLocker** and disable hibernation if physical disk seizure is in scope.
   * **Host Malware & Malicious Extensions:** Enable `EnableExtensions` (`wraith://extensions`) only for MV3 extensions whose authors you trust, and keep Windows + Edge WebView2 Runtime updated for renderer/V8 sandbox patches.

---

## 2. Cryptographic Architecture (`ObsidianCrypto.cs` & `VaultStore.cs`)

### A. Encrypted Vault (`wraith.vault`, Format `WRV2` Obsidian Cascade)
Any legacy `WRV1` (`AES-256-CBC` + `HMAC-SHA256`, `60,000` PBKDF2-SHA256) vault automatically migrates on unlock to **`WRV2`**:

| Component | Technical Specification |
|---|---|
| **Fixed Size Container (`32,776` bytes flat)** | 8-byte `"WRV2"` header + two indistinguishable `16,384`-byte compartments (**Primary Slot 0** + optional **Plausible Deniability Hidden Ghost Slot 1** filled with CSPRNG bytes when unused). |
| **Memory-Hard Obsidian-KDF** | Per-slot 32-byte CSPRNG salt + optional **64-byte 2FA Keyfile SHA-512** + optional **PC Hardware Pepper** (`SOFTWARE\Microsoft\Cryptography\MachineGuid` + machine/user domain tag) -> **`100,000`-round `PBKDF2-HMAC-SHA512`** -> **`8 MB` (`131,072` x 64B blocks) 3-pass ARX memory-hard graph** -> **HMAC-SHA512** fold -> domain-separated subkeys (`WRV2-SLOT0` vs `WRV2-SLOT1`). |
| **4-Layer Cipher Cascade** | 1) Keyed 256-entry Fisher-Yates dynamic S-Box + 4-round SHA-512 Feistel network -> 2) Hardware **AES-256-CTR** -> 3) Pure-C# **RFC 8439 ChaCha20** (20 ARX rounds) -> 4) **512-bit SHA-512** hash-ratchet feedback OTP over Deflate-compressed, CSPRNG-padded `16,180`-byte block payloads. |
| **Dual Constant-Time MACs (`80` bytes)** | Trailing **RFC 8439 Poly1305** (`16B`) + **HMAC-SHA512** (`64B`) checked via constant-time comparison **strictly before** decryption. |
| **Zero Recovery / 3-Pass Shred** | Zero plaintext keys on disk, non-inlined memory zeroization on lock/exit, and optional `3`-pass (`0xFF`, `0x00`, CSPRNG) Vault wipe. **Forgotten PINs/Keyfiles cannot be recovered by design.** |

### B. Companion Cryptographic Formats
- **`WRC2` Encrypted Settings (`SettingsStore.cs`):** Mode `1` locks `wraith.cfg` under your Obsidian-KDF passphrase; Mode `2` locks `wraith.cfg` transparently to the local PC hardware key so `ProxyServer`, `CustomBangs`, and filter lists aren't stored in plaintext.
- **`WRF2` Streaming File Vault & `.wrf2` Updates (`ObsidianCrypto.cs`):** Chunked authenticated encryption for arbitrary files with automatic 3-pass source shredding and sealed EOF authentication tags (blocks truncation).
- **`WRT2` Text Drop & `WRAITH_GCM1` (`ToolsPage.cs`):** Offline `100,000`-round PBKDF2 + 256-bit `AES-GCM` text sealing in WebCrypto/C#.
- **`WSH1` Shamir Recovery (`SplitSecretShamir`):** `GF(256)` *M-of-N* (e.g., 3-of-5) secret sharing cleanly audited with exact subset reconstruction.
- **Offline RFC 6238 TOTP:** Verified against RFC test vectors inside both `wraith://tools` and encrypted `WRV2` vault slots.

---

## 3. Process Boundaries, IPC Hardening & Runtime Guards (`v3.0.0`)

1. **Per-Tab CSPRNG Bridge Authentication (`BrowserTab.cs`, `AntiFingerprint.cs`):**
   - `WRAITH_CHALLENGE_DETECTED`, `WRAITH_PROBE:`, `WRAITH_CON:`, `WRAITH_AUDIO:`, and `WRAITH_HOVER:` require a secret per-tab 128-bit `@W:<_ipcToken>|` prefix validated in constant time (`ConstantTimeEqualsStr`), with `window.chrome.webview.postMessage.bind(...)` captured at `document-start`.
   - `window.__wraithDisarmChallenge` is defined `configurable: false, writable: false` behind a separate SHA-256-derived disarm secret (`AntiFingerprint.ComputeDisarmToken`).
   - Element Zapper (`WRAITH_ZAP:`) requires explicit user arming, same-top-origin validation (`HasSameTopOrigin`), a single-use `_zapNonce`, `<= 220` char length, and `SafeZapSelectorRegex`.
   - Internal `WRAITH_CMD:` messages are accepted **only** from `about:blank` / `data:` synthetic views while `CurrentUrl` matches `wraith://` or active interstitial warnings (`ALLOW_PHISH:`/`ALLOW_IP_GRAB:` require exact URL match). `AuxHostPanel` enforces `args.get_Source` `about:blank`/`data:` validation.
2. **Cross-Scheme Navigation & Popup Isolation:** Web pages (`http://`/`https://`) are blocked in both `NavigationStarting` and `NewWindowRequested` from opening or redirecting toward `wraith://` or `file://`.
3. **Reader Mode Strict CSP & Multi-Pass Sanitizer (`TextReaderEngine.cs`):**
   - Refuses direct clearnet requests when `HasSocksProxy` is true; validates up to `5` redirect hops via `IsUnsafeHttpFetchTarget`; enforces a `10 MB` cap (`MaxReaderBytes`).
   - Runs a 4-pass fixed-point tag stripper (`<scr<script>ipt>` defense), slash/whitespace event scrubbing, decoded `http`/`https`/`#` URI allowlist (`rel="noopener noreferrer"`), injects strict `<meta http-equiv='Content-Security-Policy' content="default-src 'none'; style-src 'unsafe-inline'; base-uri 'none'; form-action 'none';">`, and forces `_settings.put_IsScriptEnabled(0)`.
4. **Proxy Switch Injection, Clean Downloads & Zip-Bomb Containment:**
   - `PrivacyRules.TryValidateProxyServer` blocks spaces, quotes, shell metacharacters, and leading `-` across Settings persistence, live UI commands, and `HardenedRuntime.BuildChromiumFlags` (`--proxy-server="..."`).
   - Clean Downloads enforce `HasSocksProxy`, validated 5-hop redirects, a `64 MB` streaming cap, safe deduplication, Windows **Mark-of-the-Web** (`:Zone.Identifier`, `ZoneId=3`), and lossless `ExifScrubber` JPEG sanitization.
   - `ExtensionManager.InstallFromArchive` enforces Zip-Slip path containment plus Zip-Bomb bounds (`64 MB` archive cap, `2,500` entries, `32 MB` per entry, `128 MB` total streamed).
5. **In-App Penetration Test Report (`wraith://pentest`):** All `11 / 11` audited vulnerabilities (`H-01`–`L-03`) are publicly documented in plain English and verified by Section 18 of `tests/VerifyWraith.cs`.

---

## Reporting a Vulnerability

If you spot an IPC boundary bypass, SSRF vector, filter/origin leak, crypto flaw, or crash:

1. Open a private security advisory at **https://github.com/omfghello/wraith-privacy-browser/security/advisories/new** (preferred for sensitive issues), or open an issue without weaponized exploit chains.
2. Include:
   * Affected module (`BrowserTab.cs`, `TextReaderEngine.cs`, `OfflineUpdater.cs`, etc.)
   * Exact steps or minimal HTML/script reproduction
   * Expected vs. observed security impact
3. Never test destructive payloads against third-party websites.

See also: [README](README.md) · [How We Update](HOW_WE_UPDATE.md) · [Tools & Obsidian Vault](TOOLS_AND_VAULT.md) · [Transparency & Storage](TRANSPARENCY_AND_STORAGE.md)
