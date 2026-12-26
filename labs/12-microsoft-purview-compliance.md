# Lab 12 — Microsoft Purview Compliance and Information Protection

**Exercises 57–59 | December 26, 2026 | Microsoft 365 Business Premium training tenant**

## Exercise 57 — Audit search

Opened Microsoft Purview Audit and attempted to search user/admin activity over a recent period. Encountered an activity-recording warning and a search failure. Reviewed Microsoft 365 Service Health, which showed a Purview Audit latency advisory. The advisory was a possible contributing factor; the particular search failure was not independently linked to it.

![Audit warning](../screenshots/57-audit-warning.webp)

![Service Health audit advisory](../screenshots/57-audit-advisory.webp)

**Result:** Audit navigation, search configuration and service-health troubleshooting practised; audit records were not successfully retrieved.

## Exercise 58 — Data Loss Prevention (DLP)

Created a custom Exchange Online DLP policy, **DLP - Credit Card Protection - Test**, with the rule **Detect Credit Card Numbers Shared Externally**.

| Setting | Configured value |
| --- | --- |
| Location | Exchange email |
| Sensitive information type | Credit Card Number |
| Confidence | High |
| Minimum instance count | 1 |
| Evaluation | Message or attachment |
| Additional condition | Shared outside the organization |
| Configured action | Block only external recipients |
| Deployment mode | Simulation without notifications (as displayed in policy list) |

![DLP condition and external-sharing rule](../screenshots/58-dlp-conditions.webp)

![DLP action](../screenshots/58-dlp-action.webp)

![DLP review in simulation mode](../screenshots/58-dlp-review.webp)

Waited for policy synchronization. Used fictional test data only, including a non-production test card number, in a controlled outbound email from the test employee. The initial simulation view showed zero matches; the built-in sensitive information type test initially found no match for a test file and later reported low-confidence matches for a separate sample. No real cardholder data was used in email testing.

The reporting dashboard subsequently recorded one triggered DLP rule, one involved user and one email workload event. The detailed report confirmed **DLP rule matched** on the message body at **12:29:17 UTC (14:29 local time)** on December 26, consistent with the outbound test email.

![DLP reporting summary](../screenshots/58-dlp-report-summary.webp)

![DLP rule match details](../screenshots/58-dlp-rule-match.webp)

**Result:** Detection verified. The policy stayed in simulation mode; actual blocking was not tested. A dashboard protective-action count is not evidence that the email was blocked in simulation.

## Exercise 59 — Sensitivity labels and information protection

Created **LAB - Confidential - Internal Only** (display name **Confidential - Internal Only**) for files and emails in Microsoft Purview.

| Setting | Configuration |
| --- | --- |
| Scope | Files and other data assets; email |
| Access control | Configure encryption; assign permissions now |
| Authorized population | Internal tenant members; guests excluded by the organization-wide rights option |
| Expiration | Never |
| Offline access | Never requested for the lab |
| Custom rights | Intended to allow reading, editing, saving and replying; restrict printing, copying, forwarding, export, rights editing and full control |
| Watermark | CONFIDENTIAL – INTERNAL USE ONLY |
| Header | Do not distribute outside the organization. |
| Footer | CONFIDENTIAL |
| Auto-labeling | Off |
| Groups and sites | Outside scope |

The review page confirmed access control was configured but did not show every custom right individually. Runtime tests below distinguish intended settings from observed enforcement.

![Label configuration review](../screenshots/59-label-review.webp)

Created **LAB - Confidential Label Policy - Test** and selected only James Miller to receive the label. Required justification when removing or lowering a classification. Left mandatory labeling, default labels and automatic inheritance disabled for the test. Publishing scope is separate from rights to decrypt protected content.

![Scoped publishing policy](../screenshots/59-publishing-scope.webp)

![Publishing policy review](../screenshots/59-policy-review.webp)

After approximately one hour, the label became available in Outlook on the web. Applied it manually to a fictional internal project email and sent it to Sarah Johnson.

![Manual label selection in Outlook](../screenshots/59-label-in-outlook.webp)

![Authorized internal recipient and applied content markings](../screenshots/59-internal-access.webp)

| Test | Observed outcome |
| --- | --- |
| Label publishing and manual application | Verified in Outlook on the web |
| Encrypted internal message | Padlock displayed; internal recipient could read content |
| Header and footer | Both visible in received email |
| Copying | Recipient reported copying was blocked |
| Forwarding | Forward button visibly disabled |
| Printing | Microsoft Information Protection warning; no final print or PDF export performed |
| Reply and Reply all | UI states not fully tested; enforcement unverified |
| External guest access | Guest received protected-message wrapper and attempted one-time passcode sign-in; generic decryption/opening error on two attempts |
| File encryption and watermark | Not independently tested in Office documents |

![Print protection warning](../screenshots/59-print-warning.webp)

![Guest protected-message wrapper](../screenshots/59-external-protected-message.webp)

![Guest opening error](../screenshots/59-external-open-error.webp)

Microsoft's internal-organization rights option excludes guest accounts. The guest could not read the message in this test, which is consistent with the intended rights; the generic error did not independently establish that authorization was the cause. SharePoint/OneDrive encrypted file processing was not enabled, so the lab does not claim document-level or cloud-file validation.

**Result:** Label creation, publishing, email encryption, internal authorized access, content marking and copying/forwarding restrictions verified. External guest access was unsuccessful; exact failure cause, print enforcement and document controls remain unverified.

## References

- [Search the audit log](https://learn.microsoft.com/en-us/purview/audit-search)
- [Data loss prevention](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp)
- [Create and publish sensitivity labels](https://learn.microsoft.com/en-us/purview/create-sensitivity-labels)
- [Apply encryption using sensitivity labels](https://learn.microsoft.com/en-us/purview/encryption-sensitivity-labels)
- [Azure Rights Management usage rights](https://learn.microsoft.com/en-us/purview/rights-management-usage-rights)
