# How Wraith Updates (`v3.0.0` Zero-Ping Offline Dropper)

> **Our Commitment to You:** Wraith will **never** install a sneaky background update service (`GoogleUpdate` / `EdgeUpdate`), create Windows scheduled tasks, or silently phone home every time you launch your browser. Every single update happens **100% locally on your computer**, only when **you** choose to drop a file in.

Most modern browsers spin up background updaters that check remote servers and phone home with install IDs or machine telemetry. **Wraith uses a Zero-Ping Offline File Dropper** built directly into **Settings (`wraith://update` or `!update`)** backed by `src/OfflineUpdater.cs`.

---

## 1. Plain-English Guide: Updating in 3 Steps (~15 Seconds)

1. **Download a new release yourself** from [GitHub Releases](https://github.com/omfghello/wraith-privacy-browser/releases) — either **`WraithBrowserSetup.exe`** (`521.5 KB` installer), standalone portable **`WraithBrowser.exe`** (`1,056.5 KB` / `1.03 MB`), or an encrypted **`.wrf2`** Obsidian update bundle.
2. Inside Wraith, open **`wraith://update`** (or type **`!update`** in the address bar, or go to **Settings -> Offline Updater**).
3. **Drag and drop** the file onto the dashed drop zone (or click **Choose Update File...**). Review the **SHA-256 checksum**, version difference, and Authenticode signature status, then click **Apply Update & Relaunch**.

> **Do I lose anything when I update?**  
> **No!** Your encrypted **`WRV2` Obsidian Vault** (`wraith.vault` — legacy `WRV1` supported seamlessly), your settings (`wraith.cfg`, including `WRC2`-encrypted configs and `PersistSessionData` saved logins), custom ABP filter rules, and installed MV3 extensions all stay untouched.

---

## 2. Cryptographic & Binary Safety Gates (`OfflineUpdater.cs`)

Because you should **never** blindly run random executables dragged into a browser, `OfflineUpdater.InspectUpdateFile(...)` inspects every candidate package **strictly in memory and metadata before executing a single instruction**:

| Security Gate | Technical Mechanism in `OfflineUpdater.cs` | Plain-English Reason |
|---|---|---|
| **1. Strict Byte & Stage Caps** | Rejects files outside `32 KB – 16 MB` (`MinUpdateBytes` / `MaxUpdateBytes`). Drag-and-drop base64 staging validates filename safety (`StageBase64Upload`) into `%TEMP%\WraithUpdate_<id>`. | Blocks empty files, oversized binary payloads, and path-traversal filenames (`..\`). |
| **2. Sealed `.wrf2` Bundle Detection** | Detects `WRF2` magic bytes (`IsEncryptedBundle = true`, `NeedsPassphrase = true`). Unwraps in a clean staging directory via `ObsidianCrypto.TryDecryptFileStream` (`100k PBKDF2-SHA512 + 8 MB ARX + 4-layer cascade + Dual Poly1305/HMAC-SHA512`) only after you enter the passphrase. | Supports distributing tamper-proof offline updates inside encrypted containers. |
| **3. Raw PE32+ x64 GUI Verification** | `VerifyPeX64DotNetGui` parses DOS `MZ` (`0x5A4D`), PE offset `0x3C` (`PE\0\0`), Machine `0x8664` (`AMD64`), Optional Magic `0x020B` (`PE32+`), Subsystem `2` (**Windows GUI**), and non-zero CLR DataDirectory[14] RVA. | Guarantees the file is genuinely a 64-bit .NET Windows desktop executable—never a DLL, script, batch wrapper, or 32-bit spoof. |
| **4. Win32 `WinVerifyTrust` Authenticode Parity (`H-03`)** | Calls Win32 `wintrust.dll` `WinVerifyTrust` (`WTD_CHOICE_FILE`, `WTD_CACHE_ONLY_URL_RETRIEVAL`, zero network pings!) on both the current running binary and the incoming package, extracting `X509Certificate2.Thumbprint`. | **Anti-downgrade protection:** if your running copy of Wraith is Authenticode-signed, an unsigned or differently signed package is **blocked automatically**. If both are local unsigned builds, `MainForm.cs` (`APPLY_STAGED_UPDATE`) pops an explicit UAC-style **Confirm Unsigned Offline Update** dialog showing the exact SHA-256 hash before applying. |
| **5. Metadata-Only CLR & Publisher Check** | Calls `AssemblyName.GetAssemblyName` (reflection-only, zero code execution), enforces `ProcessorArchitecture == Amd64`, `MatchesBinaryIdentity` (`WraithBrowser` / `WraithBrowserSetup`), authentic embedded runtime/setup markers (`AdBlockEngine`, `WraithStartPage`, `WraithBrowser.exe.gz` + GZip `1F 8B 08`), and checks `FileVersionInfo` (`CompanyName`/`ProductName` contains `Wraith` for `Major >= 2`). | Prevents renamed `.NET` EXEs (even custom non-Wraith utilities) from masquerading as an official Wraith update. |
| **6. Version Diff & Double SHA-256 Anti-TOCTOU** | Computes incoming vs `CurrentVersion` (`"3.0.0"` -> `newer` / `same` / `older`), displays full **64-char SHA-256**, and **re-hashes the file on disk immediately before swap**. | Prevents Time-of-Check-to-Time-of-Use (TOCTOU) file-swap tampering between drag-and-drop and clicking *Apply*. |

---

## 3. Exactly How Atomic File Replacement Works

Wraith automatically adapts to whether you run the installed copy or the standalone portable binary:

### Path A: Updating via `WraithBrowserSetup.exe`
1. Staged cleanly inside `%TEMP%\WraithUpdate_<id>\`.
2. Inspects `IsCurrentInstalled(...)` and `wraith.install.ini` beside your running EXE:
   - **If Installed:** Preserves your existing Start Menu, Desktop shortcut, and default browser registration preferences cleanly.
   - **If Portable:** Passes `--update-only --nodesktop --nostartmenu --noregister` so zero unwanted Registry keys or shortcuts are created.
3. Spawns the installer silently with `--silent --launch --wait-pid=<pid> --dir="<currentDir>"` (prompting UAC elevation only when replacing inside protected `Program Files`), shuts down Wraith cleanly, shreds volatile `%TEMP%\Wraith_*` tabs, waits for file unlock, overwrites, and **relaunches automatically**.

### Path B: Updating Portable `WraithBrowser.exe` Directly
1. Windows blocks overwriting an `.exe` file that is currently executing—**but NTFS allows renaming a running `.exe` in place**.
2. Wraith atomically renames the running `WraithBrowser.exe` -> `WraithBrowser.exe.old` (or calls a constrained elevated `--self-install-to="<existingDir>" --wait-pid=<pid>` helper if writing to a protected folder).
3. Copies the newly hashed verified binary into place with full rollback if copy fails.
4. Relaunches the fresh `WraithBrowser.exe` passing `--cleanup-old="<oldPath>"`.

### Startup CLI Confinement (`H-03` Hardening)
On startup, `OfflineUpdater.ProcessStartupArgs(args)` enforces strict confinement rules so malicious shortcuts or links can never abuse updater flags:
* **`IsSafeCleanupOldPath(path)`:** Only deletes paths ending strictly in `.old` located in the **exact same directory** as the currently executing Wraith binary.
* **`IsValidSelfInstallTarget(dir)`:** Rejects UNC network paths (`\\server\share`) and refuses to write unless the destination directory **already contains an existing `WraithBrowser.exe`**.

---

## 4. What Survives Updates vs. What Gets Wiped

| Location | Status During Update | Notes |
|---|---|---|
| `%LOCALAPPDATA%\WraithBrowser\wraith.cfg` | **Preserved** | All presets, Custom Personas, Custom Filters, Themes, and Container rules remain intact. |
| `%LOCALAPPDATA%\WraithBrowser\wraith.vault` | **Preserved** | `WRV2` Obsidian Cascade vault compartments stay untouched (`vault.dat` legacy `WRV1` too). |
| `%LOCALAPPDATA%\WraithBrowser\Extensions\` | **Preserved** | All unpacked, `.crx`, `.zip`, and `.xpi` MV3 extensions remain ready. |
| `%LOCALAPPDATA%\WraithBrowser\PersistentSession\` | **Preserved** *(if `PersistSessionData = true`)* | Opt-in saved logins persist cleanly across app upgrades. |
| `%TEMP%\Wraith_<12hex>` & Staging Folders | **Shredded / Pruned** | Active ephemeral tabs shred cleanly via `ShredDirectory`; stale `WraithUpdate_*` folders >1h old prune automatically. |

See also: [README](README.md) · [Security Policy & Audit](SECURITY.md) · [Transparency & Storage](TRANSPARENCY_AND_STORAGE.md) · [Build Pipeline & Installer](BUILD_AND_INSTALLER.md)
