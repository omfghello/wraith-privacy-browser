# Frequently Asked Questions & Plain-English Troubleshooting (`v3.0.0`)

> **Plain-English Summary:** Quick, honest, non-jargon answers to common questions—from keeping your logins saved between sessions, unbreaking strict websites or CAPTCHAs, configuring Tor/proxies without DNS leaks, and recovering if you ever hit a snag with `WRV2` vaults or AdBlock rules.
>
> **Stuck on something new?** Open an issue at **https://github.com/omfghello/wraith-privacy-browser/issues**!

---

## General, Logins & Everyday Usability

### 1. Why did Wraith log me out of Gmail / Discord / Amazon when I closed the window?
Because by **default**, Wraith launches in maximum-privacy ephemeral `--inprivate` mode and wipes session state when you exit!

* **Want to stay logged in across restarts?** Go to **`wraith://settings`** and turn **Keep Logins Between Sessions (`PersistSessionData`) ON**!
* **How it works:** Third-party ad trackers, Grabify traps, and fingerprint shields **stay active**, while your own first-party login session cookies persist cleanly inside `%LOCALAPPDATA%\WraithBrowser\PersistentSession`—so you never have to re-type 2FA codes every morning unless you click *Wipe Saved Logins*.

### 2. Why is `WraithBrowser.exe` ~1.03 MB now instead of ~576 KB in `v1.0`?
Inside that single `1,056.5 KB` (`1,081,856`-byte) zero-dependency binary, `v3.0.0` now embeds **`36` C# modules (`45,495` lines)**, the complete **`WRV2` / `WRT2` / `WRF2` / `WRC2` / `WSH1`** cryptographic engine, a **Custom Persona Forge (`12` archetypes)**, a **`7`-tab Toolbox**, an **`11`-finding built-in Pentest Report (`wraith://pentest`)**, **`80` color themes**, and an **offline 5-game Breakroom Arcade (`wraith://arcade`)**—still roughly **`1/100th` the disk size of normal Chromium wrappers**.

### 3. Does Wraith phone home, collect analytics, or auto-update silently?
**Zero developer telemetry and zero auto-updating EXE pings.** Software updates (`OfflineUpdater.cs`) never contact the network—you verify `.exe`/`.wrf2` releases locally in `wraith://update`. The only optional non-identifying background lookup (`FilterUpdater.cs`) refreshes stale (`>= 48h`, or `7` days in SSD Saver mode) community AdBlock/Grabify lists into `community_lists.txt` cleanly. See [How We Update](HOW_WE_UPDATE.md) and [Transparency & Storage](TRANSPARENCY_AND_STORAGE.md).

---

## Shields, CAPTCHAs & Website Compatibility

### 4. Help! A site keeps spinning on "Verify you are human" (Cloudflare Turnstile / hCaptcha / reCAPTCHA)!
1. Make sure you are on **`v3.0.0`** (which preserves native coherence automatically inside Cloudflare, reCAPTCHA, hCaptcha, AWS WAF, DataDome, Arkose, FriendlyCaptcha, MTCaptcha, and Altcha challenge iframes).
2. If you turned on **Unhinged / Hyper-Chaos** or **Custom Persona: Quantum Touch Fridge (`128` Core, Antarctica timezone)**, aggressive bot filters flag impossible hardware combos right away! Switch temporarily to **Everyday** preset (`WindowsChrome` / `SessionRandom`) or tap the **Shield icon -> Pause / Relax Shields on This Site**, pass the check, then turn Chaos back on!
3. If using a VPN or Tor SOCKS5 proxy, note that shared exit IPs sometimes get prompted by Cloudflare more often regardless of browser.

### 5. Why did Dark Mode + Grayscale Reading look washed out in older builds, and is it fixed?
Older versions stacked two separate filters in a way that washed contrast out when both **Force Dark Mode** and **Grayscale E-Ink Reading** were turned on together. In **`v3.0.0`** (`FunFeaturesHelper.cs`), Dark + Grayscale now composes cleanly (`invert(0.92) hue-rotate(180deg) grayscale(1)`) while keeping media double-inverted and tuning high-contrast ink to page luminance!

