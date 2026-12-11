# Microsoft Intune – Windows Update Policy Configuration

## 1. Overview

This document defines the recommended Windows Update configuration for company-managed Windows devices in Canada using Microsoft Intune.

The objective is to:
- Maintain operating system security through timely updates.
- Reduce the risk of unexpected restarts during business hours.
- Control Windows feature update deployments.
- Establish consistent update management across Canadian devices.
- Allow IT to test updates before deploying them organization-wide.

## 2. Policy Scope

| Property | Configuration |
|---|---|
| Platform | Windows 10 and Windows 11 |
| Management | Microsoft Intune |
| Policy type | Windows Update Ring |
| Target group | Canada-All-Devices |
| Deployment approach | Pilot followed by production |
| Active hours | 8:00 AM – 5:00 PM |

## 3. Update Settings

| Setting | Recommended Configuration |
|---|---|
| Microsoft product updates | Allow |
| Windows drivers | Allow |
| Quality update deferral (days) | 0 |
| Feature update deferral (days) | 30 |
| Upgrade Windows 10 to Windows 11 | Yes (subject to compatibility and organizational approval) |
| Feature update uninstall period | 10 days |
| Enable pre-release builds | Not Configured |
| Select pre-release channel | Not Configured |

### Configuration rationale

- **Microsoft product updates:** Allows updates for supported Microsoft products.
- **Windows drivers:** Allows driver updates through Windows Update. Driver deployment should be monitored for compatibility.
- **Quality update deferral:** No intentional delay for monthly security and quality updates.
- **Feature update deferral:** Provides IT with time to assess compatibility before feature updates are deployed.
- **Windows 11 upgrade:** Allows eligible devices to upgrade, subject to hardware compatibility and organizational approval.
- **Feature update uninstall period:** Provides a recovery window if a feature update introduces compatibility problems.
- **Pre-release builds:** Prevents production devices from receiving Windows Insider preview builds.

## 4. User Experience Settings

| Setting | Recommended Configuration |
|---|---|
| Automatic update behavior | Auto install at maintenance time |
| Active hours start | 8:00 AM |
| Active hours end | 5:00 PM |
| Option to pause Windows updates | Disable |
| Option to check for Windows updates | Enable |
| Change notification update level | Use the default Windows Update notifications |

### Configuration rationale

- Updates should install automatically without requiring users to initiate installation.
- Active hours reduce interruptions during normal business operations.
- Users should not be able to indefinitely pause updates.
- Users can manually check for available updates.
- Default notifications provide users with Windows Update status information.

## 5. Deadline Settings

| Setting | Recommended Configuration |
|---|---|
| Use deadline settings | Allow |
| Deadline for feature updates | 7 days |
| Deadline for quality updates | 3 days |
| Grace period | 2 days |
| Auto reboot before deadline | No |

### Configuration rationale

Deadlines help ensure that devices install required updates within an established timeframe.

- **Feature update deadline:** Allows seven days for installation.
- **Quality update deadline:** Allows three days for installation of security and quality updates.
- **Grace period:** Provides two additional days before enforcement.
- **Automatic restart:** Configured to No to avoid restarting devices before the deadline.

Actual restart behavior depends on the Windows Update policy and applicable deadline enforcement settings.

## 6. Deployment Strategy

Updates should be deployed in stages to minimize operational disruption.

| Group | Purpose | Deployment |
|---|---|---|
| IT-Pilot-Devices | Initial testing and validation | First |
| Canada-Production-Devices | General employee devices | After pilot validation |
| Canada-Critical-Devices | Operationally sensitive devices | Controlled deployment |

### Deployment procedure

1. Assign the Windows Update Ring to the IT pilot group.
2. Monitor installation status and device compatibility.
3. Investigate failed updates and unexpected behavior.
4. Validate critical business applications.
5. Expand deployment to Canadian production devices.
6. Monitor update compliance through Intune.

## 7. Monitoring and Maintenance

IT administrators should periodically review:

- Windows Update installation status.
- Devices with pending updates.
- Failed or unsuccessful installations.
- Devices that have not checked in with Intune.
- Windows 11 compatibility.
- Unexpected restarts and update-related incidents.

Recommended monitoring location:

**Microsoft Intune Admin Center → Devices → Windows → Windows updates**

## 8. Important Considerations

- Feature update deferrals and Windows Update Ring settings should be coordinated with any separate Feature Updates policies.
- Windows 11 upgrades require compatible hardware and appropriate licensing.
- Driver updates should be tested where hardware compatibility is important.
- Critical production systems may require separate deployment policies.
- Update deadlines should be validated in a pilot environment before organization-wide deployment.
- Windows Update Ring policies do not replace endpoint security, compliance policies, or backup procedures.

## 9. Policy Summary

The recommended configuration establishes a controlled Windows Update process for Canadian company-managed devices.

The approach prioritizes timely security updates, controlled feature upgrades, predictable installation behavior, and staged deployment to reduce operational risks.

**Policy owner:** IT Department  
**Management platform:** Microsoft Intune  
**Target environment:** Canada  
**Review frequency:** Every 6 months or following significant changes to Microsoft's Windows Update management capabilities.
