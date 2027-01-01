# Roshifta 0.79.2

Optional Windows update.

## Settings → Data → Health

Sign in as owner to see the latest result, checked records and issues by category. Expand **Last 30 days** to review daily results. **Check now** runs a background check. **Download diagnostics** saves a local JSON file with counts, times, engine information and anonymous error references. Nothing is sent automatically.

Checks run at 2 AM local PC time or on the next available run. Missed days are left blank. A repeat check updates that day and marks earlier issues. History starts with this release. Check each pharmacy PC separately.

The monitor compares the journal with the record database, reconciles receipt totals, returns, closed shifts, customer wallet and debt entries, stock movements and local transfer records. It checks a temporary copy of the latest local backup. It cannot independently verify another PC, real cash, physical stock or a transaction missing from every local record.

If a check needs review, keep the backup files, check the affected category and share the diagnostic with support. A failed or incomplete check does not repair, reset or roll back data.

## New pharmacies

Fresh setup starts on the record database. On the backup step, leave rollback off or choose **Enable 30-day rollback protection**. Both options retain integrity journaling and backups. With rollback off, owner restore and confirmed reset work directly on the record database.

Existing installations keep their current engine and rollback setting. Find **Manage database** under **Settings → Data**. Nothing switches or gets deleted on day 30.
Save work, close shifts and stocktaking, and keep a verified external backup before updating. Run RoshiftaSetup.exe and keep the existing pharmacy. No reset is needed.
