# Vault X privacy policy

Vault X is made by Snap & Co (Pty) Ltd. This policy covers the Vault X Windows app. It applies from version 1.9.0.

## The short version

Vault X has no accounts, no cloud, no telemetry, no analytics and no advertising. Your vault is encrypted on your PC
and never leaves it unless you copy it somewhere yourself. Snap & Co never receives your passwords, vault contents,
master password or keys, and has no way to read or recover them.

## What stays on your PC

Vaults (KeePass KDBX 4, encrypted), encrypted backups, settings, the Windows Hello key and a local security log, all
in `%LOCALAPPDATA%\VaultX`, readable only by your Windows account. Nothing here is uploaded.

## When Vault X uses the network

| Feature | Default | Who it contacts | What is sent |
|---|---|---|---|
| Update checks | On (Settings › Updates) | GitHub (github.com, api.github.com and GitHub's download servers) | A normal HTTPS request for the public release files, with the user agent `VaultX-Updater/<version>`. Nothing about you or your vault. |
| Update download | When you choose *Download* or turn on automatic downloads | GitHub | The same, for the installer file |
| Logo discovery | Off | The website of an item you chose | Only that site's host name, as when you visit it (see `docs/SECURITY.md`) |
| Local AI | Off | Ollama on your own PC (127.0.0.1) | Item titles, site names, categories; never passwords, usernames, notes or codes |
| Opening a saved website | When you click it | That website, in your browser | What your browser normally sends |

As with any download, GitHub and your network provider can see your IP address and that you fetched a Vault X file.
GitHub's handling of that is covered by the
[GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
Snap & Co does not receive these requests and does not run any server for Vault X.

Turn off *Check automatically* and leave logo discovery off, and Vault X makes no connections at all. The Security
Centre's "Network privacy" row always shows what is on.

## The website

The Vault X page on shotbymason.com reads the latest version number, date, size and checksum from GitHub's public API
on the website's server, so your browser does not contact GitHub until you click Download. The site's own privacy
policy covers the rest of the site.

## Children, sale of data, transfers

Vault X collects no personal data, so it sells none, shares none and transfers none.

## Changes and contact

Changes to this policy are listed in `CHANGELOG.md` and shown with the release. Questions: open an issue on
[GitHub](https://github.com/midasmonster/VaultX-releases/issues), or for security matters see `SECURITY.md`.
