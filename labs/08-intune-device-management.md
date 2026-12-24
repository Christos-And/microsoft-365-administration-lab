# Lab 08 – Microsoft Intune Device Management

**Exercises 37–44 | Microsoft 365 Business Premium training tenant**

## Exercise 37 — Tenant readiness

Reviewed the Intune tenant status, MDM authority, available licensing and initial device inventory. The lab tenant had 25 Intune-capable licences, four licensed users and no enrolled devices at the initial check.

![Intune tenant readiness](../screenshots/37-tenant-readiness.webp)

## Exercise 38 — Automatic MDM enrollment scope

Scoped automatic enrollment to the fictional test user James Miller through the security group **SG-Intune-Test-Users**. Used the **Some** MDM user scope, kept the WIP scope at None and retained the default URLs.

![Enrollment scope](../screenshots/38-mdm-scope.webp)

## Exercise 39 — Windows enrollment

Created a dedicated Hyper-V Generation 2 Windows 11 Enterprise Evaluation VM with two virtual CPUs, 4 GB RAM, a dynamically expanding 64 GiB VHDX, Secure Boot and virtual TPM. Automatic checkpoints were disabled. Connected through the Hyper-V Default Switch (NAT; not a fully isolated network).

- Joined the VM to Microsoft Entra ID using the licensed test user.
- Encountered a Windows Hello PIN setup error (`0x80090010`); enrollment nevertheless succeeded. The PIN error itself was not independently resolved.
- Confirmed Entra join and Intune enrollment; identified the machine as a Microsoft virtual machine.
- Renamed the guest to **PC-03-INTUNE** and synchronized it.
- Kept the physical host out of the lab tenant.

![Microsoft Entra join confirmed](../screenshots/39-entra-join.webp)

![Enrolled Windows device](../screenshots/39-enrolled-device.webp)

## Exercise 40 — Remote synchronization and device monitoring

Initiated an Intune device sync and reviewed the managed device overview and inventory. The sync completed and the portal reported policy results.

![Device synchronization](../screenshots/40-device-sync.webp)

## Exercise 41 — Windows compliance and remediation

Created **INTUNE - Windows Compliance - Test** and assigned it to SG-Intune-Test-Users. Required Secure Boot, code integrity, TPM, firewall, antivirus, antispyware, Defender antimalware, current Defender signatures and real-time protection. The policy marks devices noncompliant immediately; it did not enforce BitLocker or Conditional Access blocking.

An initial noncompliant result led to troubleshooting through the Intune device reports and Windows Defender status. Identified outdated Defender signatures, verified the clock/time zone, updated the signatures inside the VM and synchronized it. Verified all nine custom checks and overall device compliance.

![Compliance policy](../screenshots/41-compliance-policy.webp)

![Outdated Defender signature finding](../screenshots/41-signature-outdated.webp)

![Nine compliance checks successful](../screenshots/41-compliance-success.webp)

![Overall device compliance](../screenshots/41-device-compliant.webp)

## Exercise 42 — Device configuration profile

Created **INTUNE - Windows Configuration - Test** using the Windows Settings Catalog. Configured the user-scoped administrative template **Prevent changing desktop background** as Enabled and included only SG-Intune-Test-Users. Synchronized the VM and verified the Windows personalization restriction locally. The Intune profile reported one successful device and no errors or conflicts.

![Configuration profile](../screenshots/42-configuration-policy.webp)

![Local policy enforcement](../screenshots/42-background-restricted.webp)

![Successful configuration report](../screenshots/42-configuration-success.webp)

## Exercise 43 — Microsoft Store app deployment

Added Microsoft PowerToys as a Microsoft Store app (new), Win32 installer, user context, package identifier XP89DCGQ3K6VLD. Assigned it as Required to SG-Intune-Test-Users. Verified installed version 0.103.3551.0 and successful launch in the VM. Intune reported one successful device and one successful user.

![Required application assignment](../screenshots/43-store-assignment.webp)

![PowerToys installed](../screenshots/43-installed.webp)

![Intune installation success](../screenshots/43-install-success.webp)

**Storage note:** The application later showed substantially greater disk usage than initially displayed. No additional application deployments were undertaken; future lab installations require size checks and approval.

## Exercise 44 — Remote uninstall troubleshooting

Removed the Required assignment and added the same test group under Uninstall. Intune reported **Uninstall Failed — Unknown (0x00000000)**.

Troubleshooting included checking group assignment, app status and sync, closing background PowerToys processes, confirming the Intune Management Extension was running, reviewing logs, checking clock synchronization, reviewing service health and testing TCP connectivity to an Intune endpoint. An attempted extension service restart failed. No firewall or service permission changes were made.

PowerToys was subsequently uninstalled manually inside the VM. The remote uninstall did not succeed and its root cause was not confirmed.

![Uninstall assignment](../screenshots/44-uninstall-assignment.webp)

![Remote uninstall failure](../screenshots/44-uninstall-failed.webp)

![Installed-apps excerpt after reported manual uninstall](../screenshots/44-manual-removal.webp)

**Result:** Exercises 37–43 completed; Exercise 44 partially successful (manual removal, not successful remote uninstall).

## References

- [Microsoft Intune documentation](https://learn.microsoft.com/en-us/intune/)
- [Windows device enrollment](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/windows-enroll)
- [Microsoft Store apps in Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/store-apps-microsoft)
