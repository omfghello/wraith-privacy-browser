# Offline Privacy Toolbox & Obsidian Cascade Vault (`v3.0.0`)

> **Plain-English Summary:** Wraith packs **20+ offline security, OSINT-hygiene, encryption, and developer tools** right inside your browser (`wraith://tools`), paired with an **encrypted, hidden-slot password/bookmark/2FA bunker (`wraith://vault`)**. Every calculation—passwords, 2FA codes, EXIF stripping, Shamir splits, and file locking—runs strictly on your machine with zero cloud accounts and zero internet pings.
>
> **Our Commitment to Users:** Your private bookmarks, TOTP 2FA secrets, encrypted drops, and notes stay strictly yours—protected by memory-hard encryption on your local disk (`%LOCALAPPDATA%\WraithBrowser\wraith.vault`) with no company server able to peek inside or reset your PIN.

---

## 1. Obsidian Cascade Cryptography (`ObsidianCrypto.cs`, `v3.0.0`)

Wraith replaces older `WRV1` single-cipher vaults (while transparently auto-upgrading any legacy `WRV1` file cleanly on unlock!) with the **Obsidian Cascade (`WRV2`)** engine (`ObsidianCrypto.cs`, `1,608` lines):

| Layer / File Format | Technical Specification | Purpose |
| :--- | :--- | :--- |
| **Obsidian-KDF** | `100,000`-round `PBKDF2-HMAC-SHA512` + `8 MB` 3-pass ARX memory-hard mixing arena + `HMAC-SHA512` fold | Resists GPU/ASIC password cracking |
| **4-Layer Cipher Cascade** | 1. Keyed Fisher-Yates Feistel-SBox permutation<br>2. `AES-256-CTR`<br>3. RFC 8439 `ChaCha20`<br>4. `SHA-512` Post-Quantum-ready OTP stream | Defense-in-depth across four independent primitives |
| **Dual Encrypt-then-MAC** | RFC 8439 **`Poly1305`** + **`HMAC-SHA512`** | Detects even a single bit flip (`#053` tested in `VerifyWraith`) before attempting decryption |
| **`WRV2` Dual-Slot Vault (`wraith.vault`)** | Fixed **`32,776`-byte** (`8`-byte header + two `16,384`-byte fixed compartments) flat encrypted envelope | **Plausible Deniability Hidden Ghost Slot (Slot 1):** Unlock Slot 0 with your normal decoy PIN, or unlock invisible Slot 1 with a separate Ghost PIN. File size never grows or betrays that a second vault exists! |
| **2FA Keyfile & PC Hardware Lock** | Optional SHA-512 local Keyfile digest + Windows Hardware ID binding (`Environment.MachineName` / user binding) | Requires passphrase + physical keyfile + same Windows profile if locked down |
| **`WRT2` Text Drops** | ASCII-armored core cascade envelopes (`WRT2-DROP` domain separation) | Send tamper-proof encrypted messages over chat, email, or paste sites |
| **`WRF2` Streaming File Locker** | Chunked `64 KB` authenticated streaming (`WRF2-C-<idx>` / `WRF2-EOF-<idx>`) using `~130 KB` RAM | Encrypts gigabyte files or offline Wraith `.wrf2` update packs cleanly without loading files into RAM, paired with **3-pass random/zero cryptographic file shredding** |
| **`WRC2` Config Shield** | Mode `1` (Obsidian-KDF passphrase) or Mode `2` (Windows Hardware lock) over `wraith.cfg` | Protects local saved preferences on disk cleanly |
| **`WSH1` Shamir M-of-N Splitting** | GF(256) polynomial `(0x11B)` secret splitting (`WSH1:k:n:x:payload`, e.g., 3-of-5 recovery shares) | Back up your Master PIN or recovery phrase across trusted offline locations; any `k` shares reconstruct the secret, while fewer reveal zero bits |

---

## 2. Encrypted Bunker (`wraith://vault` / `!vault`)

Inside the `32,776`-byte `WRV2` vault (`VaultStore.cs` + `VaultPage.cs`), both Outer Slot 0 and Hidden Ghost Slot 1 independently hold:

* **Private Encrypted Bookmarks** (title, URL, UTC timestamp)
* **Encrypted Secure Notes** (long-form notes completely invisible when locked)
* **Offline 2FA Authenticator (TOTP)** (RFC 6238 6/8-digit rotating verification codes computed locally with live countdowns—no phone cloud backup needed)
* **Frozen Workspaces** (named multi-tab URL collections saved offline without cluttering disk history)

