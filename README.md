# Roshifta downloads

**Firebase reset — 2 December 2026:** At the owner’s request, Google confirmed deletion is scheduled for the entire old Firebase project `roshifta-owner-27c6e4`, including logins, data, Hosting and the address directory. Cloud/permanent-link setup below is historical. A separate clean directory-only project `roshifta-connect-fdd7cd` has since been provisioned, with billing disabled. Its Authentication, address database and minimal Hosting are ready; the new desktop connection setup remains pending, and it does not host the old dashboard or branch data. Local pharmacy data and direct PC-hosted analytics remain; the proposed common branch-sharing server is not yet implemented.

This public repository contains Windows installers, ZIPs, checksums and signed update metadata. Application source and pharmacy records are not published here.

[Latest Windows installer](https://github.com/ebnramadan/-roshifta-releases-/releases/latest/download/RoshiftaSetup.exe) · [All releases](https://github.com/ebnramadan/-roshifta-releases-/releases)

Current preview: **0.33.0** — Owner-private Firebase address directory for the existing Plink analytics server. Cached healthy endpoints need no directory read; changed URLs are resolved after failure and checked against the saved Server ID. Reports still travel through the relay. [Release notes and ZIP](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.33.0). Windows and demo Firebase/phone tests passed; installed 0.32.4 updater verified signed 0.33.0. GitHub only; Drive unchanged.

Update the host PC, copy its current HTTPS link from Settings → Roshifta Server and reopen it in Safari. Existing settings, pairing and records remain. Entering and confirming a new server password replaces it and signs out phones; leaving the fields blank keeps it. If loading times out, share the Last dashboard request status on the PC.

Open Settings → Roshifta Server → Set up server. Set a server password, start the host and connect this pharmacy. Open the generated HTTPS address on your phone. Remote pharmacies connect using that address and a five-minute pairing code. Reports upload every 30 minutes while Roshifta runs; Upload analytics now sends immediately. The server continues when checkout closes and starts at Windows sign-in.

The free relay address can change after reconnecting or restarting. This MVP shares analytics only; existing Firebase branch catalogue/price/transfer features remain separate. Existing records are retained. Windows 7 compatibility runtime is included, but physical Windows 7 testing remains required.

Back up in Settings, save your work and Exit Roshifta before a manual installation. Install over the existing copy; do not reset your pharmacy. The installer automatically selects its modern/legacy runtime. Windows publisher signing is omitted, so Windows policies may block the installer.

Version 0.16.0 and older use the earlier update address. Install 0.16.1 once manually to connect to this repository. Subsequent versions are checked daily while Roshifta is running and through Settings → App updates. Download/install requires the owner's action; installation backs up, closes, installs and reopens the app. No mandatory deadline is enabled.

The update manifest is RSA/SHA-256 signed and the app verifies the installer hash/size. The private signing key is never included in this repository or the application. Release publication checks the signature and exact installer bytes before making a release public. The signed `update.json` asset is available at the stable latest-release URL. Public releases are used for feed routing; the software itself is still a preview.

Firebase mobile dashboard: https://roshifta-owner-27c6e4.web.app . Create/verify your own cloud email from owner Settings, connect the pharmacy and scan its QR. Local pharmacy work stays available offline. Independent installations stay separate unless the owner explicitly joins a shared branch group. Joined groups share product definitions/prices and support expiry-specific transfers and owner mobile price decisions; stock remains branch-specific. Phone notifications are in-app, not background OS push.

Physical Xprinter calibration and the affected Windows 7 PC still require hardware testing. Premium catalogue providers are not activated.

Version 0.32.3 fixes replacing the server owner password and hiding the empty sign-in error box. A new password invalidates owner phone sessions while retaining pharmacy pairings. Server setup shows the last report request stage and timing. The ongoing Safari timeout remains under investigation; share that status if it recurs. Windows tests load a 6,000-product fictional report through Plink.

For permanent entry: update the PCs, connect the same Firebase owner account, open Settings → Roshifta Server and enable Firebase address discovery. Save its Permanent entry link and reopen that link after URL changes. A new hostname may require server sign-in again. Direct mode stays independent of directory lookup. Tailscale hosting/gateway activation is documented but not automated; the Windows 7 path remains Plink. Firebase Hosting/rules are deployed with billing disabled. Real phone/remote-PC URL-change testing is still required.
