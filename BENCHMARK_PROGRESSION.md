# Complete Benchmark Arsenal & Score Progression (`v1.0.0`)

We did **not** slap "lightweight" and "privacy-focused" onto Wraith on vibes alone. Every single shield, anti-fingerprinting decoy, memory trim, binary compression pass, and compatibility rule was hammered against **real public privacy auditors**, **browser speed benchmarks**, **brutal compatibility traps**, and **custom live WebView2 test harnesses** — and every time a score disappointed us, we hunted down the exact root cause and drove the numbers up!

Here is the **unfiltered playbook** of every benchmark, test site, and custom harness used to forge **Wraith `v1.0.0`**, including the exact score progression from rough prototype to shipped release.

---

## 1. Public Web Privacy, AdBlock & Performance Benchmarks

### 1.1 TurtleCute Ad Blocker Test (`https://adblock.turtlecute.org/`)
**Harness:** `TestTurtleAdblock.cs` (live WebView2 navigation, CSS/DOM color + counter scraping, CDP block inspection)

| Run Stage | Score | What Happened |
|---|---:|---|
| **Baseline Run (`S1594`)** | **`20 / 130` blocked** *(110 missed)* | Static Ad, Dynamic Ad, `/ads.js`, `/pagead.js`, Amazon S3 ads, DoubleClick, and dozens of ad/analytics probes slipped past early built-in rules. |
| **Mid-Refactor (`task-1618`)** | **`4 / 130` blocked** *(126 missed)* | Exposed the missing bridge between Chromium's pre-navigation CDP rule sync and `AbortedBlockStream` handling on script probes. |
| **Final Fix (`S1772` / `task-1645` -> `task-1885`)** | **`130 / 130` blocked** *(0 missed)* | Fixed the `ICoreWebView2.GetDevToolsProtocolEventReceiver` COM vtable slot order right before `Stop()`, wired live `Network.setBlockedURLs` + bait script filters (`/ads.js^$script`, `/pagead.js^$script`), and added cosmetic rules (`.adsbox`, `.textads`) -> **100% clean sweep** (`256` total blocked requests across load + reload). |

---

### 1.2 SuperAdblockTest (`https://superadblocktest.com/` — `482` Checks)
**Harness:** `TestSuperAdblock.cs` (triggers `START TEST` live inside WebView2 across AdTech, OEM telemetry, Social pixels, CMP, Affiliate, Video ads & Miner checks)

| Run Stage | Overall Score | Blocked vs Reachable | What Changed Between Runs |
|---|---:|---|---|
| **Baseline Run (`S1906`)** | **`66`** | `343 blocked` · `139 reachable` (`482` total) | Initial rules missed scores of DSP exchanges, SSPs, OEM telemetry domains (Samsung/Xiaomi/Oppo/OnePlus/LG/Apple), CMPs, ID syncers (`id5-sync`, `uidapi`), affiliates, and browser crypto miners (`coinimp`, `webminepool`). |
| **Rule Engine Expansion (`S1943`)** | **`98`** | **`475 blocked` · `7 reachable`** (`482` total) | Added targeted third-party & host rules across AdTech, SSPs, affiliates, A/B analytics, OEM telemetry, and crypto miners (`TOTAL_BLK` jumped `1,013 -> 1,415`, allowed subresources fell `520 -> 39`). **Why `98` instead of `100`?** The remaining 7 reachable probes (e.g. `redirector.googlevideo.com`, `ssl.p.jwpcdn.com`, `clientstream.launchdarkly.com`, `i.instagram.com`) were **intentionally spared** so YouTube video delivery, JWPlayer embeds, and real app logins never break. |

---

### 1.3 EFF Cover Your Tracks (`https://coveryourtracks.eff.org/`)
**Harness:** `TestCoverYourTracks.cs` (executes the full live EFF fingerprinting & tracker test suite twice per profile check)

