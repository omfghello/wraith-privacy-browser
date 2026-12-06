# Build Pipeline & Single-File Installer (`build.ps1`, `build_setup.ps1`, `installer/`)

Wraith builds cleanly on stock **Windows 10 / 11 (x64)** without Visual Studio, MSBuild, NuGet, Python, or Node.js! Only PowerShell and the OS-bundled `.NET Framework 4.8` C# compiler (`C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`) are needed.

---

## 1. Quick Commands

```powershell
# Portable build -> .\bin\WraithBrowser.exe (~576 KB)
powershell -ExecutionPolicy Bypass -File .\build.ps1

# Full build + compressed installer -> .\bin\WraithBrowser.exe + .\bin\WraithBrowserSetup.exe (~384 KB)
# Also copies fresh binaries into repo root (WraithBrowser.exe & WraithBrowserSetup.exe)
powershell -ExecutionPolicy Bypass -File .\build_setup.ps1
```

---

## 2. How the Two-Stage Packer Pipeline Works (`installer/MakeAssets.cs`)

1. **`MakeAssets.exe` Compilation**:
   - Compiled directly from `installer/MakeAssets.cs` targeting x64.
   - Generates `assets/Wraith.ico` programmatically (multi-size crisp vector/GDI icon, zero binary `.ico` repo rot!).
2. **String Deduplication & Deflate Packing (`-pack`)**:
   - `MakeAssets.exe -pack src\ <tmp>\packed <tmp>\w.d 8 w.d` scans every `src\*.cs` source file, pulls string literals into an indexed UTF-8 Deflate blob (`w.d`), rewrites packed temp `.cs` files to resolve via `S.G(...)`, and feeds them into `csc.exe /optimize+ /debug- /filealign:512 /resource:w.d,w.d`.
   - Typical compression: **`2,805` unique strings (~`645 KB` raw UTF-8) -> `~177 KB` Deflate**, yielding a single portable **`~576 KB`** executable (`bin\WraithBrowser.exe`)!
3. **Self-Extracting Windows Installer (`WraithSetup.cs`)**:
   - `MakeAssets.exe` gzip-compresses `WraithBrowser.exe` into `installer/WraithBrowser.exe.gz` (`~351 KB`).
   - Packs `installer/WraithSetup.cs` strings into `ws.d` and embeds `WraithBrowser.exe.gz` as a Win32 embedded resource inside **`bin\WraithBrowserSetup.exe` (`~384 KB`)**.

---

## 3. Installer Features & CLI Flags (`WraithSetup.cs`)

Running **`WraithBrowserSetup.exe`** provides a dark-slate GUI installer + built-in uninstaller supporting:
- **Install Scope**: Current User (`%LocalAppData%\Programs\WraithBrowser`) or Machine (`%ProgramFiles%\WraithBrowser`)
- **Shortcuts & Associations**:
  - Desktop & Start Menu shortcuts (skip via `--nodesktop` / `--nostartmenu`)
  - Registers `WraithBrowserHTML` (`wraith://`), Windows StartMenuInternet (`Software\Clients\StartMenuInternet\WraithBrowser`), and Add/Remove Programs (`Software\Microsoft\Windows\CurrentVersion\Uninstall\WraithBrowser`)
- **Uninstaller Mode**:
  - Run `WraithBrowserSetup.exe --uninstall` (or `Uninstall.exe`)
  - Add `--wipeuserdata` if you also want `%LocalAppData%\WraithBrowser` purged during uninstall!
