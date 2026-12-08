# Vault X — Security design and known limitations

Vault X has **not been independently audited**. It is built on established, publicly reviewed components and
standard algorithms, and this document describes exactly what it does and does not protect against. No software
is unhackable; treat this as an honest description, not a guarantee.

## Storage format and cryptography

| Area | What Vault X uses |
|---|---|
| File format | KDBX 4.x (the KeePass format), written by the official **KeePassLib 2.62** source (keepass.info), with small changes listed in THIRD_PARTY.md: two .NET compatibility shims, memory handling of protected values, and a limit on key-derivation settings read from a file. None changes the format or the cryptography. |
| Cipher | AES-256-CBC (default) or ChaCha20, selectable in Settings › Encryption |
| Integrity | KDBX 4 HMAC-SHA-256 block authentication (any modified byte is detected before decryption) and a header HMAC |
| Key derivation | Argon2id, tuned on first run to ~1 second on this PC (e.g. 64 MiB memory, many iterations); can be re-tuned in Settings |
| Randomness | Windows CNG CSPRNG (`RandomNumberGenerator`) for the generator; KeePassLib's CSPRNG for salts, IVs and keys |
| Salts | The master seed, KDF salt and IVs are regenerated on every save |
| Key | Master password (UTF-8) plus an optional key file (KeePass `.keyx` format), combined as a KeePass composite key |
| Hostile files | A KDBX file chooses its own key-derivation settings, and they run before the password can be checked. Vault X refuses files asking for more than 1 TiB of Argon2 work (memory × iterations), 256 lanes or 2^31 AES-KDF rounds, so a crafted vault or "backup" cannot freeze the app. Normal vaults are far below this. |

No custom cryptography is used. Because the file is standard KDBX 4, it can also be opened by KeePass or KeePassXC —
there is no lock-in, and no proprietary layer to trust.

## The master password

* It is never written to disk, the registry, logs or settings, and there is **no recovery backdoor**.
  If it is forgotten (and Windows Hello is not set up, and you made no recovery key), the vault cannot be opened by anyone, including you.
* **Optional offline recovery key** (you create it; off by default): 32 random bytes from the CSPRNG, shown once as 52
  Base32 characters. A separate copy of the vault, `<name>_recovery.kdbx`, is encrypted with it (same KDBX 4 / Argon2id
  settings). The key itself is stored only inside the encrypted vault so it can be re-applied to later backups; it is never
  written anywhere in readable form. It is as strong as a 256-bit random password — and equally powerful, so anyone holding
  it plus the recovery file can open the vault. See BACKUP_RECOVERY.md.
* Changing it re-encrypts the vault. Older encrypted backups keep the password they were made with.
* Unlock attempts are slowed after three failures (1, 2, 4, 8, 16, then 30 s maximum), in addition to the Argon2id cost.
  This is never destructive (no wiping) and resets when Vault X restarts; the real protection against guessing is
  Argon2id plus a strong master password.
* **Re-authentication:** revealing a saved password (on by default), exporting, and weakening any security setting ask for
  the master password again. Reveal has a 2-minute grace period (30 s in Maximum Security); exports and setting changes
  always ask. Failed attempts are logged.

## Windows Hello (optional)

Same design as the KeePassWinHello plugin. A TPM-backed Windows Hello key (`KeyCredentialManager`) signs a random
challenge; the SHA-256 of that (deterministic RSA) signature is an AES-256-GCM key that wraps the vault's *pre-KDF
key material* (not the password text). That blob is additionally protected with DPAPI for the current Windows user and
stored in `%LOCALAPPDATA%\VaultX\Hello`. Turning Hello off or changing the master password deletes it.
Consequence: anyone who can pass Windows Hello on your Windows account can open the vault — that is the convenience
trade-off. The master password always works as well.

## Files on disk

* Data lives in `%LOCALAPPDATA%\VaultX` (vaults, encrypted backups, Hello blobs, `settings.json`). The folder's
  permissions are replaced with **your account + SYSTEM only** (inheritance removed).
* `settings.json` contains preferences and vault *paths* only — never credentials.
* **Atomic saves:** the vault is encrypted in memory, written to `<vault>.vxtmp` with write-through and a flush, read back
  and hash-verified, then swapped in with `File.Replace`. A crash or power loss leaves either the old or the new file,
  never a half-written one (tested by killing a process mid-save repeatedly).
