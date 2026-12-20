# Lab 07 – OneDrive for Business Administration

**Exercises 32–36 | Microsoft 365 Business Premium training tenant**

## Exercise 32 — Per-user storage quota

Opened Nathan Reed's OneDrive settings in the Microsoft 365 admin center and changed his individual quota from 1024 GB to 100 GB. The organization default remained 1024 GB.

![Original OneDrive quota](../screenshots/32-quota-before.webp)

![Individual OneDrive quota](../screenshots/32-quota-100gb.webp)

## Exercise 33 — Sharing and permission revocation

Reviewed Nathan's external sharing setting, then restricted external sharing. Created **OneDrive Test.docx** and shared it with James Miller using view-only access.

- James received the shared document and opened it in viewing mode.
- Removed James's access and attempted to open the document again.
- The access-denied screen confirmed the restriction after revocation.

![Private test document](../screenshots/33-test-document.webp)

![Restricted link choices](../screenshots/33-sharing-options.webp)

![Recipient sees shared file](../screenshots/33-received-file.webp)

![Recipient viewing mode](../screenshots/33-view-only.webp)

![Access denied after removal](../screenshots/33-access-denied.webp)

## Exercise 34 — OneDrive sync troubleshooting (scenario)

For a user whose file is not syncing:

1. Confirm the file is in the correct synced folder and check file name, path and restrictions.
2. Verify the correct OneDrive account and sync icon; look for a paused state or errors.
3. Check connectivity, available local space and cloud storage quota.
4. Resume or restart the client; sign out and back in if necessary after protecting unsynced work.
5. Rename or move the file where appropriate. Reset OneDrive only as a last resort.
6. Verify the original file and a new test file appear in OneDrive on the web.

**Result:** Troubleshooting workflow completed as a scenario, not a live desktop sync incident.

## Exercise 35 — Deleted-file recovery

Practised deleting a disposable OneDrive file and restoring it through the recycle bin. Restoration was reported during the exercise, without separate screenshot evidence.

## Exercise 36 — Offboarding and file handover

Using authorized administrator access in the lab:

- Created an administrative access link to Nathan's OneDrive through Microsoft 365 admin center.
- Copied the test document to **IT Support Department → Documents** in SharePoint, retaining the original.
- Verified that the copied document appeared in the destination library.
- Blocked Nathan's sign-in and attempted a new sign-in, which was rejected.

![Administrative access to user files](../screenshots/36-admin-access.webp)

![Copy destination selected](../screenshots/36-copy-destination.webp)

![Copied document in destination library](../screenshots/36-handover-destination.webp)

![Blocked sign-in validation](../screenshots/36-blocked-sign-in.webp)

**Important:** A file copy is not a full archival backup and should not be assumed to preserve complete version history. The final state of active sessions, recipient opening of the copied file, and removal of temporary administrative access were not independently verified. In an actual offboarding, follow approved retention and handover procedures and remove temporary privileges when finished.

## Skills demonstrated
Per-user quotas, sharing restrictions, view-only link testing, access revocation, sync troubleshooting, file recovery and controlled offboarding handover.
