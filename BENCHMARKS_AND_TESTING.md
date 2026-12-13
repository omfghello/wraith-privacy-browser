# Verification Suite (`VerifyWraith.exe`) & Live Benchmarks (`v3.0.0`)

> **Plain-English Summary:** Every claim Wraith makes—AdBlock blocking, IMDb `apstag` scripts, YouTube video & BotGuard stability, `WRV2` encryption tampering detection, `153`-domain Grabify zero-packet blocking, Chromium flags, Cookie Poisoning, and all `11` Penetration-Test fixes—is tested automatically on live WebView2 pages before release. Anyone with Windows can compile and run the exact same test suite locally in under `30` seconds and inspect the forensic log at **`tests\logs\verify-wraith-latest.log`**.
>
> **Our Commitment to Users:** "Works on my machine" is not verification. We verify every release headlessly with `497` automated checks (`0` failures, `0` skipped tests) and ship an in-browser diagnostic log + Pentest Report (`wraith://pentest`) so you can verify everything yourself.

---

## 1. Latest Verified Run (`v3.0.0` Full Telemetry)

From `tests\logs\verify-wraith-latest.log` (`VerifyWraith.exe` `Run ID: 69F6BFC516A4`):

| Metric | Verified Measurement (`v3.0.0`) |
| :--- | :--- |
| **Final Verdict** | **`ALL TESTS PASSED (CLEAN)` — `497 / 497` PASS (`Failed = 0`, `100.00%`)** |
| **Total Wall Duration** | **`23.358 s`** (`23,358.18 ms`) across **`19` sections** |
| **Async WebView2 Wait Polls** | **`96` calls (`Timeouts = 0`)** |
| **WebView2 Runtime Tested** | **`159.0.4402.55`** (`EmbeddedBrowserWebView.dll`, x64, .NET CLR `4.0.30319.42000`) |
| **Chrome Coherence Detected** | `Major=159 | RealBuild=159.0.4402.55 | GREASE=Not/A)Brand v8 | WinPlat=19.0.0` |
| **Managed Process RAM (`VerifyWraith`)** | Start `18.16 MB` -> End `64.30 MB`, Peak **`77.77 MB`**, GC Heap End `41.23 MB` |
| **Live WebView2 Browser Sample** | `RootPID=15008 | Host=64 MB | WebView2Tree=446 MB across 7 process(es)` |
| **Win32 Process I/O (Full Suite)** | Read `25.37 MB` (`3,330` ops), Write `17.73 MB` (`1,762` ops) |

---

## 2. How to Compile & Run `VerifyWraith.exe` Yourself

```powershell
# 1. Build clean Wraith binaries first
.\build_setup.ps1

# 2. Compile tests\VerifyWraith.cs cleanly with strict /warn:4 (zero warnings, C# 5)
$csc = "C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe"
& $csc /nologo /platform:x64 /target:exe /optimize+ /warn:4 /main:VerifyWraith `
  /out:.\bin\VerifyWraith.exe `
  /r:System.dll /r:System.Core.dll /r:System.Drawing.dll /r:System.IO.Compression.dll /r:System.Net.Http.dll /r:System.Windows.Forms.dll `
  .\src\*.cs .\tests\VerifyWraith.cs

