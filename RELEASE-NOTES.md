# Roshifta 0.54.0 — simpler daily work and safe required updates

## Google sign-in

Next opens the secure sign-in window immediately with a loading message, avoiding a second Continue with Google click in Roshifta. The app polls automatically, checks again when focus/visibility returns, and advances only after verified authorization. A bounded pending handoff is retained in the local protected vault so reloading the app page or restarting the coordinator can resume it without starting another Google session. The chosen setup/recovery journey is retained in the browser session. Completed/expired handoffs do not automatically restart. Browser popup restrictions still require the user to allow the window; no authorization is bypassed.

## Header and Settings

The header gives pharmacy identity, current shift status and Start/Close shift controls a clear hierarchy; language, notifications, license and profile remain available. Existing opening-cash, closing-count, permissions, stocktaking and unsaved-work safeguards are reused. Refresh is in the profile menu. Account & license opens the same dialog from Settings and the header; the duplicate inline target is removed.

Settings is grouped by task: Pharmacy, Sales & shifts, Printing, Appearance & language, Account & license, Connections, Backup & updates, and Advanced. Search finds settings inside closed groups. Colorful is the default when no appearance preference was saved; an explicitly saved Simple preference is retained. New pharmacy details offer recommended settings or manual customization before creation. Recommended settings do not recreate an existing pharmacy or replace its records.

## Separate receipt printing

Receipt and barcode-label printers have independent saved names and options. Receipts support 58/80 mm thermal paper and optional direct Windows raster printing through the existing bounded, durable print-job bridge. Direct printing is off initially. Choosing/saving a printer does not print. When direct printing is off, or after an explicit fallback on failure, select the receipt printer in the system dialog. Receipt content retains Arabic/English, totals and insurance information. Physical driver/paper feed and alignment still require an owner check on the actual printers.

## Required updates and backup

This release adds the capability; **0.54.0 itself is an optional update**. Future releases are made required only on the owner's explicit instruction, using the signing tool's `--mandatory` option. The required policy is signed with the existing updater key. New clients honor `required_from=0.54.0`; the schema retains `mandatory=false` so earlier clients can still authenticate and download an optional migration update. Clients older than 0.54.0 cannot enforce the new restriction until upgraded.

Updates are checked hourly while Roshifta runs, independently of the unchanged 24-hour license check-in. An online PC enforces a required release when it receives and verifies the notice, rather than through an instant server push. The local UI polls policy without reloading unsaved forms; backend checks enforce it across tabs and users. Offline PCs learn of new notices after reconnecting and a successful update check. A known required notice remains enforced if a later download/check fails.

The backend admits a cart reference when work begins. Already admitted carts can finish once or be saved as pending without changing stock; their references cannot be reused for a new sale. New carts and opening another pending cart are blocked until updating. Duplicate committed-sale retries still return the original result. The owner can read records, handle existing work, access backups and install the update; staff see an owner-action prompt. Existing purchase drafts and stocktaking must be safely resolved before installation; nothing installs automatically or discards them.

Before installation the owner can create/verify a backup and download the backup archive outside the PC. A required update cannot skip backup even if a client submits a skip request. Backup failure prevents installer launch and permits retry. Normal saved-work confirmation, signed metadata, exact installer hash/size verification and data-preserving helper remain in force.

## Validation and rollout

Native tests cover signed policy/tampering, persisted policy, new-cart rejection, existing-sale completion/idempotency, safe pending archive, reference consumption and compulsory backup. Browser tests cover direct popup return, reload recovery without duplicate authorization, Settings license opening, header shift start/close, independent printer preferences and receipt raster output, policy notice/new-cart blocking, and responsive English/Arabic flows. Windows run 50180274155 passed at ef34ccba21eb34390ac0430fe412db6ebc6ebf49, including full native regressions, actual Tailscale hash/publisher verification, installer/runtime, updater handoff and 0.50.0 data-preserving migration. 36 targeted native checks, financial/printing regressions, Worker/D1/desktop integration and real browser flows passed locally. Physical driver/paper/UAC checks remain owner checks.

Tests use fictional pharmacies only. Existing registration, sales, stock, license usage, licensing signer and updater trust are preserved. No backend/Worker/schema or Hosting deployment is needed for this desktop-only batch. No Drive upload or billing upgrade. Test on the testing PC first, then save a fresh external backup before upgrading the single production pharmacy.

Installer SHA-256: `5a0ffaa86a6838d58e3df0de708d05451c801cd673003dbe1b2684dd63cfd499`

Installer size: 25559232 bytes.

[Windows validation](https://github.com/ebnramadan/pharamcyapp/actions/runs/50180274155).
