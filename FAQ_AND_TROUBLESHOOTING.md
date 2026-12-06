# FAQ & Troubleshooting

Quick answers for common questions! Still stuck? Pop open **`https://github.com/omfghello/wraith-privacy-browser/issues`**!

---

## General & Philosophy

**Q: Why is Wraith built on Microsoft Edge WebView2 instead of bundling a custom Chromium fork?**  
A: Bundling Chromium adds `~250 MB+` of binary weight and makes security patching slow. By binding directly via Win32 COM to the OS-managed WebView2 Runtime (`EmbeddedBrowserWebView.dll`), Wraith inherits upstream V8/TLS/sandbox security updates automatically while layering its own network blocker, tracking stripper, anti-fingerprinter, encrypted vault, and ephemeral storage lifecycle on top — in a **`576 KB`** binary.

**Q: Does Wraith send ANY analytics, telemetry, or crash reports back to the developer?**  
A: **Zero.** Check every source file in `src/`! The only outbound requests Wraith ever makes outside websites you intentionally visit are:
1. Optional community AdBlock filter refreshes (`FilterUpdater.cs`: Peter Lowe, uAssets Quick-Fixes, OISD Small)
2. Your selected DoH resolver (`Quad9`, `Cloudflare`, or `Mullvad`) if enabled
3. SponsorBlock API lookups on YouTube if `SponsorBlockEnabled` is toggled on

**Q: Where is my history or cache stored?**  
A: Inside `%TEMP%\Wraith_<random>`, and **nowhere else**. Closing Wraith, clicking **New Private Identity**, or firing **Panic Nuke** deletes the session folder completely. Only your preferences live in `%LocalAppData%\WraithBrowser\wraith.cfg`.

---

## Everyday Usage & Troubleshooting

**Q: A site looks broken (missing login button or custom fonts). What do I flip?**  
A: Click the toolbar **Shield icon**:
1. First toggle **Relax 3rd-Party Scripts on This Site** (or pause **Shields** just for that domain with the master switch).
2. If icons look like rectangles on a strict design tool, toggle off **Strict OS Font Masking** or switch Fingerprint Level from `Nuclear` -> `Aggressive` / `Standard`.
3. For banking/checkout portals, click the **Banking Safe** preset!

**Q: How do I recover bookmarks if I forget my `wraith://vault` PIN?**  
A: You can't — by design. `vault.dat` (`WRV1`) derives AES-256-CBC and HMAC-SHA256 keys directly from your PIN via 60,000 PBKDF2 iterations with zero plaintext backup or cloud recovery key. Keep your PIN somewhere safe!

**Q: I zapped the wrong part of a page with Visual Element Zapper!**  
A: Easy fix! Open **Shield Popup -> Power Tools -> Undo Last Zap** (or **3-dot menu (`⋮`) -> Privacy & Power Tools -> Undo Last Zapped Element**) to restore it and reload cleanly. You can also hand-edit or clear custom element rules under **`wraith://settings` -> Custom Filters**.

**Q: I enabled Mouse Gestures and want normal right-click menus!**  
A: Short right-clicks (`< 28 px` movement) **never** trigger gestures — your normal right-click menu works as usual. Gestures only activate when you hold right-click and drag across the page (`Back`, `Forward`, `New Tab`, `Close Tab`, `Scroll Top`). You can turn Mouse Gestures on/off anytime inside **`wraith://fun`**.

**Q: How do Custom `!Bangs` work?**  
A: Open **`wraith://fun` -> Tab 4 -> Custom `!Bangs Studio`** and add one per line, like:
```text
!r|https://www.reddit.com/search/?q={q}
!maps|https://www.openstreetmap.org/search?query={q}
```
Save, then type `!r mechanical keyboards` in either the address bar or New Tab search!

**Q: Extensions button says extensions are disabled at boot?**  
A: To protect zero-extension setups cleanly, Chromium locks extension loading at environment boot (`--disable-extensions`). Inside **`wraith://extensions`**, toggle **Enable Browser Extensions** ON and click the clean session reload prompt once — after that, Chrome MV3 (`.crx`/`.zip`/unpacked) and Firefox MV3 (`.xpi`) add-ons load smoothly!
