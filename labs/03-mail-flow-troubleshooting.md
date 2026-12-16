# Lab 03 – Mail Flow and Troubleshooting

## Objective
Investigate successful and failed mail delivery and configure a narrowly scoped transport rule.

## Message Trace

Exchange Admin Center → Mail flow → Message trace → Start a trace.

- Searched for messages from Sarah Johnson to James Miller.
- Two messages returned with Delivered status.
- Opened the Email Alias Test details. Events were Receive → Submit → Deliver, and the message was delivered to the Inbox.

![Message trace results](../screenshots/trace-results.png)
![Successful delivery events](../screenshots/trace-detail.png)

### Helpdesk case HD-002 – Delivered but missing from Outlook

Simulated ticket: a user reports a missing email despite successful Inbox delivery.

Recommended checks: Focused/Other Inbox, Junk, Deleted Items, Archive, mailbox rules, search across folders, Outlook on the web, desktop sync/connectivity and Microsoft Service Health. Avoid altering transport rules simply because an employee cannot find a delivered message.

## Mail flow rule – Urgent email tagging

Exchange Admin Center → Mail flow → Rules → Add a rule.

| Setting | Value |
| --- | --- |
| Name | IT Support - Urgent Email Tagging |
| Sender | Sarah Johnson |
| Recipient | James Miller |
| Subject includes | Network outage |
| Action | Prepend subject with `[IT URGENT]` |
| Conditions | All three must match (AND) |
| Rule mode | Enforce |
| Match sender address | Header |
| Exceptions | None |
| Stop processing further rules | No |

Created and enabled the transport rule. Verified using two new internal messages.

| Test | Sent subject | Received subject | Outcome |
| --- | --- | --- | --- |
| Positive | Network outage ticket | [IT URGENT]Network outage ticket | Passed |
| Negative | Weekly IT Report | Weekly IT Report | Passed |

The original prefix did not include a trailing space; this is cosmetic. Tests establish keyword matching and non-matching behaviour for the specified sender/recipient pair, not exhaustive verification of every condition in isolation.

![Rule configuration](../screenshots/rule-config.png)
![Positive test](../screenshots/rule-positive.png)
![Negative test](../screenshots/rule-negative.png)

In production, use test mode and carefully review scope before enabling rules. The lab rule was intentionally narrow and non-blocking.

## Non-delivery report (NDR)

- Sarah sent an internal test message to a deliberately nonexistent recipient (Mike Little).
- Exchange generated an NDR containing `550 5.1.10 RESOLVER.ADR.RecipientNotFound`.
- An initial trace search returned no data; after allowing time for trace data to appear, the failed message was located.
- Message events: Receive → Submit → Fail. This confirms a recipient resolution failure, not a general Exchange outage.
- Recommended real-world resolution: confirm the correct address, remove stale autocomplete entries if necessary, verify recipient/alias and forwarding where relevant, then resend to the intended valid recipient. No account was created to resolve the intentional lab error.

![NDR notice](../screenshots/ndr-notice.png)
![NDR error details](../screenshots/ndr-details.png)
![Failed message trace](../screenshots/ndr-trace.png)

## References

- [Message trace](https://learn.microsoft.com/en-us/exchange/monitoring/trace-an-email-message/message-trace-modern-eac)
- [Manage mail flow rules](https://learn.microsoft.com/en-us/exchange/security-and-compliance/mail-flow-rules/manage-mail-flow-rules)
- [NDR 550 5.1.10](https://learn.microsoft.com/en-us/troubleshoot/exchange/email-delivery/ndr/fix-error-code-550-5-1-10-in-exchange-online)
