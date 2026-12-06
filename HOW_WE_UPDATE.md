# How Wraith Updates (100% Zero-Ping Offline Dropper)

Most "privacy" browsers still run silent background update daemons or phone home to developer APIs every time you open a window.

**Wraith refuses to make sneaky background connections.** Instead, Wraith updates with a **Zero-Ping Offline File Dropper** built right inside **Settings (`wraith://update` or `!update`)**.

---

## 1. Update in 3 Easy Steps

1. **Grab the latest release manually** from [GitHub Releases](https://github.com/omfghello/wraith-privacy-browser/releases) — either **`WraithBrowserSetup.exe`** or standalone portable **`WraithBrowser.exe`**.
2. Inside Wraith, type **`wraith://update`** (or **`!update`**) in the address bar, or head to **Settings -> Offline Updater**.
3. **Drag & drop the `.exe`** onto the dashed upload zone (or click **Choose Update File...**), inspect the green verification card & **SHA-256** checksum, and hit **Apply Update & Relaunch**.

> Your encrypted **`WRV1` Vault** (`vault.dat`), settings (`wraith.cfg`), custom filter rules, and installed extensions stay completely untouched across updates!

---

## 2. What Wraith Verifies *Before* Swapping (`OfflineUpdater.cs`)

Because you should never blind-execute random files dropped into a browser, Wraith inspects every byte safely **in memory / metadata** before launching or overwriting anything:

| Safety Gate | What It Checks |
|---|---|
| **File & Staging Limits** | Confirms local file exists cleanly (`32 KB – 16 MB`, and caps browser drag-drop staging at `8 MB` under `%TEMP%\WraithUpdate_*`). |
| **Raw PE32+ x64 GUI Check** | Parses DOS `MZ`, `PE\0\0`, x64 machine code (`0x8664`), `PE32+` header (`0x020B`), Windows GUI subsystem (`2`), and non-zero `.NET` CLR descriptor (`DataDirectory[14]`). |
| **Metadata-Only CLR Check** | Reads assembly metadata via `AssemblyName.GetAssemblyName(...)` **without executing or loading untrusted bytes**, verifying `Amd64` architecture and `WraithBrowser` / `WraithBrowserSetup` identity boundaries. |
| **Authentic Payload Markers** | Verifies compiled portable binaries (`w.d` resource + `AdBlockEngine` + `WraithStartPage`) or setup packages (`WraithBrowser.exe.gz` + `ws.d` + GZip header `1F 8B 08`). |
| **SHA-256 & Version Diff** | Displays full **SHA-256**, file size, and **Current -> Incoming Version** (`Newer Build Ready`, `Same Version`, or `Older Build`) — and **re-hashes the file** immediately before swap to block TOCTOU file swaps. |

---

## 3. How Swapping Works Under the Hood

Wraith detects automatically whether you installed via `WraithBrowserSetup.exe` or run portable from anywhere:

### Option A: Updating via `WraithBrowserSetup.exe`
1. Stages the verified installer into `%TEMP%\WraithUpdate_<id>\`.
2. Reads `wraith.install.ini` beside your running copy (if installed) to preserve your shortcuts, Start Menu, and Default Apps preferences — **or** passes `--update-only --nodesktop --nostartmenu --noregister` when running portable so zero unwanted Registry keys or shortcuts get created.
3. Launches the staged installer silently with `--silent --launch --wait-pid=<currentPid> --dir="<currentDir>"` (requesting UAC only when updating inside `Program Files`), while Wraith closes cleanly, shreds its ephemeral session folder, gets overwritten (with file-lock retry guard), and **relaunches automatically**.

### Option B: Updating Portable `WraithBrowser.exe` Directly
1. Windows won't let a running EXE overwrite itself, **but NTFS allows renaming it in place**.
2. Wraith atomically renames the running `WraithBrowser.exe` -> `WraithBrowser.exe.old` (or invokes a verified self-elevating `--self-install-to` swap if inside a protected folder), copies the new verified binary into place with automatic rollback on failure, launches the fresh EXE with `--cleanup-old=<oldPath>`, and deletes `.old` + temp staging folders quietly on startup.

---

## 4. What Stays vs. What Vanishes

- **Kept Safe Across Every Update**: `%LocalAppData%\WraithBrowser\` (`vault.dat` encrypted bookmarks, `wraith.cfg` rules/themes, installed extensions, cached community blocklists).
- **Still Shredded as Always**: Active `%TEMP%\Wraith_<id>` browsing rooms, session cookies, and RAM scratchpad notes wipe cleanly when Wraith closes for the update relaunch.

See also: [README](README.md) · [Security Model & Cryptography](SECURITY.md) · [Transparency & Storage](https://github.com/omfghello/wraith-privacy-browser/blob/main/TRANSPARENCY_AND_STORAGE.md)
