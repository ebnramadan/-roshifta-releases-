# Roshifta 0.55.0 — guided setup and clearer account context

- Google sign-in attempts to open the account chooser from the first app action. Valid identity is reused only for the same pending handoff; explicit switching, loading and clear redirect/popup fallback are retained. The app advances only after verified authorization.
- The setup header and ordinary license badge show the verified pharmacy owner's Google email and license status. Unverified license state is labeled pending, and account switching clears stale context.
- Simple is the default appearance for new/missing preferences; deliberately saved Colorful choices remain. Catalogue refresh stays manual by default. Automatic licensing, required-update checks, backups and operational synchronization are unchanged.
- Setup & preferences is available from the top bar. It prefills current choices, allows review of recommended settings, and applies changes only after Save. Cancel keeps existing choices. Pharmacy-wide changes remain owner-only; opening setup never recreates a pharmacy or resets records.
- Short spotlight guides cover sales, purchases and receipts, with dimming, an animated pointer, Back/Next/Skip, Escape, replay, reduced motion and English/Arabic layouts. New pharmacies get a guide chooser by default; existing completed/dismissed preferences are retained. Tours do not perform transactions or printing.
- Purpose-based labels use Roshifta Medicine Catalogue, Roshifta Private Connect and Roshifta Pharmacy Hub. Provider names, source attribution and license information remain available where needed for support, configuration and installation.
- The licensing and updater modules are selectively compiled for both embedded 32-bit Python runtimes. Protected payloads omit their readable source/bytecode; installation cleans old copies. The rest of the application is not claimed secret or tamper-proof. Existing license checks, offline rules and both trust keys remain in place; no compiler or new paid service is needed on pharmacy PCs.

## Safe update and remaining owner checks

This release is optional. Clients 0.51.0 and later can use the normal updater; 0.50.0 and earlier need one manual in-place trust-bootstrap installation. Test on the testing PC first. Save a fresh external backup and exit Roshifta before the production pharmacy update. Install over the existing version under the same Windows account. Do not uninstall, reset registration or delete records. Verify stock, sales, balances, shifts, staff access, licensing and printers afterward. Stop if first-time setup appears unexpectedly.

Windows publisher/Authenticode signing remains unavailable. Actual Google/browser-provider behavior, physical printer feed/alignment, owner-PC antivirus/startup behavior and Windows 7/8 machine compatibility remain owner checks. The legacy runtime is a compatibility preview. Optional Private Connect still identifies its separate Tailscale installation and requires explicit account/network configuration.

No real pharmacy data/registration was used for testing; no trust key rotated, billing plan upgraded or Drive file changed. Older release assets remain unchanged.

Windows validation run 50491144315 passed at 6f803f0c33bc95b584485254becfbec64c4a1c84, including compilation/smoke of both native ABIs, actual embedded/installed native imports, attested source regressions from run 50489138237, vendor hash/publisher verification, installation/runtime, updater handoff and 0.50.0 data-preserving migration. Local native, compiled-core, browser and Worker/D1 integration checks passed.

The first Windows run passed source regressions and native/runtime/update checks, but exposed a migration-fixture downgrade collision: old 0.50.0 could not remove newer native binaries. The fixture now removes only those binaries before preparing the old installation. A short intermediate attempt stopped at an overly strict attestation that treated an intentionally skipped step as a failure; this was corrected and verified locally. Application/licensing source is unchanged; the final retry attests prior regressions and repeats native build, installer/runtime/update and migration gates.

Installer SHA-256: `348c51bbb31bb4af6089c3a7645bb86575de439c298976ef4ad73819b06ae5d9`

Installer size: 25777789 bytes.

[Windows validation](https://github.com/ebnramadan/pharamcyapp/actions/runs/50491144315).