| Mode / Run Stage | Tracking Ads | Invisible Trackers | Fingerprinting Verdict | Details |
|---|---|---|---|---|
| **Unprotected Baseline (`S2425`)** | `No` | `No` | **Unique fingerprint** | Early run with blocking disabled (`BLK=0`, `ALLOWED=162`, `PROBES=13`). |
| **Ghost + Nuclear without Chaos (`S2554`)** | **`Yes`** | **`Yes`** | **Unique fingerprint** *(Strong Web tracking protection)* | Blocked ads & invisible trackers (`BLK=18`, `ALLOWED=144`), but EFF only upgrades the FP badge to **Randomized** if **`4+` `fpi_whorls` metrics mutate between first-party origins**. |
| **Paranoia / Chaos Data Poisoning ON (`S2607`)** | **`Yes`** | **`Yes`** | **`Randomized fingerprint`** | *"Your browser fingerprint has been randomized among the 344,485 tested in the past 45 days."* Mutated **5 / 5** tracked `fpi_whorls` domains (`audio`, `canvas_hash_v2`, `webgl_hash_v2`, `plugins`, `hardware_concurrency`) across origins with deterministic absurdity (`BLK=18`, `ALLOWED=144`). |

---

### 1.4 BrowserAudit (`https://browseraudit.com/` — `431` Security, CSP, HSTS, CORS & Referrer Checks)
**Harness:** Manual live screenshot (`S1250`) + automated `RunBrowserAudit.cs` (`S1397`)

| Run Stage | Passed | Warnings | Critical | Skipped | Breakdown |
|---|---:|---:|---:|---:|---|
| **Baseline Run (`S1250`)** | `392` | `39` | **`0`** | `0` | Zero critical security failures straight out of the gate; minor auth/header friction needed refinement. |
| **Post-Fix Automated Suite (`S1397`)** | **`398`** | **`33`** | **`0`** | **`0`** | Out of `350` requests, only `4` were blocked — strictly Wraith's intentional **CSP report telemetry block** (`CspViolationReport`). `9` warnings came from stricter-than-baseline privacy overrides (`EnforceHttpsOnly` auto-upgrading plain HTTP HSTS checks + `StripReferrer`), and `20` from standard Chromium harness checks (`AllowWorker`, `sandbox allow-forms`, `Access-Control-Expose-Headers`). **Zero Critical failures across all 431 tests.** |

---

### 1.5 BrowserLeaks Suite (`https://browserleaks.com/`)
**Harness:** `TestBrowserLeaks.cs` covering `/javascript`, `/canvas`, `/webgl`, `/webrtc`, `/rects`, and `/fonts`

| Vector Tested | Before Fix (`S1990`) | After Hardening (`S2053` -> `S2239`) |
|---|---|---|
| **Timezone Consistency (`/javascript`)** | `Intl.DateTimeFormat` said `UTC`, while `Date.toString()` leaked `GMT-0500 (Eastern Standard Time)`. | Added CDP `Emulation.setTimezoneOverride` (`UTC`) -> `System Time` and `DateTimeFormat` agree cleanly (`GMT+0000 Coordinated Universal Time`). |
| **Canvas & ClientRects (`/canvas`, `/rects`)** | Hidden `about:blank` / `srcdoc` `iframe.contentWindow` bypassed hooks (`5538D653...`); `getClientRects()` wasn't hooked. | Inherited parent host + bridged `window.top.chrome.webview` inside sub-iframes; hooked `Element` + `Range.prototype.getClientRects()`. Canvas hashes rotated cleanly per session (`5538D653...` -> `82BE5628...` -> `31E6F595...`), Rects rotated (`00D52843...` -> `DF4D61B2...` -> `3B639159...`). |
| **WebGL (`/webgl`)** | Exposed Windows GPU mismatches under non-Windows personas. | Coherent persona spoofing (`Apple Inc.` / `Apple GPU`, `WebGL 2.0`, `WebGL GLSL ES 3.00`) + randomized WebGL Image Hash. |
| **WebRTC (`/webrtc`)** | Checked leak posture live. | `RTCPeerConnection: False`, `RTCDataChannel: False` — **`No Leak`**. |
| **OS Font Enumeration (`/fonts`)** | DirectWrite fallback exposed **`117` fonts and `82` unique metrics**. | Added opt-in **Strict Font Privacy** (`WeakMap` style proxy) -> slashed down to **`7` fonts and `6` unique metrics**! |

