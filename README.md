# Roshifta for Windows

## Latest release — 0.56.1

[Download RoshiftaSetup.exe](https://github.com/ebnramadan/-roshifta-releases-/releases/latest/download/RoshiftaSetup.exe) · [Release notes and checksums](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.56.1)

Fixes the blank main screen after pharmacy creation or login. Setup now labels the field Superuser Name. Do not recreate the pharmacy or delete its records. The real installed Windows browser flow passed recommended-settings creation, auto-login, core navigation, logout and password login.

Premium mobile stocktaking lets staff join over pharmacy Wi-Fi, sign in with their permitted staff accounts, scan barcodes or search medicines, and review expiry/pack quantities. Phone submissions wait for PC supervisor approval; ready-only bulk approval and conflict safeguards are included. Pharmacy Network and mobile stocktaking are Premium. Ordinary PC stocktaking remains Free.

This optional release passed Windows regressions, both native runtimes, embedded HTTPS, installation, updater handoff and a data-preserving older-version migration. The released 0.56.0 updater authenticated and downloaded the exact public installer. Existing records, licensing and signing trust are retained.

Test on the testing PC and a phone first. Back up the production pharmacy and finish mobile sessions before updating in place. Do not uninstall or reset live records. Physical phone camera/Wi-Fi/firewall behavior remains an owner pilot. Internet is needed for certificate setup/renewal and ordinarily DNS lookup; counts stay on the pharmacy network. Mobile hosting requires the modern Windows 10/11 runtime.

Only the latest release is public; previous versions are preserved privately. Application source is maintained separately. Installers are release assets, not Git source files. In Roshifta, use **Settings → App updates → Check for updates**.

Installer SHA-256: `9e0d1362b76b31316af6ab41e9f398b3849edb208fb32f11a34ac393ba197c0a`
