# Extensions Guide — Chrome `.crx` & Firefox `.xpi` MV3 Support (`wraith://extensions`)

By default, Wraith launches WebView2 with `--disable-extensions` and **zero** add-on overhead. Whenever you want privacy extensions, dark readers, or developer add-ons, opt in cleanly inside **`wraith://extensions`** (`!ext`).

---

## What Formats Work Out of the Box?

| Format | Support Details |
|---|---|
| **Unpacked Folder** | Any folder containing a valid Manifest V3 `manifest.json` |
| **Chrome `.crx` (CRX3)** | Parses the CRX3 binary header/protobuf offset natively in C#, extracts the ZIP payload cleanly |
| **Chrome `.zip`** | Extracts packed MV3 extension ZIP archives |
| **Firefox `.xpi` (MV3 Adapter!)** | Unpacks `.xpi` ZIP, strips `browser_specific_settings` Gecko keys, merges `background.scripts` arrays into a unified `_wraith_sw.js` service worker, and injects a `browser.*` -> `chrome.*` compatibility shim! |

---

## How to Add an Extension

1. Open **`wraith://extensions`** (via the toolbar Puzzle button, `!ext` in New Tab/Omnibox, or **3-dot menu (`⋮`) -> Extensions**).
2. Flip **Enable Browser Extensions** ON (this adds `AreBrowserExtensionsEnabled` to WebView2 environment creation; Wraith offers an instant clean session reload if extensions weren't enabled at boot).
3. Click **Install .crx / .zip / .xpi...** or **Load Unpacked Folder...** (you can install custom ad/dev MV3 extensions!).
4. Installed extensions are stored neatly in `%LocalAppData%\WraithBrowser\Extensions\<folder>` with catalog metadata (`extensions.json`) and can be **Enabled**, **Disabled**, **Removed**, or have their **Popup UI** (`popup.html`) launched right from Wraith!

---

## Important Security Notes About Extensions

- Only load `.crx` / `.xpi` files or unpacked folders from developers you trust! Once enabled (`AreBrowserExtensionsEnabled=true`), Chrome/Edge WebView2 grants the extension access to the permissions declared in its `manifest.json`.
- Wraith mounts active extensions cleanly per session (`ExtensionManager.SyncToRuntime`) and tracks live Chromium runtime IDs inside `wraith://extensions` so `chrome-extension://<id>/...` extension pages and popups load inside tabs or dedicated popup windows cleanly.
- Verified live in `tests/VerifyWraith.cs` with both packed Chrome **CRX3** popup loading (`chrome-extension://<id>/popup.html`) and Firefox MV3 **`.xpi`** transformation tests (`DemoFirefoxMV3`).
