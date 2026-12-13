# Complete Benchmark Arsenal & Score Progression (`v1.0.0` -> `v3.0.0`)

Every single number claimed across Wraith's docs—from adblock coverage and anti-fingerprinting coherence to RAM working-set trims, cryptographic throughput, binary footprint, and regression hardening—is backed by reproducible public gauntlets and automated live WebView2 test harnesses. Whenever a test uncovered an edge case or visual flaw, we fixed the root cause, re-tested, and kept a permanent regression guard inside `tests/VerifyWraith.cs`.

---

## 1. Public Privacy, AdBlock & Compatibility Benchmarks

### 1.1 `adblocktesters.com`, `blockmeter.io/de/`, & `whox.com/ad-blocker-test` (`v2.0+` / `v3.0.0` Engine)
Following the **`v2.0.0`** AdBlock Engine overhaul (`1,311` built-in network rules across `1,207` hosts + `104` patterns + `44` exceptions, IMDb/Amazon `apstag` `noopjs` stub, `AbortedBlockStream` 3P `script.onerror` support, and 3rd-party `fetch`/`XHR` guards in `AntiFingerprint.cs` + 5-source `FilterUpdater` up to `140,000` deduped rules):

| Public Auditor | Measured Wraith Score | Breakdown & Notes |
|---|---|---|
| **`https://adblocktesters.com/`** | **`100%` (`37 / 37`)** | Clean sweep across script, image, XHR, fetch, and cosmetic traps. |
| **`https://blockmeter.io/de/`** | **`83%` Offline Built-In** | **`53 / 53`** ads, **`42 / 42`** telemetry, **`8 / 8`** anti-breakage control checks preserved. |
| **`https://whox.com/ad-blocker-test`** | **`100%` Server & Cosmetic** | **`9 / 9` (`100%`)** Edge/Server, **`15 / 15` (`100%`)** Cosmetic baits, **`20 / 32` (`63%`)** random URL sample offline built-in. |

---

### 1.2 Live Local Privacy Mirror Test (`DOSSIER // 00` — `http://localhost:5173/`, `v3.0.0`)
Running Wraith `v3.0.0` against an interactive Vite privacy mirror testing 16 fingerprinting clues (`DOSSIER // 00`):

- **Under Active Paranoia / Chaos Profile:**
  - Fed rotating decoy GPUs (*Virtual Boy Red-LED Stereoscopic 3D Visor*, *S3 ViRGE/DX 4MB PCI (De-Accelerator)*, *Difference Engine No. 2 Brass-Gear Raytracer*), fake platforms (*OS/2 Warp 4.52; PunchedCardReader*, *HP Inkjet Printer*, *Mozilla Firefox*), rotating timezones (*Pacific/Marquesas*, *Antarctica/McMurdo*, *Australia/Eucla*), absurd CPU/RAM/screens (`42` cores / `256 GB`, `11` cores / `12 GB`), `window.WebAssembly = undefined`, and decoy speech/battery sensors.
  - Explicitly spotted **`Canvas fingerprint randomized`** (`ChaosPerCallRandom`), **`Audio fingerprint scrambled`**, **`Subpixel geometry noise active`**, **`Global Privacy Control (GPC) active`**, and **`36 of 36 probed fonts detected (Protected)`**.
- **Under `Everyday` Crowd-Blend Profile (`Stealth`):** Masked GPU cleanly (`ANGLE (Generic GPU Direct3D11 vs_5_0 ps_5_0)`), kept `Global Privacy Control (GPC)` active, locked sensitive permissions (`prompt`/`denied`), and blended seamlessly (`1920x1080`, `4` CPU threads, `8 GB` RAM).
- **Bonus Real-World Bug Fixed (`FunFeaturesHelper.cs`):** Visual screenshot inspection of `DOSSIER // 00` under simultaneous `ForceDarkMode` + `ClutterGrayscaleReading` + `ClutterHighContrastText` + `ClutterKillPaywallBlur` caught a CSS filter-override collision turning light cards invisible. Fixed via clean filter composition (`invert(0.92) hue-rotate(180deg) grayscale(1)`) and pre-filter luminance contrast detection (`_lum < 128 ? '#f1f5f9' : '#111827'`).

---

### 1.3 `v1.0.0` Foundational Gauntlets (Preserved in Continuous Regression)

