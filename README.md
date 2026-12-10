# Roshifta for Windows

Current preview: **0.44.1**. [Download](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.44.1).

Quick walk-in cash payment, signed customer wallets with explicit payment choices, global/per-customer wallet and loyalty switches, and disabled family features with balances preserved.

Update in **Settings → App updates → Check for updates**.

[Full guide PDF](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.44.1/Roshifta-User-Guide.pdf) · [Offline HTML](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.44.1/Roshifta-User-Guide.html) · [Insurance](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.44.1/Insurance-and-customer-accounts.html) · [Statements](https://github.com/ebnramadan/-roshifta-releases-/releases/download/desktop-v0.44.1/Customer-insurance-statements.html). The existing full guide remains the 0.41 baseline; release notes describe the current quick-payment, wallet, loyalty and family changes.

407 local native tests ran: 405 passed, 2 Windows-only skips. Focused disposable tests cover quick cash, duplicate-click protection, shift/customer/payment guards, loyalty persistence, blocked earning/redemption, original returns and retained family balances. Windows workflow 48655598440 passed at `b9a9a20bee42ef9dcb0525bbb83e0f9235a29bce`; browser workflow 48655410618 passed at `274905ff0ea405e86bb5fc439dac3f80377ee6cd` with identical runtime sources. The browser test waits for the resize handler before measuring row containment. EXE SHA256 `6b0ae1702ca759267dbcde3d08bfde059859946ab3520d72d12bcf28ac6972ed`. The released 0.44.0 updater downloaded and authenticated 0.44.1; current version suppresses reinstall. No live reset, real deletion, Firebase deployment or Drive replacement.
