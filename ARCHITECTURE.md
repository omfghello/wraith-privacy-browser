# Architecture & Zero-NuGet Internals (`v3.0.0`)

> **Plain-English Summary:** Wraith is a full desktop privacy browser compiled directly with Microsoft's built-in `.NET 4.8` C# compiler (`csc.exe`) using **zero third-party libraries, zero NuGet packages, and zero `npm` bundles**. Even with `36` source modules (`45,495` lines), a `5`-layer vault crypto suite, custom Persona Forge, offline Breakroom Arcade, and Chrome/Firefox MV3 extension loader, the standalone portable executable measures just **`1,081,856` bytes (`1,056.5 KB` / `1.03 MB`)** and the setup installer **`534,016` bytes (`521.5 KB`)**.
>
> **Our Commitment to Users:** We keep every line inspectable in plain C# 5 so you never have to trust an opaque binary blob or an ecosystem of transitive dependencies.

---

## 1. High-Level System Data Flow

```
  +-----------------------------------------------------------------------------------+
  |                           WraithBrowser.exe (v3.0.0)                              |
  |                .NET Framework 4.8 WinForms · Strict C# 5 · 1,056.5 KB             |
  +-----------------------------------------------------------------------------------+
     |                                    |                                     |
     v                                    v                                     v
  [MainForm / Shell UI]          [Privacy & Filter Pipeline]        [Encrypted Local Bunker]
  - MainForm.cs (8,463 lines)    - AdBlockEngine.cs (1,311+ rules)  - ObsidianCrypto.cs (WRV2/WRT2/WRF2/WRC2/WSH1)
  - BrowserTab.cs (2,910 lines)  - FilterUpdater.cs (5 feeds/140k)  - VaultStore.cs (32,776-byte Dual-Slot)
  - WraithStartPage / Settings   - AntiFingerprint.cs (3,558 lines) - SettingsStore.cs (wraith.cfg / WRC2)
  - ToolsPage / Arcade / Legal   - TextReaderEngine.cs (Zero-JS)    - ExifScrubber.cs & Download Guards
     |                                    |                                     |
     +--------------------------+---------+-------------------------------------+
                                |
                                v  Hand-Written COM Interop (WebView2Interop.cs)
  +-----------------------------------------------------------------------------------+
  |                  Microsoft Edge WebView2 Chromium Runtime (x64)                   |
  |             Tested Live on Runtime 159.0.4402.55 (No NuGet Wrapper DLL)           |
  +-----------------------------------------------------------------------------------+
```

---

## 2. Why Zero External Dependencies?

Most desktop browsers and Electron/CEF wrappers ship `100–250+ MB` of duplicate frameworks, `node_modules`, or wrapper DLLs. Wraith replaces the entire stack with native Windows components already present on Windows 10 and Windows 11:

1. **System Chromium Without Duplication (`WebView2Interop.cs`):** Instead of bundling another Chromium copy, Wraith hosts the OS WebView2 Runtime (`EmbeddedBrowserWebView.dll`) directly through hand-crafted `[ComImport]` COM interfaces (`ICoreWebView2Environment`, `ICoreWebView2Controller`, `ICoreWebView2`, `ICoreWebView2Settings`, `ICoreWebView2EnvironmentOptions6`, `ICoreWebView2BrowserExtension`, etc.) defined in `src\WebView2Interop.cs` (`1,067` lines). That eliminates `WebView2Loader.dll` and all Managed NuGet glue.
2. **Native .NET Cryptography & Compression:** Cryptographic building blocks build strictly on `System.Security.Cryptography` (`SHA256`, `SHA512`, `HMACSHA512`, `HMACSHA256`, `Rfc2898DeriveBytes`, `RijndaelManaged`/`AesManaged`, `RNGCryptoServiceProvider`), while `.crx`/`.zip`/`.xpi` archive parsing and installer compression use `System.IO.Compression` and a lightweight managed LZMA encoder/decoder (`MakeAssets.cs` / `WraithSetup.cs`).
3. **Compile-Time Web Asset Minifier (`installer\MakeAssets.cs`, `WebAssetStore.cs`):** Built-in pages (`wraith://home`, `wraith://settings`, `wraith://tools`, `wraith://legal`, `wraith://identity`, `wraith://arcade`, `wraith://fun`, `wraith://audit`, `wraith://pentest`) store rich HTML, CSS, and JavaScript inside C# string literals. During compilation, `MakeAssets.exe -minify` compresses `3,812` UTF-8 web literals across `33` files (`792,584` -> `492,272` raw bytes, compacted into a `1,563,862`-byte `WraithWebAssets.txt` embedded resource), fetched at runtime in `O(1)` by `WebAssetStore.cs`. This lets Wraith pack deep interactive UIs while keeping total PE size at `1,056.5 KB`.

