# Roshifta for Windows

## Latest release — 0.55.0

[Download RoshiftaSetup.exe](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.55.0/RoshiftaSetup.exe) · [ZIP, release notes and checksums](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.55.0)

Google sign-in attempts to open account selection from the first app action, with a clear browser fallback. The pharmacy owner's Google email and license status appear in setup and the normal header. Simple is the default when no appearance choice was saved; explicit saved preferences remain. Catalogue refresh stays manual by default.

Setup & preferences is available from the top bar, with recommended choices, Save/Cancel and short replayable guides for sales, purchases and receipts. New pharmacies get a guide chooser by default. Spotlight tours support Arabic/English, keyboard controls, Skip and reduced motion; they do not perform transactions or printing. Roshifta Medicine Catalogue, Private Connect and Pharmacy Hub are purpose-based names; provider attribution remains available.

The licensing/updater core is selectively compiled for both embedded 32-bit Python runtimes. No compiler or additional user step is needed on pharmacy PCs. This raises casual inspection effort; it does not make the whole application secret or tamper-proof. Both trust keys, records and existing license rules remain unchanged.

This release is optional. Required-update support from 0.54.0 remains available for future releases explicitly designated by the owner. Update checks are hourly while running; the separate license check-in remains every 24 hours. Startup updates, independent receipt/barcode printer choices and reviewed PC recovery remain available.

## Updating safely

**From 0.51.0 or later:** use Settings → Backup & updates → App updates → Check for updates (older Settings layouts show App updates directly), or install the downloaded setup over the existing version under the same Windows account. Startup screens offer update checking from 0.53.0.

**From 0.50.0 or earlier:** one manual in-place installation is required to establish updater trust introduced in 0.51.0. Signature verification remains enabled.

Test on your testing PC first. Before upgrading a live pharmacy, save a fresh external backup and exit Roshifta completely. Do not uninstall, reset registration or delete records. Verify stock, sales, balances, shifts, staff login, license and printers afterward. Stop if first-time setup appears unexpectedly.

Windows native compilation, exact embedded/installed imports, full regressions, installation, real updater handoff and 0.50.0 data-preserving migration passed. The released 0.54.0 updater authenticated and downloaded the exact public installer. Actual Google/browser behavior, owner-PC antivirus/startup, physical printer alignment and legacy Windows machine compatibility remain owner checks. Windows publisher/Authenticode signing remains unavailable; legacy runtime support is a compatibility preview.

Installer SHA-256: `348c51bbb31bb4af6089c3a7645bb86575de439c298976ef4ad73819b06ae5d9` (25,777,789 bytes).

[Previous 0.54.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.54.0) · [Previous 0.53.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.53.0) · [Previous 0.52.1](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.52.1) · [Previous 0.51.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.51.0) · [Previous 0.50.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.50.0). Older assets remain unchanged.
