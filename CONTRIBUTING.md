# Contributing to Wraith Privacy Browser (`v3.0.0`)

Welcome under the hood of **Wraith Privacy Browser**! Whether you want to harden another browser API surface, add filter rules without breaking real websites, polish UI ergonomics, or contribute regression tests to `VerifyWraith.cs`, this guide covers everything you need to hack comfortably in seconds.

---

## The 6 Non-Negotiable Rules of Wraith

1. **Zero External Dependencies**
   - No NuGet packages, no npm, no bundled Chromium/Electron blobs, no third-party DLLs.
   - Everything compiles using Windows' stock `.NET Framework 4.8` compiler (`C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`).
2. **Strict C# 5 Syntax Only**
   - Do **not** use C# 6+ features: no `$""` string interpolation, `?.` null propagation, `nameof`, `out var`, pattern matching, switch expressions, `new()` target-typed syntax, or file-scoped namespaces.
   - Stick cleanly to `+` / `string.Format`, classic `out` declarations, and explicit `new TypeName(...)` constructors so any clean Windows PC can build Wraith with zero IDE install.
3. **Never Compromise Privacy or Real-Web Compatibility**
   - Zero telemetry, zero analytics SDKs, zero silent phone-home requests outside explicit user browsing, opted-in DoH, optional SponsorBlock, and manual/cached filter refreshes (`FilterUpdater.cs`).
   - Do not break YouTube playback / BotGuard (`jnn-pa.googleapis.com`), Google/OAuth popups, or multi-provider CAPTCHA verification (`Cloudflare Turnstile`, `reCAPTCHA`, `GeeTest`, `AWS WAF`, `Arkose`, `hCaptcha`).
4. **Respect Trust Boundaries (`H-01`–`L-03`)**
   - Web pages must never obtain direct access to `WRAITH_CMD:`, un-tokenized shield IPC messages (`@W:<token>|`), unvalidated `ProxyServer` strings, or un-confined URL fetches (always route HTTP helpers through `PrivacyRules.HasSocksProxy` + `IsUnsafeHttpFetchTarget`).
5. **Respect Template Minification (`MakeAssets.exe -minify`)**
   - `build.ps1` and `build_setup.ps1` compile `installer/MakeAssets.cs` first and run `MakeAssets.exe -minify` across `src\*.cs` (`3,812` UTF-8 HTML/CSS/JS templates extracted cleanly into `WraithWebAssets.txt` outside UTF-16 `#US`). Avoid preprocessor directives inside web template literals.
6. **Verify With `VerifyWraith.exe` (`497 / 497` Passing, `/warn:4`, `0` Failures)**
   - Every PR must build both `build_setup.ps1` (`BUILD_EXIT=0`) and compile/run `VerifyWraith.exe` (`COMPILE_EXIT=0`, zero warnings, `Failed=0`, `Timeouts=0`).

---

## Developer Workflow (`< 30 Seconds` Setup)

```powershell
# 1. Build portable binary -> .\bin\WraithBrowser.exe (1,056.5 KB)
powershell -ExecutionPolicy Bypass -File .\build.ps1

# 2. Build both portable EXE and Setup installer -> .\bin\WraithBrowserSetup.exe (521.5 KB)
powershell -ExecutionPolicy Bypass -File .\build_setup.ps1
```

### Compiling & Running the Full Verification Suite (`tests/VerifyWraith.cs`)
Notice `Program.cs` has its own `Main()`, so compile with `/main:VerifyWraith` and `/warn:4`:

```powershell
$csc = "C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe"
$srcs = @(Get-ChildItem src\*.cs | ForEach-Object { $_.FullName }) + "$PWD\tests\VerifyWraith.cs"
& $csc /nologo /platform:x64 /target:exe /main:VerifyWraith /warn:4 /optimize+ `
  "/out:$PWD\bin\VerifyWraith.exe" `
  /r:System.dll /r:System.Core.dll /r:System.Drawing.dll `
  /r:System.IO.Compression.dll /r:System.Net.Http.dll /r:System.Windows.Forms.dll $srcs

.\bin\VerifyWraith.exe
```

Verify output finishes with:
`=== SUMMARY: ALL TESTS PASSED (Passed=497, Failed=0, Total=497, ...) ===` and check the full telemetry report written to `tests\logs\verify-wraith-latest.log`.

---

## Where Everything Lives (`36` Source Files, `45,495` Lines)

| Area | Files |
|---|---|
| **App Shell & Entry** | `src/Program.cs` (`3.0.0.0`), `src/MainForm.cs` (`8,463` lines — custom chrome, Vertical Tabs, Split View, Clean Downloads, shortcuts, command dispatch) |
| **WebView2 & Network** | `src/BrowserTab.cs` (COM lifecycle, CDP rules, CSPRNG `_ipcToken`, scheme/origin guards), `src/WebView2Interop.cs` (manual Win32 COM definitions), `src/HardenedRuntime.cs` (flags, RAM trim, IO counters, `ShredDirectory`) |
| **AdBlock & Privacy Core** | `src/PrivacyRules.cs` (`PrivacyConfig`, 5 presets, `153` Grabify hosts, CAPTCHA/OAuth lists, SSRF/proxy validators), `src/AdBlockEngine.cs` (`1,311` built-in + `140k` community rules), `src/AntiFingerprint.cs` (seeded/per-call JS shields), `src/FilterUpdater.cs`, `src/PrivacyTelemetry.cs` |
| **Crypto, Vault & Files** | `src/ObsidianCrypto.cs` (`WRV2`/`WRT2`/`WRF2`/`WRC2`/`WSH1`/TOTP), `src/VaultStore.cs` (`32,776`-byte dual compartment vault), `src/ExifScrubber.cs`, `src/QrCode.cs`, `src/SettingsStore.cs`, `src/TextReaderEngine.cs`, `src/OfflineUpdater.cs`, `src/ExtensionManager.cs` |
| **UI & Experience (`wraith://*`)** | `src/WraithStartPage.cs`, `src/SetupPage.cs`, `src/SettingsPage.cs`, `src/LegalPage.cs` (9 Policy/Comparison/Pentest tabs), `src/DevToolsPage.cs`, `src/ShieldPopupPage.cs`, `src/IdentityPage.cs`, `src/ToolsPage.cs`, `src/VaultPage.cs`, `src/ExtensionsPage.cs`, `src/FunPage.cs`, `src/ArcadePage.cs`, `src/FunFeaturesHelper.cs`, `src/PowerPrivacyHelper.cs`, `src/UiTheme.cs` |
| **Installer & Tests** | `installer/MakeAssets.cs`, `installer/WraithSetup.cs`, `tests/VerifyWraith.cs` |

See also: [Architecture Internals](ARCHITECTURE.md) · [Benchmarks & Testing](BENCHMARKS_AND_TESTING.md) · [Build & Installer](BUILD_AND_INSTALLER.md) · [Security Policy](SECURITY.md)
