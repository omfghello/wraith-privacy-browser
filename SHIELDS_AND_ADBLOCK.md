# Shields, AdBlock, Grabify Defense & YouTube Coherence (`v3.0.0`)

> **Plain-English Summary:** Wraith blocks ads, trackers, hidden IP grabbers, and noisy cookie banners *before* a packet even leaves your PC—while still letting video sites (YouTube), shopping storefronts, CAPTCHAs (Cloudflare Turnstile, hCaptcha, reCAPTCHA), and embedded players load smoothly without breaking logins.
>
> **Our Commitment to Users:** Aggressive blocking is useless if half the web breaks and forces you to turn shields off. Wraith focuses on high-precision rules, polite script stubs (`noopjs`/`noopjson`) when a broken missing script would freeze a page, and instant per-site toggles in the Shield Popup.

---

## 1. Three-Layer Request & DOM Pipeline

```
  Page requests URL (script, XHR, fetch, iframe, beacon, pixel, WebSocket)
     |
     v
  [Stage 1: Early JS Traps] (AntiFingerprint.cs, injected before page scripts run)
  - Intercepts fetch / XHR / navigator.sendBeacon / WebSocket / <script>/<link>/<img> setters
  - Drops 153+ Grabify/IP-logger hosts at JS boundary BEFORE DNS/TCP even touches the OS
  - Poisons embedded Geo / Advertising ID cookies & storage keys safely when enabled
     |
     v
  [Stage 2: Native C# Request Firewall] (BrowserTab.cs + AdBlockEngine.cs + PrivacyRules.cs)
  - Evaluates 1,311 built-in rules + up to 140,000 community FilterUpdater rules + custom blocklists
  - Blocks third-party trackers, ad auctions, telemetries, CNAME cloaks, & Grabify/SSRF targets
  - Serves synthetic 200 OK `noopjs` / `noopjson` for strict anti-adblock checks (IMDb `apstag`, GA, GTM)
  - Strips tracking URL query params (`utm_*`, `fbclid`, `gclid`, `mc_eid`, `_hsenc`, `si`, etc.)
     |
     v
  [Stage 3: Cosmetic DOM & Cookie Banner Cleaner] (AntiFingerprint.cs)
  - Hides sponsored cards, sticky overlays, newsletter modals, & GDPR nags without breaking `:not(html):not(body)` roots
  - Preserves YouTube player UI, settings cog, & Google BotGuard authentication flows cleanly
```

---

## 2. Core AdBlock Rules & `5`-Source Community Feed (`AdBlockEngine.cs`, `FilterUpdater.cs`)

| Engine Component | Count / Cap (`v3.0.0`) | What It Protects |
| :--- | :--- | :--- |
| **Built-In Fast Network Rules** | **`1,311`** rules (`1,207` hosts, `104` patterns, `44` exceptions) | DoubleClick, AdSense, Amazon/IMDb `apstag`, Criteo, Taboola, Outbrain, AppNexus, Meta/TikTok/Snap pixels, Sentry/Mixpanel/Segment/Amplitude, programmatic video ads |
| **Dynamic Community Updater** | **`5` curated HTTPS feeds** (capped at **`140,000`** rules) | Refreshes asynchronously when cached rules are missing or stale (`>= 48h`, or `7` days in SSD Saver mode), or anytime you click *Update Lists* |
| **Built-In Feed Sources (`FilterUpdater.cs`)** | 1. uBlock Origin `quick-fixes.txt`<br>2. uBlock Origin `privacy.txt`<br>3. Peter Lowe `pgl.yoyo.org`<br>4. OISD Small (`small.oisd.nl/abp`)<br>5. HaGeZi Multi PRO (`hagezi/pro.txt`) | Combined modern coverage with low false-positive breakage, cached locally in `%LOCALAPPDATA%\WraithBrowser\community_lists.txt` (with grabber feeds in `ipgrabber_lists.txt`) |
| **IMDb & High-Breakage Redirect Stubs** | `redirect=noopjs` / `redirect=noopjson` | Prevents sites like IMDb or opt-out scripts from crashing when `amazon-adsystem.com/aax2/apstag.js`, `/gtag/js`, `/gtm.js`, `/fbevents.js`, `/analytics.js`, `api.optimizely.com`, or YouTube ad endpoints are neutered |

### Live Gauntlet & Verification Highlights (`VerifyWraith.exe` Section 7 & External Testers)

* **`adblocktesters.com`:** `37 / 37` checks blocked (**`100%`**).
* **`blockmeter.io/de/`:** **`83%`** direct block rate against mixed ad-probe matrices.
* **`whox.com/ad-blocker-test`:** **`100%`** server + cosmetic ad probes neutralized.
* **Custom Local Privacy Tester (`DOSSIER // 00` / `VerifyWraith.exe` Section 16):** Fires `onerror` or receives harmless `200 OK` `noopjs` for `apstag.js`, blocks `iplogger`/`grabify`/`2no.co`, strips tracking headers/params, and poisons Geo/Ad-ID cookies simultaneously.

---

## 3. YouTube Defense & BotGuard Coherence

Aggressive blockers often break YouTube thumbnails, pause playback with "Experiencing interruptions?", or trigger signed-in account logouts. Wraith threads the needle carefully:

