# Roshifta 0.52.0 — simpler setup and reviewed PC recovery

Arabic is the initial language; the remembered Arabic/English control lives in the top bar across setup. New pharmacy is preselected. Next leads to Google sign-in; the task is retained inside Roshifta. Google only verifies identity in the system browser. Pharmacy selection is an in-app dropdown.

## New pharmacy

Welcome → Next → Google verification → pharmacy/owner details and local password → Create pharmacy → Ready/Open. Other preferences retain defaults and can be changed in Settings. Existing configured pharmacies retain their records and normal staff login.

## Existing pharmacy

Welcome/Open existing → Next → Google verification → choose a pharmacy. If another PC is linked (including removed registrations), a dedicated move page explains the consequences and collects a reason. The owner submits a request. The admin independently verifies ownership, reviews the exact destination and confirms the owner email to approve. The original binding stays during the wait and after approval. The same Google owner must explicitly confirm on the reviewed PC within 24 hours; approval cannot be claimed by a different account or destination. Rejected, canceled and expired requests cannot bind. The owner can refresh/cancel while waiting; signing in again resumes through the pharmacy selection if the short session expires.

After binding, choose Restore a backup or Start with empty records. Backup preview and restore reject another pharmacy's identity. Starting empty requires an explicit acknowledgment in the UI and server-side; it keeps the same pharmacy ID, Google ownership, license settings and protected sales-usage floor. It does not delete records on the old PC. Missing historical metadata from registrations removed before this feature cannot be recreated: admin must independently verify the old owner and review the plan after recovery. Those old IDs can be entered under the missing-registration option.

Google sign-in is separate from the local staff/owner password. Google does not download clinical or sales records. An existing installation cannot be overwritten through first-run endpoints. Never reset a live pharmacy to install an update.

## Daily license checks

Automatic checks are due 24 hours after the last signed successful server check, including across restarts. At 23 hours a reconnect does not send a check; at 24 hours or later the running background worker checks when the network permits, normally within its next minute. Local sales and UI reads do not renew the timestamp. A failed request does not renew access or success time; retries back off from one minute to at most 15 minutes. Explicit Check now, initial binding, record recovery and transfer actions can contact the authority immediately.

The existing 72-hour Free offline allowance, annual expiry/grace, Lifetime allowance, cap and signature verification remain unchanged. Admin changes and online revocation may take up to the daily interval to reach a connected client; old signed offline access may survive until its deadline. Admin monitoring shows last successful daily report, not live presence. A pending move screen polls only while the owner is actively waiting; it is separate from daily licensing.

## Trust and release

Uses the same updater key established by 0.51.0 and the unchanged pharmacy licensing signer/configuration. 0.51.0 clients can use the normal updater; 0.50.0 and earlier need a manual in-place installation to establish new updater trust. Do not uninstall or clear data. No paid service, billing upgrade or Drive deployment.

Windows run 50058524038 passed at source 0545b4fc87d394caccb70e75c7d82497622f5f96, including actual installation, updater handoff and the 0.50.0 in-place migration preserving records and licensing trust. Production API deployment 50057539665 succeeded; matching Hosting pages and rejection of invalid identities were verified. 26 targeted native tests, Worker/D1/desktop delegation and browser workflow checks passed. Physical owner-PC testing has not been reported. Tests use fictional identities, disposable D1 and temporary local records. No real pharmacy registration is removed or rebound for validation.

Installer SHA-256: `ecc4fff49d730aab3bfbc60506228e92ed20901e572ea0975774cff5bccd580f`

Installer size: 25551950 bytes.

[Windows validation](https://github.com/ebnramadan/pharamcyapp/actions/runs/50058524038).
