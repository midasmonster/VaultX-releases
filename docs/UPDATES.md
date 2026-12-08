# How Vault X updates itself

Users install Vault X once with `VaultX-Setup.exe`. Every later version arrives through the app (Settings › Updates),
from this repository's GitHub Releases. Because Vault X guards passwords, the update path is treated as security
infrastructure: an attacker who could push an update could read every vault it opens.

## What the app does

1. **Check.** At start-up (after 20 s) and every 6 hours, if *Check automatically* is on, and whenever you press
   *Check for updates*. Stable: `https://github.com/midasmonster/VaultX-releases/releases/latest/download/vaultx-update.json`
   and its `.sig`. Beta: the GitHub API lists releases, and the highest version tag (pre-releases included) is used.
   Requests are anonymous GETs over HTTPS with the user agent `VaultX-Updater/<version>`. Nothing from the vault,
   settings or the PC is sent. GitHub sees the PC's IP address, as with any download.
2. **Verify the manifest** (`Core/Updater.cs › Verify`) and refuse the update unless all of these hold:
   - the ECDSA P-256 / SHA-256 signature over the exact manifest bytes matches a public key **built into the exe**
     (`src/VaultX/Assets/update-keys.txt`, embedded at build time);
   - `product` is `VaultX`, and the channel matches the version (`-beta.N` versions only on beta, and only for users
     who chose beta);
   - the installer URL is `https://github.com/midasmonster/VaultX-releases/releases/download/v<that version>/…` on port 443;
   - size is 1 byte–400 MB, the SHA-256 is 64 hex digits and the file name is a plain `.exe` name.
3. **No downgrades, replays or freezes.** Only versions newer than the running one (SemVer 2.0 order) are offered. The
   highest verified version seen is stored in `settings.json`; a manifest older than that is refused, so a replayed
   (genuinely signed, but old) manifest can't hold a PC back.
4. **Download** to `%LOCALAPPDATA%\VaultX\Updates\…exe.part` (folder restricted to the user), hashing while writing.
   It stops if the file grows past the signed size. Only a file whose size and SHA-256 match the signed manifest is
   renamed to its final name; anything else, including a dropped connection, is deleted.