---

### 1.6 BrowserBench Suite: Speedometer 3.1, JetStream 3.0 & MotionMark 1.3.2 (`https://www.browserbench.org/`)
**Harness:** `TestBrowserBench.cs`

| Benchmark / Stage | Result | Notes & What Improved Speed |
|---|---:|---|
| **Speedometer 3.1 — Baseline (`S1977`)** | **`19.5 ± 1.0`** | Clean run (`BLK=0`, `ALLOWED=546`, `CON=0`), weighed down by `--optimize-for-size`, disabled shader disk cache, per-probe overhead, and redundant shield re-injection. |
| **Speedometer 3.1 — After Flag & Hot-Path Cleanup (`S2053`)** | **`24.5 ± 2.1`** | **+25.6% faster** after removing `--optimize-for-size` / `--disable-gpu-shader-disk-cache` and trimming hot-path DOM overhead. |
| **Speedometer 3.1 — After Shield Cache & Burst Coalescing (`S2239`)** | **`25.8 ± 1.4`** | **+32.3% faster over baseline** (`BLK=0`, `ALLOWED=546`): cached 8-entry shield scripts, memoized CDP patterns, coalesced UI refreshes, and throttled `CreateToolhelp32Snapshot` RAM polls to 2.5s. |
| **Speedometer 3.1 — Full Paranoia Chaos Mode (`S2621`)** | **`22.4 ± 1.2`** | Even with `PoisonAllData=true` actively mutating APIs across calls, still stays well above initial baseline (`SPEEDO_PROBES=1`, `CON=0`). |
| **JetStream 3.0 (`S1977`)** | `Loaded cleanly` | All `677` workloads initialized with `Start Test` ready (`BLK=0`, `ALLOWED=465`, `CON=0`). |
| **MotionMark 1.3.2 (`S1977`)** | `144 fps` stage active | Detected 144 Hz refresh rate cleanly and rendered test frames with zero console errors (`BLK=0`, `ALLOWED=11`, `CON=0`). |

---

### 1.7 Real-World Torture & Anti-Breakage Harnesses
Because an adblocker that scores 100% by breaking the internet is useless, we continuously hammered Wraith against real-world breakages:
- **Cloudflare Turnstile & 11-Site Gauntlet (`DiagWhiteCloudflare.cs`)**: Verified `dash.cloudflare.com`, `2captcha.com/demo/cloudflare-turnstile`, `github.com`, `x.com`, `reddit.com`, `twitch.tv`, `linkedin.com`, `medium.com`, `discord.com`, `fandom.com`, and `nowsecure.nl` under strict settings + `Everyday` preset (`0` white pages, `0` Cloudflare challenges blocked).
- **IMDb Recovery & Ad Cleanup (`DiagImdb.cs`)**: Fixed an AWS WAF white-screen stall (`txtLen: 0`, `htmlLen: 772`) to full page render (`txtLen: 2,095–2,145`) + constructable `adoptedStyleSheets` persistence hiding `.nas-slot` & APE SafeFrames (`adHintsCount: 0`, `TOTAL_BLK=11–41`).
- **Google OAuth & YouTube (`TestGoogleAuthLive.cs`, `TestYoutubeLive.cs`, `DiagYt44.cs`, `DiagYtIso.cs`)**: Diagnosed popup `window.opener` detachment, pre-roll stalls, `16x` playback errors, ~48s BotGuard probe failures, and 0:44s stalls -> continuous playback with `errWord=false` and `TOTAL_BLK=8–9`.

