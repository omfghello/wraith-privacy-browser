# Fun Studio, Ergonomics, Userscripts & Breakroom Arcade (`v3.0.0`)

> **Plain-English Summary:** Strict privacy shouldn't feel like punishment. Wraith bundles **80 color combinations (`10` themes x `8` neon accents)**, vertical tabs, split view, keyboard-only **Vim Link Hints (`Ctrl+Shift+H`)**, a live **Spy X-Ray Bar (`Ctrl+Shift+U`)**, a **Fixed Dark + Grayscale Reading Lens**, a **5-game offline Breakroom Arcade (`wraith://arcade`)**, and **10 hidden Easter eggs** honoring its **Priva Browser** heritage.
>
> **Our Commitment to Users:** Every comfort feature, game, sound effect, and visual tweak executes 100% locally in memory—zero telemetry pings, zero cloud themes, and clean contrast accessibility fixes when visual modes overlap.

---

## 1. Fun & Customization Studio (`wraith://fun` / `!fun`)

Open **`wraith://fun`** (`FunPage.cs`) or adjust live visual settings cleanly in groups:

### 80 Color Palettes (`10` Base Themes x `8` Accents)
* **Base Themes (`BrowserThemeKind`):** `Obsidian`, `Midnight` (*Midnight Navy*), `Forest` (*Stealth Forest*), `Graphite` (*Graphite Studio*), `Amoled` (*AMOLED Black*), `Synthwave` (*Synthwave Dusk*), `Terminal`, `Nord`, `RoseQuartz`, `CyberAmber`
* **Neon Accents (`BrowserAccentKind`):** `ElectricBlue`, `EmeraldMint`, `CyberViolet`, `CrimsonRed`, `AmberGold`, `NeonPink`, `CyanIce`, `LimeMatrix`
* **Geometry & Chrome (`UiTheme.cs`):** Customize UI corner radius, density spacing, font style (`Segoe UI`, `JetBrains/Cascadia Mono`, `Serif`), reduced UI motion toggle, and New Tab wallpaper mood.

### Reading Comfort, Clutter-Cutter & `v3.0.0` Contrast Fix (`FunFeaturesHelper.cs`)
Toggle clean focus modes per-session or site-wide:
* **Force Dark Mode (`ForceDarkMode`):** Inverts light sites smoothly while double-inverting `img`, `video`, `picture`, `canvas`, and SVG media so photos aren't solarized negatives.
* **Grayscale E-Ink Reading (`ClutterGrayscaleReading`):** Now composes seamlessly with Dark Mode (`invert(0.92) hue-rotate(180deg) grayscale(1)`)—fixing an overlap bug spotted during live testing against `DOSSIER // 00`.
* **High-Contrast Typography (`ClutterHighContrastText`), Paywall Blur Remover (`ClutterKillPaywallBlur`), Sticky Bar Killer & Newsletter Nag Hider:** Keeps readable contrast calibrated automatically to the page's active background luminance.
* **YouTube Polish (`FunPage` / `AdBlockEngine`):** Optional YouTube Zen filters hide Shorts shelves, end-cards, and clickbait recommendation distractions cleanly.

### Layout, Ergonomics & Decoy Shields
* **Vertical Tabs (`Ctrl+Shift+V`)** & **Side-by-Side Split View (`Ctrl+Shift+2`)**
* **Command Palette (`Ctrl+K`)** & **Fuzzy Tab Search (`Ctrl+Shift+A`)**
* **Boss Key (`Ctrl+Shift+W`)**: Instantly drops an innocent disguise cover screen (`PRIVA-01` spreadsheet / diagnostic / code view) over sensitive tabs.
* **Idle Privacy Curtain (`Ctrl+Shift+L`)**: Locks your open workspace behind an instant blur/PIN screen when stepping away from your desk.
* **Offline Synth Sound FX (`BuildSoundFxScript`):** WebAudio tactile micro-beeps generated purely in memory (no `.wav`/`.mp3` bloat), toggleable ON/OFF at any time.

---

## 2. Power-User Shortcuts, Link Hints, Spy X-Ray & Userscripts