| Benchmark Site / Harness | Progression | Key Milestone Breakthrough |
|---|---|---|
| **TurtleCute Ad Blocker Test** (`adblock.turtlecute.org`) | `20 / 130` -> **`130 / 130`** (`100%`) | Fixed `ICoreWebView2.GetDevToolsProtocolEventReceiver` COM slot order + CDP `Network.setBlockedURLs` + bait scripts/selectors. |
| **SuperAdblockTest** (`superadblocktest.com`, `482` checks) | `66` (`343` blk) -> **`98`** (**`475` blk**, `7` intentionally preserved) | Expanded DSP/SSP/OEM/crypto-miner coverage while sparing essential YouTube `googlevideo` and JWPlayer video endpoints. |
| **EFF Cover Your Tracks** (`coveryourtracks.eff.org`) | Unique -> **`Randomized fingerprint`** | Mutated 5/5 tracked `fpi_whorls` metrics across first-party origins under Chaos mode alongside full ad/tracker blocks. |
| **BrowserAudit** (`browseraudit.com`, `431` tests) | `392 Pass` -> **`398 Pass`, `0 Critical`, `0 Skipped`** | `4` intentional CSP violation report blocks; `9` warnings caused by Wraith's stricter HTTPS-Only + Referer policies. |
| **BrowserLeaks** (`/javascript`, `/canvas`, `/webgl`, `/webrtc`, `/rects`, `/fonts`) | Exposed `117` fonts / `82` metrics -> **`7` fonts / `6` metrics** | Added CDP `Emulation.setTimezoneOverride`, sub-iframe `about:blank`/`srcdoc` injection, `getClientRects` hooks, WebRTC `No Leak`, and `StrictFontPrivacy` (`WeakMap`). |
| **Speedometer 3.1 / JetStream 3.0 / MotionMark 1.3.2** | `19.5 ± 1.0` -> **`25.8 ± 1.4`** (`+32.3%`) | 8-entry shield script cache, memoized CDP rule keys, throttled working-set telemetry (`22.4 ± 1.2` even with full Paranoia Chaos ON; `144 fps` MotionMark). |

---

## 2. Internal Footprint, Build, Memory & Verification Progression

### 2.1 `v3.0.0` Measured Engine Speed & Memory Telemetry (`tests/logs/verify-wraith-latest.log`)
Measured on Windows x64, `.NET CLR 4.0.30319.42000`, WebView2 Runtime `159.0.4402.55`:

* **Built-In Rules:** `1,311` network rules (`1,207` host rules, `104` pattern rules, `44` exceptions) + **`153` Grabify IP-grabber domains** (Engine v2) + optional `140,000`-rule `FilterUpdater`.
* **`AntiFingerprint.cs` Build Speed & Footprint (`~200.6 KB` payload):**
  * `Off`: `200,666` bytes — `0.09 ms` cold, **`0.73 µs` cached**
  * `Standard` / `Aggressive`: `200,657` bytes — `0.06–0.07 ms` cold, **`0.72 µs` cached**
  * `Nuclear`: `200,654` bytes — `1.34 ms` cold, **`0.71 µs` cached**
  * `Unhinged (Chaos)`: `200,632` bytes — `0.03 ms` cold, **`0.70 µs` cached**
* **Live WebView2 Memory Sample (inside `VerifyWraith.exe`):** `Host=65 MB` | `WebView2Tree=444 MB` across 7 isolated sandbox processes (with lazy `AuxHostPanel` allocation and Win32 `EmptyWorkingSet` trims dropping idle host memory down to single-digit MBs under Eco modes).

### 2.2 Binary & Template Packing Progression (`MakeAssets.cs`)

| Milestone | `WraithBrowser.exe` | `WraithBrowserSetup.exe` | Notes |
|---|---:|---:|---|
| Proof of Concept (`S185`) | `109.0 KB` | — | Raw Win32 COM + single WebView2 window |
| First Setup + UI Peak (`S3913`) | `1,315.0 KB` | `376.0 KB` | Pre-packing UTF-16 `#US` strings |
| `MakeAssets -pack` (`v1.0.0`) | `576.0 KB` | `384.0 KB` | UTF-8 Deflate resource packing (`w.d` / `ws.d`) |
| `MakeAssets -minify` (`v2.0.0`) | `1,022.5 KB` | `498.0 KB` | Switched to clean plaintext UTF-8 `WraithWebAssets.txt` (`low PE entropy`) + Persona Forge, Persistent Logins, `WRV2` Obsidian Cascade, 40+ Chaos Lab |
| **`v3.0.0` (Current Hardened)** | **`1,056.5 KB`** (`1,081,856 B` / `1.03 MB`) | **`521.5 KB`** (`534,016 B`) | Packed **`3,812` UTF-8 templates** across `33` source files (`792,584 -> 492,272` bytes) + `11 / 11` pentest hardening, `WinVerifyTrust`, `wraith://pentest`, Dark+Grayscale contrast fix |

### 2.3 Continuous `VerifyWraith.exe` Assertion Growth
- `v1.0.0`: `13` -> `22` -> `36` -> `59` -> `221` -> `337` -> `346` assertions
- `v2.0.0`: `455 / 455` assertions
- **`v3.0.0`: `497 / 497` assertions across 19 sections (`0` failures, `96` live async WebView2 polls with `0` timeouts, `23.358s`)**, writing full SHA-256 + memory + timing telemetry to `tests/logs/verify-wraith-latest.log`.

See also: [Benchmarks & Automated Testing](BENCHMARKS_AND_TESTING.md) · [Build & Installer](BUILD_AND_INSTALLER.md) · [Architecture](ARCHITECTURE.md)
