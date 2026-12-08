# Vault X

**Your passwords protect everything. Vault X protects your passwords.**

Vault X is a free, offline password manager for Windows 10 and 11 by Snap & Co. Your vault stays on your PC,
encrypted in the open KeePass KDBX 4 format (AES-256 or ChaCha20, Argon2id). No account, no cloud, no tracking.

This repository publishes Vault X **releases** and user documentation. The source code is not hosted here; see
[SOURCE.md](SOURCE.md) to get it.

## Download

**[Download VaultX-Setup.exe](https://github.com/midasmonster/VaultX-releases/releases/latest/download/VaultX-Setup.exe)**
(latest stable release) · [All releases](https://github.com/midasmonster/VaultX-releases/releases) ·
[Product page](https://shotbymason.com/snap-and-co/vault)

- Requires 64-bit Windows 10 (version 2004 or later) or Windows 11. Installs for your account only; no administrator
  rights needed.
- Check the download against `SHA256SUMS.txt` on the release page:
  `(Get-FileHash .\VaultX-Setup.exe).Hash`
- Vault X is **not code-signed yet**, so Windows SmartScreen may warn on first run (More info › Run anyway).
- Vault X updates itself from these releases. Every update is checked against a digital signature before it runs
  ([how updates work](docs/UPDATES.md)).

## Documentation

- [Install, update and uninstall](docs/INSTALL.md)
- [How updates work and are secured](docs/UPDATES.md)
- [Security design and limits](docs/SECURITY.md)
- [Backups and recovery](docs/BACKUP_RECOVERY.md)
- [Privacy](docs/PRIVACY.md)
- [Changelog](CHANGELOG.md)
- [Third-party components](docs/THIRD_PARTY.md)

## Security

Vault X has **not been independently audited**. No software is unhackable: malware running as you on your PC can
read what you can read. Report security problems privately as described in [SECURITY.md](SECURITY.md).

## Licence

Vault X is free software under the [GNU General Public License v2 or later](LICENSE.txt). It includes KeePassLib
by Dominik Reichl. You may get the complete corresponding source code: see [SOURCE.md](SOURCE.md).

Vault X — Developed by Snap & Co.