# Roshifta for Windows

## Latest release — 0.52.0

[Download RoshiftaSetup.exe](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.52.0/RoshiftaSetup.exe) · [ZIP, release notes and checksums](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.52.0)

Arabic-first setup with the language switch in the top bar. Choose New pharmacy (default) or Existing, then Next. Google verifies identity in the browser; pharmacy selection, move requests and recovery continue inside Roshifta. PC moves require admin review followed by owner confirmation on the approved destination. After binding, restore a matching backup or explicitly start with empty records under the same pharmacy identity, license and protected usage.

Automatic license checks are due 24 hours after signed success. Reconnecting at 23 hours does not check; at 24 hours or later it checks when online. Manual Check now remains available. Existing offline allowances are unchanged, so admin changes can take up to a day to reach an online PC, and old signed offline access can last until its deadline.

## Updating safely

**From 0.51.0:** use Settings → App updates → Check for updates, or install the downloaded setup over the existing version under the same Windows account.

**From 0.50.0 or earlier:** one manual in-place installation is required to establish the updater trust introduced in 0.51.0. Signature verification remains enabled.

Test on your testing PC first. Before upgrading a live pharmacy, save a fresh pharmacy backup outside the PC and exit Roshifta completely. Do not uninstall, delete records or reset registration. Verify stock, sales, balances, staff login and license afterward. Stop if first-time setup appears unexpectedly.

Windows validation passed, including actual installation, updater handoff and a 0.50.0 in-place migration preserving records and licensing trust. The actual released 0.51.0 updater authenticated and downloaded this release. Windows publisher/Authenticode signing remains unavailable. Physical owner-PC testing has not been reported at publication.

Installer SHA-256: `ecc4fff49d730aab3bfbc60506228e92ed20901e572ea0975774cff5bccd580f` (25,551,950 bytes).

[Previous 0.51.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.51.0) · [Previous 0.50.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.50.0). Existing release assets remain unchanged.
