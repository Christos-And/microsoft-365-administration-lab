# Lab 02 – Exchange Online Administration

## Objective
Configure and validate common email administration tasks in Exchange Online using two existing licensed test employees.

## Email aliases

Exchange Admin Center → Recipients → Mailboxes → James Miller → Manage email address types.

- Added secondary SMTP address: `j.miller` in the tenant domain.
- Preserved the existing primary SMTP address.
- Sarah sent an alias test message and James received it in his mailbox.

![Secondary SMTP alias](../screenshots/alias-config.png)
![Received alias test](../screenshots/alias-test.png)

## Shared mailbox and delegation

Exchange Admin Center → Recipients → Mailboxes → Add a shared mailbox.

- Created **IT Support**, with email local part and alias `support`.
- Assigned two Full Access and two Send As delegations for the lab users.
- Opened the shared mailbox as James using his own account.
- Sent a message as IT Support to Sarah; Sarah's reply arrived in the shared mailbox.

| Permission | Purpose | Verification |
| --- | --- | --- |
| Full Access | Read and manage mailbox contents | James opened the mailbox |
| Send As | Send as IT Support | Sarah received the test from IT Support |
| Send on Behalf | Identify the delegate in the sender display | Deferred to PowerShell |

![Delegation configuration](../screenshots/shared-delegation.png)
![Shared mailbox access](../screenshots/shared-access.png)
![Send As result](../screenshots/shared-send-as.png)
![Shared mailbox reply](../screenshots/shared-reply.png)

## Distribution list

Exchange Admin Center → Recipients → Groups → Distribution list.

- Created IT Staff with local part `it-staff`, owner James and members James and Sarah.
- Configured for internal senders.
- Sent one network maintenance announcement from IT Support to IT Staff; both users received it (confirmed during the exercise). No standalone screenshot verifying both recipients was captured.

## Automatic replies and MailTips

Exchange Admin Center → Recipients → Mailboxes → James Miller → Others → Manage automatic replies.

- Enabled an internal Out of Office response, leaving external replies disabled.
- Sarah saw the Out of Office MailTip before sending.
- After sending, Sarah received the automatic reply.
- Cleanup instruction: disable automatic replies after testing. Final off-state was not captured.

![Automatic reply configuration](../screenshots/automatic-reply-config.png)
![Out of Office MailTip](../screenshots/mailtip.png)
![Automatic reply result](../screenshots/automatic-reply-test.png)

## References

- [Email addresses](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-user-mailboxes/add-or-remove-email-addresses)
- [Shared mailboxes](https://learn.microsoft.com/en-us/exchange/collaboration-exo/shared-mailboxes)
- [Distribution groups](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-distribution-groups/manage-distribution-groups)
- [Automatic replies](https://learn.microsoft.com/en-us/troubleshoot/exchange/user-and-shared-mailboxes/set-automatic-replies)