---

## 2. Internal Architecture, Speed, RAM & Size Progression

### 2.1 Memory Diet & Working-Set Profiling (`Get-Process` + `BenchLight.cs`)

| Optimization Milestone | Process Count | Measured Footprint | What Changed |
|---|---:|---|---|
| **Pre-Diet Baseline (`S835`)** | `9` processes | **`481.6 MB` WS** (`271.7 MB` Private) | Host shell was `48.1 MB`, while pre-warmed Shield + DevTools WebView2 controllers added two idle `~50 MB` renderers upfront (`8` `msedgewebview2.exe` procs = `433.5 MB` WS). |
| **Lazy Aux WebViews + Tab Flags (`S892`)** | `7` processes | **`360.5 MB` WS** (`224.8 MB` Private) | **Immediate `-121.1 MB` (`-25%`) reduction** at startup — lazy-allocated Shield Popup, DevTools, and Boss Key WebViews only on open (`47.7 MB` host + one tab renderer instead of three). |
| **Process Consolidation Study (`S4413`)** | Tested `6` / `5` / `2` | `279 MB` -> `256 MB` -> `173 MB` | Proved collapsing WebView2 to `2` procs via `--single-process --no-sandbox` kills the renderer sandbox (`173 MB`), so Wraith kept **full 6-proc AppContainer sandboxing** (`Ultra-Light`) + aggressive working-set trims! |
| **Final `BenchLight.exe` Trim (`S5063`)** | Lazy host + 6 child | Host **`62 MB -> 3 MB`** · Child **`270 MB -> 1 MB`** | Verified `bossLazyNotBuilt=True`, `auxTimerIdleStopped=True`, and `EmptyWorkingSet` trims dropping idle native + renderer working sets to `3 MB` / `1 MB`. |

---

### 2.2 Engine Microbenchmarks (`BenchLight.cs` Progression)

`BenchLight.cs` compiled and timed `AdBlockEngine` + `AntiFingerprint` directly against compiled `WraithBrowser.exe`:

| Build Snapshot | Rules Compiled | Compile Time (`ms`) | Heap Delta (`MB`) | 2,000-Hit Lookup Avg (`µs`) | AntiFP Script Size | Cold Build (`ms`) | Cached Avg (`µs`) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **`S3126`** (Flyweight `HashSet` refactor) | `25,519` | `16 ms` | `2.86 MB` | `1.03 µs` | `99,999` chars | `6.90 ms` | `0.340 µs` |
| **`S3304`–`S3420`** (Setup & Start Studio era) | `25,520` | `17 ms` | `2.86 MB` | `1.08–1.09 µs` | `100,018` chars | `5.85–5.93 ms` | `0.348–0.366 µs` |
| **`S3997`** (Post Deflate String Packing) | `25,520` | `20 ms` | `3.35 MB` | `1.10 µs` | `100,565` chars | `6.39 ms` | `0.349 µs` |
| **`S4361`** (Extensions + Humanized UI) | `25,520` | `22 ms` | `3.42 MB` | `1.11 µs` | `100,642` chars | `6.07 ms` | `0.343 µs` |
| **`S5063` (`v1.0.0` Shipped)** | **`25,520`** | **`23 ms`** | **`3.49 MB`** | **`1.18 µs`** | **`100,642` chars** | **`6.25 ms`** | **`0.339 µs`** |

---

### 2.3 Binary Size Progression (`WraithBrowser.exe` & `WraithBrowserSetup.exe`)

