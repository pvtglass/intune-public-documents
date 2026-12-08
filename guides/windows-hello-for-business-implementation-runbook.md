# Windows Hello for Business

Implementation and Validation Runbook

Reusable administrator guide · Microsoft Intune and Windows · November 2026

**Author:** William Glass · Founder & President · Veri-Tech, Inc.

## Contents

- [Purpose](#purpose)
- [1. Understand the deployment choices](#1-understand-the-deployment-choices)
- [2. Prerequisites and design checklist](#2-prerequisites-and-design-checklist)
- [3. Configure Windows Hello for Business in Intune](#3-configure-windows-hello-for-business-in-intune)
- [4. Validate a pilot device](#4-validate-a-pilot-device)
- [5. Migrating from Group Policy to Intune](#5-migrating-from-group-policy-to-intune)
- [6. Troubleshooting quick reference](#6-troubleshooting-quick-reference)
- [7. Production rollout and operational handoff](#7-production-rollout-and-operational-handoff)
- [8. Implementation record template](#8-implementation-record-template)
- [9. Official Microsoft references](#9-official-microsoft-references)

## Purpose

A practical, customer-shareable guide for planning, configuring, piloting, troubleshooting, and rolling out Windows Hello for Business (WHfB). Follow the branch that matches your identity architecture. This runbook does not assume any organization-specific PIN, biometric, or trust-model decision.

### Who should use this

Endpoint administrators, identity administrators, security teams, and service desk leads implementing WHfB on supported Windows 10/11 devices.

### At a glance

| Phase | Outcome |
|----|----|
| 1\. Assess | Select join state, trust model, and requirements |
| 2\. Prepare | Confirm device, identity, network, and recovery prerequisites |
| 3\. Configure | Create a scoped Intune WHfB policy |
| 4\. Pilot | Verify enrollment, sign-in, and resource access |
| 5\. Expand | Roll out in waves with monitoring and rollback controls |

## 1. Understand the deployment choices

Windows Hello for Business uses a device-bound cryptographic credential unlocked with a PIN or biometric gesture. The PIN is local to the device, not the user’s account password.

| Scenario | Implementation consideration |
|----|----|
| Microsoft Entra joined; cloud resources | Configure WHfB with Intune; verify Entra sign-in and application access. |
| Microsoft Entra joined or hybrid joined; on-prem AD resources | Evaluate cloud Kerberos trust (often the simpler hybrid approach) and validate domain prerequisites. |
| Existing key trust or certificate trust | Inventory the existing trust architecture; migration is a separate planned change. |
| Domain-joined only / specialized legacy requirements | Use the applicable on-premises deployment documentation; do not assume the Intune path applies. |

> **Decision gate:** Confirm the chosen trust model with Identity and Security before enabling users. Cloud Kerberos trust is not a blanket replacement for every certificate-based scenario.

## 2. Prerequisites and design checklist

- Inventory supported Windows editions/builds, join states, TPM capability, Intune enrollment, and current WHfB provisioning status.
- Confirm Microsoft Entra registration and primary refresh token status; for hybrid scenarios validate Active Directory and synchronization prerequisites.
- Determine whether users need on-premises Kerberos SSO, certificate-based authentication, VPN pre-logon, RDP, or other specialized scenarios.
- For cloud Kerberos trust, deploy Microsoft Entra Kerberos for the relevant AD domains and verify domain controller and user eligibility requirements.
- Agree on PIN minimum/maximum length, character rules, TPM requirement, biometrics, PIN recovery, and break-glass/password fallback.
- Review existing user and computer GPOs, Intune policies, enrollment policy, Account protection, security baselines, and custom OMA-URI for conflicting WHfB settings.
- Create dedicated pilot user/device groups and confirm change approval, support coverage, and communication.

## 3. Configure Windows Hello for Business in Intune

Recommended approach for a phased rollout: use a targeted Settings Catalog policy (or the appropriate Endpoint security > Account protection policy). Avoid overlapping configuration sources.

1. Sign in to the Microsoft Intune admin center with a role authorized to manage device configuration.
2. Go to Devices > Configuration > Create > New policy. Select Windows 10 and later and Settings catalog. (Portal labels can change.)
3. Name the policy clearly, for example WHfB - Pilot - Windows, and describe its owner and scope.
4. Add the Windows Hello for Business / PassportForWork settings needed for the approved design, including Use Windows Hello for Business and the applicable PIN, biometric, and hardware requirements.
5. For a cloud Kerberos trust design, configure the relevant Use cloud trust for on-premises authentication setting as documented by Microsoft; do not enable it for unrelated trust models.
6. Assign only the approved pilot group; check exclusions, assignment filters, and user-versus-device targeting.
7. Review and create the policy. Allow devices to check in and review per-setting and device configuration status.

> **Important:** The tenant-wide WHfB enrollment setting is an alternative configuration surface that can affect enrollment behavior and is not the best way to target a small pilot. Verify its state before deployment.

## 4. Validate a pilot device

Use a representative device and a real pilot user. Record evidence before and after changes.

| Test | Expected result / evidence |
|----|----|
| Join and registration | Run dsregcmd /status in the user context; confirm AzureAdJoined, DomainJoined and PRT as applicable. |
| Policy application | Intune shows the targeted policy and no unresolved errors or conflicting settings. |
| Provisioning | User completes WHfB setup using the approved verification method and PIN/biometric options. |
| Local sign-in | Lock/restart and sign in using PIN; test biometric sign-in if enabled. |
| Cloud access | Confirm Microsoft 365 and required SaaS applications work. |
| On-premises access | Test file shares, intranet, and line-of-business apps if required by the trust model. |
| Recovery | Test approved PIN reset/help-desk recovery and documented password fallback. |
| Audit | Capture test results, screenshots, error codes, owner, and go/no-go decision. |

## 5. Migrating from Group Policy to Intune

Treat GPO-to-MDM migration as a controlled change, not a switch in precedence. Microsoft documents WHfB precedence as user GPO, computer GPO, user PassportForWork CSP, then device PassportForWork CSP. MDMWinsOverGP does not override PassportForWork WHfB settings.

1. Export the current GPO and capture gpresult /h, applied registry values, policy scope, and user/device state.
2. Map each current GPO setting to the approved intended behavior and target Intune setting. Resolve mismatches before changing scope.
3. Assign the equivalent Intune configuration to the pilot; verify sign-in and resource access while GPO is still present.
4. Remove only the pilot from the applicable GPO scope through an approved change, refresh policy, and restart if required.
5. Repeat sign-in, resource access, policy-status, and registry checks; investigate lingering (tattooed) settings without deleting keys blindly.
6. Record whether the existing credential was preserved, whether any re-enrollment occurred, and whether expansion is approved.

## 6. Troubleshooting quick reference

| Symptom | What to check first |
|----|----|
| WHfB setup not offered | Policy scope, join state, user eligibility, TPM, dsregcmd /status NGC prerequisites, event logs. |
| Intune reports conflict | Overlapping GPO, enrollment policy, Settings Catalog, Account protection, baseline, or OMA-URI. |
| PIN sign-in works; on-prem SSO fails | Trust model, Entra Kerberos deployment, DC reachability, user eligibility, and tickets. |
| Unexpected PIN reset prompt | Policy differences, user profile/NGC state, credential lifecycle, and device registration. |
| Pilot remains governed by GPO | Effective gpresult, user/device GPO precedence, scope filters, and residual values. |

Useful read-only diagnostics (run on the affected Windows device):

- `dsregcmd /status`
- `gpresult /h "%USERPROFILE%\Documents\WHfB-gpresult.html"`
- Event Viewer > Applications and Services Logs > Microsoft > Windows > User Device Registration > Admin
- Event Viewer > Applications and Services Logs > Microsoft > Windows > HelloForBusiness > Operational (where available)

Collect logs before attempting remediation. Do not delete the NGC folder or reset credentials as a routine first step.

## 7. Production rollout and operational handoff

- Approve pilot results with Endpoint, Identity, and Security owners.
- Expand in manageable waves by device/user cohort, geography, and support readiness.
- Publish end-user setup and PIN-reset instructions, with accessibility and biometric alternatives.
- Monitor Intune policy status, enrollment failures, authentication issues, and help-desk tickets after each wave.
- Maintain a rollback path: pause assignments and restore the approved previous configuration where supported; credential changes may require separate recovery.
- Document final owners, policy names, trust model, exception process, and support escalation path.

## 8. Implementation record template

| Field | Record |
|----|----|
| Tenant / environment | |
| Join state / trust model | |
| Security approver / Identity owner | |
| Intune policy / pilot group | |
| Existing GPO(s) / conflicting sources | |
| Pilot devices and users | |
| Tests passed / exceptions | |
| Rollback / recovery plan | |
| Change approval / rollout date | |

## 9. Official Microsoft references

- [Configure Windows Hello for Business](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/configure)
- [Cloud Kerberos trust deployment](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust)
- [Troubleshoot device registration with dsregcmd](https://learn.microsoft.com/en-us/entra/identity/devices/troubleshoot-device-dsregcmd)
- [Windows Hello for Business in Intune](https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-hello)
- [PassportForWork CSP](https://learn.microsoft.com/en-us/windows/client-management/mdm/passportforwork-csp)

Note: Validate Microsoft Learn guidance and Intune portal labels against the current tenant before applying production changes.
