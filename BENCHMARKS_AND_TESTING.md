# Benchmarks & Automated Verification (`tests/VerifyWraith.cs`)

Wraith treats speed, memory discipline, and regression safety as hard testable engineering contracts — not marketing guesswork.

---

## 1. Main Comprehensive Verification Suite (`tests/VerifyWraith.cs`)

**Current Verified Result (`v1.0.0`)**: **`337 / 337` assertions passing (`PASS=337 FAIL=0`, exit code `0`)**

What `VerifyWraith.exe` tests on every build:
1. **AdBlock & URL Hygiene**:
   - Analytics/ad subdomain blocking, PopAds, cookie banners, ABP `$script,third-party,domain=` + `@@` exceptions, HTTPS-Only upgrades, tracking query param stripping.
   - All **9 private search engines** + Custom search templates + `!bangs` (`!yt`, `!ddg`, `!ext`, `!fun`, `!arcade`, custom user bangs).
2. **YouTube Compatibility Matrix**:
   - Verifies ad endpoints (`doubleclick`, `/get_midroll_info`, `ad_break`, QoE `adformat=`) stub cleanly to `noopjson` / `1x1-gif`.
   - Verifies playback streams (`googlevideo.com`), `/youtubei/v1/player`, `/api/stats/atr`, SponsorBlock, and **BotGuard** (`jnn-pa.googleapis.com`, `google.com/js/th/...`, `ancestorOrigins`) keep working even in Strict `Ghost` mode.
3. **Anti-Fingerprint & Live WebView2 DOM Probes**:
   - Boots real Edge WebView2 (`158.0.4370.61`), loads synthetic test pages, executes JS probes, and verifies spoofed `hardwareConcurrency`, `globalPrivacyControl=true`, WebRTC block, UTC timezone (`tz=0`), offscreen Canvas noise, `[native code]` function wrappers, NetworkInfo stub, Strict Font blocking, XR/Keyboard/Battery guards, and ClientRects jitter.
4. **LAN Scan Guard & Phishing Guard**:
   - Verifies external sites cannot scan `127.0.0.1` / `localhost`, while `wraith://`, Punycode/homoglyph (`xn--pypal-4ve.com`), typosquat (`paypa1-secure.com`), and shorteners are classified accurately.
5. **Cryptography & Scrubbers**:
   - Vault creation, bookmark storage, lock, HMAC tamper/wrong-PIN rejection, decrypt verify, and secure `WipeVault()`.
   - Lossless JPEG (`APP1`/`COM`) & in-memory `ExifScrubber.ScrubBytes`, QrCode bitmap rendering, `WraithStartPage`, `SetupPage`, `ToolsPage` (`tt1`–`tt6`), `SettingsPage`, `FunPage` (`10` themes × `8` accents = `80` valid palettes checked!), `ArcadePage`, `IdentityPage`, `ShieldPopupPage`, and `PrivacyTelemetry`.
6. **Chrome CRX3 & Firefox XPI Extension Suite**:
   - Packs live Chrome `.crx` (CRX3 header + ZIP) and Firefox `.xpi` archives on the fly, verifies Gecko metadata stripping + `_wraith_sw.js` merger + `browser->chrome` shim, mounts CRX3 into a live WebView2 session (`AreBrowserExtensionsEnabled=true`), and verifies live `chrome-extension://<id>/popup.html` execution!
7. **Live Internal Route Navigation**:
   - Navigates real WebView2 tabs across `wraith://welcome`, `wraith://welcome?tab=6&autorun=1`, `wraith://setup`, `wraith://home`, `wraith://settings`, `wraith://extensions`, `wraith://fun`, and `wraith://arcade`.

---

## 2. Live UI Integration Harnesses

Run cleanly against compiled `WraithBrowser.exe`:

| Harness | What It Verifies | Latest Observed Output |
|---|---|---|
| **`TestFunUiLive.exe`** | Cold first launch (`wraith://welcome` visible DOM `len=1164`), standard `wraith://home` (`len=524`), `wraith://fun`, `wraith://arcade`, Vertical Tabs toggle, Split View divider, `CapturePreview` EXIF-scrubbed PNG (`41,352` bytes), Terminal Boss & Matrix Idle Lock skins | `=== ALL NEW FUN & LAYOUT LIVE TESTS PASSED ===` |
| **`TestMenuClose.exe`** | Opens `_browserMenu`, checks `MenuDismissMessageFilter` + `IsPointInsideToolStripTree`, clicks inside `MenuZoomBar` & open submenus stay open, clicks on `_navBar`/`_tabBar`/`_webHost`/caption/`Escape` dismiss cleanly | `=== MENU CLOSE LIVE VERIFICATION PASSED ===` |
| **`TestShortcutsLive.exe`** | Sends real Win32 keystrokes while native WebView2 child HWND holds focus (`F9` Boss, `F12` DevTools, `Ctrl+T`, `Ctrl+Shift+E`, `Ctrl+W`, `Ctrl+Shift+T`) | `=== ALL LIVE SHORTCUT & EXTENSION UI TESTS PASSED ===` |
| **`TestYoutubeLive.exe`** | Navigates live `youtube.com/watch` + Next video + homepage click with strict shields + SSD Saver enabled | Continuous video playback (`errWord=false`, `TOTAL_BLK=9`, `YouTubeAdPruned`) |

---

## 3. Microbenchmarks (`BenchLight.exe`)

Measured directly against `WraithBrowser.exe`:

| Benchmark | Result (`v1.0.0`) |
|---|---|
| **`AdBlockEngine` Rule Compile** | **`25,520` rules in `23 ms`** (`~3.49 MB` heap delta) |
| **`AdBlockEngine` Lookup Speed** | **`1.18 µs` average** across `2,000` hits |
| **`AntiFingerprint` Script Build** | **`6.25 ms` cold build (`100,642` chars)** · **`0.339 µs` cached** |
| **Host Shell Laziness & Memory Trim** | Boss & Aux hosts lazy-allocated (`bossLazyNotBuilt=True`); working-set trim drops host RAM **`62 MB -> 3 MB`** and child WebView2 working sets **`270 MB -> 1 MB`** |