### 6. My Shield Level or Preset seemed to switch itself or behave differently on one tab—why?
Check two places:
* **Container Tabs (`Ctrl+Shift+C`):** Tabs tagged *Burner*, *Anon*, *Shopping*, *Work*, or *Obsidian* override that individual tab's Persona cleanly while leaving global config intact.
* **Domain Matrix / Site Exemptions (`wraith://fun` / Shield Popup):** Per-site shield exceptions override global shields for that hostname only—open the Shield Popup in the toolbar or check **`wraith://devtools`** -> *Blocked / Allowed* to see exactly why a host was blocked or permitted.

### 7. YouTube thumbnails or sign-in acted weird—how do I fix it?
* Make sure **`IsEssentialSiblingInfrastructure`** exemptions aren't bypassed by an external hosts file or custom block rule blocking `googlevideo.com`, `ytimg.com`, `jnn-pa.googleapis.com`, or `accounts.google.com`.
* For YouTube ad blocking without losing controls/settings cog, ensure AdBlock is ON and turn optional YouTube Zen visual tweaks ON/OFF in **`wraith://fun`** to taste.

---

## Fingerprinting, Chaos vs. Crowd Mode & Proxies

### 8. Why do some fingerprint testers say "Unique!" when I turn ON Hyper-Chaos / Nuclear?
Privacy tests work in **two opposite ways**:
* **Uniqueness counters** reward looking *identical* to `10,000,000` normal Windows 11 Chrome users (**Everyday** / **Banking** preset -> **Crowd Blending**).
* **Cross-site linkers** fail when your Canvas, Audio, WebGL, ClientRects, Hardware Concurrency, and Plugins scramble randomly per session or spoof *Haunted Furby WebUSB* (**Paranoia** / **Unhinged** -> **Hash Shifting / Chaos**).
Both are valid defenses! Pick **Everyday** when you want to blend into the crowd silently, and **Paranoia/Unhinged** when you want every session to lie creatively. Read more in [Anti-Fingerprinting](ANTI_FINGERPRINTING.md).

### 9. How do I force Wraith through Tor or a local SOCKS5 proxy without DNS leaks?
1. Launch Tor Browser or `tor.exe` locally (`socks5://127.0.0.1:9050`).
2. In **`wraith://settings`**, enter `socks5://127.0.0.1:9050` in **Proxy Server** (validated by `TryValidateProxyServer`).
3. Wraith passes `--proxy-server="socks5://127.0.0.1:9050"` AND `--host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1"` so Chrome cannot resolve hostnames outside the proxy, and C# helpers (`TextReaderEngine`, Hover Unshortener, Clean Downloads) fail closed via `HasSocksProxy` instead of leaking on clearnet.
4. Click **Verify Live** at **`wraith://audit`**!

---

## Obsidian Vault (`wraith.vault`), Security & Updating

### 10. I forgot my `WRV2` Master PIN (or Ghost Slot 1 PIN)—can you reset it?
**No—never.** Because `WRV2` uses `100,000`-round `PBKDF2-HMAC-SHA512` + `8 MB` memory-hard ARX mixing + optional Keyfile + optional Hardware lock purely offline (`ObsidianCrypto.cs`), **nobody (including Wraith's developers) can bypass or recover a forgotten PIN.** Always store a paper/USB backup or use our **`WSH1` Shamir 3-of-5 Secret Splitter** in **`wraith://tools` (Tab 7)**!

### 11. What happens if I type my regular PIN instead of my Ghost Slot 1 PIN?
Your **`32,776`-byte `wraith.vault`** opens **Outer Slot 0** smoothly, showing your harmless outer bookmarks cleanly while revealing **zero hints** that a Hidden Ghost Slot 1 exists in the other half of the envelope!

### 12. Where can I inspect Wraith's security fixes & Penetration-Test status?
Type **`wraith://pentest`** (or `!pentest`, or visit **Settings -> Policies -> Pentest Report**)! All **`11` findings (`H-01`–`H-04`, `M-01`–`M-04`, `L-01`–`L-03`)** are documented in plain English alongside live config health checks—and covered technically in [Security Policy & Audit](SECURITY.md).

---

See also: [README](README.md) · [Shields, AdBlock & YouTube](SHIELDS_AND_ADBLOCK.md) · [Tools & Obsidian Vault](TOOLS_AND_VAULT.md) · [Benchmarks & Testing](BENCHMARKS_AND_TESTING.md)
