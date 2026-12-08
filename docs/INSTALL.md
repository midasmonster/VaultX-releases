# Installing Vault X

## System requirements

- 64-bit Windows 10 version 2004 (build 19041) or later, or Windows 11. x64 PCs; Arm64 PCs run it under emulation.
- About 80 MB of disk space for the program. No .NET or other runtime to install: everything is inside.
- No administrator rights. Vault X installs for your Windows account only.
- Optional: Windows Hello (face, fingerprint or PIN) for quick unlock. An internet connection only for update checks.

## Install

1. Download `VaultX-Setup.exe` from the [Snap & Co Vault X page](https://shotbymason.com) or
   [GitHub Releases](https://github.com/midasmonster/VaultX-releases/releases/latest).
2. Optional, recommended: check the file. In PowerShell, in your Downloads folder:

   ```powershell
   Get-FileHash .\VaultX-Setup.exe -Algorithm SHA256
   ```

   The result must equal the SHA-256 shown on the download page and in that release's `SHA256SUMS.txt`.
3. Run it. Vault X is **not code-signed yet**, so Windows SmartScreen may say "Windows protected your PC". Only if the
   checksum matched: choose *More info › Run anyway*.
4. *Options* lets you pick the folder (default `%LOCALAPPDATA%\Programs\Vault X`). Choose *Install*.
5. Open Vault X from the Start menu or desktop and create your vault. Your master password is never stored and
   **can't be recovered**: write it down somewhere safe.

Silent install for IT: `VaultX-Setup.exe /quiet` (or `/passive` for a progress bar). `InstallFolder=<path>` sets the
folder.

## Updates

Vault X checks for updates itself (Settings › Updates). When one is ready, choose *Download*, then *Restart and install*.
Your vaults, backups and settings are kept. Running Setup for a newer version over an older one does the same.
Details and the security design: `docs/UPDATES.md`.

## Uninstall

Settings › Apps › Installed apps › Vault X › Uninstall (or run `VaultX-Setup.exe` again and choose *Uninstall*).
This removes the program, its shortcuts and registry entries.

**Your vaults are never deleted by uninstalling.** They stay in `%LOCALAPPDATA%\VaultX` (vaults, encrypted backups,
settings). To remove them too, after making sure you have the backups you want, delete that folder yourself.

## Where things are

| What | Where |
|---|---|
| Program | `%LOCALAPPDATA%\Programs\Vault X` (or the folder you chose) |
| Vaults, backups, settings, security log | `%LOCALAPPDATA%\VaultX` (only your account can open it) |
| Downloaded updates (temporary) | `%LOCALAPPDATA%\VaultX\Updates`, deleted after installing |
| Install record | `HKEY_CURRENT_USER\Software\Vault X` |
