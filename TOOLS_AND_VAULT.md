# Privacy Toolbox (`wraith://tools`) & AES-256 Vault (`wraith://vault`)

Why leak sensitive pastes, EXIF coordinates, 2FA seeds, passwords, or scratchpad notes to shady online "free utility" websites? Wraith builds every everyday security, crypto, and dev toy right into **`wraith://tools`** (`!tools`) — 100% offline in local RAM.

---

## 1. Six-Tab Offline Toolbox (`ToolsPage.cs`)

### Tab 1 — Personas & Keys (`tt1`)
- **Burner Disguise Generator**: One-click fake name, disposable email handle format, and test metadata for throwaway signups.
- **WebCrypto Password & Passphrase Forge**: Uses `crypto.getRandomValues` to forge random character strings (`10–48 chars`) or Diceware-style readable word passphrases with live entropy bit count!
- **Luhn Test Card Generator**: Valid Luhn-checksum Visa, Mastercard, and Amex test numbers for developer checkouts.
- **Pocket 2FA (TOTP) Authenticator**: Live RFC 6238 SHA-1 6-digit TOTP codes with countdown ring (`SubtleCrypto HMAC`).

### Tab 2 — Photos, Hashes & QR (`tt2`)
- **Lossless EXIF / GPS Scrubber (`ExifScrubber`)**: Strips JPEG `APP1`–`APP15` & `COM` camera/location segments and PNG `eXIf`/`tEXt`/`zTXt`/`iTXt`/`tIME` chunks in C#, saving a `-clean` copy with byte-count report. *(Bonus: toggle auto-EXIF scrubbing on every JPEG download in Settings!)*
- **In-RAM Image Metadata Peeker**: Inspects JPEG markers inside browser RAM before scrubbing.
- **SHA-256 & SHA-512 File Hasher**: Drops any local file to compute both digests locally plus expected-hash match verification.
- **Tintable Clean QR Generator (`QrCode.cs` + `qrTintSel`)**: Strips URL tracking parameters (`utm_*`, `fbclid`, etc.), generates a pure C# SVG QR matrix, lets you tint it (*Classic Noir*, *Mint Matrix*, *Cyber Violet*, *Crimson Neon*, *Cobalt Ink*), and exports clean `.svg`!

### Tab 3 — Links, JWT & Text (`tt3`)
- **Bulk Link De-Tracker & Phish Auditor**: Paste 20 URLs at once — C# cleans tracking params, flags Punycode/typosquat phishing risks, and spots LAN/private IPs!
- **Offline JWT Decoder**: Inspects `header.payload.signature` claims and UTC expiration timestamp without touching any web decoder.
- **Zero-Width Ghost Character Scanner**: Detects and strips invisible tracking watermarks (`U+200B..U+200D`, `FEFF`, `2060`, `00AD`) hidden inside copied text!
- **Base64 / URL / Hex Codec**: Encode/decode UTF-8 strings offline cleanly.

### Tab 4 — Scratchpad & Text Locker (`tt4`)
- **Volatile RAM Notes**: Ephemeral scratchpad held strictly in `MainForm` memory — wiped cleanly on browser close or **Panic Nuke**.
- **PBKDF2 + AES-GCM Text Locker (`WRAITH_GCM1`)**: Encrypt/decrypt arbitrary text blobs with your own passphrase (`100,000` PBKDF2-SHA-256 iterations + `256-bit AES-GCM`).

### Tab 5 — Quick Actions (`tt5`)
- **1-Click Workspace & Privacy Launcher**: Trigger Boss Key, Wraith Inspector, Split View, New Isolated Tab, Idle Lock, Highlighter Pen, Element Zapper, Undo Zap, Trim RAM, Nap Idle Tabs, or Panic Wipe straight from a calm button grid.

### Tab 6 — Color, Dev & Crypto Dice (`tt6`)
- **Color Contrast, WCAG & Gradient Lab**: Test any text/background pair for exact WCAG 2.1 contrast ratio (`AAA Great`, `AA Pass`) and copy generated CSS gradients.
- **Unix Epoch & Live Regex Tester**: Convert Unix timestamps between epoch/UTC/local and test JS regex patterns & flags live.
- **WebCrypto Dice & Coin Roller**: Fair hardware-seeded `D6`, `2x D6`, `D20`, and `Coin Flip`.
- **Password Crack-Time Reality Check**: Offline character-pool & entropy benchmark at `100B` GPU guesses/sec.

---

## 2. Extras Built Into the Browser Shell
- **Clean Viewport Screenshot**: Captures the live active viewport via `ICoreWebView2.CapturePreview`, runs `ExifScrubber.ScrubBytes` in memory (stripping PNG metadata chunks), copies the bitmap to Clipboard, and writes `<title>-<timestamp>-clean.png` into `Pictures\Wraith Screenshots\`.
- **Per-Site RAM Notes**: Keep session-scoped notes tied to each domain (`_siteNotes`), accessible from Shield Popup -> Power Tools, the 3-dot menu, or Toolbox Tab 5 — wiped completely on Exit or Panic Nuke.
- **Zero-JS C# Reader**: Fetches HTTP/HTTPS articles via cookie-less `HttpClient`, strips scripts/styles/embeds in C#, and opens crisp distraction-free text (`Save Reader Page (.html)` exports a clean standalone file).

---

## 3. WRV1 PIN-Encrypted Bookmark Vault (`wraith://vault`)

Wraith refuses to store plain-text browsing bookmarks next to Chrome/Edge profiles.
- **File**: `%LocalAppData%\WraithBrowser\vault.dat`
- **Format (`WRV1`)**:
  - `60,000` iterations of **PBKDF2-HMAC-SHA256** (`Rfc2898DeriveBytes`) with random salt
  - Separate 32-byte **AES-256-CBC** encryption key + 32-byte **HMAC-SHA256** authentication key
  - Encrypt-then-MAC: HMAC verified before decryption
- **Vault Bookmarks Bar**: Even when enabled, **zero** bookmark titles or URLs are shown or decoded while the Vault is locked.
- Locking the Vault, exiting Wraith, or running Panic Nuke scrubs decoded entries from memory immediately.
