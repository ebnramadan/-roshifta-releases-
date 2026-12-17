# Roshifta 0.51.0 — pharmacy access and manual updater migration

Guided first-screen pharmacy setup and backup recovery, clearer Google account/error guidance, and a dedicated administrator portal with licensing monitoring. The administrator manages pharmacies without becoming their owner.

## One-time manual upgrade required

0.50.0 and earlier trust the original updater key and cannot automatically install this release. Download RoshiftaSetup.exe manually. Exit Roshifta completely and install over the existing version using the same Windows account. Do not uninstall, delete local data, reset registration or create a new pharmacy on an existing production installation.

Test on a testing PC first. Before upgrading a live pharmacy, save a fresh pharmacy backup outside the PC. After the in-place upgrade, verify stock, sales, balances, existing staff login and license status. If first-time setup appears unexpectedly, stop and retain the backup. New setups use the pharmacy owner's Google account; ebnramadan's account is for administration only.

The new updater trust is included; future updates must authenticate with that key. The separate licensing signer and configuration are unchanged. Installer Windows publisher/Authenticode signing remains unavailable; updater metadata signing is separate.

## Validation

Windows workflow https://github.com/ebnramadan/pharamcyapp/actions/runs/49895772992 passed at source 1139501c6b0605abd63a8236aa225c7adf04fc63. Actual released 0.50.0 was upgraded in place on disposable Windows data, preserving stock, sales, wallet, accounts, pharmacy/device identity and licensing trust. Physical owner-PC testing has not been reported at publication.

Installer SHA-256: 370cbd12483fe31a1220f39aa749f6568aa4fc7505ca5caa64a65661f4adef19
Size: 25,549,437 bytes. Signed update metadata independently verified. Existing 0.50.0 release is retained unchanged.
