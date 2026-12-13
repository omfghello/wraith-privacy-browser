# Anti-Fingerprinting, Custom Persona Forge & Hardware Confusion (`v3.0.0`)

> **Plain-English Summary:** Even with cookies blocked and ads hidden, analytics scripts still try to recognize your computer by measuring your graphics card, screen resolution, CPU core count, timezone, audio hardware, and installed fonts. Wraith replaces those leaky signals with either a **coherent everyday disguise** (blending into millions of normal laptops/phones) or an **unhinged Chaos Goblin persona** (making trackers record a 128-core SmartFridge on Antarctica time).
>
> **Our Commitment to Users:** You get clear, honest explanations of the difference between *Crowd Blending* and *Chaos Noise* right inside Wraith (`wraith://legal`, `wraith://compare`, and `wraith://identity`) so you can pick the exact strategy that matches your threat model.

---

## 1. Two Anti-Fingerprinting Philosophies

Fingerprinting detectors judge uniqueness across dozens of APIs (`navigator`, `screen`, WebGL, Canvas 2D, AudioContext, ClientRects, MediaDevices, WebRTC, CSS media queries). Wraith lets you choose between two distinct modes:

| Strategy | Best Presets | How It Defeats Tracking | Tradeoff / Website Compatibility |
| :--- | :--- | :--- | :--- |
| **1. Coherent Crowd Blending** | **Everyday** (Score `97`), **Banking** (Score `89`) | Emulates a realistic, mathematically self-consistent `Win32`, `MacIntel`, `Linux`, or `iPhone` rig (`User-Agent`, `navigator.userAgentData` Client Hints, `platform`, `vendor`, GPU, screen, DPI) using stable session-seeded noise | Highest day-to-day compatibility across banking, shopping, streaming, and Google Sign-In |
| **2. Nuclear & Chaos Goblin Poisoning** | **Paranoia** (Score `100`), **Unhinged** (Score `100`) | Injects seeded or aggressive canvas/audio/ClientRects perturbation, locks timezone to UTC, enables Strict Font privacy, enables Per-Tab Containers, and (in Chaos mode) feeds `40+` absurdist decoys (Haunted Furby WebUSB, `DownloadMoreRAM.com` fake plugins, Cray-1 GPUs, baked potato webcams) | Breaks strict cross-session linking completely; rare aggressive checks may treat obvious absurd personas as suspicious unless switched to Crowd Mode |

### Live `AntiFingerprint.cs` Footprint & Cache Speed (`VerifyWraith.exe` Section 4)

Wraith compiles its entire `~200.6 KB` early-injection defense shield cleanly inside `AntiFingerprint.BuildShieldScript(...)` with lock-protected LRU memoization (`_scriptCache`):

| Spoof Profile | Script Size | Cold Build Time | Warm Cache Hit |
| :--- | :--- | :--- | :--- |
| **Off** | `200,666` bytes | `0.07 ms` | `0.69 us` |
| **Standard** | `200,657` bytes | `0.05 ms` | `0.70 us` |
| **Aggressive** | `200,657` bytes | `0.07 ms` | `0.76 us` |
| **Nuclear** | `200,654` bytes | `0.06 ms` | `0.70 us` |
| **Unhinged (Chaos)** | `200,632` bytes | `0.06 ms` | `0.69 us` |

---

## 2. Custom Persona Forge (`wraith://identity` · `12` Built-In Archetypes)

In addition to built-in personas (`SessionRandom`, `WindowsChrome`, `MacSafari`, `LinuxFirefox`, `iPhoneMobile`), `IdentityPage.cs` and `PowerPrivacyHelper.cs` give you a live **Decoy Persona Spin Wheel** and a full **Custom Persona Forge** where you can tune every field manually or load **`12` one-click hardware archetypes**:

1. **Win11 Chrome · RTX 4080** (`Win32`, 16 threads, 32 GB, `2560x1440`, NVIDIA GeForce RTX 4080)
2. **Win10 Edge · ThinkPad UHD** (`Win32`, 8 threads, 16 GB, `1920x1080`, Intel UHD Graphics)
3. **macOS Sequoia · M3 Max** (`MacIntel`, 14 threads, 36 GB, `1728x1117` Retina DPR 2, Apple GPU)
4. **Ubuntu 24 · Firefox 136** (`Linux x86_64`, 8 threads, 16 GB, `1920x1080`, Mesa Intel Iris Xe)
5. **Arch Dev · 32-Core RX 7900** (`Linux x86_64`, 32 threads, 64 GB, `3840x2160` 4K, AMD Radeon RX 7900 XTX)
6. **FreeBSD Workstation · Mesa** (`FreeBSD amd64`, 16 threads, 32 GB, `1920x1200`, Mesa llvmpipe)
7. **iOS 18 · iPhone 16 Pro** (`iPhone`, 6 threads, 8 GB, `402x874` DPR 3, 5-point touch)
8. **Android 15 · Pixel 9 Pro** (`Linux armv8l`, 8 threads, 12 GB, `412x915` DPR 2.625, Mali-G715)
9. **ChromeOS · Chromebook** (`Linux x86_64`, 4 threads, 8 GB, `1366x768`, 1-point touch, Mesa UHD 605)
10. **Tor Lookalike · Win10 ESR** (`Win32`, 2 threads, 2 GB, `1400x900` UTC, Firefox ESR 128)
11. **Retro WinXP · 800x600 Voodoo3** (`Win32`, IE 8 UA, `800x600`, 3dfx Voodoo3 PCI)
12. **Quantum Touch Fridge · 128 Core** (`Linux aarch64`, 128 threads, 64 GB RAM, `1080x1920`, Antarctica/McMurdo, CryoEngine v9)

