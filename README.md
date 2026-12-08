# Intune Public Documents

Practitioner guides for organizations running Windows endpoints on Microsoft Intune: frameworks, runbooks and setup guides written from enterprise deployment experience.

Written and maintained by William Glass, Founder & President, Veri-Tech, Inc.

These are independent practitioner documents, not official Microsoft guidance. Validate every recommendation against current product documentation and your own requirements before acting on it.

## Guides

| Guide | What it covers | Status |
|----|----|----|
| [Windows Organizational Baseline Framework](guides/windows-organizational-baseline-framework.md) | A staged method for defining the minimum security and productivity baseline when moving from Configuration Manager and Group Policy to Intune, including the security requirements register, SOP standards and a six-step process | Published |
| [Windows Hello for Business Implementation Runbook](guides/windows-hello-for-business-implementation-runbook.md) | Planning, configuring, piloting and rolling out Windows Hello for Business with Intune, including Group Policy migration | Published |
| [Windows Autopilot Troubleshooting Runbook](guides/windows-autopilot-troubleshooting-runbook.md) | First-response evidence collection and isolation workflow for Autopilot and Autopilot device preparation | Published |
| [VS Code Setup Guide for Intune and Microsoft Graph Scripting with GitLab](guides/vscode-setup-intune-graph-gitlab.md) | Extensions, team standards and CI checks for PowerShell and Graph work | Published |

## Repository layout

```
guides/            One Markdown file per guide
guides/images/     Diagrams and figures referenced by the guides
```

## Corrections

Intune changes often. If something here is out of date or wrong, open an issue with the guide name, the section and a link to the current Microsoft documentation.
