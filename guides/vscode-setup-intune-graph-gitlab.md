# VS Code Setup Guide for Intune and Microsoft Graph Scripting with GitLab

**Author:** William Glass · Founder & President · Veri-Tech, Inc.

*Recommended extensions, setup steps and team standards for service desk and endpoint management teams.*

## Contents

- [Purpose and audience](#purpose-and-audience)
- [Before you begin](#before-you-begin)
- [Software prerequisites](#software-prerequisites)
- [Recommended extensions](#recommended-extensions)
- [Installing the extensions](#installing-the-extensions)
- [Connecting VS Code to GitLab](#connecting-vs-code-to-gitlab)
- [Standardizing the team setup](#standardizing-the-team-setup)
- [Automated script checks in GitLab CI/CD](#automated-script-checks-in-gitlab-cicd)
- [Security and governance practices](#security-and-governance-practices)
- [Quick reference](#quick-reference)

## Purpose and audience

This guide helps service desk and endpoint management teams set up Visual Studio Code (VS Code) as a shared workspace for writing PowerShell scripts, testing Microsoft Graph queries and maintaining documentation for Microsoft Intune. It assumes the team stores its scripts and runbooks in GitLab, either on GitLab.com or on a self-managed GitLab server.

The goal is a consistent toolset across the team. When everyone uses the same extensions, settings and review process, scripts are easier to read, safer to run against production devices and simpler to hand over between team members.

## Before you begin

Confirm the following with your IT or security team before rolling this out:

| Item | Why it matters |
|----|----|
| VS Code Marketplace access | Some managed devices block the Marketplace through a proxy, firewall or policy. Extensions can still be installed offline (see Installing the extensions). |
| GitLab type and URL | GitLab.com uses browser sign-in. A self-managed server needs its URL and a personal access token. |
| Approved Git connection method | Your GitLab administrators decide whether HTTPS (with a token) or SSH keys are allowed. |
| AI assistant licensing | GitLab Duo and GitHub Copilot are separately licensed. Use whichever your organization has approved. |
| Microsoft Graph permissions | Confirm which Graph permissions the team has (for example, read-only reporting) so scripts and test queries stay within scope. |

## Software prerequisites

Install the following on each team member's device. The commands use the Windows Package Manager (winget) and should be run from an elevated terminal.

| Software | Install command | Purpose |
|----|----|----|
| Visual Studio Code | `winget install --id Microsoft.VisualStudioCode` | The editor itself |
| PowerShell 7 | `winget install --id Microsoft.PowerShell` | Modern PowerShell runtime, recommended over Windows PowerShell 5.1 |
| Git for Windows | `winget install --id Git.Git` | Source control, includes Git Credential Manager for GitLab sign-in |

Then install the PowerShell modules the team will use most often:

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
Install-Module Microsoft.Graph.DeviceManagement -Scope CurrentUser
Install-Module PSScriptAnalyzer -Scope CurrentUser
Install-Module Pester -Scope CurrentUser
```

If scripts are blocked from running, allow locally created scripts for the current user only:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

## Recommended extensions

Each extension is listed with its Marketplace ID. Searching by ID is the most reliable way to find an extension, and the ID is required for command-line and offline installation.

### Core set (everyone)

| Extension | ID | What it gives the team |
|----|----|----|
| PowerShell (Microsoft) | `ms-vscode.powershell` | Syntax highlighting, IntelliSense, debugging, F8 to run selected lines, and built-in PSScriptAnalyzer checks that flag risky or non-standard code as you type. |
| GitLab Workflow (GitLab) | `GitLab.gitlab-workflow` | Merge requests, issues and CI/CD pipeline status inside VS Code, plus validation of the .gitlab-ci.yml file. Includes GitLab Duo features where licensed. |
| GitLens | `eamodio.gitlens` | Line-by-line history showing who changed what and why. Works with any Git host, including GitLab. |
| Markdown All in One | `yzhang.markdown-all-in-one` | Live preview, automatic table of contents and shortcuts for writing runbooks and knowledge articles. |
| markdownlint | `DavidAnson.vscode-markdownlint` | Keeps documentation formatting consistent across authors. |
| Code Spell Checker | `streetsidesoftware.code-spell-checker` | Catches spelling mistakes in documentation and script comments. |

### Microsoft Graph and Intune work

| Extension | ID | What it gives the team |
|----|----|----|
| REST Client | `humao.rest-client` | Saves Graph requests in .http files and runs them from the editor. Useful for testing a query before turning it into a script, and the files double as documentation. |
| XML (Red Hat) | `redhat.vscode-xml` | Validates and formats OMA-URI custom configuration XML, ADMX files and connector configuration files. |
| YAML (Red Hat) | `redhat.vscode-yaml` | Validation for YAML files, including GitLab CI/CD pipeline definitions. |
| Rainbow CSV | `mechatroner.rainbow-csv` | Colour-codes and queries CSV exports such as device inventories and stale-device reports. |

### Quality and collaboration

| Extension | ID | What it gives the team |
|----|----|----|
| Error Lens | `usernamehw.errorlens` | Shows errors and warnings inline next to the code, which helps newer scripters see problems immediately. |
| Todo Tree | `Gruntfuggly.todo-tree` | Collects TODO and FIXME comments from every script into one list. |
| Live Share | `MS-vsliveshare.vsliveshare` | Real-time co-editing and debugging for pairing and troubleshooting sessions. |

### Documentation extras (optional)

| Extension | ID | What it gives the team |
|----|----|----|
| Markdown Preview Mermaid Support | `bierner.markdown-mermaid` | Renders flowcharts and diagrams written as text inside runbooks. |
| Draw.io Integration | `hediet.vscode-drawio` | Editable architecture and process diagrams stored alongside the scripts. |
| Markdown PDF | `yzane.markdown-pdf` | Exports runbooks to PDF for readers who do not use VS Code. |

### AI assistant: choose one

GitLab Duo is included in the GitLab Workflow extension and is the natural choice for organizations that already license it. GitHub Copilot (`GitHub.copilot` and `GitHub.copilot-chat`) also works with repositories hosted in GitLab, because it runs in the editor rather than in the Git host. Enable only one assistant per team to avoid duplicate suggestions, and confirm with your security team which one is approved for use with internal scripts.

## Installing the extensions

### Option 1: from the Extensions view

1. Open VS Code and press Ctrl+Shift+X to open Extensions.
2. Clear the search box and type the extension ID, for example `ms-vscode.powershell`.
3. Select the extension from the correct publisher and choose Install.

### Option 2: from the terminal

Open the VS Code terminal with <kbd>Ctrl</kbd>+<kbd>`</kbd> and run one command per extension:

```powershell
code --install-extension ms-vscode.powershell
code --install-extension GitLab.gitlab-workflow
code --install-extension eamodio.gitlens
code --install-extension yzhang.markdown-all-in-one
code --install-extension DavidAnson.vscode-markdownlint
code --install-extension streetsidesoftware.code-spell-checker
code --install-extension humao.rest-client
code --install-extension redhat.vscode-xml
code --install-extension redhat.vscode-yaml
code --install-extension mechatroner.rainbow-csv
code --install-extension usernamehw.errorlens
```

If the terminal reports that code is not recognized, open the Command Palette (Ctrl+Shift+P) and run Shell Command: Install 'code' command in PATH, then open a new terminal.

### Option 3: offline installation (restricted networks)

If the Marketplace is blocked on the device:

1. On a device with internet access, open the extension's Marketplace page, for example <https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell>.
2. Select Download Extension to save the .vsix file.
3. Copy the file to the restricted device.
4. In VS Code, open Extensions, select the ... menu and choose Install from VSIX, then select the file.

### Troubleshooting: extensions do not appear in search

If searching for a common extension such as Python returns nothing, the Marketplace is most likely blocked. Open View > Output and select Extensions in the drop-down to look for proxy, certificate or connection errors. Also check Help > About: builds such as VSCodium use a different extension gallery, and installing standard Visual Studio Code resolves that. Organization policies can also restrict which extensions are allowed, in which case VS Code shows a message that extensions are managed by your organization.

## Connecting VS Code to GitLab

### Step 1: authenticate the GitLab Workflow extension

1. Open the Command Palette (Ctrl+Shift+P) and run GitLab: Authenticate.
2. For GitLab.com, complete the sign-in in your browser.
3. For a self-managed GitLab server, enter the server URL and a personal access token. Create the token in GitLab under Preferences > Access Tokens with the api and read_user scopes, and set an expiry date in line with your organization's policy.

### Step 2: clone the team repository

1. Open the Command Palette and run Git: Clone.
2. Paste the repository URL from GitLab (the Clone button on the project page).
3. Choose a local folder and open the repository when prompted.

For HTTPS connections, Git Credential Manager stores your credentials securely after the first sign-in. For SSH connections, generate a key and add the public key in GitLab under Preferences > SSH Keys:

```powershell
ssh-keygen -t ed25519 -C "your.name@yourcompany.com"
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

### Step 3: make PowerShell 7 the default terminal

Open the Command Palette, run Terminal: Select Default Profile and choose PowerShell. Then run PowerShell: Show Session Menu and select PowerShell (x64) so the extension uses PowerShell 7 rather than Windows PowerShell 5.1.

## Standardizing the team setup

### Recommended extensions file

Add a file named extensions.json inside a .vscode folder at the root of the repository. When a team member opens the repository, VS Code prompts them to install any recommended extensions they are missing.

```json
{
  "recommendations": [
    "ms-vscode.powershell",
    "GitLab.gitlab-workflow",
    "eamodio.gitlens",
    "yzhang.markdown-all-in-one",
    "DavidAnson.vscode-markdownlint",
    "streetsidesoftware.code-spell-checker",
    "humao.rest-client",
    "redhat.vscode-xml",
    "redhat.vscode-yaml",
    "mechatroner.rainbow-csv",
    "usernamehw.errorlens"
  ]
}
```

If the team uses GitHub Copilot instead of GitLab Duo, add `GitHub.copilot` and `GitHub.copilot-chat` to the list.

### Shared workspace settings

A .vscode/settings.json file in the repository keeps formatting consistent for everyone:

```json
{
  "editor.formatOnSave": true,
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "powershell.codeFormatting.preset": "OTBS",
  "powershell.scriptAnalysis.enable": true,
  "[markdown]": { "editor.wordWrap": "on" }
}
```

### Suggested repository layout

| Folder | Contents |
|----|----|
| `scripts/remediations` | Intune Remediations (detection and remediation script pairs) |
| `scripts/platform` | Platform scripts deployed through Intune |
| `scripts/graph` | Graph reporting and automation scripts |
| `requests` | REST Client .http files for testing Graph queries |
| `docs` | Runbooks, knowledge articles and diagrams |
| `.vscode` | Shared extension recommendations and settings |

## Automated script checks in GitLab CI/CD

A short pipeline can run PSScriptAnalyzer on every merge request, so problems are flagged before a script is merged and deployed to devices. Add the following to a .gitlab-ci.yml file at the root of the repository:

```yaml
lint-powershell:
  image: mcr.microsoft.com/powershell:latest
  script:
    - pwsh -Command "Install-Module PSScriptAnalyzer -Force -Scope CurrentUser; $r = Invoke-ScriptAnalyzer -Path . -Recurse -Severity Error,Warning; $r | Format-Table; if ($r) { exit 1 }"
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

This example assumes GitLab runners that can run container images. If your organization uses Windows shell runners instead, replace the image line with the runner's tags and keep the same script. The GitLab Workflow extension validates this file and shows the pipeline result next to the merge request in VS Code.

## Security and governance practices

Scripts written for Intune often run with system-level privileges on every managed device, so the repository deserves the same care as any production change process.

| Practice | How to apply it in GitLab |
|----|----|
| Protect the main branch | Set main as a protected branch so changes arrive only through reviewed merge requests. |
| Require review | Configure merge request approval rules so at least one other team member approves each change. |
| Keep secrets out of the repository | Never commit tokens, client secrets, certificates or passwords. Add .env, \*.pfx and any REST Client environment files that hold tokens to .gitignore. |
| Scan for leaked secrets | Turn on GitLab Secret Detection where your GitLab tier includes it. |
| Use least privilege for Graph | Request only the Graph permissions a script needs, and prefer read-only permissions for reporting. |
| Test before broad deployment | Run new scripts on a single test device, then a pilot group, before assigning them to all devices. |

A starter .gitignore for an Intune scripting repository:

```gitignore
.env
*.pfx
*.p12
*.key
*.secret
http-client.private.env.json
.vscode/*.local.json
output/
*.log
```

## Quick reference

| Task | How |
|----|----|
| Open Extensions | Ctrl+Shift+X |
| Open Command Palette | Ctrl+Shift+P |
| Open terminal | <kbd>Ctrl</kbd>+<kbd>`</kbd> |
| Run whole script with debugging | F5 |
| Run selected lines | F8 |
| Sign in to GitLab | Command Palette > GitLab: Authenticate |
| Clone a repository | Command Palette > Git: Clone |
| Switch PowerShell version | Command Palette > PowerShell: Show Session Menu |
| Install an extension by ID | `code --install-extension <ID>` |
