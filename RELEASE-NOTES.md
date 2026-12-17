# Roshifta 0.53.0 — startup updates, sign-in return and clear licensing

## Startup updates

Check for updates is available on both the first-run screen and the existing-pharmacy login screen, without Google or staff sign-in just to check/download. It uses the same pinned public key, signed metadata, bounded download, SHA-256 verification and restart helper as normal updates. Installation requires explicit saved-work confirmation. An existing pharmacy additionally requires its current owner password and a successful backup; an unconfigured install path rechecks that no pharmacy exists and cannot bypass existing-record protection. Calls are local-only with the existing Host/Origin/JSON protections. Nothing installs automatically.

## Optional Tailscale installation

The NSIS component was an empty, read-only Coming soon placeholder. On Windows 10+ it is now selectable, remains optional/unselected, and calls the existing helper for the pinned official Tailscale package. Hash and Windows publisher signature are verified before Windows requests elevation. Existing Tailscale is retained. Canceling/failing optional setup does not remove Roshifta or its records. Windows 7/8 keep the option hidden. Installing does not sign in, enable Funnel, change routes or expose pharmacy data; account/network setup remains explicit.

The pinned official vendor download passed local SHA-256 verification. Windows validation checks the actual vendor publisher signature without installing a service or joining a tailnet. Interactive vendor/UAC/account setup still needs a physical supported-PC check.

## Google handoff and language

The app sends its selected Arabic/English preference to the sign-in handoff. Google authentication and the short return page follow that language; remembered English is retained rather than overwritten. A successful, verified handoff attempts to close its own sign-in window. Roshifta also closes the window it opened after its private polling channel confirms authentication and requests focus. Browser restrictions may prevent focus/closing; the fallback is a small localized Sign-in complete / Close this window card, not the full pharmacy portal. Failed authorization does not close the window or advance the app. Legacy non-desktop portal workflows remain available for older clients.

## Account & license

Plan/status and feature entitlement are clear at the top, followed by owner account, last check-in, monthly gross sales and subscription renewal where applicable. Pricing appears once, under an expandable management section. PC transfer is a separate explicit section; device/pharmacy IDs and the offline deadline are in closed technical details. Date-only renewal avoids distracting timestamps. Close replaces Cancel for this informational dialog. The layout supports English/Arabic, RTL and narrow screens. Daily check-in, existing offline allowances, renewal/grace, cap, licensing signer and updater trust are unchanged.

## Verification and rollout

Local native checks cover startup owner-password protection, compulsory backup selection, unconfigured-path isolation, explicit confirmation and tampered installers, alongside existing backup/license/update/Windows-version cases. Browser checks cover startup download/confirmation, actual script-opened sign-in window closure, language propagation, negative authorization fallback, new-owner entry, record-preserving restore validation, private admin controls and responsive English/Arabic license layout. Windows run 50152587523 passed at 2d9ea2ed1b8cc8d0b7861a017e4ef9c31dd58505, including the official Tailscale package publisher check, installer/runtime, updater handoff and data-preserving 0.50.0 migration. Public updater verification follows publication. The full source regressions passed in run 50148790476; the final run attested unchanged source except the explicit OS security-module import, reran affected native checks, and ran all vendor/build/install/runtime/migration/update gates. Local native, Worker/D1/desktop integration and real browser checks also passed. Physical owner-PC/vendor-UAC/account setup has not been reported.

No real pharmacy registration or records are changed for tests. No billing upgrade, signing-key rotation or Drive upload. Test on the testing PC first; back up the single live pharmacy before updating. 0.51.0+ can update normally; 0.50.0 and older need manual in-place trust bootstrap.

Installer SHA-256: `7c7cc7d7704bc62ca36809afbfeac69c63bb40f1b9c19fddcb13925796b21625`

Installer size: 25556781 bytes.

[Windows validation](https://github.com/ebnramadan/pharamcyapp/actions/runs/50152587523).
