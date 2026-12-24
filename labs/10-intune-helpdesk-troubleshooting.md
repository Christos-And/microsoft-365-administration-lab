# Lab 10 – Intune Helpdesk Troubleshooting and Remote Actions

**Exercises 50–51 | Microsoft 365 Business Premium training tenant**

## Exercise 50 — Troubleshooting and reporting

Opened **Troubleshooting + support → Troubleshoot**, selected the fictional user James Miller and reviewed the available reports.

| Check | Result |
| --- | --- |
| Account | Enabled |
| Intune licence | Present |
| Device enrollment | One device; zero reported enrollment failures |
| Configuration policies | One compliant; zero errors/conflicts in summary |
| Compliance policies | Two compliant; zero errors/conflicts in summary |
| Applications | One reported failure |

![Troubleshooting dashboard](../screenshots/50-troubleshooting-summary.webp)

Filtered the managed apps report to failed installations. Identified Microsoft PowerToys, version 0.103.3551.0, on PC-03-INTUNE. The individual app user report showed zero errors, whereas the troubleshooting dashboard retained one failure. The reason for the discrepancy was not confirmed. No redeployment was attempted; the application had already been removed manually in Exercise 44.

![Application failure investigation](../screenshots/50-managed-app-failure.webp)

Verified the device was Intune-managed, corporate-owned and compliant in both Intune and Entra; the device list showed App lifecycle status Success. Reviewed the two included user-targeted policies: the Windows Compliance and Windows Configuration test policies.

![Device compliance report](../screenshots/50-device-status.webp)

![Policy assignment report](../screenshots/50-policy-assignments.webp)

**Result:** Troubleshooting and reporting workflow verified. The historical remote uninstall failure remained unresolved.

## Exercise 51 — Remote device restart

Reviewed the Windows device in Intune and confirmed its name, Microsoft virtual-machine model, primary user and compliant state. Prior to the test, Windows displayed a pending update restart. Accepted the potential completion of those pending installs during the reboot, saved work and used the lab VM as the target rather than the physical host.

From the device overview, chose **Remote actions → Restart** and confirmed the request. The VM received the restart notification and subsequently rebooted. Verified the action in **Device action status**, where Restart appeared as **Complete**.

![Remote restart action](../screenshots/51-remote-actions.webp)

![Completed remote restart](../screenshots/51-restart-complete.webp)

No wipe, retire, Fresh Start, diagnostic collection or new software installation was initiated. The exact storage impact of the pending Windows updates was not measured.

**Result:** Remote restart successfully tested in the VM and verified in Intune.

## References

- [Intune helpdesk troubleshooting dashboard](https://learn.microsoft.com/en-us/mem/intune/fundamentals/help-desk-operators)
- [Remote restart](https://learn.microsoft.com/en-gb/intune/device-management/actions/restart)