Any Forge config exports/imports via compact `name=...|ua=...|plat=...|hc=...|dm=...|glv=...|glr=...` text specs (`PowerPrivacyHelper.SerializeCustomPersonaSpec` / `ApplyCustomPersonaSpec`) and updates both HTTP headers and JavaScript APIs coherently (`UA Synthesize Helper` prevents common OS/UA mismatch flags).

---

## 3. Per-Tab Color Containers (`PowerPrivacyHelper.cs`)

Switch identities across tabs in the same browser window without switching browsers (`PowerPrivacyHelper.ContainerPresets`):

| Container | Badge / Color | Forced Persona Strategy | Ideal Use Case |
| :--- | :--- | :--- | :--- |
| **Burner** | Red (`#F87171`) | `SessionRandom` | Quick throwaway research, untrusted links, disposable signups |
| **Shopping** | Green (`#34D399`) | `WindowsChrome` | Storefronts & checkout carts insulated from social/work trackers |
| **Work** | Blue (`#60A5FA`) | `WindowsChrome` | Clean office portals, dashboards, documentation |
| **Anon** | Purple (`#A78BFA`) | `LinuxFirefox` | Anonymous research tabs with Linux/Firefox surface |
| **Obsidian** | Gold (`#FACC15`) | `MacSafari` | High-privacy vaults, sensitive accounts, Apple Safari coherence |

---

## 4. Vector-by-Vector Technical Breakdown

| Vector Spoofed | Technical Implementation (`AntiFingerprint.cs` + `BrowserTab.cs`) |
| :--- | :--- |
| **HTTP + JS User-Agent & Client Hints** | Rewrites HTTP `User-Agent`, overrides `navigator.userAgent`, and synchronizes `navigator.userAgentData` (`getHighEntropyValues`, coherent GREASE `Not/A)Brand v8` matching runtime Major build) |
| **Canvas 2D & WebGL Pixels/Params** | Applies subtle deterministic per-session pixel offset on `getImageData` / `toDataURL` / `toBlob` + masks `WEBGL_debug_renderer_info` (`UNMASKED_VENDOR_WEBGL`, `UNMASKED_RENDERER_WEBGL`) |
| **AudioContext Fingerprint** | Adds sub-audible deterministic jitter on `AnalyserNode` / `AudioBuffer.getChannelData` |
| **Text Metrics & ClientRects** | Protects `Element.getBoundingClientRect` / `Range.getClientRects` against sub-pixel OS font rendering probes |
| **Font Enumeration (`StrictFontPrivacy`)** | Locks font queries (`document.fonts.check` & metric tables) to safe universal baseline stacks rather than leaking installed Windows software fonts |
| **WebRTC Local IP Leak** | Blocks or strips host ICE candidates so WebRTC STUN requests cannot reveal your internal LAN IPv4/IPv6 behind VPNs |
| **LAN Port Scanning (`BlockLanScanning`)** | Drops untrusted page requests to `localhost`, `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`, `100.64.0.0/10` (CGNAT), `::1`, `fc00::/7`, and IPv4-mapped IPv6 (`::ffff:*`) |
| **Timezone, Locale & Clock Jitter** | Supports UTC / IANA custom timezone (`Intl.DateTimeFormat`, `Date.prototype.getTimezoneOffset`), `Accept-Language` (`en-US`, `en-GB`, `de-CH`, `ja-JP`, `tlh-QON`, `eo-001`, `la-VA`), and precision rounding on `performance.now()` |
| **Prototype Chain & Native Appearance** | Avoids crude property deletions—uses clean descriptor patching and `PluginArray` / `MimeTypeArray` prototype compliance (`instanceof PluginArray`, `item()`, `namedItem()`) so anti-bot probes pass cleanly |

---

## 5. Proxy / DoH / Leak Self-Audit (`wraith://audit` & `wraith://identity`)

* **`wraith://identity`** (`!id`, `!identity`): Live in-browser fingerprint readout showing exact UA, Client Hints, Screen, CPU/RAM, GPU renderer, Timezone, WebRTC ICE check, Audio/Canvas entropy, plus the Persona Spin Wheel and Custom Forge.
* **`wraith://audit`** (`!audit`): One-click network leak audit checking whether a SOCKS5/HTTP proxy is active, testing DNS behavior, inspecting Chromium hardening flags, and confirming fail-closed protections (`HasSocksProxy`).

---

See also: [README](README.md) · [Shields, AdBlock & YouTube](SHIELDS_AND_ADBLOCK.md) · [Transparency & Storage](TRANSPARENCY_AND_STORAGE.md) · [Benchmarks & Testing](BENCHMARKS_AND_TESTING.md)