1. **Multi-Layer YouTube Ad Neuter:** Blocks `doubleclick.net`, `googlesyndication.com`, `googleadservices.com`, `imasdk.googleapis.com` (via `noopjs` stub), and `ads.youtube.com` (`noopjson` stub) plus player-level overlay/telemetry endpoints—while keeping `googlevideo.com`, `ytimg.com`, and first-party player controls intact.
2. **YouTube Zen Mode (`FunPage` / Ergonomics):** Optional toggleable visual calmers (hide Shorts shelves, hide distracting end-screens, calm comment/recommendation clutter, optional SponsorBlock segment integration).
3. **Google Sign-In & BotGuard Allowlist:** First-party Google/YouTube attestation endpoints (`jnn-pa.googleapis.com`, `signaler-pa.googleapis.com`, `waa-pa.googleapis.com`, `oauth2.googleapis.com`, `accounts.google.com`, `accounts.youtube.com`) keep coherent User-Agent/Platform hints and BotGuard continuity (`IsEssentialSiblingInfrastructure`) so Sign-In, OAuth popups, and video streams do not infinite-loop.

---

## 4. Multi-Provider CAPTCHA & Worker Coherence (`AntiFingerprint.cs`)

Nothing ruins a browsing session faster than an endless "Verify you are human" spinner caused by mismatched Timezone/Canvas/Worker spoofs inside challenge iframes. Wraith automatically detects challenge origins and inherits challenge coherence cleanly across **all major CAPTCHA vendors**:

* **Cloudflare (`challenges.cloudflare.com`, `challenges-staging.cloudflare.com`, `turnstile.cloudflare.com`, `/cdn-cgi/challenge-platform/`, `/cdn-cgi/l/chk_`)** — explicitly excludes unrelated `cloudflareinsights.com` analytics beacons!
* **Google reCAPTCHA (`recaptcha.net`, `www.google.com/recaptcha/`, `www.gstatic.com/recaptcha/`)**
* **hCaptcha (`hcaptcha.com`)**
* **AWS WAF (`awswaf.com`, `opfcaptcha-prod.s3.amazonaws.com`)**
* **DataDome (`captcha-delivery.com`, `datadome.co`)**
* **Arkose Labs / FunCaptcha (`arkoselabs.com`, `arkose.com`, `funcaptcha.com`)**
* **FriendlyCaptcha, MTCaptcha, KeyCaptcha, mCaptcha, Altcha, Lemin, BotDetect**

Inside active challenge verification frames, Wraith preserves consistent Navigator/Intl timing and defers ServiceWorker interference so Turnstile / proof-of-work challenges pass on the first check without relaxing protections on normal websites.

---

## 5. Grabify Zero-Packet Firewall & Forensic Bait (`153` Built-In Hosts)

Clicking a suspicious short link (`grabify.link`, `iplogger.org`, `2no.co`, `blasze.tk`, `bmwforum.co`, `yip.su`, `ps3cf.com`, etc.) normally logs your home IP, ISP, city, OS, GPU, and User-Agent immediately on TCP connect.

Wraith blocks **all `153` built-in IP-grabber domains** (plus optional live feeds from `DeGrabify` & `tryka-1213/Grabify-Links` via `FilterUpdater`) at **two independent barriers**:
1. **Before navigation / subresource load (`BrowserTab.cs` & `AdBlockEngine.cs`):** Cancels navigation, images, iframes, redirects, and tracking pixels (`web_resource_requested` / `navigation_starting`) so **zero TCP/DNS packets reach the trap host** and routes you safely to a local warning banner (`wraith://blocked-grabber`).
2. **At the DOM/API boundary (`AntiFingerprint.cs`):** Intercepts dynamic `fetch()`, `XMLHttpRequest`, `WebSocket`, and `navigator.sendBeacon()` calls targeting any IP-grabber domain and rejects with `DOMException('IP grabber request blocked by Wraith', 'NetworkError')`.

### Forensic Disarm Token Security (`v3.0.0`)
If you inspect or intentionally study a blocked trap using Wraith's forensic hover/unshortener or challenge disarm flow, unshortening uses a cookie-less C# lookup (`HasSocksProxy` fail-closed when proxy mode is active) and requires cryptographic per-session `_ipcToken` / `ComputeDisarmToken` validation so untrusted scripts cannot forge IPC commands to disarm shields silently.

---

## 6. Safe Cookie, Storage & Beacon Poisoning (`v2.0+` / `v3.0.0`)

Instead of wiping cookies so hard every shopping cart logs out, Wraith lets you toggle **Cookie & Storage Location/Ad-ID Poisoning** (`PoisonLocationAndAdCookies`, enabled by default in *Unhinged* preset or individually in Settings):

* Overwrites common ad-tech/geo cookies and `localStorage` keys (`_ga`, `_gid`, `_fbp`, `IDE`, `gcl_au`, geolocation coordinate keys, device-ID tokens) with realistic decoy noise *without* corrupting first-party session auth cookies (`__Host-*`, CSRF tokens, login cookies).
* Intercepts tracking pixels & telemetry beacons to return plausible decoy values rather than crashing single-page apps.

---

See also: [README](README.md) · [Architecture & Internals](ARCHITECTURE.md) · [Anti-Fingerprinting & Personas](ANTI_FINGERPRINTING.md) · [Transparency & Hardening Flags](TRANSPARENCY_AND_STORAGE.md) · [FAQ & Troubleshooting](FAQ_AND_TROUBLESHOOTING.md)
