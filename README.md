# Roshifta for Windows

## Latest release — 0.53.0

[Download RoshiftaSetup.exe](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.53.0/RoshiftaSetup.exe) · [ZIP, release notes and checksums](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.53.0)

Check for updates is now on both startup screens. Checking and downloading work before login; installation over an existing pharmacy requires the current owner password, saved-work confirmation and a successful backup.

Optional Tailscale installation is selectable on Windows 10+, initially unchecked. The official pinned package is checked by hash and Windows publisher signature. Account/network configuration stays explicit, and canceling optional setup leaves Roshifta working locally.

Google sign-in follows the chosen Arabic/English language and closes its sign-in window after verified success where the browser permits. A small localized close-window fallback remains otherwise. New preferences default to Arabic; a saved English preference is retained.

Account & license now has clear plan/status, a facts grid and separate expandable management, PC transfer and technical sections. License rules, existing offline allowances and daily background check-in are unchanged.

Arabic-first in-app pharmacy setup, reviewed PC moves, explicit backup/empty-record recovery, direct new-owner entry and clear wrong-pharmacy backup validation remain available.

## Updating safely

**From 0.51.0 or later:** use Settings → App updates → Check for updates, or install the downloaded setup over the existing version under the same Windows account. After this update, startup screens also offer update checking.

**From 0.50.0 or earlier:** one manual in-place installation is required to establish the updater trust introduced in 0.51.0. Signature verification remains enabled.

Test on your testing PC first. Before upgrading a live pharmacy, save a fresh pharmacy backup outside the PC and exit Roshifta completely. Do not uninstall, delete records or reset registration. Verify stock, sales, balances, staff login and license afterward. Stop if first-time setup appears unexpectedly.

Windows validation passed, including vendor hash/publisher verification, actual installation, updater handoff and a 0.50.0 in-place migration preserving records and licensing trust. The released 0.52.1 updater authenticated and downloaded the exact published installer. Source regressions were reused only after strict source attestation; affected tests and all packaging/runtime/update/migration gates ran on the final source. Windows publisher/Authenticode signing of Roshifta remains unavailable. Physical Tailscale UAC/account setup and owner-PC testing have not been reported.

Installer SHA-256: `7c7cc7d7704bc62ca36809afbfeac69c63bb40f1b9c19fddcb13925796b21625` (25,556,781 bytes).

[Previous 0.52.1](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.52.1) · [Previous 0.52.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.52.0) · [Previous 0.51.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.51.0) · [Previous 0.50.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.50.0). Existing release assets remain unchanged.