| Milestone | `WraithBrowser.exe` | `WraithBrowserSetup.exe` | What Drove the Size Change |
|---|---:|---:|---|
| **First Proof of Concept (`S185`)** | `109.0 KB` | — | Raw Win32 COM + single WebView2 window |
| **Familiar Browser Chrome (`S229`)** | `189.0 KB` | — | Full nav bar, search selector, Start Page & Settings |
| **YouTube 3-Layer Shield (`S321` / `S508`)** | `223.5 KB` -> `236.5 KB` | — | Added player payload scrubbing + Brave-style rule compiler |
| **Shield Popup + Custom DevTools (`S825`)** | `661.0 KB` | — | Added dedicated WebView control centers & Setup Studio |
| **First Standalone Setup Installer (`S1148`)** | `755.0 KB` | `251.0 KB` | Built self-extracting `WraithSetup.cs` + programmatic `Wraith.ico` |
| **Feature Peak Before Packing (`S3913`–`S3925`)** | **`1,315.0 KB` -> `1,305.5 KB`** | `376.0 KB -> 373.0 KB` | 7 policy pages, 6-tab Toolbox, rich Setup Studio (`~1 MB` uncompressed UTF-16 `#US` strings!) |
| **`MakeAssets -pack` Compression (`S4004`)** | **`465.0 KB`** *(`-64.4%`!)* | **`315.5 KB`** | Added build-time UTF-8 Deflate string packing (`w.d` / `ws.d`) + quantized `Wraith.ico` (`18,695 B -> 8,532 B`) without cutting a single feature! |
| **Chrome `.crx` / Firefox `.xpi` Support (`S4181`)** | `509.5 KB` | `344.0 KB` | Added `ExtensionManager` CRX3/XPI parser + `browser.*` shim |
| **Final `v1.0.0` (`S5063`)** | **`576.0 KB`** | **`384.0 KB`** | Added `wraith://fun` (10 themes, 9 backdrops, Vertical Tabs, Split View, Gestures, Boss/Lock skins), `wraith://arcade` (5 games), Audio Deck, and packed `2,805` strings (`644,975 B` -> `176,959 B` Deflate) |

---

### 2.4 Automated Regression Suite Growth (`tests/VerifyWraith.cs` + 4 Live UI Harnesses)

Every bug discovered during live testing became a permanent assertion inside `tests/VerifyWraith.cs` so nothing ever silently regresses:

- **Milestone Progression of Full-Suite `PASS` Counts**:
  `13` (`S133`, `3` initial COM script-timing fails) -> `22` (`S180`, first clean `0 FAIL`) -> `36` (`S223`) -> `46` (`S286`) -> `59` (`S501`) -> `61` (`S1102`) -> `221` (`S3913`) -> `224` (`S4041`) -> `237` (`S4358`) -> `241` (`S4548`) -> **`337 / 337` (`S5063`, `PASS=337 FAIL=0`)**!
- **4 Dedicated Live WinForms + WebView2 UI Harnesses (All Passing at `v1.0.0` Sign-Off)**:
  - **`TestFunUiLive.exe`**: Cold first launch DOM check (`wraith://welcome` text `len=1164`), standard `wraith://home` (`len=524`), `wraith://fun`, `wraith://arcade`, Vertical Tabs, Split View, EXIF-scrubbed viewport screenshot (`41,352` bytes), Terminal Boss & Matrix Lock skins (`=== ALL NEW FUN & LAYOUT LIVE TESTS PASSED ===`).
  - **`TestMenuClose.exe`**: Validates `_browserMenu` click-out dismissal across native WebView2 child HWNDs (`WM_PARENTNOTIFY`, `WM_MOUSEACTIVATE`, `_navBar`, `_tabBar`, `Escape`, submenu hit-testing -> `=== MENU CLOSE LIVE VERIFICATION PASSED ===`).
  - **`TestShortcutsLive.exe`**: Sends Win32 keystrokes while native WebView2 child HWND holds OS focus (`F9`, `F12`, `Ctrl+T`, `Ctrl+Shift+E`, `Ctrl+W`, `Ctrl+Shift+T` -> `=== ALL LIVE SHORTCUT & EXTENSION UI TESTS PASSED ===`).
  - **`TestYoutubeLive.exe`**: Live watch + Next-video SPA transition under strict shields + SSD Saver (`errWord=false`, `TOTAL_BLK=9`).
