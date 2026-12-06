# Wraith Architecture — Inside a `576 KB` Native Privacy Browser

How does Wraith ship a custom tabbed browser UI, multi-layer adblocker, anti-fingerprinter, encrypted vault, offline developer toolbox, extension adapter, and 5 mini-games in **`576.0 KB`**?

Short answer: **zero framework baggage.** Instead of bundling Chrome (`~250 MB`), Electron, or NuGet UI kits, Wraith builds directly on `.NET Framework 4.8`, WinForms GDI+ custom chrome, raw Win32 P/Invoke, and **direct COM vtable interop** with the WebView2 Runtime already living on Windows!

---

## High-Level System Map

```mermaid
flowchart TD
    Main["Program.cs -> MainForm.cs (WinForms Custom Chrome, Split View, Vertical Tabs, Menu, Hotkeys)"]
    Main --> Env["HardenedRuntime.cs (Flags + Ephemeral %TEMP%\\Wraith_*)"]
    Main --> Tabs["BrowserTab.cs (WebView2 COM Controller + Lifecycle)"]
    Main --> Aux["AuxWebViewHost (Lazy Shield Popup & F12 DevTools — Allocated On-Demand)"]

    Tabs --> Rules["PrivacyRules.cs + AdBlockEngine.cs (~25.5k Rules, ABP + YouTube JSON Pruner)"]
    Tabs --> AFP["AntiFingerprint.cs (Session-Seeded JS/Prototype Shields)"]
    Tabs --> CDP["WebView2 CDP & WebResourceRequested Hooks"]
    Tabs --> Reader["TextReaderEngine.cs (Zero-JS HttpClient HTML Reader)"]
    Tabs --> Ext["ExtensionManager.cs (CRX3 / XPI Adapter & chrome-extension:// Bridge)"]

    Main --> Pages["Offline Built-In HTML Pages (wraith://*)"]
    Main --> Vault["VaultStore.cs (WRV1 PBKDF2 + AES-256-CBC + HMAC)"]
    Main --> Exif["ExifScrubber.cs (Lossless JPEG/PNG Byte & File Scrubber)"]
```

---

## Core Design Pillars

### 1. Direct Win32 COM Interop (`WebView2Interop.cs`)
Instead of redistributing official NuGet WebView2 wrapper DLLs (`Microsoft.Web.WebView2.*.dll`), Wraith loads `EmbeddedBrowserWebView.dll` dynamically from Windows / Edge installations and binds COM interfaces directly via `[ComImport]` and `[Guid]` declarations (`ICoreWebView2`, `ICoreWebView2Environment`, `ICoreWebView2Controller`, `ICoreWebView2CapturePreviewCompletedHandler`, etc.).
- Zero external wrapper DLLs beside your `.exe`
- Complete control over `AddWebResourceRequestedFilter`, `AddScriptToExecuteOnDocumentCreated`, DevTools Protocol events, and `CapturePreview` memory streams (`IStream`)

### 2. Custom String-Table Compression (`installer/MakeAssets.cs`)
During builds (`build.ps1` and `build_setup.ps1`), `MakeAssets.exe -pack`:
1. Scans every `src\*.cs` file for string literals (all the HTML/CSS/JS of `SetupPage`, `LegalPage`, `ToolsPage`, `FunPage`, `ArcadePage`, `ShieldPopupPage`, plus built-in blocklist rules).
2. Deduplicates unique strings (e.g., packing **`2,805` strings (~`645 KB` UTF-8) -> `~177 KB` Deflate resource `w.d`**).
3. Replaces inline literals inside temporary packed sources with fast runtime string-table lookups (`S.G(...)`), then compiles everything with `csc.exe /optimize+ /filealign:512`.

Result: a single self-contained `576 KB` Win64 executable — no asset folder required!

