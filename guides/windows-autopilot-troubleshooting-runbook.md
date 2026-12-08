# Windows Autopilot Troubleshooting Runbook

Basic evidence collection and isolation workflow

Operational guidance based exclusively on official Microsoft documentation

Version 1.0 · September 2026

**Author:** William Glass · Founder & President · Veri-Tech, Inc.

## Contents

- [Purpose and scope](#purpose-and-scope)
- [Quick triage workflow](#quick-triage-workflow)
- [1. Capture the incident record](#1-capture-the-incident-record)
- [2. Confirm prerequisites and connectivity](#2-confirm-prerequisites-and-connectivity)
- [3. Collect diagnostics during OOBE](#3-collect-diagnostics-during-oobe)
- [4. Collect diagnostics after sign-in](#4-collect-diagnostics-after-sign-in)
- [5. Validate Microsoft Entra device state](#5-validate-microsoft-entra-device-state)
- [6. Review Event Viewer evidence](#6-review-event-viewer-evidence)
- [7. Analyze Enrollment Status Page issues](#7-analyze-enrollment-status-page-issues)
- [8. Review Intune Management Extension evidence](#8-review-intune-management-extension-evidence)
- [9. Review Windows Autopilot device preparation](#9-review-windows-autopilot-device-preparation)
- [10. Compare a slow deployment with a successful deployment](#10-compare-a-slow-deployment-with-a-successful-deployment)
- [11. Evidence package for Microsoft Support](#11-evidence-package-for-microsoft-support)
- [Official Microsoft references](#official-microsoft-references)

## Purpose and scope

This runbook provides a repeatable first-response process for Windows Autopilot and Windows Autopilot device preparation issues. It focuses on preserving evidence, identifying the affected provisioning stage, collecting Microsoft-supported diagnostics, and preparing a complete escalation package. It does not replace Microsoft Support or product-specific design documentation.

> **Important:** Use the section that matches the deployment technology. Classic Windows Autopilot can use the Enrollment Status Page (ESP). Windows Autopilot device preparation has a different architecture and provides its own deployment reporting and monitoring experience.

## Quick triage workflow

| Step | Action | Output |
|----|----|----|
| 1 | Identify the deployment method | Classic Autopilot, pre-provisioning, self-deploying, or Autopilot device preparation |
| 2 | Record the exact symptom and stage | Screen, error code, timestamp, and last successful checkpoint |
| 3 | Preserve evidence before reset | Screenshots, serial number, user UPN, diagnostic archive, and relevant logs |
| 4 | Validate identity and enrollment state | dsregcmd output and MDM enrollment evidence |
| 5 | Review workload-specific evidence | ESP, application, policy, script, or device preparation report |
| 6 | Compare against a successful deployment | First timestamp or component where behavior diverges |
| 7 | Escalate with a complete evidence package | Reproduction steps, UTC time, device identifiers, logs, and correlation IDs |

## 1. Capture the incident record

Before restarting, resetting, or reimaging the device, record the following:

- Device serial number and device name, if assigned
- Windows edition, version, and build
- Deployment scenario and join type
- User principal name used during OOBE, if applicable
- Date and time in UTC
- Network type and location
- Exact screen, phase, status text, and error code
- Screenshot or photograph of the displayed error
- Whether the issue reproduces on another device or network

Microsoft describes the Autopilot flow as network establishment, profile download, authentication where applicable, Microsoft Entra join, automatic MDM enrollment, and settings application. Use these checkpoints to establish the first point of failure.

## 2. Confirm prerequisites and connectivity

Validate that the device and deployment meet the documented requirements for the selected Autopilot scenario. Confirm that required Microsoft services are reachable and that DNS and time synchronization are functioning.

1. Confirm the device runs a supported Windows version for the selected scenario.
2. Confirm the intended Autopilot profile or device preparation policy is assigned.
3. Confirm the user is licensed and included in automatic MDM enrollment scope when user authentication is required.
4. Confirm DNS can resolve required internet names.
5. Confirm Network Time Protocol access to time.windows.com over UDP port 123.
6. Confirm Intune, Microsoft Entra ID, Windows Autopilot, Windows Update, Microsoft Store, and other required service endpoints are not blocked.

> **Microsoft guidance:** Windows Autopilot contacts the deployment service after network connectivity is established. Microsoft lists ztd.dds.microsoft.com and login.live.com among the Autopilot service URLs and directs customers to the Intune network endpoints documentation for Intune connectivity requirements.

## 3. Collect diagnostics during OOBE

On a non-S mode device in OOBE, press Shift+F10 to open Command Prompt. Save the archive to a location that can be copied from the device.

### Classic Autopilot, user-driven

```cmd
mdmdiagnosticstool.exe -area Autopilot -cab C:\Diagnostics\Autopilot.cab
```

### Self-deploying or pre-provisioned physical device

```cmd
mdmdiagnosticstool.exe -area "Autopilot;TPM" -cab C:\Diagnostics\Autopilot-TPM.cab
```

### Broader MDM and provisioning collection

```cmd
mdmdiagnosticstool.exe -area "DeviceEnrollment;DeviceProvisioning;Autopilot" -zip "C:\Users\Public\Documents\MDMDiagReport.zip"
```

Copy the resulting CAB or ZIP to approved storage before resetting the device. Microsoft states that the archive can include MDM configuration reports, registry data, event logs, provisioning traces, and Autopilot traces.

## 4. Collect diagnostics after sign-in

On a managed Windows device:

1. Open Settings.
2. Select Accounts > Access work or school.
3. Select the connected work or school account, then select Info.
4. At the bottom of the page, select Create report, then select Export.
5. Open `C:\Users\Public\Documents\MDMDiagnostics` to retrieve the report.

For a remote collection from Intune, open the device record in the Microsoft Intune admin center and use Collect diagnostics. Microsoft documents platform, role, and network prerequisites for this remote action.

## 5. Validate Microsoft Entra device state

Run dsregcmd from the device under the affected user context. Microsoft recommends running the utility as a domain user account when interpreting user-related state.

```cmd
dsregcmd /status
dsregcmd /status > C:\Diagnostics\dsregcmd-status.txt
```

### Review these sections

**Device State:** For Microsoft Entra joined devices, AzureAdJoined is YES and DomainJoined is NO. For Microsoft Entra hybrid joined devices, AzureAdJoined and DomainJoined are both YES.

**Device Details:** Confirm DeviceId, TenantId or tenant details, certificate information, and DeviceAuthStatus. Microsoft documents SUCCESS when the device is present and enabled in Microsoft Entra ID.

**SSO State:** After user sign-in, review AzureAdPrt. If AzureAdPrt is NO, use Microsoft PRT troubleshooting guidance.

**Tenant details:** Confirm the tenant and MDM URLs correspond to the intended environment.

> **Scope note:** dsregcmd validates registration and authentication state. It does not by itself confirm that every Autopilot application, policy, or ESP workload completed.

## 6. Review Event Viewer evidence

Open Event Viewer and correlate events with the recorded UTC troubleshooting window.

| Log | Use |
|----|----|
| Applications and Services Logs > Microsoft > Windows > DeviceManagement-Enterprise-Diagnostics-Provider > Admin | Primary MDM enrollment and management events. |
| Applications and Services Logs > Microsoft > Windows > ModernDeployment-Diagnostics-Provider > Autopilot | Autopilot profile and deployment events. |
| Applications and Services Logs > Microsoft > Windows > Provisioning-Diagnostics-Provider > Admin | Provisioning and ESP-related information, including application failures or timeouts. |
| Applications and Services Logs > Microsoft > Windows > AAD > Operational | Microsoft Entra authentication and registration evidence when present. |

Export relevant logs as EVTX files. Preserve the original timestamps and include the device serial number in the exported file names.

## 7. Analyze Enrollment Status Page issues

The ESP tracks applications, security policies, certificates, and network connections before first desktop access. Microsoft recommends collecting information about the received ESP settings and the applications and policies tracked at each stage.

1. Identify whether the device is in Device preparation, Device setup, or Account setup.
2. Record the exact substatus, error code, and timeout screen.
3. If the ESP policy exposes Collect logs, select it and copy the logs to USB storage.
4. Review MdmDiagReport_RegistryDump.reg as text. Do not import the file into the registry.
5. Locate the enrollment FirstSync data under `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Enrollments\{EnrollmentGUID}\FirstSync`.
6. Review provisioning and MDM event logs for application failures, policy timeouts, and unexpected restarts.

> **Before reset:** Preserve the CAB or ZIP, screenshots, timestamps, and event logs before resetting or reimaging the device.

## 8. Review Intune Management Extension evidence

When Win32 applications, PowerShell scripts, remediations, custom compliance settings, or supported Microsoft Store applications are involved, review the Intune Management Extension. Microsoft states that IME installs automatically when a supported workload is assigned and prerequisites are met.

Default client log location:

```text
C:\ProgramData\Microsoft\IntuneManagementExtension\Logs
```

Use IntuneManagementExtension.log as the main client log. Microsoft also documents using the local agent logs and Intune troubleshooting views when investigating Win32 application delivery. Correlate the log timestamps with the ESP or device preparation stage and the affected application or script.

## 9. Review Windows Autopilot device preparation

For Windows Autopilot device preparation, use the built-in deployment report instead of classic ESP analysis as the primary monitoring surface.

1. Sign in to the Microsoft Intune admin center.
2. Select Devices > Monitor.
3. Open Windows Autopilot device preparation deployments.
4. Select the affected device.
5. Review deployment status, last reported phase, deployment time, user principal name, applied policy, application status, and PowerShell script status.
6. For a failed deployment, download diagnostics when available in the deployment details.

Microsoft documents near real-time reporting for policy installation, script installation, and application installation. Compare the failed or slow deployment with a successful deployment to identify the first differing phase or workload.

## 10. Compare a slow deployment with a successful deployment

Use the same evidence categories for both devices and identify the first point where the timelines diverge.

| Checkpoint | Slow device | Successful device |
|----|----|----|
| Network connected | Time / result: | Time / result: |
| Autopilot profile received | Time / result: | Time / result: |
| User authenticated | Time / result: | Time / result: |
| Microsoft Entra join completed | Time / result: | Time / result: |
| MDM enrollment completed | Time / result: | Time / result: |
| ESP/device preparation started | Time / result: | Time / result: |
| Required application or script started | Time / result: | Time / result: |
| Desktop reached | Time / result: | Time / result: |

## 11. Evidence package for Microsoft Support

- Tenant ID and affected user UPN
- Device serial number, device name, Microsoft Entra device ID, and Intune device ID
- Deployment scenario and profile or policy name
- Windows edition, version, and build
- UTC reproduction date and time
- Exact error text, error code, request ID, or correlation ID
- Screenshots of the failure
- MDM diagnostics CAB or ZIP
- Exported EVTX files
- dsregcmd /status output
- Relevant Intune Management Extension logs
- Device preparation deployment report details, when applicable
- Clear reproduction steps and comparison with a successful device

Microsoft Support can use correlation information and the preserved diagnostic package to investigate service-side and device-side evidence. Remove credentials and unrelated sensitive content before transferring files through the approved support channel.

## Official Microsoft references

- [Windows Autopilot documentation](https://learn.microsoft.com/en-us/autopilot/)
- [Windows Autopilot troubleshooting FAQ](https://learn.microsoft.com/en-us/autopilot/troubleshooting-faq)
- [Windows Autopilot requirements](https://learn.microsoft.com/en-us/autopilot/requirements)
- [Troubleshoot the Enrollment Status Page](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/device-enrollment/understand-troubleshoot-esp)
- [Windows Autopilot Enrollment Status Page](https://learn.microsoft.com/en-us/autopilot/enrollment-status)
- [Collect MDM logs](https://learn.microsoft.com/en-us/windows/client-management/mdm-collect-logs)
- [Troubleshoot devices by using dsregcmd](https://learn.microsoft.com/en-us/entra/identity/devices/troubleshoot-device-dsregcmd)
- [Troubleshoot Microsoft Entra device registration and Windows Autopilot](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/device-enrollment/azure-ad-device-registration-autopilot)
- [Intune Management Extension for Windows](https://learn.microsoft.com/en-us/intune/device-management/tools/management-extension-windows)
- [Troubleshoot Win32 apps in Microsoft Intune](https://learn.microsoft.com/en-us/intune/app-management/deployment/troubleshoot-win32)
- [Device action: Collect diagnostics](https://learn.microsoft.com/en-us/intune/device-management/actions/collect-diagnostics)
- [Windows Autopilot device preparation overview](https://learn.microsoft.com/en-us/autopilot/device-preparation/overview)
- [Windows Autopilot device preparation reporting and monitoring](https://learn.microsoft.com/en-us/autopilot/device-preparation/reporting-monitoring)
- [Windows Autopilot device preparation troubleshooting FAQ](https://learn.microsoft.com/en-us/autopilot/device-preparation/troubleshooting-faq)
- [Windows Autopilot device preparation known issues](https://learn.microsoft.com/en-us/autopilot/device-preparation/known-issues)
