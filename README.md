# Roshifta for Windows

[Download the full installer](https://github.com/ebnramadan/-roshifta-releases-/releases/latest/download/RoshiftaSetup.exe) · [Version 0.38.0 and ZIP](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.38.0)

Existing users: **Settings → App updates → Check for updates**. This is a full installer for existing or fresh installations. Save unfinished work before installing.

0.38.0 offers Public HTTPS or Private Tailscale during network setup. Both connect to the same central database. Existing configurations are recognized, and changing connection method requires all connected pharmacies to be open and updated, verified backups on every PC, new-route checks and a one-minute countdown. The old route remains until everyone verifies completion. Product identities, local stock, mappings and pending work are retained.

**Show QR code** opens a closable popup for the permanent Firebase entry or private Tailscale dashboard link. Codes are generated locally. Connect Tailscale on the phone before using the private link; the Firebase entry does not redirect to it.

Direct Tailscale on Windows requires Windows 10 or later, an installed/signed-in client and appropriate network/HTTPS permissions. Windows 7/8 uses Public HTTPS. Moving the physical database host is a separate migration. Actual multi-PC Tailscale, phone/VPN/camera and legacy hardware acceptance remain owner-device checks.

The ZIP contains the full EXE, build metadata, Start-here.txt, Owner-setup-left.txt and release notes. SHA256SUMS.txt and signed update.json are attached. The released 0.37.2 updater was verified downloading and authenticating this release. Windows publisher signing remains unchanged; the installer is an unsigned preview.

This repository distributes releases only. Source and validation history are in the private source repository. A full EXE and ZIP are also retained in the owner's versioned Drive archive.
