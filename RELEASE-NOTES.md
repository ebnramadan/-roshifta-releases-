# Roshifta 0.52.1 — clear license status and smoother creation

- Successful new-local-pharmacy creation signs the newly created owner in and opens the pharmacy directly. It uses the existing HttpOnly/SameSite session and password-credential invalidation rules. Failed verification creates no owner session. Existing installations cannot bypass owner authentication; restoring a backup still requires an account from that backup.
- The everyday license badge shows Free/Annual/Lifetime and Active or a genuine action requirement. It no longer counts down the saved offline allowance. The 24-hour automatic check-in is a background refresh, not a daily usage cutoff. The detailed Account & license page clearly labels the offline-access deadline. Existing offline windows, annual renewal/grace, cap, signatures and daily scheduling remain unchanged.
- The admin page no longer advertises the authorized account email or displays that account's email. Role/access decisions remain server-enforced; the public frontend no longer contains the allowed administrator email. The normal pharmacy screen no longer links to administrator sign-in. Administrators use their direct portal URL.
- Backup pharmacy identity is checked before full-state/license processing, with a dedicated `backup_pharmacy_mismatch` validation error: This backup belongs to a different pharmacy. Choose a backup for this pharmacy. No records were changed. This applies to setup and Settings restore. The current owner password is checked in a small preflight before a Settings upload, so an incorrect password is not mistaken for an interrupted upload. Confirmed identity mismatches guarantee no records were changed. Genuine transport failures use restore-specific wording asking the owner to check the result before retrying, rather than claiming a change did or did not commit. Arabic error text is included.

## Why a PC can be linked without records

Roshifta generates a random installation secret in local app data, protected by Windows. The authority records its hash against a pharmacy, and the app verifies a signed device/pharmacy license before saying the computer is linked. This identifies the Roshifta installation, not a hardware serial number. It may have been linked earlier or just linked during recovery; linking does not download stock or sales. Reinstalling normally retains the identity, while deleting it can make the same physical PC appear new.

## Validation and release

28 targeted native tests passed, including newly created-owner authentication, unsuccessful registration/session isolation, backup identity and existing license/update rules. Real browser checks passed for creation directly opening the authenticated owner pharmacy, no public admin link, no countdown at 23 hours, wrong-owner-password preflight, and a wrong-pharmacy backup showing its specific message while preserving records. Worker/D1/desktop integration and admin privacy/access checks passed. Windows run 50136983000 passed at b3987f4f53bd992c24ca6b0040528e2400d51555, including installation, updater handoff and the data-preserving 0.50.0 migration. Matching admin Hosting and API deployment 50136673465 were verified.

No real pharmacy registration or records were changed. No signing-key rotation, billing upgrade or Drive upload. Test on the testing PC before the single live pharmacy; back up before updating. 0.51.0 and later use the normal updater; 0.50.0 and earlier require manual in-place updater trust bootstrap. Existing releases remain immutable.

Installer SHA-256: `f3df23ac88b3f65bf0190d415717ea041c6cc4c192dc02807fffd1d63220c4a4`

Installer size: 25553010 bytes.

[Windows validation](https://github.com/ebnramadan/pharamcyapp/actions/runs/50136983000).
