# AI Prompt Report

`ai-prompt-report.ps1` (version 1.6.0) is a read-only report of prompts people typed into Microsoft 365 Copilot. By default it tries to obtain the verbatim prompt. If you did not pass a certificate or client secret, and there is no app-only session that already has `AiEnterpriseInteraction.Read.All`, it searches for an existing app and a local certificate without asking first, then lists Copilot-licensed users and downloads their prompts from the Microsoft Graph AI Interaction History API.

The full guide, including the parameter table and an annotated console transcript, is in the repository:

[docs/ai-prompt-report.md](https://github.com/directorcia/Office365/blob/master/docs/ai-prompt-report.md)

Script: [ai-prompt-report.ps1](https://github.com/directorcia/Office365/blob/master/ai-prompt-report.ps1)

## What it does

Purview DSPM for AI Activity explorer shows these prompts and has no public API. This script reads the same prompt and response store those views are built on:

`GET /v1.0/copilot/users/{id}/interactionHistory/getAllEnterpriseInteractions`

([API reference](https://learn.microsoft.com/en-us/graph/api/aiinteractionhistory-getallenterpriseinteractions))

On PowerShell 7 it downloads users in parallel, filters `createdDateTime` on the server, and retries HTTP 429 using `Retry-After` plus jitter. A typical run is seconds to a couple of minutes. The Purview audit search is opt-in (`-IncludePurviewAudit`). It used to block the script for 5 to 45 minutes and is no longer required to read prompt text.

You get the verbatim user prompt, the time, the user, and the Copilot host (Teams, Word, Outlook, BizChat, and the other hosts the API returns). `-IncludeResponses` adds the AI response. With `-IncludePurviewAudit` you also get accessed files, sensitivity labels, web search, and jailbreak or XPIA flags. Audit records do not contain the prompt string. Copilot Studio agent conversations are not returned by the interaction API. Audit can add agent metadata only.

The script writes an HTML dashboard, a JSON file, a prompts-only CSV, and a prompts-only text file. `-NoPromptExport` skips the CSV and text file.

## Requirements

- PowerShell 7 is recommended. Windows PowerShell 5.1 runs the same work one user at a time. **5.1 has not been tested** with version 1.6.0, and `-ThrottleLimit` is ignored there. The printed PFX line uses `Read-Host -MaskInput`, which is PowerShell 7. The same hint explains how to set the password on 5.1 without typing it into history.
- `Microsoft.Graph.Authentication`

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
```

- A Microsoft 365 Copilot licence, including the Microsoft Copilot with Graph-grounded chat service plan, on each user you want prompts for.
- Application permission `AiEnterpriseInteraction.Read.All`. Delegated sign-in is not supported for this API.
- `User.Read.All` and `LicenseAssignment.Read.All` to find Copilot-licensed users. `Organization.Read.All` is used if the licence role is not offered.
- `AuditLogsQuery.Read.All` and, optionally, `InformationProtectionPolicy.Read.All` only when you use `-IncludePurviewAudit`.

Limits to know about:

- No Copilot Studio agent conversation text. Use `-IncludePurviewAudit` for agent metadata.
- Retention. The script accepts 1 to 180 days, but a Purview retention policy can delete Copilot interactions sooner, and the service only returns what it still holds. See [Learn about retention for Copilot and AI apps](https://learn.microsoft.com/en-us/purview/retention-policies-copilot).
- Throttling. Microsoft allows 30 requests per second per app per tenant. Keep `-ThrottleLimit` at 8 to 12 (default 8, maximum 30).

## Setup

Prompt text needs an app registration. A normal run searches for one you already have before it will write a report without prompt text.

### Find an app you already have

The search is read-only. It never changes the tenant. `-CreateApp`, `-GrantMissingPermissions`, and `-AddCertificateToApp` are not started by it. Each of those stays a separate command, with `-WhatIf` and a typed `YES` on a real run.

A normal report runs the search automatically when it cannot already read prompt text: no certificate or client secret was supplied, the current session is delegated, or an app-only session does not list `AiEnterpriseInteraction.Read.All`. It does not ask "run discovery?" first. An existing app-only session that already has that role is reused and is not scanned. `-NoAutoDiscover` restores the version 1.5.0 question (an interactive host is asked whether to search; a non-interactive host does not search on its own). `-SkipInteractionHistory` skips the search.

`-DiscoverApp` is the explicit scan. It still stops afterwards unless you accept a result-A app.

```powershell
.\ai-prompt-report.ps1 -Days 7
.\ai-prompt-report.ps1 -Days 7 -NoAutoDiscover
.\ai-prompt-report.ps1 -DiscoverApp -CertificateSearchPath 'Default'
.\ai-prompt-report.ps1 -DiscoverApp -TenantId 'contoso.onmicrosoft.com' -CertificateSearchPath 'D:\certs','.\secmon'
```

It signs in with `Application.Read.All` only when the current session cannot list app registrations (or reuses a session that already has `Application.Read.All` or `Directory.Read.All`). `-UseDeviceCode` is used for that sign-in when you pass it. A non-interactive host (redirected input, `-Confirm:$false`, or no console) still searches when the current session can read app registrations, or when you pass `-UseDeviceCode`. If the search needs an interactive sign-in that cannot happen, the script exits 1 and does not write a metadata-only report.

Certificates are matched to the tenant's app registrations by thumbprint. The search looks in `Cert:\CurrentUser\My`, `Cert:\LocalMachine\My`, and the folder that contains the script. Pass `-CertificateSearchPath` to add other folders. `Default` means `~/.local/share` and the current folder on Linux and macOS; the script folder is still included unless you name a specific folder. A password-protected `.pfx` is not opened during the scan. It is matched through a public `.cer` or `.pem` of the same name, or a file named with the 40-character thumbprint. The password is asked once, masked, only after an app that needs that file is chosen. The password is never printed. `AIPROMPT_PFX_PASSWORD` is used if set. On a non-interactive host a certificate that needs a password and has no `AIPROMPT_PFX_PASSWORD` is skipped instead of prompting.

| Result | Meaning | Next step |
| --- | --- | --- |
| **A** | An app has every prompt role and a certificate you hold. | On a normal run the least-privileged ready app that is not flagged high-privilege is used immediately, any delegated session is disconnected, and the report continues app-only. The console names the app and why (read-only name, privilege weight, certificate lifetime). A high-privilege app is not used unless you confirm it (default No). Explicit `-DiscoverApp` still asks, and stops if you decline. |
| **C** | An app already has every prompt role, but its certificate is not on this computer. Listed first, ahead of B. | Labelled ready - certificate not on this machine. Import the PFX into `Cert:\CurrentUser\My`, pass `-CertificatePath`, or add a certificate with `-AddCertificateToApp -AppId <id>`. |
| **B** | No app is prompt-ready. An app that uses a certificate you hold is missing roles, or the roles are configured and only admin consent is missing. Secondary when C also exists. | Add the missing roles with `-GrantMissingPermissions`, or grant consent. Privileged apps are ranked last and flagged. |
| **D** | Nothing is usable. | `-CreateApp`, below. |

C is the lead when both C and B exist. B is printed as a secondary option.

**Configured, consent pending.** An app whose API permissions list the report roles, but which has no admin consent, stays in the list even with no local certificate. The Roles column shows that, for example `0/3 granted (3 configured, consent pending)`. Consent-only apps rank above apps that need new roles. Fix it with `-GrantMissingPermissions -AppId <id>`, or in the Entra portal under App registrations > API permissions > Grant admin consent. `Directory.Read.All` already covers `User.Read.All` and `LicenseAssignment.Read.All`. With `-IncludePurviewAudit`, the prompt-text roles are scored first and the audit roles are optional extras.

### Modify an existing app

These two modes change the tenant. They are separate from discovery and are never started automatically. Each needs `-AppId`, supports `-WhatIf` (no sign-in and no change), and asks you to type `YES`. **Neither has been run live. Only mocks and `-WhatIf` have been exercised.** Choosing an app automatically has not been run against a live tenant. See the test status at the end of this page.

Add the missing roles (outcome B), or grant consent when the roles are already configured. Only missing roles are added. Nothing is removed. The same command grants admin consent for roles that are already on the app. Add `-IncludePurviewAudit` to include the audit roles.

```powershell
.\ai-prompt-report.ps1 -GrantMissingPermissions -AppId '<application (client) id>' -TenantId 'contoso.onmicrosoft.com' -WhatIf
.\ai-prompt-report.ps1 -GrantMissingPermissions -AppId '<application (client) id>' -TenantId 'contoso.onmicrosoft.com'
```

Append a new certificate (outcome C). Existing certificates and secrets stay. You type the new `.pfx` password twice, masked.

```powershell
.\ai-prompt-report.ps1 -AddCertificateToApp -AppId '<application (client) id>' -TenantId 'contoso.onmicrosoft.com' -WhatIf
.\ai-prompt-report.ps1 -AddCertificateToApp -AppId '<application (client) id>' -TenantId 'contoso.onmicrosoft.com'
```

Wait 1 to 5 minutes, then run the report or `-DiscoverApp` again to confirm the change is visible.

### Option A: let the script create the app

**`-CreateApp` has not been run against a live tenant.** Only `-WhatIf` has been tested. The duplicate-certificate check now treats a `customKeyIdentifier` that is already a hex thumbprint the same way as a base64 key id.

```powershell
.\ai-prompt-report.ps1 -CreateApp -WhatIf
.\ai-prompt-report.ps1 -CreateApp -AppName 'Contoso-AIPromptReport'
```

`-WhatIf` prints the plan and does not sign in. A real run signs in as an admin (add `-UseDeviceCode` when there is no browser), shows what it will create or reuse, and asks you to type `YES` before it changes the tenant. It then creates or reuses the app, prompts twice for a masked `.pfx` password (at least 8 characters, never stored), writes a 2-year self-signed certificate, and grants admin consent for `AiEnterpriseInteraction.Read.All`, `User.Read.All`, and `LicenseAssignment.Read.All`. Add `-IncludePurviewAudit` on the same command to include the audit permissions. It prints the client id and the command to run next.

The admin needs rights to create apps and to grant Graph application permissions, for example Global Administrator, or Privileged Role Administrator with Application Administrator.

### Option B: Entra admin center

Create a single-tenant app registration. Under **Certificates & secrets**, upload a certificate. Under **API permissions**, **Microsoft Graph**, **Application permissions**, add `AiEnterpriseInteraction.Read.All`, `User.Read.All`, and `LicenseAssignment.Read.All`, then **Grant admin consent**. Add `AuditLogsQuery.Read.All` and `InformationProtectionPolicy.Read.All` only if you will use `-IncludePurviewAudit`.

### Run with an existing app

Set the PFX password with a masked prompt. Do not type the password into the command or into shell history. `-MaskInput` is PowerShell 7. On Windows PowerShell 5.1, use `Read-Host -AsSecureString` and assign the text to `$env:AIPROMPT_PFX_PASSWORD` in the session.

```powershell
$env:AIPROMPT_PFX_PASSWORD = Read-Host 'PFX password' -MaskInput
.\ai-prompt-report.ps1 -TenantId 'contoso.onmicrosoft.com' -ClientId '<application (client) id>' `
    -CertificatePath '.\app.pfx' -CertificatePasswordEnvironmentVariable AIPROMPT_PFX_PASSWORD -Days 7 -NoLaunch
```

A certificate already in `CurrentUser\My` or `LocalMachine\My` can be passed as `-CertificateThumbprint` instead of `-CertificatePath`. The commands printed by `-CreateApp`, `-AddCertificateToApp`, and discovery use the same masked prompt.

## Examples

```powershell
# Last 7 days. Searches for an existing app when you did not pass a certificate.
.\ai-prompt-report.ps1 -Days 7 -NoLaunch

# Same window, but ask before searching (version 1.5.0 behaviour)
.\ai-prompt-report.ps1 -Days 7 -NoAutoDiscover -NoLaunch

# Last 7 days with an app you name
.\ai-prompt-report.ps1 -Days 7 -TenantId 'contoso.onmicrosoft.com' -ClientId '<application (client) id>' -CertificateThumbprint '<thumbprint>' -NoLaunch

# Explicit dates
.\ai-prompt-report.ps1 -StartDate '2026-11-01' -EndDate '2026-11-08' -TenantId 'contoso.onmicrosoft.com' -ClientId '<application (client) id>' -CertificateThumbprint '<thumbprint>' -NoLaunch

# Two users, include AI responses, return a summary object
.\ai-prompt-report.ps1 -UserPrincipalName 'alice@contoso.com','bob@contoso.com' -Days 30 -IncludeResponses -NoLaunch -PassThru

# Every enabled member, not only Copilot-licensed users
.\ai-prompt-report.ps1 -AllUsers -Days 7 -TenantId 'contoso.onmicrosoft.com' -ClientId '<application (client) id>' -CertificateThumbprint '<thumbprint>' -NoLaunch

# Also collect Purview files, labels, and risk flags
.\ai-prompt-report.ps1 -Days 14 -IncludePurviewAudit -TenantId 'contoso.onmicrosoft.com' -ClientId '<application (client) id>' -CertificateThumbprint '<thumbprint>' -NoLaunch

# Parallelism on PowerShell 7
.\ai-prompt-report.ps1 -Days 30 -ThrottleLimit 12 -ChunkDays 2 -TenantId 'contoso.onmicrosoft.com' -ClientId '<application (client) id>' -CertificateThumbprint '<thumbprint>' -NoLaunch

# HTML and JSON only
.\ai-prompt-report.ps1 -Days 7 -NoPromptExport -NoLaunch -TenantId 'contoso.onmicrosoft.com' -ClientId '<application (client) id>' -CertificateThumbprint '<thumbprint>'
```

## What the run prints

`[1/4]` (the step total changes when Purview is included) always prints the auth mode, the app display name, how the app was chosen, and whether prompt text can be collected. The app name is read from the service principal. If that lookup fails, the app id is shown. A delegated session prints `No app - signed-in user (delegated)` and `Prompt text: No`, plus an explanation that `getAllEnterpriseInteractions` needs the application permission `AiEnterpriseInteraction.Read.All`. When discovery selects an app, the console also prints the application (client) id and why that app was chosen.

The Summary, the HTML report, the JSON `metadata`, and `-PassThru` record `appSelection`:

| `appSelection` | Meaning |
| --- | --- |
| `Supplied` | `-ClientId` was passed with a certificate or secret. |
| `AutoDiscovered` | Discovery selected the app for this run (the automatic search, or an app you accepted during `-DiscoverApp`). |
| `ReusedSession` | An existing app-only session that can read prompt text was reused. |
| `Delegated` | The report ran as the signed-in user and did not read prompt text. |

They also record authentication mode, `applicationName`, and `promptTextCollected` (`Yes` or `No`). Certificate passwords and client secrets are never written there.

A delegated session cannot read prompt text. The script does not silently write a metadata-only report.

- By default it searches first, without asking. A safe result-A app is connected and the report continues.
- If nothing usable is found, an interactive host is asked `Continue without prompt text?` The default is No, which stops.
- A non-interactive host that cannot sign in for the search stops (exit 1) unless you passed `-SkipInteractionHistory` or `-UseDeviceCode`. `-SkipInteractionHistory` is the switch for a Purview metadata report with no prompt text. When Purview is the only source because prompt text is unavailable, the step is labelled as the fallback, not as optional extra metadata.
- `-NoAutoDiscover` asks whether to search before it runs, as in version 1.5.0.

## Output

Default names are timestamped beside the script: `.html`, `.json`, `-prompts.csv`, and `-prompts.txt`. Existing files are not overwritten.

- **HTML.** Self-contained dashboard with search, category, app, user, and governance filters, sortable columns, light and dark mode, and buttons to export the visible rows to CSV or JSON or to print or save PDF.
- **JSON.** `metadata` (including `appSelection`), `summary`, and `prompts` for another script or a SIEM.
- **CSV columns.** `DateTime` (Australia/Sydney, with offset), `DateTimeUtc`, `User`, `DisplayName`, `App/Host`, `Prompt`. One row per user prompt, oldest first, UTF-8 with BOM. A leading `= + - @` is prefixed with an apostrophe.
- **TXT.** The same prompts as blocks: `Sydney time | user | app`, then the prompt, then a line of hyphens.

## Troubleshooting

- **ACTION NEEDED** means this sign-in cannot read prompt text. Delegated access is not supported. On version 1.6.0 the automatic search has already run; the result is printed above the notice. Otherwise grant `AiEnterpriseInteraction.Read.All`, or run `-CreateApp`. Confirm `Continue without prompt text?` only when a metadata-only report is acceptable. The default is No.
- **Interaction history skipped**, with `No app - signed-in user (delegated)`, means a delegated Microsoft Graph session is in use. Prompt text was not collected. Version 1.6.0 searches for an app before it will do that. You see this when the search found nothing usable, you passed `-NoAutoDiscover` and declined the search, or you passed `-SkipInteractionHistory`. If the search printed result C or B, follow that guidance (`-GrantMissingPermissions`, import the certificate, or `-AddCertificateToApp`). Those commands are not run for you. On a non-interactive host the run stops unless `-SkipInteractionHistory` is passed.
- **0/3 granted (3 configured, consent pending)** means the roles are already on the app registration and an admin has not granted consent. Run `-GrantMissingPermissions -AppId <id>`, or use Entra portal > API permissions > Grant admin consent.
- A **403 that says the user has no Copilot licence** (or HTTP 404 or 412 for no mailbox) skips that user. It does not abort the run, including when the first user is the one without a licence. A 403 that is not a licence or mailbox error is a missing permission.
- **HTTP 429** is retried. Lower `-ThrottleLimit` if retries dominate. Do not go above 30.
- **No prompts** in a completed run usually means the window, the licence, or retention. Try `-Days 30`. Agent transcripts will not appear.
- **PowerShell 5.1** is serial and untested for this version. Use PowerShell 7. The PFX password hint's `-MaskInput` is PowerShell 7 only.

**Test status for 1.6.0.** The automatic discovery decision (when to search, which app is chosen, high-privilege refusal, `-NoAutoDiscover`, non-interactive stop, device-code sign-in, and `appSelection`) was tested with Pester 4.10.1 on PowerShell 7 against a simulated Graph. It was not run against a live tenant. Discovery outcomes A and B were run read-only against two live tenants on 1.4.0. Outcomes C and D, the ranking, `-GrantMissingPermissions`, `-AddCertificateToApp`, and choosing an app automatically have not been run against a live tenant. `-CreateApp` has only had `-WhatIf` exercised. Use `-WhatIf` before any command that changes the tenant, and type `YES` only when the printed plan is what you want. PowerShell 5.1 has not been tested with version 1.6.0.
