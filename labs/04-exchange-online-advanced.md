# Lab 04 – Exchange Online: Mail Flow, Offboarding and Recovery

**Exercises 16–19 | Microsoft 365 Business Premium training tenant**

## Objective
Practise first-line support and administration using Exchange Online, Microsoft 365 admin center and Microsoft Entra ID. All accounts and messages used for testing are lab data.

## Exercise 16 — Mail forwarding

- Configured internal forwarding from Sarah Johnson to James Miller, with a copy retained in Sarah's mailbox.
- Sent a test message and checked both mailboxes.
- Reviewed the outbound anti-spam policy and its automatic forwarding setting. External automatic forwarding can be restricted by policy; it is not necessarily a local firewall problem.
- Disabled forwarding afterwards and tested delivery again.

**Result:** Internal forwarding and its removal were tested. External automatic forwarding was reviewed, not enabled.

![Mailbox forwarding settings](../screenshots/16-forwarding.webp)

![Outbound spam policy](../screenshots/16-outbound-spam-policy.webp)

## Exercise 17 — Employee offboarding and mailbox delegation

- Blocked Sarah's sign-in and reviewed the account/session controls.
- Converted her mailbox to a shared mailbox to preserve business email.
- Delegated Full Access to James for mailbox access; did not grant Send As.
- Tested mailbox access and then reversed the temporary lab configuration.
- Investigated sign-in failures using Entra sign-in logs and restored access.

**Result:** Conversion, mailbox delegation and sign-in troubleshooting were practised. Session revocation was part of the workflow but was not independently evidenced. The account and license were retained.

![Shared mailbox conversion](../screenshots/17-mailbox-converted.webp)

![Full Access delegation](../screenshots/17-full-access.webp)

![Sign-in troubleshooting](../screenshots/17-sign-in-errors.webp)

## Exercise 18 — Restore a deleted user

- Used the disposable Nathan Reed lab account.
- Sent a test email before deletion, deleted the user, and located him in Deleted users.
- Restored the user and reassigned the required license.
- Troubleshot Outlook access by checking sign-in logs and enabled email apps.
- Opened Outlook directly and confirmed the preserved test message.

**Result:** User and mailbox access recovered. The exact cause of the temporary Outlook sign-in error was not established.

![Deleted user ready for restore](../screenshots/18-deleted-user.webp)

![Email applications enabled](../screenshots/18-email-apps.webp)

![Successful Outlook sign-in](../screenshots/18-successful-sign-in.webp)

## Exercise 19 — Mailbox quota troubleshooting (scenario)

Reviewed a mailbox with low usage. For a hypothetical full-mailbox incident:

1. Check mailbox quota and usage, service health and the delivery error.
2. Identify large items and discuss safe cleanup or archiving with the user.
3. Review recoverable items and retention requirements before any destructive cleanup.
4. Escalate a quota/license change where necessary.
5. Verify the user can send and receive email again.

**Result:** Troubleshooting workflow completed as a scenario; a real full-mailbox incident was not simulated.

## Skills demonstrated
Mail forwarding, outbound spam policy review, mailbox delegation, offboarding, user recovery, sign-in log troubleshooting and mailbox quota diagnosis.