### 3. Lazy Aux WebView Allocation (`InitAuxWebViews`)
Opening another hidden renderer for floating popups at startup would burn `~100 MB` of idle Chromium memory. Instead, Wraith allocates **`_shieldHost`** (the floating/dockable Shield Control Center) and **`_devToolsHost`** (the custom F12 Wraith DevTools Inspector) **only when opened**, and disposes them cleanly on close when **Low Memory** or **Ultra-Light** mode is active.

### 4. Process & RAM Discipline (`HardenedRuntime.cs`)
- Uses `--process-per-site` cleanly to rein in renderer process sprawl while isolating cross-site tabs.
- Under `UltraLightMode` / `LowMemoryMode`: caps renderer counts (`--renderer-process-limit=2` / `4`), limits JS V8 heap size (`--max-old-space-size=768`), enables `--enable-low-end-device-mode`, sleeps idle background tabs (`BrowserTab.Sleep()` closes + releases the WebView2 COM controller until you click back!), and periodically trims Chromium working sets via native `EmptyWorkingSet`.

### 5. Sandboxed Internal IPC (`wraith://*`)
All built-in pages render offline strings via `_webView.NavigateToString(...)` under `wraith://...` routes:
- `BrowserTab` checks `IsSyntheticSource(src)` (`data:` / `about:blank`) **and** verifies `CurrentUrl.StartsWith("wraith://")` before forwarding any `WRAITH_CMD:*` action to `MainForm.OnWraithCommand`.
- Random web origins (`https://evil.com`) **never** get access to browser commands, preferences, Vault actions, or screenshots!

---

## Source File Quick Map

| File | Responsibility |
|---|---|
| [`Program.cs`](../src/Program.cs) | Single entry point, DPI awareness, startup URL resolver |
| [`MainForm.cs`](../src/MainForm.cs) | Borderless dark-slate chrome, tab strip, Vertical Rail, Split View, Audio Deck, Boss/Idle screens, 3-dot menu, Command Palette |
| [`BrowserTab.cs`](../src/BrowserTab.cs) | WebView2 controller lifecycle, CDP interceptor, request shield, per-site audio boost/PiP, screenshot capture, `wraith://` router |
| [`WebView2Interop.cs`](../src/WebView2Interop.cs) | COM interfaces, `WebView2KeyHelper`, `ComStreamHelper`, runtime loader |
| [`AdBlockEngine.cs`](../src/AdBlockEngine.cs) | Multi-layer ABP filter parser, cosmetic selector injector, YouTube JSON ad pruner |
| [`AntiFingerprint.cs`](../src/AntiFingerprint.cs) | Dynamic JS injection builder for Canvas/WebGL/Audio/Font/WebRTC/UTC guards |
| [`PrivacyRules.cs`](../src/PrivacyRules.cs) | `PrivacyConfig`, presets, search engines, `!bangs`, phishing & shortener heuristics, theme palettes |
| [`PrivacyTelemetry.cs`](../src/PrivacyTelemetry.cs) | Thread-safe request log formatting, company attribution, session swat counter & leaderboard |
| [`HardenedRuntime.cs`](../src/HardenedRuntime.cs) | Chromium switches, ephemeral profile creation, secure directory shredding, `EmptyWorkingSet`, process I/O stats |
| [`FunFeaturesHelper.cs`](../src/FunFeaturesHelper.cs) | Page comfort CSS, mouse gestures, Highlighter Pen canvas, Boss/Idle skins, YouTube speed/A-B loop, Web Audio synth |
| [`ExtensionManager.cs`](../src/ExtensionManager.cs) | Unpacked, Chrome CRX3, ZIP, and Firefox XPI parser/adapter + runtime synchronization |
| [`VaultStore.cs`](../src/VaultStore.cs) & [`ExifScrubber.cs`](../src/ExifScrubber.cs) | Encrypted `WRV1` bookmark storage & lossless JPEG/PNG metadata removal |
| [`SettingsStore.cs`](../src/SettingsStore.cs) | Plain-text `wraith.cfg` serializer & atomic reader (`SettingsStore.Load` / `Save`) |
| `src/*Page.cs` | Dedicated UI renderers for every built-in `wraith://` view |
