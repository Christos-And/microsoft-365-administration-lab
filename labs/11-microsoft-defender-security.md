# Lab 11 — Microsoft Defender and Email Security

**Exercises 52–56 | December 2026 | Microsoft 365 Business Premium training tenant**

## Exercise 52 — Microsoft Secure Score

Reviewed the Secure Score dashboard and prioritised recommended improvement actions without changing production-style settings. The training tenant displayed a score of **48.11% (128.45/267)**, 40 recommended actions and one regression at the time of review. Inspected the recommendation to enable impersonated domain protection, which displayed an estimated 3% score improvement. Checked the available Microsoft Defender for Office 365 Plan 1 entitlement before moving to anti-phishing configuration.

![Secure Score overview](../screenshots/52-secure-score.webp)

![Improvement recommendation](../screenshots/52-recommended-action.webp)

**Result:** Dashboard and improvement-action review completed; no settings changed. A Secure Score is a point-in-time configuration indicator, not a certification or guarantee of security.

## Exercise 53 — Anti-phishing policy

Attempted to create a test anti-phishing policy scoped to fictional employee James Miller. The review showed threshold 2 (Aggressive), domain impersonation protection for owned domains, mailbox intelligence and impersonation intelligence enabled, and spoof intelligence enabled; individual user impersonation was not enabled. Reviewed quarantine and DMARC-related actions. Policy creation returned an Exchange backend exception. Verified administrator role, licensing and service health; attempted the available setup workflow. No related service incident was confirmed.

![Attempted anti-phishing policy review](../screenshots/53-anti-phishing-threshold.webp)

![Policy creation error](../screenshots/53-policy-creation-error.webp)

**Result:** Configuration workflow practised, but deployment did not succeed. No anti-phishing enforcement is claimed. In a real environment, document the error, preserve existing working policies and escalate to the appropriate administrator or Microsoft support.

## Exercise 54 — Email quarantine management

Opened Microsoft Defender **Email & collaboration → Review → Quarantine**, examined the available filtering options (recipient, received date, quarantine reason and message identifiers), and verified the selected search returned no quarantined messages.

![Empty quarantine result](../screenshots/54-quarantine-empty.webp)

![Quarantine filters](../screenshots/54-quarantine-filters.webp)

Practised the decision-making workflow using a hypothetical high-confidence phishing message: review headers and authentication, sender/Return-Path/Reply-To, URLs and attachments; investigate why it was quarantined and avoid releasing suspicious messages. Escalate when security review or privileged release is required.

**Result:** Quarantine navigation and filtering practised. No real malicious message was released or deleted and no live quarantine disposition was tested.

## Exercise 55 — Safe Links

Created **DEFENDER - Safe Links - Test** and scoped it to James Miller.

| Setting | Configured value |
| --- | --- |
| Policy | On, priority 0 |
| Email protection | On, including intra-organization emails |
| Real-time URL scanning | On |
| Wait for URL scanning before delivery | On |
| API-only checks (no rewriting) | Off |
| URL exclusions | None |
| Teams and Microsoft 365 apps protection | On |
| Track user clicks | On |
| Allow click-through | Off |

![Safe Links policy settings](../screenshots/55-safe-links-policy.webp)

![Click tracking and click-through settings](../screenshots/55-safe-links-click-settings.webp)

Reviewed the Defender for Office 365 Plan 1 service entitlement and tested benign URLs in internal and external email. The links did not visibly rewrite and the URL threat protection report returned no data. A non-resolving test hostname only generated a browser DNS error and was not a valid threat-blocking test. Checked the scope and settings again and reviewed a Message Center notice concerning recipient inclusion logic; no causal connection was established.

![URL report with no data](../screenshots/55-url-report-empty.webp)

**Result:** Policy creation and configuration verified. URL rewriting, click reporting and malicious URL blocking were not verified; root cause remains unresolved.

## Exercise 56 — Safe Attachments

Created **DEFENDER - Safe Attachments - Test**, scoped to the same test user. Selected **Block** for detected malware, the admin-only quarantine policy, and left redirect disabled. Confirmed the custom policy was On at priority 0; built-in protection remained enabled.

![Safe Attachments configuration](../screenshots/56-safe-attachments-settings.webp)

![Safe Attachments policy enabled](../screenshots/56-safe-attachments-enabled.webp)

**Result:** Policy creation verified. No live malware or malware-detection test was performed; blocking and quarantine behavior are therefore unverified. No endpoint onboarding or security-control bypass is claimed by this exercise.

## References

- [Microsoft Secure Score](https://learn.microsoft.com/en-us/defender-xdr/microsoft-secure-score)
- [Anti-phishing policies](https://learn.microsoft.com/en-us/defender-office-365/anti-phishing-policies-about)
- [Quarantine](https://learn.microsoft.com/en-us/defender-office-365/quarantine-about)
- [Safe Links](https://learn.microsoft.com/en-us/defender-office-365/safe-links-about)
- [Safe Attachments](https://learn.microsoft.com/en-us/defender-office-365/safe-attachments-about)
