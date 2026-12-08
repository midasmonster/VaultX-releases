# Changelog

All notable changes to Vault X. Versions follow [Semantic Versioning](https://semver.org). The section for each version
is shown to users in the app's update screen and on the release page. A `### Security` heading marks a security
release, which the app highlights.

## [1.9.0] - 2026-12-08

### Added
- `VaultX-Setup.exe`: a branded installer for your Windows account (no administrator rights), with a choice of
  folder, Start menu and desktop shortcuts, upgrade over older versions, and an uninstaller that never deletes vaults.
- Automatic updates from GitHub Releases, in Settings › Updates: checks at start-up and every 6 hours, release notes,
  size and date, download progress, and *Restart and install* after you confirm. Every update must carry a valid
  signature from the Vault X update key and match its SHA-256 before it runs; older versions are never installed.
- Stable and beta channels, optional automatic downloads, and an alert for security updates.
- Privacy policy (`docs/PRIVACY.md`), security disclosure policy (`SECURITY.md`), install and update guides.

### Changed
- Vault X now makes update checks by default (it sends nothing about you or your vault). Turn them off in
  Settings › Updates for no network traffic at all; the Security Centre shows which applies.
- Publisher name: Snap & Co (Pty) Ltd.

## Earlier versions

1.1 to 1.8: see "New in …" in `README.md`.
