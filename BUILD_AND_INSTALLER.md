# Build Pipeline, Asset Minifier & Self-Extracting Setup (`v3.0.0`)

> **Plain-English Summary:** You do not need Visual Studio, NuGet, Node.js, or an internet connection to build Wraith from source. Windows already includes Microsoft's C# compiler (`csc.exe`) inside `.NET Framework 4.8`. Running `.\build_setup.ps1` turns all `36` C# source files into a **`1,056.5 KB` (`1.03 MB`) portable `WraithBrowser.exe`** and a **`521.5 KB` `WraithBrowserSetup.exe` installer** in roughly **10–15 seconds**.
>
> **Our Commitment to Users:** Clean, reproducible single-step compilation lets any technical user audit our C# source code, recompile locally, and verify the resulting SHA-256 outputs byte-for-byte with complete confidence.

---

## 1. Prerequisites

* **OS:** Windows 10 or Windows 11 (x64)
* **Compiler:** Built into Windows at `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`
* **Runtime:** Microsoft Edge WebView2 Evergreen Runtime (preinstalled on modern Windows; `WraithBrowserSetup.exe` also guides cleanly if missing)
* **Dependencies:** **Zero NuGet, zero `npm`, zero SDK downloads**

---

## 2. One-Command Build (`build.ps1` & `build_setup.ps1`)

### Portable Only (`build.ps1`)
Checks that `bin\WraithBrowser.exe` is unlocked, compiles `MakeAssets.exe`, minifies web strings into `WraithWebAssets.txt`, and emits:
```powershell
.\build.ps1
# -> .\bin\WraithBrowser.exe (1,081,856 bytes / 1,056.5 KB)
```

### Full Release + Compressed Setup Installer (`build_setup.ps1`)
Runs the complete asset, browser, gzip compression, and installer chain:
```powershell
.\build_setup.ps1
# Emits:
#   .\bin\WraithBrowser.exe         (1,081,856 B / 1,056.5 KB)  + copy in repo root
#   .\bin\WraithBrowserSetup.exe    (  534,016 B /   521.5 KB)  + copy in repo root
#   .\installer\MakeAssets.exe      (   60,416 B /    59.0 KB)
#   .\installer\WraithBrowser.exe.gz ( 484,575 B)
```

---

## 3. Inside the Compilation Stages (`v3.0.0`)

```
  [1] Compile installer\MakeAssets.cs -> installer\MakeAssets.exe (60,416 B / 59.0 KB)
         |
         +-> Generates vector Windows icon assets\Wraith.ico
         |
         +-> Executes `MakeAssets.exe -minify src\ obj_setup_<PID>\minsrc`
             - Parses 33 C# files containing inline HTML/CSS/JS UI templates
             - Minifies 3,812 UTF-8 web literals (792,584 -> 492,272 raw bytes)
             - Writes compact manifest resource WraithWebAssets.txt (1,563,862 B)
             - Replaces inline strings in temporary C# copies with WebAssetStore O(1) lookups
         |
         v
  [2] Compile minified src\*.cs + WraithWebAssets.txt -> bin\WraithBrowser.exe
         - Flags: /platform:x64 /target:winexe /optimize+ /highentropyva+ /debug- /filealign:512
         - Framework Refs Only: System, System.Core, System.Drawing, System.IO.Compression,
                                System.Net.Http, System.Windows.Forms
         - Emits: 1,081,856 bytes (1,056.5 KB / 1.03 MB)
         |
         v
  [3] GZip-compress WraithBrowser.exe -> installer\WraithBrowser.exe.gz (484,575 bytes)
         |
         v
  [4] Compile installer\WraithSetup.cs + embedded .gz resource -> bin\WraithBrowserSetup.exe
         - Flags: /platform:x64 /target:winexe /optimize+ /highentropyva+ /debug- /filealign:512
         - Emits: 534,016 bytes (521.5 KB)
```

*(Note: Always verify `/highentropyva+` ASLR, `/filealign:512`, and `/optimize+` remain intact when customizing build flags.)*

---

## 4. `WraithBrowserSetup.exe` Installer & Maintenance CLI Modes

`installer\WraithSetup.cs` (`1,304` lines) provides both a sleek Windows installer GUI and unattended deployment switches:

| Switch / Action | What `WraithSetup.exe` Does |
| :--- | :--- |
| **Interactive Install (default)** | Extracts `WraithBrowser.exe`, lets user choose Per-User (`%LOCALAPPDATA%\WraithBrowser`) or System install, configures desktop/Start Menu shortcuts, and registers standard Windows Uninstall entry |
| **`--update-only` / `/update-only`** | Replaces only the active `WraithBrowser.exe` executable cleanly without touching saved shortcuts, `wraith.vault`, or `wraith.cfg` |
| **`--uninstall` / `/uninstall` (`/S` quiet)** | Removes installed binary, Start Menu/Desktop shortcuts, and Windows Uninstall registration (with clean confirmation/status) |

And `WraithBrowser.exe` itself implements strictly confined self-update helper arguments validated in `OfflineUpdater.cs`:
* **`--self-install-to="<targetDir>"`**: Refused unless `<targetDir>` already exists and contains a valid `WraithBrowser.exe`.
* **`--cleanup-old="<exe>.old"`**: Refused unless the filename ends in `.old` and sits inside the exact same directory as the running `WraithBrowser.exe`.

---

## 5. Verified `v3.0.0` Binary SHA-256 Hashes

From the clean `v3.0.0` build & `VerifyWraith.exe` audit (`tests\logs\verify-wraith-latest.log`):

* **`WraithBrowser.exe`** (`1,081,856` B / `1,056.5 KB` / `1.03 MB`): `73a7239365d592ef90dcfae0e3a7957f8286b422c07574b3018c2a4f84372cc`
* **`WraithBrowserSetup.exe`** (`534,016` B / `521.5 KB`): `9b1397dea7761af7d684027862a6f0fc31bcc5cc8ea886c2b2cbb2e0de22822d`
* **`MakeAssets.exe`** (`60,416` B / `59.0 KB`): `28b58585fd53bca5ea6dd9b56e752c398e7c98c2c90808142c21c4fd91eb2d3c`

---

See also: [README](README.md) · [How We Update](HOW_WE_UPDATE.md) · [Architecture & Internals](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md)