---

## 3. Complete `7`-Tab Offline Toolbox (`wraith://tools` / `!tools`)

| Tab | Tools Included (`ToolsPage.cs`) | Plain-English Use Case |
| :--- | :--- | :--- |
| **1. Personas & Keys** | • **Burner Signup Generator**<br>• **Crisp Password Forge**<br>• **Test Card Numbers (Luhn)**<br>• **Pocket 2FA Codes (TOTP)** | Generate realistic burner names/usernames, cryptographic WebCrypto passwords, valid Luhn sandbox test cards, and instant offline TOTP codes |
| **2. Photos & QR** | • **Photo Metadata Stripper (`ExifScrubber.cs`)**<br>• **Instant File Checksum (SHA-256 / 512)**<br>• **Tracker-Free QR Code Maker (`QrCode.cs`)** | Drag-and-drop JPEG/PNG photos to wipe camera serials, EXIF timestamps, and GPS latitude/longitude bytes locally; hash downloads offline; create clean QR codes without third-party APIs |
| **3. Links & Text** | • **Bulk Link De-Tracker**<br>• **Offline JWT X-Ray**<br>• **Ghost Character Sniffer**<br>• **Quick Encoder / Decoder** | Strip `utm_*`/`fbclid`/`si` junk from lists of URLs, inspect JWT tokens offline without pasting secrets online, spot zero-width watermarks, Base64/URL/Hex decode |
| **4. Scratchpad** | • **Ephemeral Scratchpad (RAM-Only)**<br>• **Secret Text Sealer (`AES-256-GCM`)** | Jot temporary notes held strictly in RAM (vanishes on exit/Panic Nuke) or wrap sensitive snippets in WebCrypto `AES-256-GCM` envelopes |
| **5. Quick Actions** | • **Workspace & Window Controls**<br>• **One-Click Browser Boosters** | Fast RAM trims, active container switches, shield toggles, clean download launches, and instant session sanitization |
| **6. Color, Dev & Dice** | • **Color Contrast, WCAG & Gradient Lab**<br>• **Unix Epoch, Cron & Live Regex Tester**<br>• **WebCrypto Dice & Coin Roller**<br>• **Password Crack-Time Reality Check** | Offline developer utilities plus honest local crack-time math |
| **7. Obsidian Bunker** | • **Obsidian Text Drop (`WRT2` Cascade)**<br>• **Streaming File Locker & 3-Pass Shred (`.wrf2`)**<br>• **Shamir M-of-N Secret Splitter (`WSH1`)**<br>• **Obsidian Cipher Telemetry & Architecture** | Direct desktop workbench for Wraith's 4-layer cipher cascade, encrypted file streams, and Shamir threshold backups |

---

## 4. Built-In Zero-JS C# Reader Mode & Clean Downloads

### Distraction- & Script-Free Reader (`TextReaderEngine.cs`)
Activate Reader (`Ctrl+Shift+R` / `F9` / `!read <url>`):
1. Fetches the target URL in C# with a hard **`10 MB` streaming cap (`MaxReaderBytes`)**, validated proxy routing (`TryValidateProxyServer`), and SSRF blocking against localhost/LAN/CGNAT/IPv4-mapped IPv6 addresses.
2. Parses readable headings, paragraphs, links, and sanitized images natively in C#.
3. Renders HTML stamped with a strict **Content Security Policy** (`default-src 'none'; style-src 'unsafe-inline'; base-uri 'none'; form-action 'none';`) **and** forces `put_IsScriptEnabled(0)` on the WebView2 instance—making malicious scripts inside articles impossible.

### Tracker-Free Clean Downloads (`MainForm.cs`)
Launch **Clean Download URL** (`MAINFORM` / 3-dot menu):
* Downloads directly in memory-bounded chunks up to **`64 MB` (`MaxDlBytes`)**, validates up to `5` HTTP redirects against SSRF/LAN/private IP ranges, **strips cookies, Referer headers, and tracking parameters** before requesting the file, automatically runs `ExifScrubber` on downloaded photos, and writes standard Windows **Mark-of-the-Web (`:Zone.Identifier` with `ZoneId=3`)** NTFS Alternate Data Streams so Windows Defender/SmartScreen treats clean downloads safely just like any major browser.

---

See also: [README](README.md) · [Architecture & Internals](ARCHITECTURE.md) · [Security Policy & Audit](SECURITY.md) · [How We Update](HOW_WE_UPDATE.md)
