# Anti-Fingerprinting & Persona Spoofing (`AntiFingerprint.cs`)

Blocking third-party cookies isn't enough when trackers identify you through invisible Canvas hashing, WebGL driver strings, installed fonts, screen geometry, battery percentage, and audio clock jitter.

**Wraith fights back at the JS/DOM API boundary cleanly**, without breaking normal sites!

---

## Spoofing Tiers (`SpoofLevel`)

Choose your exact comfort level inside **Shield Popup**, **Settings (`wraith://settings`)**, or **Setup Guide (`wraith://welcome`)**:

| Level | Behavior |
|---|---|
| **`Off`** | Disables API spoofing (network/adblock shields still run!) |
| **`Standard`** | Masks core hardware giveaways, GPC (`navigator.globalPrivacyControl = true`), WebRTC leak block, `window.name` clearing, basic Canvas/Audio stabilization |
| **`Aggressive`** *(Default)* | Enables full session-seeded Canvas noise, WebGL vendor/renderer spoofing, AudioContext/offline perturbation, ClientRects micro-jitter, timer coarsening, Battery/Sensors/XR/Keyboard masking & NetworkInformation coherence |
| **`Nuclear`** | Locks down aggressive APIs, Strict OS Font Masking, high-noise surfaces, and tight hardware normalization |

Plus toggleable **Chaos Noise Mode (`PoisonAllData` / `ChaosPerCallRandom`)**: swaps static consistent session seeds for randomized hardware/noise values!

---

## Key Defenses Under the Hood

### 1. Canvas Poisoning via Offscreen Clone
Trackers render hidden shapes/emoji to a `<canvas>` and call `toDataURL()` / `getImageData()` to fingerprint your GPU antialiasing.
- Wraith intercepts readbacks (`toDataURL`, `getImageData`, `toBlob`) using a **non-destructive offscreen canvas clone**!
- Your screen visuals stay crisp and uncorrupted while trackers read subtly session-salted pixel hashes (`0x...` verifiable live inside `wraith://identity` and `wraith://welcome`).

### 2. WebGL, Audio, ClientRects & Timers
- **`SpoofWebGlReadback`**: Masks `UNMASKED_VENDOR_WEBGL` / `UNMASKED_RENDERER_WEBGL` cleanly to coherent strings matching your selected Device Persona and salts `readPixels`.
- **`SpoofAudioAndOffline`**: Perturbs `AudioBuffer.getChannelData` and `OfflineAudioContext` timing signatures.
- **`SpoofClientRects`**: Adds deterministic sub-pixel jitter to `getBoundingClientRect()` / `getClientRects()` to defeat DOM glyph measurement fingerprinting.
- **`CoarsenTimers`**: Rounds `performance.now()` timing precision to frustrate micro-timing side channels.

### 3. Strict OS Font Masking (`StrictFontPrivacy`)
Font enumeration attacks measure hundreds of fonts (`Segoe Fluent Icons`, Adobe suites, dev tools) to fingerprint your Windows install. With **Strict Font Privacy**, Wraith restricts observable fonts cleanly to safe cross-platform system families so obscure local fonts stay invisible!

### 4. Device Personas & The Decoy Spin Wheel (`wraith://identity`)
Switching UA alone gets spotted instantly when `navigator.platform`, `maxTouchPoints`, `hardwareConcurrency`, and GPU disagree. Wraith bundles **5 coherent Personas**:
- `SessionRandom` *(picks a fresh consistent mask every launch!)*
- `WindowsChrome`
- `MacSafari` (`MacIntel`, Safari coherence)
- `LinuxFirefox`
- `iPhoneMobile` (`maxTouchPoints = 5`, mobile hardware envelope)

**Fun bonus**: Open **`wraith://identity` -> Spin Disguise Wheel!** to spin a colorful prize roulette that picks a random decoy persona with a cheeky roast and runs all live probe checks automatically!

### 5. WebRTC, LAN/Localhost & Hardware Guards
- **`BlockWebRtc`**: Stops RTCPeerConnection local/VPN ICE candidate IP leaks while keeping safe playback/challenge pages coherent.
- **`BlockLanScanning`**: Prevents random external websites from fetching `http://127.0.0.1`, `localhost`, or private LAN subnets (`192.168.*`, `10.*`) to port-scan services on your PC.
- **`BlockSensorsAndXr`**: Blocks `Accelerometer`, `Gyroscope`, `navigator.xr`, `navigator.bluetooth`, `navigator.usb`, `navigator.keyboard`, and Battery probing.
- **Stealth Native Signature**: Patches `Function.prototype.toString` so spoofed APIs report standard `[native code]` signatures rather than shouting *"I'm hooked!"*.
