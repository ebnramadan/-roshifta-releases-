# Roshifta for Windows

## Latest release — 0.50.0

[Download RoshiftaSetup.exe](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.50.0/RoshiftaSetup.exe) · [Release notes and checksums](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.50.0)

Published releases are listed under **Releases**, rather than as application source files in this repository. In Roshifta, use Settings to check for updates.



Current preview **0.46.0**. [Download](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.46.0).

New purchase can read invoice photos locally with bundled Arabic/English OCR, crop and column controls, reviewed medicine matching, missed rows and inline medicine creation. Confirmed supplier matches/layouts can be remembered or forgotten. Net purchase prices, bonus units and original paper references are preserved. Stock changes only through Save purchase.

Open **New purchase → select supplier → Read invoice photo**. Update in **Settings → App updates → Check for updates**.

This first version accepts JPG/PNG/WebP photos. Supplier, invoice number/date and tax/fee allocation are manual. Learning remembers approved matches and columns. PDF import, automatic header capture, image archiving and neural-model retraining remain future work. Every row requires review. Tests used synthetic bilingual invoices and real local OCR; accuracy on the owner’s photographed invoice is unmeasured.

[Existing guide PDF](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.46.0/Roshifta-User-Guide.pdf) · [Offline HTML](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.46.0/Roshifta-User-Guide.html) · [Insurance](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.46.0/Insurance-and-customer-accounts.html) · [Statements](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.46.0/Customer-insurance-statements.html). Full guide is the 0.41 baseline. Current release notes describe OCR.

Windows workflow 49008592674 and browser workflow 49008592685 passed at `62b60b69166110d4d1d500e2844ac4a489fad87a`. Checks cover actual offline OCR with no external requests, ambiguous numerals requiring correction, cancellation, variable columns, confirmed learning/conflicts/forgetting, missing-medicine creation with preserved edits, stock unchanged before saving, box/unit bonus conversion, original invoice references, retail-price preservation, receiving idempotency, financial regressions and responsive layouts. EXE SHA256 `abb878cb15177af02904d50a763e09cc19238b99e1427490619387ce211bf13b`. Download size 25.54 MB. The released 0.45.0 updater downloaded and authenticated 0.46.0; current version suppresses reinstall. Existing guide exports are retained.
