# Chrome (`.crx`/`.zip`) & Firefox (`.xpi`) Extension Guide (`v3.0.0`)

> **Plain-English Summary:** Out of the box, Wraith runs with **zero extensions active** for maximum stealth and minimal fingerprint surface. Whenever you want your favorite Chrome or Firefox Manifest V3 add-on (Bitwarden, Dark Reader, uBlock Origin Lite, Tampermonkey, etc.), you can install local unpacked folders, `.crx` packages, `.zip` bundles, or Firefox `.xpi` files safely from **`wraith://extensions`**.
>
> **Our Commitment to Users:** Extensions stay 100% opt-in, offline, and security-bounded against archive zip-bombs and path traversal attacks—and we automatically warn you cleanly when an add-on expands your browser fingerprint or requests broad permissions.

---

## 1. How Extension Support Works (`ExtensionManager.cs`, `ExtensionsPage.cs`)

Unlike browsers that require downloading via Chrome Web Store telemetry APIs or third-party cloud accounts, Wraith loads extensions straight into the Chromium runtime using native **`ICoreWebView2Profile7.AddBrowserExtension`** COM interop (`WebView2Interop.cs`):

* **Off by Default (`EnableExtensions = false`):** When disabled, Wraith launches WebView2 with `--disable-extensions`, keeping extensions completely inert on disk.
* **Supported Formats (`ExtensionManager.cs`, `1,085` lines):**
  1. **Unpacked Chrome / Edge Manifest V3 folders** (directory containing `manifest.json`)
  2. **Signed Chrome `.crx` packages (`CRX2` & `CRX3`)** — strips the `Cr24` binary signature/header cleanly and extracts the inner ZIP payload
  3. **`.zip` extension archives**
  4. **Firefox `.xpi` Manifest V3 packages** — strips Firefox-specific `browser_specific_settings` / incompatible compatibility stubs automatically during staging when safe, converting compatible MV3 manifests cleanly into WebView2

Installed add-ons live in `%LOCALAPPDATA%\WraithBrowser\Extensions` tracked by `%LOCALAPPDATA%\WraithBrowser\extensions.cfg`.

---

## 2. Archive Security Boundaries (`v3.0.0` Hardening)

Because untrusted `.crx`, `.zip`, and `.xpi` archives can harbor zip-bombs or path-traversal payloads, `ExtensionManager.InstallFromArchive(...)` enforces four hard safety limits before writing files into your extension folder:

| Security Control | Hard Limit (`ExtensionManager.cs`) | Attack Defeated |
| :--- | :--- | :--- |
| **Archive File Ceiling** | **`64 MB`** (`maxArchiveBytes`) | Oversized payload blobs / memory exhaustion |
| **Entry Count Ceiling** | **`2,500` files** (`maxZipEntries`) | Inode flooding / decompression stalls |
| **Single-File Ceiling** | **`32 MB`** (`maxEntryUncompressedBytes`) | Single-entry zip bombs |
| **Total Extracted Ceiling** | **`128 MB`** (`maxTotalUncompressedBytes`) | Nested/multi-entry compression bombs (`42.zip`-style) |
| **Zip-Slip Canonical Guard** | `Path.GetFullPath` prefix verification (`stageRootWithSep`) | Rejects `../` or rooted archive entries attempting to write outside the staging directory |

If any limit trips or a `../` path traversal entry is detected, staging is immediately aborted and rolled back cleanly.

---

## 3. Privacy & Compatibility Expectations

* **No Chrome Web Store Telemetry:** `wraith://extensions` never contacts `clients2.google.com` or Mozilla telemetry endpoints. Download official `.crx`/`.xpi` packages or inspect open-source GitHub releases yourself, then import locally.
* **Fingerprint Warning:** Adding extensions creates detectable side channels (`web_accessible_resources`, injected DOM elements, altered CSS). For maximum anonymity on sensitive sessions, toggle **Enable Extensions OFF** (or switch into Wraith's *Ghost* / *Paranoia* workflows), while keeping extensions active when browsing everyday accounts.
* **Manifest V3 Compatibility:** Chromium removed Manifest V2 background pages in modern runtime branches (`159.x`); choose MV3 builds of your extensions (for example, uBlock Origin Lite rather than legacy MV2 add-ons) or use Wraith's built-in `140k`-rule AdBlock engine and custom micro-userscripts (`wraith://fun`).

---

See also: [README](README.md) · [Architecture & Internals](ARCHITECTURE.md) · [Security Policy & Audit](SECURITY.md) · [Fun Studio & Userscripts](FUN_AND_ARCADE.md)