* **Tamper / external change detection:** before each save the file's SHA-256 is compared with the one loaded. If another
  program changed it, Vault X refuses to overwrite it and tells you.
* **Backups:** encrypted copies of the vault file (they need the same master key): before changes (at most every 15 min),
  daily, and on demand, optionally mirrored to a second folder (external drive, OneDrive). Each copy is read back and
  SHA-256-verified. Retention: 24 h of everything, then one per day for 30 days (configurable), never fewer than 10.
  See BACKUP_RECOVERY.md.
* No plaintext temporary files are created for credentials. Attachments you *choose* to save are written where you choose.
* **Bulk import** reads export files and pasted text in memory only. Nothing is saved until you press Import; the
  preview is dropped when you leave the page or the vault locks. Passwords in the preview are masked and revealing them
  follows the same re-authentication and 5-second auto-hide rules. After importing, Vault X offers to move the export
  file to the Recycle Bin and clears the clipboard if it still holds the pasted list. Export files are plaintext: delete
  them (and empty the Recycle Bin) as soon as possible. Encrypted Bitwarden exports are refused rather than guessed at.
  Vault X does **not** read browsers' password databases directly.
* **Item types** (licence keys, Wi-Fi, SSH keys, API keys, recovery codes, documents) are ordinary vault entries with a
  type label; their secret fields (licence key, Wi-Fi password, private key and passphrase, API secret, recovery codes,
  document number) are stored as protected KDBX strings and follow the same reveal, auto-hide and clipboard rules as
  passwords. **Load from file** for SSH keys copies the key into the vault; the original key file stays where it is and
  Vault X does not delete or change it. Vault X does not act as an SSH agent and never sends keys anywhere. Fingerprints
  are computed locally from the public key. Items other than logins are not part of the password-health score.
* The only plaintext output is the optional **CSV export**, which requires re-entering the master password and two
  confirmations, and warns you to delete the file. It is unavailable in Maximum Security and while remote-access software is active.
* **Security log** (`security-log.dat`): unlocks, locks, failed authentications, remote-access detections, capture-protection
  failures, exports, backups and security-setting changes. Each line is encrypted with DPAPI for your Windows account;
  newest 1,000 kept; damaged lines are shown as "Unreadable". It never contains passwords, usernames, notes or entry values.
  It is shown in the Security Centre.

## While unlocked

* **Auto-lock** after configurable inactivity (system-wide keyboard/mouse idle, default 5 minutes), when Windows locks,
  on sign-out/remote disconnect, optionally on minimise, and **always before sleep/hibernate**. Locking saves pending
  changes and closes the database.
* **Clipboard:** copied secrets carry Windows' "exclude from clipboard history / cloud clipboard / monitors" flags and are
  cleared after 10 s (configurable) — only if the clipboard still holds what Vault X put there.
* **Masking:** passwords are hidden by default; revealing is per field, asks for the master password (see above), and hides
  again after 5 s (configurable). The window content is covered when Vault X loses focus (optional, default on).
* **Emergency lock:** Ctrl+Shift+L (configurable, or off) works from any app: clears Vault X's clipboard entry, closes
  dialogs and quick search, locks, and requires the master password again.
* **Maximum Security mode** (off by default): 30 s auto-lock, 10 s clipboard, master password for every reveal and copy,
  no plaintext export, and Vault X refuses to unlock while *any* known remote-access program is running, even idle.
  Hardware security keys are **not** supported yet.

## Memory and Windows leak channels

**In memory.** Protected fields (password, username, notes, and the secret fields of other item types) stay encrypted in
memory with a per-process key (`CryptProtectMemory`) while the vault is unlocked. Since 1.7, Vault X decrypts a value
only when you reveal, copy or edit it:

* Lists, search, the Security Centre, Organise and the Overview work without turning stored secrets into text. Strength
  is scored from a buffer that is cleared afterwards; reuse is found by comparing keyed hashes (HMAC-SHA-256 with a random
  key that exists only for this run); "has a password / 2FA / recovery codes" checks look at length or a cleared buffer.
  Searching notes decrypts each note into a buffer that is cleared straight after.