---

## 3. Process, Profile & Storage Modes (`HardenedRuntime.cs`)

`HardenedRuntime.cs` controls how Wraith launches Chromium processes, passes hardened CLI flags, and cleans up after exit:

| Mode | Trigger Condition | WebView2 Storage Location | Exit Behavior |
| :--- | :--- | :--- | :--- |
| **Default Ephemeral Mode** | `PersistSessionData = false` (factory default) | `%TEMP%\Wraith_<12hex>` (`--inprivate`) | Shreds ephemeral profile directories (`ShredDirectory`) on exit; `8 MB` zero-overwrite sweep on targeted files |
| **Opt-In Persistent Logins** | `PersistSessionData = true` | `%LOCALAPPDATA%\WraithBrowser\PersistentSession` | Preserves cookies, tokens, and logins cleanly across restarts; zero `ShredDirectory` deletion on exit unless you click *Wipe Saved Logins* |
| **Proxy Fail-Closed Mode** | Valid proxy configured in `Cfg.ProxyServer` | Passes validated `--proxy-server="<safeProxy>"` + `--host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1"` | Prevents Chrome/Chromium from leaking DNS queries outside SOCKS5/Tor |
| **Tor & Onion Routing** | `.onion` or Tor mode enabled | Requires working SOCKS5 (`socks5://127.0.0.1:9050`) + blocks C# fallback requests (`HasSocksProxy`) | Zero silent clearnet fallback if SOCKS proxy is unreachable |

---

## 4. Complete Module Map (`36` Source Files, `45,495` Lines)

Every source module compiles together in a single `csc.exe` pass (see [Build Pipeline & Installer](BUILD_AND_INSTALLER.md)):

