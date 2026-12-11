# Roshifta for Windows

Current preview: **0.44.8**. [Download](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.44.8).

Cart expiry rows disappear immediately at zero quantity. Cash checkout offers Return change or Keep change in wallet, with a balance preview and separate account-payment reporting.

Update in **Settings → App updates → Check for updates**.

[Full guide PDF](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.44.8/Roshifta-User-Guide.pdf) · [Offline HTML](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.44.8/Roshifta-User-Guide.html) · [Insurance](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.44.8/Insurance-and-customer-accounts.html) · [Statements](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.44.8/Customer-insurance-statements.html). The existing full guide remains the 0.41 baseline; release notes describe the current expiry-increment changes.

Five native wallet-change tests and disposable browser checks passed for immediate zero-row removal, preserved other expiry selections, last-product removal, 152/200/48 cash-versus-sales reconciliation, wallet statements, positive/negative/disabled wallets, stale balances, insurance contribution, duplicate submissions, returns, receipts/printing and mobile/Arabic layouts. Existing wallet, expiry, recovery, insurance and statement regressions passed. Windows workflow 48894552102 passed at `5f492532aab31dbedeede1f4a2dc560981270068`; browser workflow 48894552012 passed at `5f492532aab31dbedeede1f4a2dc560981270068` with identical runtime sources. EXE SHA256 `3f5b2834e8170a5da71268a863eb2094ce7aa98bf5d132cb0c087c54b74660cb`. The released 0.44.7 updater downloaded and authenticated 0.44.8; current version suppresses reinstall. Existing guide exports are retained. No live reset, real deletion, Firebase deployment or Drive replacement.