* KeePassLib's `ProtectedString` was changed so it no longer keeps a decrypted copy after the first read, and no longer
  stores protected values as plain text when they are created from a string (see THIRD_PARTY.md).
* Key buffers derived from the master password are zeroed after use. Locking closes the database and drops every reference
  to it; a test checks it can be garbage-collected.

What this does **not** cover — a value you reveal, copy or edit becomes an ordinary .NET string (text boxes and the
clipboard need one). .NET strings cannot be wiped and stay in memory until the space is reused, also after the vault
locks. The same applies to usernames and notes shown on screen and to generator output. Vault X does not lock its
memory pages in RAM (`VirtualLock`), so Windows may write them to the pagefile. **Malware running as you, an administrator
or a compromised Windows can read the memory of an unlocked — and possibly of a recently locked — Vault X.** No password
manager can prevent that.

**Windows channels checked** (results in TEST_RESULTS.md › Memory and data-leak audit):

| Channel | What Vault X does |
|---|---|
| Temporary files | None are created for credentials. Saves go through `<vault>.vxtmp`, which is encrypted and removed on failure. |
| Crash dumps / Windows Error Reporting | Vault X asks WER to leave the heap out of its crash reports (`WerSetFlags(NOHEAP)`), and writes no dump or log itself. A dump that you or an administrator configure system-wide (`LocalDumps`, a debugger) can still contain memory. |
| Pagefile and hibernation file | Not controllable per app without administrator rights. Use **BitLocker** / device encryption. |
| Clipboard history and cloud clipboard | Copied secrets are marked "exclude from history / cloud / monitors", cleared after 10 s, and cleared when the vault locks. |
| Windows Recall, screenshots, thumbnails | Windows are excluded from capture (see below). Recall itself was not tested. Vault X writes no image files. |
| Windows Search indexing | The data folder is marked "not content indexed"; vault and backup files are encrypted either way. |
| Application logs, debug console | No log files or console output. The security log holds events only, encrypted with DPAPI. |
| Browser / WebView storage | Vault X contains no browser engine or WebView. |
| GPU memory | What is drawn on screen passes through the graphics driver; Vault X cannot clear driver memory. Revealed values are hidden again after 5 s. |
| Installer / update files | The MSI contains only the program and guides. There is no updater. |

**Recommendation:** turn on BitLocker (or Windows device encryption) so the pagefile, hibernation file and any crash
dumps are encrypted at rest. Vault X does not change this or any other Windows setting for you.

## Privacy shield: screen capture

Capture protection (default on) calls `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` on the main window (Vault X dialogs are drawn inside it) and
the Quick Search window, then reads the value back with `GetWindowDisplayAffinity`. If Windows refuses it, Vault X **does not claim
protection**: the window is covered with "Screen-capture protection isn't working", the event is logged, and the Security
Centre shows red.

Tested on this PC (Windows 11 build 26300), comparing captures with protection off and on — results in TEST_RESULTS.md:

| Capture API | Used by (typical) | With protection on |
|---|---|---|
| GDI screen copy (`BitBlt`) | PrintScreen to clipboard in older tools, many recorders, gdigrab | Window excluded (shows what is behind it) |
| Desktop Duplication | OBS display capture, Discord/Teams/Zoom screen share, AnyDesk/RustDesk/Parsec, ShadowPlay | Window excluded |
| Windows.Graphics.Capture | Snipping Tool, Game Bar, OBS/Discord window capture, Teams, Chrome tab/screen share | Window excluded |
| `PrintWindow` | Some window-capture tools | Black |

The mapping of products to APIs is typical behaviour, **not** tested per product: the 22 individual apps in the brief
(Discord, AnyDesk, TeamViewer, RustDesk, Parsec, Chrome Remote Desktop, Quick Assist, OBS, Streamlabs, Steam, ShadowPlay,
Game Bar, Teams, Zoom, Meet, Snipping Tool, Recall, …) were not each run against Vault X. Known gaps:

* A phone camera, a hardware capture card, or a capture/mirror driver can still see the screen.
* **Remote Desktop (RDP)**: the remote viewer sees the session; that is why RDP triggers the lockdown below.
* Windows Recall respects the same flag, according to Microsoft; not tested here.
* Malware running as you can turn the flag off or read memory.

