# Shields, AdBlock & YouTube Defense (`AdBlockEngine.cs` + `PrivacyRules.cs`)

Wraith blocks ads, trackers, cookie banners, session replay scripts, and fingerprinting endpoints natively at **two layers** — network request interception and in-page cosmetic/script pruning — without slowing pages down or snapping YouTube in half.

---

## 1. How the Native Filter Engine Works (`AdBlockEngine.cs`)

- **Built-In + Community Lists (`FilterUpdater.cs`)**:
  - Ships with curated built-in privacy & adblock rules out of the box.
  - Optionally syncs and caches community ABP lists (Peter Lowe's Ad Server list, uAssets Quick-Fixes, OISD Small ABP) locally into `%LocalAppData%\WraithBrowser\community_lists.txt` (respecting SSD Saver's 7-day cadence instead of hammering disk).
  - Pre-compiles **25,520+ rules** in **~22 ms** using indexed domain/token structures so evaluating each network request takes roughly **`1.1 µs`**.
- **Full Custom Filter Support (`wraith://settings`)**:
  - Domain anchors: `||tracker.example.net^`
  - Resource modifiers: `$script`, `$xhr`, `$fetch`, `$image`, `$third-party`, `domain=site.com|other.org`
  - Allow exceptions: `@@||partner.example.com^`
  - Cosmetic hiding rules: `example.com##.annoying-banner`

---

## 2. Clean Redirect Stubs Instead of Broken Promises

Blocking an ad script with a hard connection reset often freezes single-page apps or leaves video players spinning forever. Instead, Wraith supports AdBlock redirect stubs that return clean `200 OK` dummy payloads:
- `noopjson` (`{}`) — ideal for YouTube `ad_break` / `/get_midroll_info` XHRs
- `nooptext` (`""`) — ideal for text beacons and `/pagead/` checks
- `1x1-gif` — tiny valid transparent 1×1 GIF (`WebView2Interop.cs`) so pixel/QoE telemetry fetches resolve gracefully with zero tracking payload

---

## 3. Why YouTube Actually Works Smoothly

A ton of DIY blockers break YouTube by blindly nuking every `google.com`, `gstatic.com`, or XHR call. Wraith takes a smarter, surgical approach that is **completely inspectable in `wraith://transparency`**:

1. **YouTube Ad Placement & Midroll Blocking**:
   - Prunes `adPlacements`, `playerAds`, and `adSlots` in player JSON and stubs `doubleclick` / `/api/stats/qoe*adformat=` / `/get_midroll_info` / `ad_break` calls.
   - Auto-clicks Skip buttons (`YouTubeAutoSkipAds`), mutes ad blips (`YouTubeMuteAds`), queries SponsorBlock segments (`SponsorBlockEnabled`), and optionally redirects `/shorts/` to standard watch view (`RedirectShortsToWatch`).
2. **Sibling Infrastructure Coherence**:
   - Explicitly exempts **BotGuard** (`jnn-pa.googleapis.com`, `www.google.com/js/th/...`, `www.google.com/js/bg/...`), `googlevideo.com` CDN streams, `fonts.gstatic.com`, `Accounts` OAuth logins, and Cloudflare Turnstile / challenge origins so videos start cleanly and anti-bot challenges pass without triggering false-positive blocks.
3. **Bot-Safe Timezone Handling**:
   - Even if you enable **Lock Timezone to UTC**, Wraith pauses UTC spoofing on YouTube watch pages, BotGuard hosts, Google Auth, and challenge origins so playback attestation doesn't mismatch!

---

## 4. Tracking Hygiene, Phishing Guard & Clutter-Cutter

- **45+ Query Tracker Stripper (`StripTrackingParams`)**: Automatically peels off `utm_*`, `fbclid`, `gclid`, `yclid`, `mc_cid`, `mc_eid`, `si`, `igshid`, and related campaign tags on clicks, Clean Downloads, and Clipboard copy!
- **HTTPS-Only Upgrade + Cross-Site Referer Scrubbing**: Upgrades plaintext `http://` navigations and strips third-party `Referer` headers where safe.
- **Phishing & Homoglyph Guard (`PhishingGuardEnabled`)**: Flags `xn--` Punycode spoofs and sensitive brand lookalikes (like `paypa1-secure.com`) before a form renders.
- **Shortener Hover Preview (`UnshortenHoverLinks`)**: Shows clear link warnings when hovering URL shorteners (`bit.ly`, `tinyurl.com`, `t.co`, etc.).
- **Visual Element Zapper + Undo Zap**: Click any floating popup or banner directly on a live page to add its selector (`host##selector`) to your custom filters — and click **Undo Last Zap** in the Shield Popup, Power Tools menu, or Fun Studio if you zapped too aggressively!
- **Clutter-Cutter**: Optional switches in Shield Popup / `wraith://fun` un-stick floating headers (`ClutterKillSticky`) and release blur/scroll-lock curtains (`ClutterKillPaywallBlur`).

---

## 5. Protection Modes & Per-Site Overrides

Switch modes anytime from the **3-dot menu** or the **Shield button** on the toolbar:

| Preset / Mode | Best For | What Changes |
|---|---|---|
| **Balanced (`Stealth`)** | Everyday web + streaming | Blocks ads, trackers, cookie banners, 3P cookies, WebRTC leaks + Aggressive Anti-Fingerprint |
| **Strict (`Ghost`)** | Research, untrusted sites | Also blocks 3rd-party scripts, 3rd-party WebSockets & strict fonts (keeps essential YouTube/OAuth siblings intact) |
| **Banking (`PrivacyPreset.Banking`)** | Logins, portals, banking | Keeps ad/tracker & phishing/clipboard shields ON while relaxing aggressive noise like ClientRects jitter |
| **Paranoia (`PrivacyPreset.Paranoia`)** | Maximum defense | Nuclear fingerprinting, Chaos noise, UTC lock, Strict Fonts, LAN guard & 30s clipboard auto-wipe |
| **Reader Only (`TextOnly`)** | Zero-JS pure reading | Fetches pages natively in C# via cookie-less `HttpClient` (`TextReaderEngine`), strips all JS/CSS/iframes & exports offline `.html` |

And if a site still acts weird, flip **Shields DOWN** (for just that domain) or **Relax 3rd-Party Scripts** right inside the floating/pinned Shield Popup!