| Shortcut / Feature | What It Does (`MainForm.cs` + `PowerPrivacyHelper.cs`) |
| :--- | :--- |
| **`Ctrl+Shift+H`** (Vim Link Hints) | Stamps crisp letter badges (`A`, `S`, `D`...) over every clickable link on the page so you can jump without touching a mouse |
| **`Ctrl+Shift+U`** (Spy X-Ray Bar) | Overlays a live page-top HUD listing trackers, cookies, blocked beacons, and origin connections spotted on the active document |
| **`Ctrl+Shift+C`** (Container Tab) | Spawns a tab locked to one of `5` persona/cookie containers (`Burner`, `Shopping`, `Work`, `Anon`, `Obsidian`) |
| **`Ctrl+Shift+S`** (Clean Screenshot) | Saves a PNG/JPG screenshot **automatically stripped of EXIF/PNG camera metadata** via `ExifScrubber` |
| **`Ctrl+Shift+I`** (Burn Identity) | Generates a fresh ephemeral disguise seed & persona on demand |
| **`Ctrl+Shift+X`** (Panic Nuke) | Wipes volatile browsing tabs, temporary notes, clipboard bait, and (when not in opt-in *Persistent Logins*) tears down the session room cleanly |
| **Custom `!Bangs` & Micro-Userscripts** | Define your own URL `!bang` shortcuts or lightweight local CSS/JS tweaks right inside `wraith://fun` (gated cleanly inside your browser) |

---

## 3. Offline Breakroom Arcade (`wraith://arcade` / `!arcade`)

Five pure-HTML5/Canvas mini-games (`ArcadePage.cs`, `429` lines) sealed inside Wraith's minified resource store with **zero internet calls and zero trackers**:

1. **Tracker Invaders:** Space shooter where waves of `utm_source` & third-party cookie ships descend—blast them with `Space` (`Arrow` / `A` / `D`).
2. **Neon Snake:** Classic smooth arcade snake collecting stealth orbs.
3. **Cipher `2048`:** Sliding exponential tile puzzle (`2` -> `2048`).
4. **Minesweeper:** Clean logic puzzle to defuse hidden trap cells.
5. **WPM Privacy Quote Race:** Timed typing speed test with live WPM & accuracy metrics.

---

## 4. Secret Easter Eggs & Priva Browser Legacy (`FunFeaturesHelper.cs`)

Wait—every good lightweight power-user browser needs soul. Discover **`10` hidden interactive pages** (visit `wraith://secrets` for the classified field manual, or type them straight into the omnibox!):

* **`wraith://priva` / `!priva` / `!origins`:** Interactive tribute to **Priva Browser** (Wraith's direct ancestor!), complete with a working **1999 GeoCities Archive Mode** switch (`Visitors: 000042` / Comic Sans).
* **`wraith://dino` / `!dino`:** Endless Offline Neon Ghost Runner jumping over red `COOKIE`, `UTM`, `GRABIFY`, `PIXEL`, and `FINGERPRINT` blocks.
* **`wraith://teapot` / `!teapot`:** Canonical RFC 2324 **HTTP `418 I'm a Teapot`** coffee refuser (try brewing Jasmine Oolong instead!).
* **`wraith://furby` / `!furby` / `!goblin`:** Interactive **Shrine of the Cursed Decoys** where clicking blasts imaginary trackers with *Haunted Furby v2*, *56k Dial-Up Choir*, and *SmartFridge OS*.
* **`wraith://matrix` / `!matrix` / `!hack`:** Live green Katakana rain terminal streaming fake hacker intercepts (`[DROP] Grabify trap shredded before TCP SYN!`).
* **`wraith://42` / `!42`:** Deep Thought terminal with Towel & Babel Fish spoof status.
* **`wraith://cake` / `!cake`:** Aperture Testing Chamber 09 (*Weighted Companion Cube loves your OPSEC*).
* **`wraith://rick` / `!rick`:** Zero-Packet Anti-Rickroll synth detector.
* **`wraith://bsod` / `!bsod`:** Harmless *SmartFridge CRITICAL_YOGURT_EXPIRED_EXCEPTION (`0xDEADBEEF`)* parody crash screen.
* **Konami Code (`Up Up Down Down Left Right Left Right B A`) & Omnibox Physics:** Type **`!roll`** (360 barrel roll), **`!flip`** (upside-down gravity inversion), **`!party`** (neon strobe party), click any `W` logo `7` times, or enter the **Konami Code** inside **`wraith://arcade`** to unlock **Triple Laser God Mode!**

---

See also: [README](README.md) · [Tools & Obsidian Vault](TOOLS_AND_VAULT.md) · [Anti-Fingerprinting](ANTI_FINGERPRINTING.md) · [FAQ & Troubleshooting](FAQ_AND_TROUBLESHOOTING.md)