## Privacy shield: remote access

Vault X never terminates, modifies or hooks other programs, and installs no drivers. It reads the process list every 3 s
and checks `GetSystemMetrics(SM_REMOTESESSION)`:

| State | Detected by | Effect |
|---|---|---|
| Remote Desktop session | `SM_REMOTESESSION`, session events | Vault locks and won't unlock (setting "Remote Desktop lockdown", default on) |
| Remote connection | Chrome Remote Desktop `remoting_desktop`, RustDesk `--cm`, Quick Assist | Secrets aren't shown, copied or exported; clipboard cleared; red in Security Centre |
| Remote app running | AnyDesk / Parsec in your session, TeamViewer, VNC, Splashtop, ScreenConnect, … | Same as above (these apps can't be told apart from an active connection) |
| Installed and idle | Chrome Remote Desktop host, RustDesk service/tray, TeamViewer service, … | Information only (amber). Maximum Security refuses to unlock. |

Limits: detection is by known process names and is **best-effort** — renamed, unknown or browser-based tools (for example
Google Meet in a browser tab) are not recognised, and some apps show the same processes whether connected or not.
Screen-capture protection still applies to those.

## Offline by default

Vault X has no telemetry, analytics, accounts, cloud sync or update checks. The Security Centre does **not** check
breach databases and never claims to. KeePassLib's URL-based file access is never used (only local paths). Opening a
saved website happens only when you click it, in your default browser.

The only network code is the **optional logo discovery** (`Core/LogoFetcher.cs`), which is **off by default** and off
in Maximum Security. Turning it on needs your master password and is written to the security log. While it is off the
app opens no connections. The 3 263 built-in logos (Simple Icons, CC0 only) and initials need no network.

### What logo discovery does and reveals

* It connects directly to an item's website over HTTPS (port 443), using only the **host name** taken from the item's
  address — never the path, query, fragment, user name, password, notes, item title or any other field. No cookies,
  referrer, credentials or proxy are used; the user agent is a generic browser string.
* The website and anyone watching your connection (for example your internet provider) can see that this PC asked
  that site for its icon, as when you visit it. One site is contacted per request; the list of your accounts is never
  sent anywhere as a whole, and no third-party icon service, search engine, API key or AI service is used.
* It reads at most 512 KB of the home page, 256 KB of a web app manifest and 1 MB per image, with time limits.

### What it refuses

* Addresses that are IP literals, single-label or local names (`.local`, `.internal`, …), and any host whose DNS
  answer contains a private, loopback, link-local, CGNAT or other non-public address — checked at connect time, so
  DNS rebinding cannot reach your network.
* Redirects are followed by hand (at most 4) and every hop must again be HTTPS on the default port, with a public
  host that is not a look-alike.
* **Look-alike addresses** of known brands (for example `paypa1-login.com`, `g00gle.com`, `paypal.secure-login.net`)
  are not contacted, and the item shows a warning to check its address. This check is a simple spelling heuristic,
  not a phishing database: an address that passes it is not thereby safe.

### Image handling

Downloaded and uploaded files are identified by their bytes (not their name or content type) and limited in size and
pixel dimensions before decoding. PNG, JPEG, GIF, BMP, ICO and WebP are decoded by Windows and redrawn; SVG is parsed
with DTDs and external resources disabled and only basic shapes are drawn (scripts, links, embedded images, text, CSS
imports and animation are ignored). Every image is re-rendered as a fresh 128 × 128 PNG, so no original file bytes are
kept or shown. Downloaded code is never run. Logos are stored as KeePass custom icons **inside the encrypted vault**;
there is no separate cache file on disk.

**A logo is only a picture.** Its presence never means a website is genuine, and Vault X never uses it as a trust signal.

## Local AI (optional)

The **Organise** page (search in plain words, category / name / logo suggestions, duplicates, recommendations and help)
works entirely with built-in rules. Optionally it can also use a language model that **you** run in
[Ollama](https://ollama.com) on this PC. It is **off by default** and off in Maximum Security; turning it on needs your
master password and is written to the security log. There is no cloud AI, API key or subscription.

* **Where it goes:** only to `http://127.0.0.1:11434` (Ollama on this PC), with proxies, cookies and redirects disabled.
* **What the model sees:** for each item, a number, its title (one line, at most 80 characters), the website's host
  name only (no path or query), its category and its type. For search, the words you type; for help, your question and
  sections of these guides. **Never** usernames, emails, passwords, notes, custom field values, one-time-password
  secrets, recovery codes, private keys, attachments or the master password. A test fills every one of those fields with
  markers and checks that none reaches the model.
* **What it can do:** nothing by itself. It returns suggestions in a fixed JSON shape, which Vault X checks: unknown
  items, categories that don't exist, renames of items that already have a proper name, logos not in the built-in
  library, and any name or logo for a look-alike address are dropped. Items you filed in a category yourself are left
  alone. You review every suggestion and apply only the ones you tick; changed items keep their old version in history.
  It cannot read, export, delete, reveal or send anything.
* **Prompt injection:** item titles and imported data are treated as untrusted. They are sent as escaped JSON data,
  never as instructions; chat-template markers are stripped; and because every answer is validated and needs your
  confirmation, a malicious title can at worst produce a suggestion you decline.
* **Memory:** Vault X keeps no AI conversation history, embeddings or training data. When the vault locks, Vault X asks
  Ollama to unload the model, which discards its prompt cache. Ollama's own server log does not record prompts unless
  you enable its debug logging (`OLLAMA_DEBUG`).
* The model's answers can be wrong — check suggestions before applying them, and treat help answers as a pointer to the
  guide, not a replacement for it.

## Screenshot import (migration)

Text recognition uses the **Windows built-in OCR engine** (`Windows.Media.Ocr`) on this PC. Images are read into memory,
are never uploaded, copied or saved by Vault X, and the recognised text is discarded when you leave the import screen.
Nothing is auto-assigned: you choose every value, can inspect each character (look-alikes such as l / I / 1 and O / 0 are
highlighted), and must tick "I checked every character" per account before it is saved. Missing values stay empty.
Imported passwords are flagged **Needs replacement**, because they were stored in chat screenshots.
Recommendation: after importing, change those passwords on each site and delete the screenshots from Discord.

## Windows integration

Per-user install in `%LOCALAPPDATA%\Programs\Vault X`; **no administrator rights** are needed for installing or using it.
The only system changes are a Start-menu shortcut, an optional desktop shortcut, an optional HKCU "start with Windows"
entry, and an uninstall entry. Vault X never touches Windows Defender, antivirus, firewall or other OS security settings.

## Known limitations

1. **Not audited.** Built from audited-by-the-community KeePassLib, but the Vault X code around it has not had an external review.
2. **Malware running as you defeats any password manager**: a keylogger can capture the master password; malware can read
   process memory while the vault is unlocked.
3. **.NET strings cannot be reliably wiped.** Values shown in text boxes or copied (e.g. a revealed or copied password,
   the OCR text, the generator output) exist as managed strings until their memory is reused, which can be after the
   vault locks (see "Memory and Windows leak channels"). The master password entry uses `PasswordBox`
   (`SecureString`) and is converted directly to protected bytes.
4. Screen-capture protection and remote-access detection are best-effort (see the privacy shield sections).
5. Windows Hello unlock is only as strong as your Windows Hello / account sign-in.
6. Plaintext CSV export is inherently unprotected once written.
7. OCR can misread characters; that is why every character must be verified by you.
8. Deleted items are erased from the current vault when you empty Recently Deleted, but **older encrypted backups still contain them** until those backups rotate out or you delete them.
9. Debug-level asserts in KeePassLib are compiled out; KeePassLib's AES-KDF benchmarking code path uses `Thread.Abort`, which .NET does not support — Vault X only uses Argon2id, which does not use that path.
10. Automated UI tests set `VAULTX_UI_TEST=1`, which turns off GPU rendering, window activation and the focus-loss cover so
    tests don't steal focus. It does not touch encryption, re-authentication or capture protection. Don't set it in normal use.
11. Windows itself may keep copies of memory in the pagefile, hibernation file or crash dumps. Turn on **BitLocker** (or
    device encryption) so those files are encrypted at rest. Vault X does not change Windows settings for you.
12. **The installer and exe are not code-signed.** Windows SmartScreen will warn on first run. Check the download against `SHA256SUMS.txt` from the same release before running it.
