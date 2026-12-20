# Lab 06 – SharePoint Online Administration

**Exercises 26–31 | Microsoft 365 Business Premium training tenant**

## Exercise 26 — Create an HR collaboration site

Created a private **HR Department** team site (without initially connecting it to Teams), assigned Sarah Johnson as owner, and verified the site in SharePoint admin center.

![HR Department active site](../screenshots/26-active-sites.webp)

## Exercise 27 — Manage site permissions

| Lab user | Assigned role | Intended access |
| --- | --- | --- |
| Sarah Johnson | Site owner | Full control |
| Nathan Reed | Site member | Edit |
| James Miller | Site visitor | Read |
| Michael Brown | Not granted access | No access |

Tested access with the lab identities. Nathan created a test folder, James was restricted to reading, and Michael encountered an access request. Group membership and SharePoint site permissions are distinct and were reviewed separately.

![HR site owners](../screenshots/27-site-owners.webp)

![HR site members](../screenshots/27-site-members.webp)

![HR site visitors](../screenshots/27-site-visitors.webp)

## Exercise 28 — Restrict external sharing

Configured the HR site's sharing settings:

- External sharing: only people in the organization.
- Default sharing link: specific people.
- Default link permission: view.

Reviewed the folder sharing dialog and confirmed restricted link choices. Existing permissions and explicitly granted access are separate from the default link settings.

![Site sharing configuration](../screenshots/28-sharing-settings.webp)

![Folder link options](../screenshots/28-folder-sharing.webp)

## Exercise 29 — Recover a previous document version

Created a test Word document in **HR Test Documents**, made changes deliberately and opened Version history. Restored an older version and verified that the original content returned. SharePoint displayed an additional version (4.0) after the restore.

![Version history before restoration](../screenshots/29-version-history-before.webp)

![Version history after restoration](../screenshots/29-version-history-after.webp)

![Restored document content](../screenshots/29-restored-content.webp)

## Exercise 30 — Recover deleted files

Tested the first-stage recycle bin and second-stage recycle bin with the HR test document. Restored the document and verified that it reappeared in its original folder.

![Second-stage recycle bin](../screenshots/30-second-stage.webp)

![Restored document in library](../screenshots/30-restored-file.webp)

**Validation:** File restoration confirmed. Full version-history preservation after recycle-bin recovery was not separately checked.

## Exercise 31 — Helpdesk scenario: one user cannot edit

Nathan can access the HR site but cannot edit a file; other users are not affected.

Troubleshooting approach:

1. Confirm the affected user, site, document and error.
2. Check Nathan's effective access at site, library, folder and file levels, including unique permissions and inheritance.
3. Correct only the affected permission if authorized; avoid broadening the site's permissions.
4. Ask Nathan to verify upload, edit and save.
5. Test deletion and recycle-bin restoration using a disposable test file if appropriate.

**Result:** Scenario completed as troubleshooting practice; no additional real permission incident was reproduced.

## Skills demonstrated
Private team sites, SharePoint permission roles, access verification, external sharing controls, document versioning, recycle-bin recovery and scoped helpdesk troubleshooting.
