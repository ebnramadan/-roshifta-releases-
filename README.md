# Roshifta downloads

This public repository contains Windows installers, ZIPs, checksums and signed update metadata. Application source and pharmacy records are not published here.

[Latest Windows installer](https://github.com/ebnramadan/-roshifta-releases-/releases/latest/download/RoshiftaSetup.exe) · [All releases](https://github.com/ebnramadan/-roshifta-releases-/releases)

Current preview: **0.30.0** — Archived carts with recovery and pending-sale protection, three barcode scan modes, one branch group per account, legacy membership repair and a persistent PC master catalogue cache. [Release notes and ZIP](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.30.0). GitHub only; Drive unchanged.

Choose the scan behavior in Settings → Barcode scanning. Saved carts are under Sales receipts → Archived and do not reserve stock or count as sales. Update pharmacy PCs and refresh the owner app. Existing stock, shifts and confirmed receipts are retained.

Back up in Settings, save your work and Exit Roshifta before a manual installation. Install over the existing copy; do not reset your pharmacy. The installer automatically selects its modern/legacy runtime. Windows publisher signing is omitted, so Windows policies may block the installer.

Version 0.16.0 and older use the earlier update address. Install 0.16.1 once manually to connect to this repository. Subsequent versions are checked daily while Roshifta is running and through Settings → App updates. Download/install requires the owner's action; installation backs up, closes, installs and reopens the app. No mandatory deadline is enabled.

The update manifest is RSA/SHA-256 signed and the app verifies the installer hash/size. The private signing key is never included in this repository or the application. Release publication checks the signature and exact installer bytes before making a release public. The signed `update.json` asset is available at the stable latest-release URL. Public releases are used for feed routing; the software itself is still a preview.

Firebase mobile dashboard: https://roshifta-owner-27c6e4.web.app . Create/verify your own cloud email from owner Settings, connect the pharmacy and scan its QR. Local pharmacy work stays available offline. Independent installations stay separate unless the owner explicitly joins a shared branch group. Joined groups share product definitions/prices and support expiry-specific transfers and owner mobile price decisions; stock remains branch-specific. Phone notifications are in-app, not background OS push.

Physical Xprinter calibration and the affected Windows 7 PC still require hardware testing. Premium catalogue providers are not activated.