5. **Install** only after you confirm. Vault X locks the vault, re-hashes the installer while holding it open against
   writes (so it can't be swapped between the check and the start), starts it with `/passive /norestart LaunchApp=1`
   and exits. Windows Installer replaces the program files transactionally: if anything fails it rolls back and the
   old version stays. Setup reopens Vault X when it finishes.
6. **Clean up.** At start-up, installers for the running version or older, and partial downloads, are deleted.

HTTPS and SHA-256 alone are not trusted to prove an update is genuine: the signature is what does. HTTPS stops casual
tampering and the checksum pins the bytes the signature vouches for.

### What updates never touch

Vaults, backups, the Windows Hello key and `settings.json` in `%LOCALAPPDATA%\VaultX` are outside the install folder.
Install, upgrade and uninstall never read, move or delete them. The updater never opens the vault, never runs while
it is unlocked during install (it locks first), and has no access to the master password or keys.

### Offline

Every feature works without a network. A failed check only changes the status line in Settings › Updates and tries
again later. Turning *Check automatically* off stops all update traffic; the Security Centre's "Network privacy" row
says whether checks are on.

### Rolling back

The app never installs an older version, and Setup refuses to downgrade over a newer one. To go back on purpose, for
example if a release breaks something on your PC:

1. Uninstall Vault X (your vaults stay in `%LOCALAPPDATA%\VaultX`).
2. Download the older `VaultX-Setup.exe` from the Releases page, check it against that release's `SHA256SUMS.txt`, and
   install it.
3. Turn off *Check automatically* until a fixed version is out, or it will offer the newer version again.

Vault files are standard KDBX 4, which every Vault X version reads. A version older than 1.9 has no updater.

## The signing key

- One ECDSA P-256 key pair. The **private key** lives only (a) offline with the owner and (b) as the repository
  secret `VAULTX_UPDATE_SIGNING_KEY` of the private source repository, used only by the release workflow on a version
  tag. It is never committed, logged or sent anywhere else. Releases are uploaded as drafts, so nothing signed reaches
  users until the owner publishes it.
- The **public key** is committed in `src/VaultX/Assets/update-keys.txt` and compiled into the exe.
- `tools/ReleaseSigner` creates keys (`keygen`, which refuses to write inside a Git repository), builds manifests,
  signs (`sign`, key from the environment variable) and verifies (`verify`) against the same key file the app embeds.

### First-time setup

```powershell
dotnet run --project tools/ReleaseSigner -- keygen D:\offline\vaultx-update-signing.key
```

1. Add the printed public-key line to `src/VaultX/Assets/update-keys.txt` and commit it.
2. Add the file's contents as the repository secret `VAULTX_UPDATE_SIGNING_KEY` (`docs/RELEASING.md › One-time setup`).
3. Keep the key file offline (encrypted USB or a password manager entry) and delete other copies.

### Rotating the key (planned)

1. `keygen` a new key. Add its public line **below** the old one in `update-keys.txt`; release a version (signed with
   the old key). Installed copies now trust both keys.
2. Wait until most users run that version (a few weeks), then replace the repository secret with the new key.
   Releases are now signed with the new key.
3. In a later release remove the old public key. Users who skipped every release in between must reinstall from the
   website once; document this in the release notes.

### If the private key leaks (emergency)

1. Delete the repository secret immediately and remove anyone else's access to the repository.
2. Generate a new key. Publish a security release (`### Security` in the changelog, which sets `critical`) that adds
   the new public key to `update-keys.txt` and removes the leaked one. Sign this one release with the leaked key for
   the last time, because installed copies trust only that key. Do it fast: until users install it, the attacker can
   sign too. From the next release on, sign with the new key only.
3. Announce on the website and GitHub that anyone who installed an update from anywhere other than GitHub Releases
   during the exposure window should reinstall from the website and check the SHA-256.
4. Consider whether the attacker could also have published to GitHub (the manifest URL must be a release of
   `midasmonster/VaultX-releases`): a leaked key alone is not enough to serve users an update; a leaked key **and** a compromised GitHub
   account is. Review the account's security log and rotate GitHub credentials too.

### Emergency security release

1. Fix on a private branch (GitHub › Security › *private vulnerability reporting* / security advisory fork).
2. Bump `VaultXVersion` (patch number), add a CHANGELOG section with a `### Security` heading, merge, tag.
3. Check and publish the draft in VaultX-releases. The app shows a security-update alert to every user with checks on within
   6 hours. Publish the advisory and update the website notice.

## Threats this design covers, and what it does not

| Threat | Defence |
|---|---|
| Tampered manifest or installer on the network or a mirror | ECDSA signature over the manifest; SHA-256 of the installer inside it; HTTPS |
| Installer replaced on disk after download | Re-hash while holding the file open for reading only, just before it runs |
| Downgrade to an old, vulnerable version | Only newer versions are offered; MSI refuses downgrades |
| Replay or freeze with an old signed manifest | Highest-seen version is remembered; older manifests are refused |
| Interrupted or corrupted download | `.part` file, size and hash checks, deleted on any failure |
| Malicious release by someone with only GitHub access | Can't sign the manifest without the private key |
| Theft of the private key **and** GitHub account | Not covered by the app. Protected by keeping the key offline, the draft-then-publish step, and 2FA |
| Malware already running as the user | Not covered: it could replace the installed exe directly. See `docs/SECURITY.md` |

The installer itself is **not Authenticode-signed** yet (see `docs/CODE_SIGNING.md`). That affects SmartScreen and how
much Windows trusts a fresh download; it does not weaken in-app updates, which rely on the manifest signature.
