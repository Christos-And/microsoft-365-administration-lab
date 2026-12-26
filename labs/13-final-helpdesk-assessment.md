# Lab 13 — Final Microsoft 365 Helpdesk Assessment

**Exercise 60 | December 26, 2026**

Completed four fictional, written Tier 1 troubleshooting scenarios independently. Each was assessed out of 10 based on troubleshooting logic and technical accuracy. No real customer incidents were involved.

| Ticket | Topic | Score |
| --- | --- | ---: |
| INC-0060-01 | Exchange Online inbound external mail | 9/10 |
| INC-0060-02 | Teams external communication | 9.5/10 |
| INC-0060-03 | SharePoint permissions | 9/10 |
| INC-0060-04 | Intune device compliance | 9.5/10 |
| **Total** | **Internal practice assessment** | **37/40 (92.5%)** |

## Ticket 1 — Exchange Online

**Scenario:** One HR employee could send email internally but was not receiving external customer messages.

**Proposed checks:** Junk, inbox rules, forwarding, mailbox storage, Exchange message trace, mail flow alerts and rules, Service Health, and external sender bounce messages/error codes.

**Assessment feedback:** Add Defender quarantine and a controlled external test message; collect bounce information and message details early.

## Ticket 2 — Microsoft Teams

**Scenario:** One employee could chat internally but not with an external partner that colleagues could reach.

**Proposed checks:** Exact address, personal blocked list, fresh browser session, partner-initiated test, external access policy, licensing, messaging permissions, and the partner's blocked list.

**Assessment feedback:** Compare the affected user's assigned external access policy with a working colleague before considering any wider configuration change.

## Ticket 3 — SharePoint Online

**Scenario:** One HR employee could read the site but no longer edit or upload documents.

**Proposed checks:** Site permissions, file checkout or retention locks, fresh session, device compliance, library permissions, Entra audit logs for membership changes, and unique folder/library permissions.

**Assessment feedback:** Check effective Read versus Edit/Contribute access, compare with a working colleague, restore authorized permissions if needed and verify the result. Custom library permissions were not a dedicated hands-on lab.

## Ticket 4 — Intune and Conditional Access

**Scenario:** A managed Windows 11 device was blocked from company resources because of compliance.

**Proposed checks:** Company Portal warning, Windows/Defender updates, Windows Security, Intune sync, compliance details, Entra sign-in logs, grace-period expiry or assignment to a stricter policy.

**Assessment feedback:** Identify the particular failed compliance setting before applying changes; after remediation and sync, verify compliance and resource access.

## Outcome

The training plan covered 60 exercises, including practical administration, controlled tests, configuration-only exercises and written scenarios. The optional fifth security scenario (suspected compromised account) was declined and is not included in the score. The result is a guided practice assessment, not an official Microsoft certification or proof of production work experience.