| Subsystem | Source Files | Responsibility |
| :--- | :--- | :--- |
| **Entry & Shell** | `Program.cs`, `MainForm.cs` (`8,463` L), `BrowserTab.cs` (`2,910` L), `AppIcon.cs` | CLI handling (`--cleanup-old=`, `--self-install-to=`), tab lifecycle, navigation/IPC dispatch, Clean Downloads (`64 MB` cap + NTFS `:Zone.Identifier`) |
| **COM & Assets** | `WebView2Interop.cs` (`1,067` L), `WebAssetStore.cs`, `UiTheme.cs` | Native COM vtables (`ICoreWebView2*`), `O(1)` minified web asset loader, `80`-palette CSS token generator (`10` themes x `8` accents) |
| **Shields & Rules** | `PrivacyRules.cs` (`2,339` L), `AdBlockEngine.cs` (`1,229` L), `FilterUpdater.cs` | `1,311` built-in network/ad rules + `5`-source auto-updater (`140,000` cap), `153` Grabify IP-grabber hosts, `12`-archetype Personas, `!bangs` |
| **Anti-Fingerprint & Chaos** | `AntiFingerprint.cs` (`3,558` L), `PowerPrivacyHelper.cs`, `PrivacyTelemetry.cs` | Early `AddScriptToExecuteOnDocumentCreated` JS shield (`~200.6 KB`, `<0.8 us` warm cache), Cookie/Storage poisoning, CAPTCHA coherence, Telemetry inspector |
| **Hardening & Updater** | `HardenedRuntime.cs`, `OfflineUpdater.cs` (`1,060` L), `TextReaderEngine.cs` | Chromium flags, Ephemeral shredder, Zero-Ping Offline Updater (`WinVerifyTrust` + SHA-256 + TOCTOU double-hash), Zero-JS Reader (`10 MB` cap + CSP) |
| **Cryptography & Vault** | `ObsidianCrypto.cs` (`1,608` L), `VaultStore.cs` (`867` L), `SettingsStore.cs` | Obsidian-KDF (`100k` PBKDF2 + `8 MB` ARX), 4-layer cipher cascade, `WRV2` `32,776`-B Dual-Slot Vault, `WRT2` drops, `WRF2` streams, `WRC2` configs, `WSH1` Shamir |
| **User Utilities** | `ExtensionManager.cs` (`1,085` L), `ExifScrubber.cs`, `QrCode.cs` | `.crx` v2/v3, `.zip` & Firefox `.xpi` adapter (`64 MB` / `2,500`-entry / `32 MB` / `128 MB` limits), raw JPEG/PNG metadata stripper, Matrix encoder |
| **Built-In `wraith://` UIs** | `WraithStartPage.cs`, `SettingsPage.cs`, `SetupPage.cs`, `ShieldPopupPage.cs`, `IdentityPage.cs`, `VaultPage.cs`, `ToolsPage.cs`, `DevToolsPage.cs`, `ExtensionsPage.cs`, `FunPage.cs`, `FunFeaturesHelper.cs`, `ArcadePage.cs`, `LegalPage.cs` (`1,933` L) | Complete self-contained HTML5/CS tools, legal policies, `wraith://pentest` audit report, custom Persona Forge, Obsidian Bunker UI, and Breakroom Arcade |
| **Build & Test Harness** | `installer\MakeAssets.cs` (`2,432` L), `installer\WraithSetup.cs` (`1,304` L), `tests\VerifyWraith.cs` (`4,330` L) | Compile-time asset minifier, GZip/LZMA self-extracting installer, and automated `497 / 497` C# + live WebView2 verification suite |

---

## 5. Navigation & IPC Security Boundary

Built-in `wraith://` pages interact with the native C# host exclusively over `window.chrome.webview.postMessage('WRAITH_CMD:...')`. In `v3.0.0`:

1. **Cross-Scheme Navigation Block:** Web origins (`http://`, `https://`) are stopped before navigating into privileged `wraith://` surfaces; only trusted user omnibox entry or internal UI handlers reach internal pages.
2. **Per-Session CSPRNG IPC Token:** Early JS shield notifications (like challenge auto-disarm or telemetry counters) must include the per-process CSPRNG `_ipcToken` (`@W:<_ipcToken>|`) and HMAC-like disarm token (`ComputeDisarmToken`) / `_zapNonce` rather than forgeable fixed prefixes.
3. **Reader Mode Isolation:** `TextReaderEngine.cs` fetches HTML in memory over SSRF-checked `HttpClient` (`10 MB` cap), extracts pure article prose via C#, stamps a strict CSP (`default-src 'none'; style-src 'unsafe-inline'; base-uri 'none'; form-action 'none';`), and enforces `put_IsScriptEnabled(0)` on Reader tabs.

---

See also: [README](README.md) · [Shields, AdBlock & YouTube](SHIELDS_AND_ADBLOCK.md) · [Anti-Fingerprinting](ANTI_FINGERPRINTING.md) · [Tools & Obsidian Vault](TOOLS_AND_VAULT.md) · [Security Policy](SECURITY.md) · [Build Pipeline & Installer](BUILD_AND_INSTALLER.md)
