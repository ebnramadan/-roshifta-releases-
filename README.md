# Roshifta for Windows

## Latest release — 0.52.1

[Download RoshiftaSetup.exe](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.52.1/RoshiftaSetup.exe) · [ZIP, release notes and checksums](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.52.1)

Creating a new pharmacy now opens its authenticated local owner account directly. Restoring a backup still requires signing in with an account from that backup.

The normal license badge shows **Free · Active** without an offline countdown. Automatic online check-in runs every 24 hours in the background; that refresh is not a daily usage cutoff. Existing offline allowances, cap and renewal rules are unchanged. Detailed offline-access deadlines remain in Account & license.

A backup from another pharmacy is rejected with a clear validation message before records are changed. Settings checks the current owner password before uploading. A genuine interrupted restore asks you to check its result before retrying. Administrator identity hints and the normal pharmacy-screen admin entry link are removed; admin access remains server-enforced.

Arabic-first setup, in-app pharmacy selection, reviewed PC moves and explicit backup/empty-record recovery remain available from 0.52.0.

## Updating safely

**From 0.51.0 or later:** use Settings → App updates → Check for updates, or install the downloaded setup over the existing version under the same Windows account.

**From 0.50.0 or earlier:** one manual in-place installation is required to establish the updater trust introduced in 0.51.0. Signature verification remains enabled.

Test on your testing PC first. Before upgrading a live pharmacy, save a fresh pharmacy backup outside the PC and exit Roshifta completely. Do not uninstall, delete records or reset registration. Verify stock, sales, balances, staff login and license afterward. Stop if first-time setup appears unexpectedly.

Windows validation passed, including actual installation, updater handoff and a 0.50.0 in-place migration preserving records and licensing trust. The actual released 0.52.0 updater authenticated and downloaded this release. Windows publisher/Authenticode signing remains unavailable. Physical owner-PC testing has not been reported at publication.

Installer SHA-256: `f3df23ac88b3f65bf0190d415717ea041c6cc4c192dc02807fffd1d63220c4a4` (25,553,010 bytes).

[Previous 0.52.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.52.0) · [Previous 0.51.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.51.0) · [Previous 0.50.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.50.0). Existing release assets remain unchanged.