# 3. Execute all 19 sections (writes full forensic report to tests\logs\verify-wraith-latest.log)
.\bin\VerifyWraith.exe
```

*(Note: Running against `.\src\*.cs` expects `/main:VerifyWraith` so `csc.exe` uses the test runner entry point instead of `WraithBrowser.Program.Main`.)*

---

## 3. All `19` Automated Verification Sections (`v3.0.0`)

| # | Verification Section (`tests\VerifyWraith.cs`, `4,330` lines) | Checks | Duration |
| :--- | :--- | :---: | :---: |
| **1** | PrivacyRules, AdBlock (`1,311` rules) & `WRV2`/`WRT2`/`WRF2`/`WRC2`/`WSH1` Cryptography | **`97`** | `10,077.2 ms` |
| **2** | `HardenedRuntime` Ephemeral Profile & `8 MB` `ShredDirectory` | **`2`** | `3.7 ms` |
| **3** | Live WebView2 Boot, Cosmetic AdBlock & Anti-Fingerprint Probes | **`22`** | `487.2 ms` |
| **3b** | Live YouTube Multi-Layer AdBlock & BotGuard Coherence | **`14`** | `1,999.6 ms` |
| **4** | Live `BrowserTab`, Setup Studio & Internal `wraith://` Routing | **`21`** | `2,485.0 ms` |
| **5** | Memory Mode, Tab Sleep/Wake, `!Bangs`, Reader Mode (Zero-JS CSP) & Legal Center (`10` Policies) | **`50`** | `1,955.2 ms` |
| **6** | Google Sign-In, OAuth Popups & Sibling Infrastructure Coherence | **`10`** | `528.7 ms` |
| **7** | Extended AdBlock (`1,311+`), IMDb/Amazon `apstag` `noopjs`, EFF, CDP & Startup Speed | **`51`** | `43.8 ms` |
| **8** | Process I/O Audit, CAPTCHA Timezone Pause & Multi-Provider Challenge Allowlists | **`12`** | `5.7 ms` |
| **9** | Live Chrome `.crx` (`CRX3`) & Firefox `.xpi` Extension Staging + WebView2 COM Load | **`17`** | `449.7 ms` |
| **10** | Themes (`80` Palettes), Fun Studio, Breakroom Arcade & Binary EXIF Byte Scrubber | **`96`** | `251.1 ms` |
| **11** | Offline Zero-Ping Updater (`.exe` PE Audit & Sealed `.wrf2` Stream Verification) | **`9`** | `216.1 ms` |
| **12** | Grabify IP-Grabber Defense (`153` Hosts), Forensics & Challenge Disarm Validation | **`34`** | `1,640.5 ms` |
| **13** | Chaos Goblin Hardware Decoys, Clipboard Bait, `10` Easter Eggs & `40+` Settings | **`10`** | `249.3 ms` |
| **14** | Custom Persona Forge (`12` Archetypes), `5` Containers, Domain Matrix & `wraith://audit` | **`10`** | `275.4 ms` |
| **15** | Persistent Logins (`PersistSessionData`), Cloudflare Worker & UI Coherence | **`9`** | `625.1 ms` |
| **16** | Live Geo / Ad-ID Cookie & `localStorage` Poisoning, Script/Fetch/XHR/WebSocket Traps & IPC Auth | **`8`** | `1,615.4 ms` |
| **17** | Shield Level Transitions, IP Domain Matching & Config Persistence | **`7`** | `3.3 ms` |
| **18** | Penetration-Test Hardening & Security Regression Suite (`H-01`–`L-03` + live `sec-probe.test` & `wraith://pentest`) | **`18`** | `401.0 ms` |
| **Total** | **19 Sections · Zero Failures · Zero Timeouts** | **`497`** | **`23.358 s`** |

---

## 4. Preset Security Scores & Shield Script Benchmarks

Recorded live inside `VerifyWraith.exe` Section 4:

| Preset | Score | Mode | Spoof Level | 3P Scripts Blocked | 3P Cookies Blocked | Poison Cookies | Hyper-Chaos |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **Everyday** | **`97`** | `Stealth` | `Aggressive` | `False` | `True` | `False` | `False` |
| **Banking** | **`89`** | `Stealth` | `Standard` | `False` | `True` | `False` | `False` |
| **Paranoia** | **`100`** | `Ghost` | `Nuclear` | `True` | `True` | `False` | `True` |
| **Unhinged** | **`100`** | `Ghost` | `Nuclear` | `True` | `True` | `True` | `True` |

### External AdBlock & Privacy Test Results (`v2.0+` / `v3.0.0`)

* **`adblocktesters.com`:** **`37 / 37` (`100%`)** blocked
* **`whox.com/ad-blocker-test`:** **`100%`** server + cosmetic ad probes blocked
* **`blockmeter.io/de/`:** **`83%`** blocked
* **Live Local Privacy Tester (`DOSSIER // 00`):** Verified `AdBlockEngine` + `AntiFingerprint` + Cookie Poisoning + Dark+Grayscale+HighContrast luminance fix cleanly in live UI.

---

See also: [README](README.md) · [Benchmark Progression Log](BENCHMARK_PROGRESSION.md) · [Security Policy & Audit](SECURITY.md) · [Build Pipeline & Installer](BUILD_AND_INSTALLER.md)
