# Microsoft 365 Administration Lab

Hands-on Microsoft 365 administration and first-line IT support practice in a dedicated Microsoft 365 Business Premium trial tenant. The lab uses fictional employee accounts and controlled internal test messages. It complements my Microsoft Entra ID Applied Skills (APL-0501, 93%) and Windows Server / Active Directory lab.

## Environment

- Microsoft 365 Business Premium, Exchange Online, Microsoft Entra ID, Outlook on the web, Microsoft Teams, SharePoint Online and OneDrive for Business.
- Fictional test users: James Miller, Sarah Johnson, Nathan Reed and Michael Brown; licences assigned as required for lab tasks.
- Shared mailbox: IT Support; distribution list: IT Staff.
- Teams and SharePoint collaboration sites: IT Support Department and HR Department.
- Separate administrator and employee browser sessions.
- Microsoft Intune: dedicated Hyper-V Windows 11 evaluation VM (PC-03-INTUNE), Microsoft Entra joined and Intune managed; test-group-scoped enrollment and assignments.
- Administrative changes were confined to the lab tenant; controlled external test messages used fictional data.

## Lab documentation

| Lab | Exercises | Status |
| --- | --- | --- |
| [Tenant Administration](labs/01-tenant-administration.md) | 1–4 | Complete |
| [Exchange Online Administration](labs/02-exchange-online.md) | 5–11 | Complete for core tasks; Send on Behalf deferred |
| [Mail Flow and Troubleshooting](labs/03-mail-flow-troubleshooting.md) | 12–15 | Complete through NDR troubleshooting |
| [Exchange Online — Advanced](labs/04-exchange-online-advanced.md) | 16–19 | Practised forwarding, offboarding and recovery; quota troubleshooting scenario |
| [Microsoft Teams Administration](labs/05-teams-administration.md) | 20–25 | Policies and access configured; some validation pending |
| [SharePoint Administration](labs/06-sharepoint-administration.md) | 26–31 | Permissions, sharing, versioning and recovery; troubleshooting scenario |
| [OneDrive Administration](labs/07-onedrive-administration.md) | 32–36 | Quota, sharing, recovery and handover; sync troubleshooting scenario |
| [Intune Device Management](labs/08-intune-device-management.md) | 37–44 | Enrollment, compliance, configuration and app installation validated; remote uninstall failed, manual removal completed |
| [Intune Update Management and Endpoint Security](labs/09-intune-endpoint-security.md) | 45–49 | Five policies created and reviewed, intentionally unassigned |
| [Intune Helpdesk Troubleshooting and Remote Actions](labs/10-intune-helpdesk-troubleshooting.md) | 50–51 | Reporting and troubleshooting practised; remote restart verified |
| [Microsoft Defender and Email Security](labs/11-microsoft-defender-security.md) | 52–56 | Secure Score and quarantine review; Safe Links and Safe Attachments configured; anti-phishing creation unsuccessful |
| [Microsoft Purview Compliance and Information Protection](labs/12-microsoft-purview-compliance.md) | 57–59 | DLP detection and email sensitivity labeling verified; audit retrieval failed; some protections unverified |
| [Final Helpdesk Assessment](labs/13-final-helpdesk-assessment.md) | 60 | Written training assessment: 37/40 (92.5%) |

**Training milestones:** 15 of 60 exercises (25%) reached December 16, 2026; 36 of 60 exercises (60%) covered by December 20, 2026; 51 of 60 exercises (85%) covered by December 25, 2026. 60 of 60 exercises (100% training coverage) reached December 26, 2026, three days before the December 29 target. Final written helpdesk assessment: 37/40 (92.5%). Progress reflects exercises covered, not a claim that every deployment or troubleshooting outcome succeeded. Some tasks are scenarios or configuration-only exercises; limitations are documented in the individual labs.

## Demonstrated skills

- Licence and service-plan management; mailbox provisioning.
- Password reset and MFA registration without disabling security controls.
- Exchange Online aliases, mailbox delegation and distribution lists.
- Administrative Out of Office configuration.
- Service Health analysis and message trace troubleshooting.
- Scoped transport rules and positive/negative testing.
- Non-delivery report diagnosis.
- Mail forwarding, shared-mailbox offboarding and deleted-user recovery.
- Teams administration: standard, private and shared channels; messaging and meeting policies; external and guest access.
- SharePoint administration: team sites, site permissions, external sharing, version history and recycle-bin recovery.
- OneDrive administration: individual storage quotas, sharing and permission revocation, sync troubleshooting and file handover.

- Intune enrollment, device inventory and sync; Windows compliance troubleshooting and Settings Catalog restrictions.
- Microsoft Store application deployment and uninstall-failure investigation.
- Windows Update rings, Defender Antivirus, Firewall, ASR policies and Windows security baselines (configuration and review).
- Intune helpdesk reporting, policy assignments and remote device restart with verification.
- Microsoft Secure Score review and quarantine investigation workflow; Safe Links and Safe Attachments policy configuration.
- Microsoft Purview DLP simulation and reporting: verified a rule match on a controlled outbound test email.
- Sensitivity labeling, publishing, encrypted internal email and usage restrictions; external guest-access testing.
- Audit and email-protection troubleshooting with unresolved results documented rather than reported as successes.

## Microsoft 365 Administration Lab — Completion and Decommissioning

- Training completed: 26 December 2026.
- Lab decommissioned: 27 December 2026.
- 60 practical exercises covered.
- Final practice assessment: 92.5%.
- Microsoft 365 Business Premium and Entra ID P2 trials cancelled.
- Intune virtual machine safely decommissioned.
- 32 GB of SSD storage reclaimed.
- Separate Windows Server and Active Directory lab preserved.
- GitHub documentation and screenshots verified.

**Project status: Completed and decommissioned.**

All screenshots are authentic captures from the lab; selected screenshots have been cropped or masked to protect personal and tenant identifiers. Troubleshooting scenarios without live evidence are identified in the documentation. Addresses and sensitive identifiers are masked where appropriate. Screenshots of billing, passwords or authentication secrets are excluded. Test users and tickets are fictional; this is lab experience, not a claim of employment or a Microsoft 365 certification.

## References

[Microsoft 365 administration](https://learn.microsoft.com/en-us/microsoft-365/admin/) · [Exchange Online](https://learn.microsoft.com/en-us/exchange/exchange-online) · [Microsoft Intune](https://learn.microsoft.com/en-us/intune/) · [Microsoft Defender for Office 365](https://learn.microsoft.com/en-us/defender-office-365/) · [Microsoft Purview](https://learn.microsoft.com/en-us/purview/)

Study time has not yet been confirmed; no estimated duration is represented as measured time.
