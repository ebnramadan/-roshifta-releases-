# Roshifta for Windows

## Latest release — 0.54.0

[Download RoshiftaSetup.exe](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.54.0/RoshiftaSetup.exe) · [ZIP, release notes and checksums](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.54.0)

Google sign-in opens immediately and advances automatically after verified success, including after reloading the app page. The header shows shift status with Start/Close shift. Settings is grouped by task; Account & license opens correctly from Settings, and receipt and barcode-label printers have independent preferences. New preferences default to Colorful; explicitly saved Simple is retained. New pharmacy setup offers recommended settings or customization.

This version adds signed required-update support for future releases explicitly designated by the owner. Existing carts can finish or be saved as pending; new carts are blocked by the backend until updating. Required installation cannot skip a verified backup, and the owner can download the backup archive. **0.54.0 itself is optional. Clients older than 0.54.0 need this capability upgrade before they can enforce future required notices.** Updates are checked hourly while running; the separate license check-in remains every 24 hours. A new notice takes effect after a successful check, rather than instant push.

Startup updates, optional verified Tailscale setup on Windows 10+, in-app pharmacy choices and reviewed PC recovery remain available.

## Updating safely

**From 0.51.0 or later:** use Settings → Backup & updates → App updates → Check for updates (older Settings layouts show App updates directly), or install the downloaded setup over the existing version under the same Windows account. Startup screens also offer update checking from 0.53.0.

**From 0.50.0 or earlier:** one manual in-place installation is required to establish the updater trust introduced in 0.51.0. Signature verification remains enabled.

Test on your testing PC first. Before upgrading a live pharmacy, save a fresh pharmacy backup outside the PC and exit Roshifta completely. Do not uninstall, delete records or reset registration. Verify stock, sales, balances, staff login and license afterward. Stop if first-time setup appears unexpectedly.

Full Windows source regressions, installed runtime, real updater handoff and a 0.50.0 in-place migration preserving records and licensing trust passed. Local native, financial/printing and real browser checks passed. The released 0.53.0 updater authenticated and downloaded the exact published installer. Physical receipt/barcode driver alignment, Tailscale UAC/account setup and owner-PC testing remain owner checks. Windows publisher/Authenticode signing of Roshifta remains unavailable.

Installer SHA-256: `5a0ffaa86a6838d58e3df0de708d05451c801cd673003dbe1b2684dd63cfd499` (25,559,232 bytes).

[Previous 0.53.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.53.0) · [Previous 0.52.1](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.52.1) · [Previous 0.52.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.52.0) · [Previous 0.51.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.51.0) · [Previous 0.50.0](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.50.0). Existing release assets remain unchanged.
