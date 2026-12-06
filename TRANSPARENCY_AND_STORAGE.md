# Transparency, Chromium Flags & Ephemeral Storage (`HardenedRuntime.cs` + `SettingsStore.cs`)

Wraith puts every switch, policy, and cache path right out in the open — both here and live inside your running browser via **`wraith://transparency`**, **`wraith://storage`**, and **`wraith://compare`**.

---

## 1. Ephemeral Browsing vs Persistent Config

| Data Type | Where It Lives | Lifecycle |
|---|---|---|
| **WebView2 Cache, Cookies, IndexedDB, LocalStorage, ServiceWorkers** | `%TEMP%\Wraith_<12hex>` | Isolated per session; **deleted permanently** on browser exit, New Identity, or Panic Nuke (`HardenedRuntime.ShredDirectory`) |
| **User Preferences (`PrivacyConfig`)** | `%LocalAppData%\WraithBrowser\wraith.cfg` | Plain key-value file holding settings (theme, search engine, filters, pins, custom `!bangs`) — **zero browsing history or session cookies** |
| **Bookmark Vault** *(optional)* | `%LocalAppData%\WraithBrowser\vault.dat` | Only created if you set a PIN (`4+` chars) inside `wraith://vault`; AES-256-CBC + HMAC-SHA256 |
| **Community AdBlock Cache** *(optional)* | `%LocalAppData%\WraithBrowser\community_lists.txt` | Cached public ABP domain rules (`FilterUpdater.cs`) |
| **Installed Extensions** *(optional)* | `%LocalAppData%\WraithBrowser\Extensions\` | Empty unless you install add-ons via `wraith://extensions` |
| **In-RAM Ephemeral State** | Process memory only | Tab history stack (`<=25` URLs), per-site RAM notes (`_siteNotes`), Scratchpad (`_ramNotes`), Swat leaderboard, live request/probe logs — wiped on close or Panic Nuke |

---

## 2. Exact WebView2 / Chromium Hardening Switches (`HardenedRuntime.BuildChromiumFlags`)

Every launch sets `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS`:

### Base Privacy & Telemetry Stripping (Always Active)
- `--inprivate`
- `--no-pings`
- `--disable-background-networking`
- `--disable-sync`
- `--disable-breakpad`
- `--disable-crash-reporter`
- `--disable-component-update`
- `--disable-domain-reliability`
- `--disable-client-side-phishing-detection`
- `--disable-default-apps`
- `--disable-speech-api`
- `--metrics-recording-only`
- `--process-per-site` *(bounds process sprawl while preserving per-site separation)*
- `--disable-features=...` (`InterestCohort`, `FederatedLearningOfCohorts`, `Topics`, `Fledge`, `BrowsingTopics`, `AttributionReportingCrossAppWeb`, `PrivacySandboxAdsAPIsOverride`, `AutofillServerCommunication`, `OptimizationHints`, `MediaRouter`, `EdgeCollections`, `EdgeShoppingAssistant`, `msEdgeSidebarV2`)
- `--disable-extensions` *(omitted only when `EnableExtensions = true`)*

### Performance, RAM & SSD Saver Flags
- **SSD Saver (`SsdSaverMode`)**:
  - `--disk-cache-size=1`, `--media-cache-size=1`
  - `--disable-gpu-shader-disk-cache`, `--aggressive-cache-discard`
  - Disables heavy `Sparse`/`BackForwardCache`/`SpareRendererForSitePerProcess`/`Prerender2`/`LoadingPredictor` bloat features
  - Skips zero-byte file overwrites during `%TEMP%` shred to save SSD write cycles (`skipZeroOverwrite = true`) and refreshes community filter lists weekly (`168h`) instead of every `48h`
- **Ultra-Light Eco (`UltraLightMode`)**:
  - `--renderer-process-limit=2`
  - `--enable-low-end-device-mode`
  - `--js-flags="--max-old-space-size=768 --optimize-for-size"`
  - Faster background `EmptyWorkingSet` trimming (`25s` cadence vs `45s` / `120s`)
- **Low Memory (`LowMemoryMode`)**:
  - `--renderer-process-limit=4`
  - `--js-flags="--max-old-space-size=1536"`

### Network Privacy Flags
- **WebRTC (`BlockWebRtc`)**: `--force-webrtc-ip-handling-policy=disable_non_proxied_udp`
- **Encrypted DNS (`Doh != Disabled`)**: `--dns-over-https-mode=secure --dns-over-https-templates=<Quad9|Cloudflare|Mullvad>`
- **Proxy (`ProxyServer`)**: `--proxy-server=...` + `--host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1"`
- **User-Agent**: `--user-agent="..."` when Windows/Random persona spoofing is active
