# Contributing to Wraith Privacy Browser

First off — welcome aboard!! Whether you're squashing an edge-case bug, adding a fresh built-in theme, tuning a YouTube ad JSON filter, or improving the docs, we're stoked you're checking out the hood at **https://github.com/omfghello/wraith-privacy-browser**.

Wraith has a very specific philosophy that keeps it tiny (`576 KB`) and rock-solid, so please read these golden rules before submitting a PR!

---

## The 5 Golden Rules of Wraith

1. **Zero External Dependencies**
   - No NuGet packages. No npm. No heavy third-party DLLs.
   - Everything compiles cleanly with Windows' built-in `.NET Framework 4.8` compiler (`C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`).
2. **Strict C# 5 Syntax (`csc.exe` 4.0/4.8 compat)**
   - Do **NOT** use C# 6+ syntax (`$""` string interpolation, `?.` null propagation, `nameof`, `??=`, switch expressions, `var x = new(...)`, file-scoped namespaces, etc.).
   - Use plain `+` / `string.Format`, classic null checks, and explicit constructors so every Windows box can build Wraith with zero IDE install!
3. **Never Compromise Privacy or Playback Compatibility**
   - Zero telemetry, zero analytics, zero phone-home endpoints outside user-initiated browsing / optional filter updates (`FilterUpdater.cs`).
   - Don't weaken `AdBlockEngine.cs` or `AntiFingerprint.cs`, and don't break YouTube BotGuard (`jnn-pa.googleapis.com`), OAuth logins, or CAPTCHA challenges!
4. **Understand String Packing (`MakeAssets.cs`)**
   - Notice `build.ps1` and `build_setup.ps1` run `MakeAssets.exe -pack` over `src\*.cs` before compiling! All string literals get deduplicated and Deflate-compressed into `w.d` automatically to keep `WraithBrowser.exe` ultra tiny. Avoid weird multiline preprocessor directives inside string literals that confuse token scanning.
5. **Test Everything (`PASS=337` -> 0 Failures)**
   - Always build AND run `VerifyWraith.exe` after edits! Keep existing UI tokens and page IDs verified by `tests/VerifyWraith.cs` intact unless intentionally updating a test alongside a feature change.

---

## Dev Setup & Workflow

```powershell
# 1. Clone the repository
git clone https://github.com/omfghello/wraith-privacy-browser.git
cd wraith-privacy-browser

# 2. Build portable WraithBrowser.exe
powershell -ExecutionPolicy Bypass -File .\build.ps1

# 3. Build installer + portable binary
powershell -ExecutionPolicy Bypass -File .\build_setup.ps1
```

### Compiling & Running the Test Suite (`tests/VerifyWraith.cs`)
```powershell
$csc = "C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe"
$srcs = Get-ChildItem ".\src\*.cs" | Where-Object { $_.Name -ne "Program.cs" } | ForEach-Object { $_.FullName }
& $csc /nologo /platform:x64 /target:exe /optimize+ /out:".\bin\VerifyWraith.exe" `
  /r:System.dll /r:System.Core.dll /r:System.Drawing.dll /r:System.IO.Compression.dll `
  /r:System.Net.Http.dll /r:System.Windows.Forms.dll @($srcs) ".\tests\VerifyWraith.cs"
.\bin\VerifyWraith.exe
```

Make sure `VerifyWraith.exe` prints `=== SUMMARY: ALL TESTS PASSED ===` (`exit code 0`) before opening a PR!

---

## Where Things Live

- `src/MainForm.cs` — Window chrome, custom tab strip, Vertical Tabs, Split View, 3-dot menu, Command Palette, Shield/DevTools panel hosts
- `src/BrowserTab.cs` — WebView2 lifecycle, CDP adblocking, `wraith://` routing, screenshots, reader engine hooks
- `src/AdBlockEngine.cs` & `src/PrivacyRules.cs` — Filter parser, tracking param stripper, DoH/Search/Persona/Theme definitions
- `src/AntiFingerprint.cs` — Client-side Canvas/WebGL/Audio/Font/WebRTC/Timezone shield generator
- `src/*Page.cs` — Built-in offline UI pages (`wraith://home`, `setup`, `fun`, `arcade`, `tools`, `settings`, `identity`, `extensions`, `vault`, `legal`, `shield`, `devtools`)
- `installer/` — `MakeAssets.cs` asset/string packer & `WraithSetup.cs` single-file self-extracting installer
- `tests/VerifyWraith.cs` — Unit, HTML DOM, serialization, crypto, and live WebView2 integration tests

Have fun hacking on Wraith!
