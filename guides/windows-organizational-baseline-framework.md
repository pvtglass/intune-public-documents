# Windows Organizational Baseline Framework

**Purpose:** Guide for defining the minimum state for every managed Windows device during the move from Configuration Manager and Group Policy to Microsoft Intune

Client-neutral reference framework · Windows endpoint modernization

**Author:** William Glass · Founder & President · Veri-Tech, Inc.

Author’s note: This framework includes practitioner guidance based on endpoint migration experience. It is not an official Microsoft migration methodology. Validate all recommendations against current product documentation and organizational requirements.

![Windows Endpoint Baseline Lifecycle: five stages (Define, Document, Implement, Validate, Maintain) with a continuous improvement loop. Security defines what and why; operations determines how and provides proof.](images/windows-endpoint-baseline-lifecycle.png)

## Contents

- [Purpose](#purpose)
- [What the baseline is, and is not](#what-the-baseline-is-and-is-not)
- [Roles and responsibilities](#roles-and-responsibilities)
- [Guiding principles](#guiding-principles)
- [Start from requirements, not from Group Policy](#start-from-requirements-not-from-group-policy)
- [Security Requirements Register: Framework Mapping, Ownership, and Audit Evidence](#security-requirements-register-framework-mapping-ownership-and-audit-evidence)
- [Standard Operating Procedures: Creation, Version Control, and Recovery](#standard-operating-procedures-creation-version-control-and-recovery)
- [The six-step process](#the-six-step-process)
- [Step 1: Define security requirements, then map and rank security policies and applications](#step-1-define-security-requirements-then-map-and-rank-security-policies-and-applications)
- [Step 2: Inventory and rank productivity policies and applications](#step-2-inventory-and-rank-productivity-policies-and-applications)
- [Step 3: Review top security items and decide where each lives](#step-3-review-top-security-items-and-decide-where-each-lives)
- [Step 4: Review top productivity items and decide where each lives](#step-4-review-top-productivity-items-and-decide-where-each-lives)
- [Step 5: Document the baselines and build the pilot](#step-5-document-the-baselines-and-build-the-pilot)
- [Step 6: Validate, resolve conflicts and confirm compliance](#step-6-validate-resolve-conflicts-and-confirm-compliance)
- [After the baseline](#after-the-baseline)
- [Documentation and change management](#documentation-and-change-management)
- [Sign-off](#sign-off)

## Purpose

Organizations transitioning Windows device management from Group Policy and Configuration Manager to Microsoft Intune often have legacy settings that have accumulated over time. Migrating every setting one-to-one can carry outdated configurations into Intune and make future cleanup harder.

This framework replaces a single all-at-once migration with a staged approach. The team first defines an organizational baseline: *the bare-minimum security and productivity configuration every managed Windows device must have before a user signs in.* That baseline is built and proven on a pilot. Additional policies and applications are then layered on at a controlled pace. This gets cloud-managed devices to a working, compliant state faster and gives security and operations a shared, documented starting point.

## What the baseline is, and is not

| The baseline is | The baseline is not |
|----|----|
| The minimum configuration every managed Windows device needs to meet security requirements | Every setting security would prefer to have |
| The minimum apps and settings people need to do their jobs | Department-specific or role-specific apps and settings |
| Driven by audit, regulatory, cyber-insurance and internal policy requirements | A copy of today's Group Policy objects |
| Documented, owned and signed off by operations and security | A one-time project that is never revisited |

## Roles and responsibilities

| Role | Responsibility | Responsible role |
|----|----|----|
| Security team | Defines security requirements, ranks security items, approves the security baseline | Designated security stakeholders |
| Operations / endpoint team | Inventories policies and apps, ranks productivity items, builds and pilots policies | Designated endpoint operations stakeholders |
| Group Policy owner | Explains what each GPO is meant to do and where it applies today | Designated Group Policy administrator |
| Change management | Ensures every change is ticketed, approved and recorded | All participating teams |
| Technical advisor | Guidance on Intune policy placement and migration method | Assigned internal or partner advisor |

## Guiding principles

- Migrate outcomes, not settings. For each item, ask what it is meant to achieve and whether a modern Intune control achieves it better.

- Security first, then productivity. Security-critical items define the floor; productivity items make the device usable.

- One source of truth per setting. A device should get each setting from exactly one place, never from both Group Policy and Intune, or from two Intune policies.

- Pilot before production. Every baseline change is proven on test devices and test groups before it reaches users.

- Document as you go. Every decision, owner and exception is recorded at the time it is made, not reconstructed later.

- Change management throughout. Every policy creation, assignment change and retirement goes through the organization’s change process.

## Start from requirements, not from Group Policy

Reviewing every GPO and asking what security compliance control each setting fulfills is not the best way to set a baseline. Working from the existing settings outward means the baseline is shaped by whatever happened to be configured years ago, not by what the organization is actually required to meet. It also makes gaps easy to miss: a required control that no GPO covers today will never show up in a review of GPOs.

The better approach starts with the security team. Security first defines the controls the organization is required to satisfy, explicitly identifying the source framework or obligation and the applicable control identifier for each requirement (for example, NIST, CIS Controls, or SOC 2 Trust Services Criteria, as applicable). The security team must distinguish mandatory requirements from recommended hardening or preferences, with a documented rationale and approving owner. Operations then maps existing policies to those requirements. A required control with no matching implementation is a gap to close; a setting with no justified requirement is a candidate for review or retirement.

This list of required controls should already exist. If the organization follows security frameworks and undergoes audits, the required controls are documented in those frameworks, audit findings, cyber-insurance requirements and internal security standards. Those are the essential baseline requirements, and the work starts there.

**Controlled security requirements register.** Security must publish the approved requirements in a version-controlled document or register hosted in managed storage with role-based access control (RBAC). Both security and operations must have appropriate visibility; editing, approval, and evidence access should follow least privilege. Record the document owner, version, approval date, change history, and review cadence. Changes to requirements should be reviewed and approved rather than silently overwriting prior decisions.

Each requirement should include its unique ID, mandatory-versus-recommended classification, framework or obligation name and exact control reference (including version where relevant), control objective, applicability, priority, security owner, and approval status. SOC 2 is an attestation framework, so cite the applicable Trust Services Criteria rather than treating “SOC 2” alone as a control identifier. Requirements based solely on internal policy or contractual obligations should identify those sources explicitly.

## Security Requirements Register: Framework Mapping, Ownership, and Audit Evidence

**Purpose and required handoff.** Before operations builds or migrates any security configuration, the security team must hand down an approved, version-controlled security requirements register. This is a living control-by-control record, not an informal wish list or a static GPO export. It establishes which security outcomes are mandatory, why they are mandatory, who approved them, how operations implemented them (once the migration is complete), and where proof can be retrieved later.

### Identify the specific framework and control

For each requirement, security must cite the exact framework, edition or version, control identifier, control objective, and applicability. Examples of references to evaluate include NIST SP 800-53 Rev. 5 (for example AC-2 Account Management or CM-6 Configuration Settings), NIST Cybersecurity Framework 2.0 (for example PR.PS-01 configuration management), CIS Controls v8 (for example Control 4 Secure Configuration of Enterprise Assets and Software), applicable CIS Benchmarks and recommendation IDs, and SOC 2 Trust Services Criteria (for example CC6.1 logical access controls). SOC 2 is an attestation context; cite the relevant Trust Services Criterion rather than labeling a setting simply 'SOC 2 compliant.' These are illustrative references, not a claim that any one Intune setting independently satisfies the entire control. The security team must confirm the exact mapping for the organization's chosen framework and scope.

Security must mark each entry Mandatory, Risk-accepted exception, or Recommended/desired. A 'must have' requires a documented source: applicable law, contract, audit commitment, approved internal policy, risk treatment, or adopted framework obligation. A preference without such justification must not be presented to operations as a compliance mandate. Security records the risk rationale, affected systems, scope, priority, owner, approver, and any exception expiration date. Operations can challenge ambiguous mappings; security decides and documents the final requirement.

### Controlled storage and shared accountability

Host the register in organization-managed storage with version history, access logging, retention and recovery controls, and role-based access control (RBAC). Security and operations must both be able to view the current approved register. Security owns and approves requirement text, framework mappings, applicability, exceptions, and acceptance criteria. Operations owns implementation details, evidence references, deployment status, and SOP links. Apply least-privilege edit permissions and retain prior approved versions so neither team can silently alter the history.

### Required fields for every control

At minimum, each row or record contains: unique requirement ID; framework name/version and exact control ID; control objective; mandatory versus recommended classification and justification; applicability and affected device scope; security owner and approval date; implementation owner; implementation status; precise Intune policy/profile name and administrative location; setting name, configured value, assignment and exclusions; associated change-ticket number/link; dated validation method and outcome; evidence links to screenshots, configuration exports, reports or device-level results; security verification or acceptance; exception and remediation details where applicable; and a link to the version-controlled SOP. Keep the implementation and proof fields directly adjacent to the corresponding requirement, not in an unrelated spreadsheet that must be reconciled manually.

### Illustrative control-to-evidence record (Example)

**Requirement SEC-001:** Encrypt managed Windows endpoint storage.

**Framework mapping:** NIST SP 800-53 SC-28 Protection of Information at Rest; evaluate any applicable CIS Benchmark recommendation and contractual requirement.

**Classification:** Mandatory only when supported by the organization's approved obligation or policy.

**Security handoff:** Define scope, approved encryption standard, recovery-key handling and acceptance criteria.

**Operations implementation:** Intune admin center \> Endpoint security \> Disk encryption; record the exact BitLocker policy, encryption settings, assignments and exclusions.

**Change:** CHG-EXAMPLE-001.

**Evidence:** Link the approved change, Intune configuration export, dated device encryption and recovery-key escrow verification, and validation results.

**SOP:** SOP-WIN-BITLOCKER, with current version and storage link.

**Security acceptance:** Reviewer, date, status and any approved exception.

*This is an illustrative record, not proof of compliance or a prescribed setting value.*

### How this simplifies future audits

When an auditor requests evidence for a specific NIST, CIS, SOC 2, internal-policy, or contractual control, security can filter the register by framework and control ID and immediately retrieve the approved requirement, implementation owner, deployed setting and scope, change approval, dated technical proof, exception history, and SOP. Operations should not have to reconstruct which policy was configured or search old tickets and screenshots. Version history establishes what was approved and implemented during a particular audit period; dated evidence helps demonstrate operation rather than configuration intent alone. Security reviews evidence sufficiency and applicability before presenting it to an auditor. A green Intune status or screenshot alone does not prove an entire framework control is met.

## Standard Operating Procedures: Creation, Version Control, and Recovery

**Mandatory documentation at creation.** Operations must create an SOP for every new or materially changed Intune setting, policy, application deployment, or related configuration when it is created, before production handoff. An SOP is not an optional cleanup task after migration. Each SOP is the durable operational record that allows another administrator to understand, validate, maintain, troubleshoot, roll back, and recover the configuration without relying on the person who originally implemented it.

### Minimum SOP contents

Each SOP must record a unique document ID and title; version, author, technical owner, reviewer, approval and revision history; business and technical purpose; linked security requirement and framework/control ID where applicable; Intune administrative path, exact policy/profile name, settings and configured values; target groups, assignments, exclusions and dependencies; prerequisites and permissions; step-by-step creation and modification procedure; validation commands or checks and expected outcomes; monitoring and troubleshooting guidance; related change ticket; rollback procedure; recovery or re-creation procedure; and links to approved configuration exports, scripts and supporting evidence. Include a tested recovery sequence when the configuration is critical to business continuity.

### Managed storage and lifecycle

Store SOPs in centrally managed, RBAC-controlled storage with version history, backup or retention safeguards, and access for authorized production/operations and security reviewers. Link the current approved SOP directly from the corresponding control register row and change ticket. Require SOP review and version updates with every material policy or assignment change, and record who approved the revision. Retain historical versions so teams can understand past production states and support audits.

### Operational continuity and disaster recovery

These SOPs protect the organization when administrators change roles or leave. Production staff can reproduce intended settings, distinguish approved values from accidental drift, and perform routine maintenance consistently. During an outage, tenant rebuild, policy deletion, or other recovery event, the documented dependencies, exports, configuration steps, validation checks and rollback instructions provide a repeatable recovery path. SOP existence supports disaster recovery readiness but does not replace backup, access recovery, or tested recovery exercises; critical procedures should be periodically exercised and updated from the results.

**Completion gate:** A setting should not be marked operationally complete until the change ticket, approved configuration, evidence entry, and version-controlled SOP are linked and accessible to the responsible teams.

## The six-step process

The process starts with the security team. Before anything is inventoried, security defines the controls the organization is required to satisfy, drawn from its security frameworks, audit findings, cyber-insurance and internal standards. Step 1 then maps existing policies and applications to those requirements. Steps 1 and 2 build the inventory. Steps 3 and 4 decide what stays and where it lives. Steps 5 and 6 build, pilot and validate the baseline. Step 2 can run alongside step 1 once security's requirements list exists, and steps 3 and 4 can run in parallel.

| Step | Focus | Output | Owner |
|----|----|----|----|
| 1 | Security defines the required controls first; then find the existing policies and apps that fulfill them, record gaps, and rank by criticality | Required-controls list; security inventory mapped to requirements, in priority order | Security (defines requirements), with operations |
| 2 | Inventory and rank productivity policies and apps | Productivity inventory, in priority order | Operations |
| 3 | Review top security items: keep or retire, and where each lives | Security baseline design | Security |
| 4 | Review top productivity items: keep or retire, and where each lives | Operational baseline design | Operations |
| 5 | Document both baselines and build them for a pilot | Signed-off baselines; pilot policies and apps | Operations and security |
| 6 | Validate delivery, resolve conflicts, confirm compliance | Validated working baseline | Operations and security |

## Step 1: Define security requirements, then map and rank security policies and applications

Start with the security team's list of required controls (see Start from requirements, not from Group Policy). For each required control, find the existing policies, settings and applications that satisfy it today. Then record anything security-related that does not map to a requirement, and rank every item by how critical it is to the organization’s security posture.

### Where to look

- Group Policy objects linked to device OUs, including security options, user rights assignment, audit policy, firewall, BitLocker and Defender settings.

- Group Policy analytics in Intune: import each GPO and export the full setting list, including the settings that are not supported in Intune.

- Configuration Manager: endpoint protection, compliance settings, configuration baselines and any security agents deployed as applications.

- Existing Intune policies: Endpoint security policies, security baselines, compliance policies and settings catalog profiles.

- Security tooling installed on devices, such as the Defender for Endpoint sensor, VPN or Global Secure Access clients, and certificate deployment.

- Requirement sources: audit findings, regulatory and customer requirements, cyber-insurance requirements and internal security standards.

### How to rank

| Tier | Definition | Examples |
|----|----|----|
| Critical | Required by audit, regulation, insurance or policy; device must not be used without it | Disk encryption, antivirus and EDR, firewall, local admin control, credential protection |
| High | Materially reduces risk; expected on every device | Attack surface reduction rules, account lockout, audit logging, update compliance |
| Medium | Hardening that adds defense in depth | Legacy protocol restrictions, additional browser hardening |
| Low or unknown | Purpose unclear, possibly outdated or not functioning | Undock without logon; settings inherited with no known owner |

### Record for each item

Use one inventory workbook for steps 1 to 4 so security and productivity decisions sit side by side. The columns below are the minimum.

The inventory should link to, or serve as, the shared version-controlled security requirements register. Security owns the requirement and control mapping; operations owns the implementation details and evidence for each control. For every requirement, provide fields immediately alongside it for implementation status, exact Intune policy/profile and setting name, configured value and assignment scope, location or administrative path, change-ticket link or number, evidence links (such as screenshots, reports, exports, or validation results), implementation owner, validation date, and version-controlled SOP link. Where a control is not applicable, not yet implemented, or met by a compensating control, record the rationale and security approval.

| Column | What to record |
|----|----|
| Item | Setting, policy or app name, exactly as it appears in the source |
| Source | GPO name, Configuration Manager object or Intune policy |
| Category | Security or productivity |
| Requirement | The requirement it satisfies, or 'none known' |
| Criticality / priority | Tier and rank within the tier |
| Currently applied? | Confirmed on sample devices, not just configured in the source |
| Decision | Keep, replace with a modern control, or retire (filled in at step 3 or 4) |
| Target location | Where it will live in Intune (filled in at step 3 or 4) |
| Owner, ticket, status | Decision owner, change ticket number and colour-coded status |

Confirm what is actually applied, not only what is configured. Compare the Group Policy export with results from a sample of devices (gpresult, registry reads or a script) so the team does not migrate settings that never took effect.

## Step 2: Inventory and rank productivity policies and applications

Repeat step 1 for everything that exists so people can do their jobs, rather than for security. Productivity items are the configurations and applications a device needs for a user to work on day one.

- Core applications: Microsoft 365 Apps, browser, line-of-business apps, printing and any app every user needs.

- User experience settings: time zone, regional settings, drive mappings, Wi-Fi and VPN profiles, OneDrive Known Folder Move, Start and taskbar layout.

- Operational settings: update rings and restart behavior, power settings, remote support tools.

- Rank by impact on work: Essential (no one can work without it), Common (most users need it), Role-specific (one team or site), Legacy (no clear current need).

Role-specific apps and settings stay out of the baseline. They are added after the baseline is proven, as described under After the baseline.

## Step 3: Review top security items and decide where each lives

Work down the security list from the top. For each item, answer two questions: is it still needed, and if so, where should it live in Intune?

### Is it still needed?

- Is there a current requirement behind it? If not, flag it for retirement with security's approval.

- Is it still effective, or has a modern control replaced it? For example, a legacy logon restriction may be superseded by Conditional Access and modern identity.

- Is it actually applied today? A setting that has never worked is a candidate to retire, not migrate.

### Where should it live?

Intune often offers more than one place to configure the same control. Choose one place per setting using the guide below, and record the choice in the inventory.

| Intune location | Use it for | Illustrative example |
|----|----|----|
| Security baselines (Windows, Defender for Endpoint, Edge) | The broad Microsoft-recommended hardening set; start here and adjust | Windows security baseline as the core of the security baseline |
| Endpoint security policies | Focused security workloads: antivirus, disk encryption, firewall, EDR, attack surface reduction, account protection, EPM | BitLocker, ASR rules, Defender onboarding, local admin group membership |
| Compliance policies | Defining what a compliant device is, for Conditional Access | Encryption required, minimum OS version, Defender risk level |
| Settings catalog | Specific settings not covered above, including most migrated Group Policy | User rights and security options not in a baseline |
| Administrative templates / imported ADMX | Third-party or legacy ADMX-based settings | Line-of-business app policies |
| Remediations or custom configuration | The rare setting with no native Intune control | Registry values with no CSP equivalent |

Decide placement before building. If a setting is put in a settings catalog profile now and the security baseline is applied later, the two will overlap and every conflict must be found and resolved by hand.

## Step 4: Review top productivity items and decide where each lives

Apply the same review to the productivity list: confirm each item is still needed for people to work, retire what is not, and choose one Intune location.

| Item type | Typical Intune location |
|----|----|
| Core applications | Win32 or Microsoft 365 Apps deployments, assigned as Required to the baseline groups |
| Update behavior | Windows Autopatch, or update rings where Autopatch is not used |
| Wi-Fi, VPN and certificates | Configuration profiles for Wi-Fi, VPN and certificates |
| Device and user experience settings | Settings catalog |
| Scripts and fix-ups | Platform scripts or Remediations |

## Step 5: Document the baselines and build the pilot

### Document and approve

- Write up the security baseline and the operational baseline: every item, its requirement, its Intune location and its owner.

- Record items retired and why, so the decision can be audited later.

- Obtain sign-off from both the operations team and the security team (see Sign-off below) before any production rollout.

### Build for the pilot

- Create device-based pilot groups containing IT test devices first, then a small group of pilot users.

- Build the policies and app assignments in the locations chosen in steps 3 and 4. Name each policy so its origin is clear, for example `GPO_<original GPO name>` for migrated policy.

- For co-managed devices, confirm the relevant co-management workloads (such as Device configuration and Endpoint Protection) are set to Pilot Intune for the pilot collection; otherwise Intune policy will not take effect.

- Exclude pilot devices from the Group Policy objects being replaced, or use GPO security filtering, so each setting comes from one source.

- Raise a change ticket for each build and assignment.

- At the time each setting or policy is created, operations must create its standard operating procedure (SOP) and store it in managed, RBAC-controlled, version-controlled storage. The SOP should describe purpose and linked control, configuration values, assignments and dependencies, implementation and verification steps, change and rollback procedures, operational ownership, and recovery or re-creation instructions. Link the SOP from the shared control register and related change ticket.

## Step 6: Validate, resolve conflicts and confirm compliance

- Confirm each policy reports Succeeded per device and per setting, not only at the policy level.

- Review Intune policy conflicts and errors and resolve each one so a single policy owns each setting.

- Check sample devices directly for Group Policy or Configuration Manager settings still applying (gpresult, registry, Configuration Manager client).

- Confirm devices report compliant and meet the security requirements in the baseline: encryption, antivirus and EDR status, firewall and baseline compliance.

- Confirm users can do their jobs: core apps install and run, printing and network access work, updates install without disruption.

- Record results and close the change tickets for the pilot phase.

- For each security control, update the shared register with the implemented setting and location, ticket reference, validation result, dated evidence link, and security review or acceptance. Evidence should be retained under appropriate RBAC and retention controls so auditors can trace each obligation to its implementation and proof without rebuilding the record later.

At this point, the pilot should establish a working organizational baseline for Windows. What is in the pilot is enough for work to be performed on cloud-managed devices while meeting the minimum security requirements.

## After the baseline

With a proven baseline in place, add the remaining policies and applications at a controlled pace: role-specific apps, department settings and lower-priority hardening. Each addition goes through the same review, pilot and validation cycle and the same change process. Expand the baseline from the pilot to production in rings, IT first, then early adopters, then broad deployment.

This reaches a working pilot far sooner than migrating everything in one step, and every later addition builds on a foundation that security and operations have both approved.

## Documentation and change management

- Keep the inventory workbook current: every decision, owner, change ticket and status, colour-coded as items move from open to done.

- Use the organization’s change management process for every policy creation, assignment change, GPO unlink and retirement.

- Add a short description to each Intune policy that names its source and change ticket.

- Maintain one governed, version-controlled security requirements and evidence register accessible to security and operations through RBAC-controlled managed storage. Security is accountable for defining and approving each requirement and framework/control citation; operations is accountable for recording its technical implementation, change ticket, proof, and current status. Preserve approval and revision history for audit traceability.

- Create and version-control an SOP when each setting is created, not after rollout. Store SOPs in managed storage, link them to the control register, and update them whenever configuration or ownership changes. These runbooks enable consistent production support, knowledge transfer when staff leave, and documented restoration or disaster recovery of configurations.

- Review the baseline on a regular cadence, for example quarterly, and when Microsoft releases a new security baseline version.

## Sign-off

Both teams sign off once the baselines are determined (end of step 5) and again once the pilot is validated (end of step 6).

| Baseline             | Team       | Name | Date | Signature |
|----------------------|------------|------|------|-----------|
| Security baseline    | Security   |      |      |           |
| Security baseline    | Operations |      |      |           |
| Operational baseline | Operations |      |      |           |
| Operational baseline | Security   |      |      |           |
