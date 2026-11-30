# Roshifta downloads

This public repository contains Windows installers, ZIPs, checksums and signed update metadata. Application source and pharmacy records are not published here.

[Latest Windows installer](https://github.com/ebnramadan/-roshifta-releases-/releases/latest/download/RoshiftaSetup.exe) · [All releases](https://github.com/ebnramadan/-roshifta-releases-/releases)

Current preview: **0.28.0** — resumable master catalogue review and verified source sharing; optional direct Windows label printing (off initially), purchase printability indicators and phone layout improvements. Existing IDs, stock and history are retained. [Release notes and ZIP](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.28.0). GitHub only; Drive downloads are unchanged.

For direct printing: Settings → Barcode defaults → Choose Windows printer, enable direct printing and Save, then test one label. The existing browser print path remains the default. Advanced group membership/removal and other unreviewed policies remain pending.

Back up in Settings, save your work and Exit Roshifta before a manual installation. Install over the existing copy; do not reset your pharmacy. The installer automatically selects its modern/legacy runtime. Windows publisher signing is omitted, so Windows policies may block the installer.

Version 0.16.0 and older use the earlier update address. Install 0.16.1 once manually to connect to this repository. Subsequent versions are checked daily while Roshifta is running and through Settings → App updates. Download/install requires the owner's action; installation backs up, closes, installs and reopens the app. No mandatory deadline is enabled.

The update manifest is RSA/SHA-256 signed and the app verifies the installer hash/size. The private signing key is never included in this repository or the application. Release publication checks the signature and exact installer bytes before making a release public. The signed `update.json` asset is available at the stable latest-release URL. Public releases are used for feed routing; the software itself is still a preview.

Firebase mobile dashboard: https://roshifta-owner-27c6e4.web.app . Create/verify your own cloud email from owner Settings, connect the pharmacy and scan its QR. Local pharmacy work stays available offline. Independent installations stay separate unless the owner explicitly joins a shared branch group. Joined groups share product definitions/prices and support expiry-specific transfers and owner mobile price decisions; stock remains branch-specific. Phone notifications are in-app, not background OS push.

Physical Xprinter calibration and the affected Windows 7 PC still require hardware testing. Premium catalogue providers are not activated.
