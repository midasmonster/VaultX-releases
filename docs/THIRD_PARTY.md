# Third-party components

| Component | Version | Use | License |
|---|---|---|---|
| KeePassLib (Dominik Reichl, keepass.info) | 2.62, official source package, SHA-256 verified against keepass.info | KDBX 4 format, AES/ChaCha20, Argon2id, HMAC, protected memory | GPL-2.0-or-later |
| Inter (Rasmus Andersson) | 4.1 | UI font, embedded | SIL Open Font License 1.1 (`Assets/Fonts/Inter-LICENSE.txt`) |
| EFF large wordlist | 2016 | Passphrase generator | CC BY 3.0 US (Electronic Frontier Foundation) |
| Simple Icons | 16.40.0 (3 263 icons: only those the project marks CC0; 214 with other licences are left out) | Bundled brand logos, used offline; regenerate with `tools/gen-brands.py` | CC0 1.0 (`Assets/simple-icons-LICENSE.md`); brand marks belong to their owners (`Assets/simple-icons-DISCLAIMER.md`) |
| .NET 10 / WPF / Windows App SDK projections | 10.0 | Runtime (bundled, self-contained) | MIT |
| Segoe Fluent Icons | — | Glyph icons, provided by Windows | Windows system font |
| WiX Toolset (Burn engine, WixStdBA, util custom actions) | 5.0.2 | `VaultX-Setup.exe` and the MSI; the setup theme in `installer/Bundle/` is adapted from WiX's HyperlinkSidebarTheme | Microsoft Reciprocal License (Ms-RL) |

Because Vault X includes KeePassLib, Vault X as a whole is distributed under the **GNU GPL version 2 or later**
(`LICENSE.txt`). The complete corresponding source code is available on request (`SOURCE.md` in midasmonster/VaultX-releases).

Local modifications to KeePassLib: `VaultXCompat/ProtectedMemory.cs` (a `CryptProtectMemory` shim for .NET) and the ACL
calls in `Serialization/FileTransactionEx.cs` (ported to the .NET API), both marked `// VaultX:`; and
`Security/ProtectedString.cs`, marked `// Vault X change:` — protected values created from a string are kept encrypted,
`ReadString()` returns a temporary copy instead of caching the decrypted text, and temporary byte copies are zeroed. `Serialization/KdbxFile.cs` (`CheckKdfCost`, marked `// Vault X change:`) refuses files whose key-derivation settings exceed a fixed work limit.
Project files for the .NET Framework builds were removed.
