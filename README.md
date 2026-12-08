# Roshifta for Windows — 0.42.0 preview

Existing users: **Settings → App updates → Check for updates**. Save unfinished work before installing.

[Latest release](https://github.com/ebnramadan/-roshifta-releases-/releases/latest) · [Update installer](https://github.com/ebnramadan/-roshifta-releases-/releases/latest/download/RoshiftaSetup.exe) · [Versioned release and ZIP](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.42.0)

This update adds:

- Customer wallet credit, unpaid debt, deposits/payments and transaction history.
- Insurance companies, Local/Imported discounts, customer contribution defaults/overrides, accounts and settlement payments.
- Insurance checkout: customer contribution uses normal selling price; company discount applies only to the insurer's remaining share. Manual discounts and loyalty redemption are disabled for insured sales.
- Receipt snapshots, exact partial/full reversals and a bilingual Insurance glossary. Customer returns reduce debt first, then credit wallet; insurer money is not refunded to the customer.

Accounts are separate at each pharmacy. Existing medicines stay Unknown until explicitly classified Local/Imported for covered insurance sales. Existing records and loyalty points are retained.

[Insurance instructions, offline HTML](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.42.0/Insurance-and-customer-accounts.html) · [Instructions, Markdown](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.42.0/Insurance-and-customer-accounts.md) · [General guide PDF — 0.41 baseline](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.42.0/Roshifta-User-Guide.pdf) · [General guide offline HTML — 0.41 baseline](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.42.0/Roshifta-User-Guide.html)

One Pharmacy Network has a host and joined guest pharmacies. Public HTTPS and Private Tailscale are connection methods for the same host database. Changing methods does not recreate product identities. Tailscale on Windows requires Windows 10 or later; Public HTTPS supports the packaged legacy Windows route. Physical legacy Windows and printer/device acceptance remain owner checks.

The updater uses a signed manifest and verified installer checksum. Windows publisher signing remains unchanged; the installer is an unsigned preview. The ZIP contains the EXE, build metadata, Start-here.txt, Owner-setup-left.txt and release notes. Guide exports are separate release assets. Drive archives and Firebase Hosting/rules are unchanged.

Test on a clean PC. Updating Roshifta does not remove file-infecting malware. This repository distributes releases only; source and detailed validation history are in the private source repository.
