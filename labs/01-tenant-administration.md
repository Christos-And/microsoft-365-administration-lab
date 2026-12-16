# Lab 01 – Tenant Administration

## Objective
Prepare a Microsoft 365 tenant for employee services and verify licensing, access and service health.

## Configuration and verification

1. Reviewed the tenant subscription and service plans, including Exchange Online, Teams, SharePoint and Intune.
2. Identified the relevant admin centres and verified access to Exchange, Teams and SharePoint. Other portals will be explored during their corresponding practical modules.
3. Assigned Business Premium directly to James Miller and Sarah Johnson, retaining James's existing group-based Entra ID P2 assignment. Sarah did not require a separate P2 licence for these standard exercises.
4. Verified that Exchange provisioned two user mailboxes automatically.
5. Reset James's forgotten test password, inspected his authentication methods in Entra and completed Authenticator registration. Verified Outlook on the web access for both users without disabling MFA or Conditional Access.
6. Reviewed Service Health and usage reports. Usage data was not yet available at the time of the exercise; employee access was separately verified.

### Evidence

**Licence assignments**  
![Business Premium assignments](../screenshots/licences.png)

**Exchange mailbox provisioning**  
![Provisioned mailboxes](../screenshots/mailboxes.png)

**Employee mailbox access**  
![Outlook inbox](../screenshots/outlook-access.png)

## Helpdesk case HD-001 – Repeated Office sign-in prompts

Simulated ticket based on an actual Microsoft service health notification observed in the lab.

- Symptom: Office prompts a Windows user to sign in again after restarting applications.
- Investigation: Microsoft 365 Admin Center → Health → Service health. Found incident MO1588495 reporting authentication-component degradation.
- Recommended response: correlate Office build and user symptoms with the advisory, notify the user and monitor the vendor fix. Avoid unnecessary password resets, MFA changes or reinstallation.
- Outcome: vendor fix was being rolled out; actual resolution was not verified in the lab.

![Service Health](../screenshots/service-health.png)

## References

- [Assign licences](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/assign-licenses-to-users)
- [Manage authentication methods](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-userdevicesettings)
- [Service Health](https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health)
