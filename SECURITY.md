# Security policy

## Reporting a vulnerability

Please report security problems **privately**, not in a public issue:

- GitHub › [midasmonster/VaultX-releases](https://github.com/midasmonster/VaultX-releases) › **Security** › **Report a vulnerability** (private vulnerability reporting).

Include what you found, how to reproduce it, the Vault X version and your Windows version. Use only synthetic test
vaults: never send a real vault, password or key file.

What to expect:

| Step | Target |
|---|---|
| Acknowledgement | within 5 working days |
| First assessment (is it real, how severe) | within 14 days |
| Fix released for critical or high severity | as fast as possible, aimed at 30 days |
| Public advisory and credit (if you want it) | when the fix is released |

Vault X has no bug bounty. Please give us a reasonable time to fix a problem before publishing it, and don't access
other people's data or vaults while testing. Good-faith research that follows this policy is welcome and we will not
pursue it legally.

## Supported versions

Only the latest stable release gets security fixes. The app updates itself (`docs/UPDATES.md`), so please stay current.

## What Vault X protects against

See `docs/SECURITY.md` for the threat model, the protections and their limits, and `docs/UPDATES.md` for the update
signing design. Vault X **has not been independently audited**, and no software can protect secrets on a PC already
controlled by malware or an administrator.
