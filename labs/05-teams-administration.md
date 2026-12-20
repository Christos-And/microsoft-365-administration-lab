# Lab 05 – Microsoft Teams Administration

**Exercises 20–25 | Microsoft 365 Business Premium training tenant**

## Exercise 20 — Create and manage a team

Created the private **IT Support Department** team and configured lab owners and members (administrator, James, Sarah and Nathan). Reviewed membership in Teams admin center.

![Team membership](../screenshots/20-team-members.webp)

## Exercise 21 — Standard, private and shared channels

| Channel | Type | Access configured |
| --- | --- | --- |
| Technical Support | Standard | Team members |
| Security Incidents – Private | Private | James (owner), Nathan (member); Sarah excluded |
| Interdepartmental Support | Shared | James (owner), Michael (member) |

Verified access using lab users. Sarah did not have access to the private channel. Michael initially could not open Teams; after licensing and refreshing, he could access the shared channel without access to the other IT Support channels. James posted a test message. An administrator does not automatically have the ability to use Teams as a licensed end user.

![Standard channel list](../screenshots/21-standard-channel.webp)

![Private channel membership](../screenshots/21-private-channel.webp)

![Shared channel membership](../screenshots/21-shared-channel.webp)
 
![Shared channel opened by lab user](../screenshots/21-shared-channel-access.webp)

## Exercise 22 — Messaging policy

Created **IT Support - Messaging Policy** with chat enabled and editing/deleting sent messages disabled. Assigned it to James Miller and checked the assignment.

![Messaging policy draft — edit setting still On before correction](../screenshots/22-messaging-policy.webp)
The draft screenshot shows editing still enabled before the reported correction; the saved assignment does not independently prove the final editing toggle.

![Policy assignment](../screenshots/22-messaging-assignment.webp)

**Validation:** Assignment confirmed; end-user enforcement test pending.

## Exercise 23 — Confidential meeting policy

Created **HR - Confidential Meetings** with recording and transcription disabled. Assigned it to Sarah Johnson.

![Recording and transcription settings](../screenshots/23-meeting-policy.webp)

![Meeting policy assignment](../screenshots/23-meeting-assignment.webp)

**Validation:** Assignment confirmed; end-user enforcement test pending.

## Exercise 24 — External and guest access

Reviewed organization-wide external collaboration controls.

- External domains: allowed all domains; disabled communication with unmanaged Microsoft accounts and trial Teams tenants.
- Guest access: kept enabled; restricted private calls, screen sharing (single application), Meet now in channels, control sharing, editing/deleting messages and deleting chats. Video conferencing and chat remained available.

![External access configuration before saving](../screenshots/24-external-access.webp)

**Validation:** Settings configured during the lab. Post-change guest behaviour was not independently tested. Allowing all external domains is a lab choice, not a recommended baseline for every production tenant.

## Exercise 25 — Teams usage reporting

Opened Microsoft 365 admin center → Reports → Usage → Microsoft Teams → User activity.

![User activity report](../screenshots/25-user-activity-no-data.webp)

**Result:** The page displayed no data. Report availability may depend on activity and processing delay. Recheck after activity has been collected; the precise cause was not confirmed.

## Skills demonstrated
Team and channel administration, least-privilege membership, user licensing, messaging and meeting policies, federation, guest controls and usage reporting.
