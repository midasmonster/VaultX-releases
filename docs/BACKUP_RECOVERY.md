# Backups and recovery

## What is backed up, and where

* **On change:** before a change is saved, if the newest backup is older than 15 minutes, the encrypted vault file is
  copied to `%LOCALAPPDATA%\VaultX\Backups\<vault id>\`.
* **Daily:** while a vault is open, Vault X checks every hour and makes a backup if the newest one is more than 24 hours old.
* **Manual:** Settings › Backups › *Back up now*, or the button on the Overview / Security Centre.
* **Second location (optional):** Settings › Backups › *Second backup location*. Pick a folder on an external SSD, a
  USB drive, or inside your OneDrive folder. Every backup is also written to
  `<that folder>\Vault X backups\<vault name>-<id>\`. Changing or stopping it asks for the master password.
  If the folder is missing (drive unplugged, OneDrive not running), the vault still saves normally; you get a
  "Backup failed" notice and an entry in the security log.
* **One-off copy:** Settings › Backups › *Copy backup to…* writes an encrypted copy wherever you choose.

Every backup is the encrypted KDBX file itself (AES-256 + HMAC-SHA-256, Argon2id). OneDrive, or anyone with the drive,
only ever sees ciphertext. Each copy is written with write-through, read back and compared by SHA-256 before it counts
as a backup.

### Retention

Settings › Backups › *Keep backups for* (7, 30 — default — 90 or 365 days). Vault X keeps:

* every backup from the last 24 hours,
* one backup per day after that, up to the chosen number of days,
* never fewer than the 10 newest, however old they are.

Shortening the retention asks for the master password. The recovery copy (below) is never pruned.

## Restoring

1. Lock the vault (title bar lock, Ctrl+L, or the emergency shortcut Ctrl+Shift+L).
2. On the unlock screen choose **Restore from backup**, or Settings › Backups › *Restore…*.
3. Pick a backup and enter the master password for that backup. Vault X opens it first to prove it is intact and that
   the key is right; only then does it replace the vault. The file being replaced is kept as a `…_pre-restore.kdbx` backup.

You can also open any backup directly in KeePass or KeePassXC.

## Offline recovery key (optional)

Settings › Backups › *Offline recovery key* › **Create**. After you confirm your master password, Vault X shows a
52-character key once (13 groups of 4, e.g. `ABCD-EFGH-…`). **Write it on paper** and keep it somewhere physically safe.
It is not stored anywhere in readable form, and Vault X cannot show it again (you can replace it with a new one).

How it works: Vault X keeps an extra encrypted copy of the vault, `<name>_recovery.kdbx`, whose key is the recovery key
instead of your master password. It is updated with every backup and also goes to the second backup location.

If you forget the master password: unlock screen › **Restore from backup** › **Use recovery key…**, type the key
(case, spaces and dashes don't matter), then choose a new master password. Windows Hello is turned off and must be set
up again. The current vault file is kept as a pre-restore backup first.

**Risk:** the recovery key is as powerful as the master password. Anyone who finds it, and gets a copy of the recovery
file, can open the vault. If you don't want that trade-off, don't create one — or use *Remove*, which deletes the
recovery copies Vault X manages (copies already taken elsewhere are not affected).

The recovery copy reflects the vault as of the **last backup**, so very recent changes may be missing.

## If something goes wrong

| Situation | What to do |
|---|---|
| "The vault file was changed by another program" | Something (sync tool, another app, another copy of Vault X) modified the file. Vault X refused to overwrite it. Lock, unlock again to load the current file, and redo the last change. |
| "Vault file is damaged" | Restore the newest backup (above). Tampered or truncated files are detected and never silently accepted. |
| "Backup failed" notice | Check the second backup location is connected. Settings › Backups › *Back up now* retries. |
| Wrong password | Check Caps Lock (Vault X warns) and keyboard layout. After 3 wrong attempts Vault X waits a little longer each time (up to 30 s). |
| Lost key file | Without the key file the vault cannot be opened (the recovery key does not need it). Keep a copy of the key file somewhere separate from the vault. |
| Windows reinstalled / Hello reset | Unlock with the master password, then turn Windows Hello on again in Settings. |
| New PC | Install Vault X, then copy your `.kdbx` (or a backup from the second location) to the new PC and use *Other vaults › Open an existing .kdbx file*. |

## Forgotten master password

Without a recovery key you created yourself, there is no recovery. Nobody — including the author of this software —
can open the vault without the master password (and key file, if used). There is no hidden backdoor.
