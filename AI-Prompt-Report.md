# AI Prompt Report

`ai-prompt-report.ps1` (version 1.4.0) is a read-only report of prompts people typed into Microsoft 365 Copilot. It lists Copilot-licensed users and downloads their prompts from the Microsoft Graph AI Interaction History API.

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

- PowerShell 7 is recommended. Windows PowerShell 5.1 runs the same work one user at a time. **5.1 has not been tested** with version 1.4.0, and `-ThrottleLimit` is ignored there.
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

Prompt text needs an app registration. Version 1.4.0 can find one you already have before it offers to create one.

### Find an app you already have

`-DiscoverApp` is read-only. It never changes the tenant. It is also offered automatically, before the ACTION NEEDED notice, when you run interactively without `-ClientId` or a certificate. Answer `n` to skip it. It is not offered with `-Confirm:$false` or when input is redirected.

```powershell
.\ai-prompt-report.ps1 -DiscoverApp -CertificateSearchPath 'Default'
.\ai-prompt-report.ps1 -DiscoverApp -TenantId 'contoso.onmicrosoft.com' -CertificateSearchPath 'D:\certs','.\secmon'
```

It signs in with `Application.Read.All` only (or reuses a session that already has it), lists certificates on this computer, and matches them to the tenant's app registrations by thumbprint. `Default` searches `~/.local/share` and the current folder for `.pfx`, `.cer` and `.pem` files. On Windows it also looks in `Cert:\CurrentUser\My` and `Cert:\LocalMachine\My`. A password-protected `.pfx` is not opened during the scan. It is matched through a public `.cer` or `.pem` of the same name, or a file named with the 40-character thumbprint. The password is asked once, masked, only after you pick an app that needs that file.

| Result | Meaning | Next step |
| --- | --- | --- |
| **A** | An app has every role and a certificate you hold. | The script offers to run the report as that app now, and prints the command for next time. |
| **B** | Apps that use a certificate you hold are missing some roles. | Add the roles with `-GrantMissingPermissions`, or in Entra. Privileged apps are ranked last and flagged. |
| **C** | Apps have every role, but none of their certificates is on this computer. | Bring the existing certificate here, or add a new one with `-AddCertificateToApp`. |
| **D** | Nothing is usable. | `-CreateApp`, below. |

B and C can both be reported. An explicit `-DiscoverApp` stops after the scan unless you accept a result-A app, in which case the report continues as that app.

### Modify an existing app

These two modes change the tenant. They are separate from discovery. Each needs `-AppId`, supports `-WhatIf` (no sign-in and no change), and asks you to type `YES`. **Neither has been run live. Only mocks and `-WhatIf` have been exercised.** The Windows certificate-store path used by discovery is also untested.

Add the missing roles (outcome B). Only missing roles are added. Nothing is removed. Add `-IncludePurviewAudit` to include the audit roles.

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

```powershell
$env:AIPROMPT_PFX_PASSWORD = '<pfx password>'
.\ai-prompt-report.ps1 -TenantId 'contoso.onmicrosoft.com' -ClientId '<application (client) id>' `
    -CertificatePath '.\app.pfx' -CertificatePasswordEnvironmentVariable AIPROMPT_PFX_PASSWORD -Days 7 -NoLaunch
```

A certificate already in `CurrentUser\My` or `LocalMachine\My` can be passed as `-CertificateThumbprint` instead of `-CertificatePath`.

## Examples

```powershell
# Last 7 days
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

## Output

Default names are timestamped beside the script: `.html`, `.json`, `-prompts.csv`, and `-prompts.txt`. Existing files are not overwritten.

- **HTML.** Self-contained dashboard with search, category, app, user, and governance filters, sortable columns, light and dark mode, and buttons to export the visible rows to CSV or JSON or to print or save PDF.
- **JSON.** `metadata`, `summary`, and `prompts` for another script or a SIEM.
- **CSV columns.** `DateTime` (Australia/Sydney, with offset), `DateTimeUtc`, `User`, `DisplayName`, `App/Host`, `Prompt`. One row per user prompt, oldest first, UTF-8 with BOM. A leading `= + - @` is prefixed with an apostrophe.
- **TXT.** The same prompts as blocks: `Sydney time | user | app`, then the prompt, then a line of hyphens.

## Troubleshooting

- **ACTION NEEDED** means this sign-in cannot read prompt text. Delegated access is not supported. On an interactive run the script offers `-DiscoverApp` first. Otherwise grant `AiEnterpriseInteraction.Read.All`, or run `-CreateApp`.
- A **403 that says the user has no Copilot licence** (or HTTP 404 or 412 for no mailbox) skips that user. It does not abort the run, including when the first user is the one without a licence. A 403 that is not a licence or mailbox error is a missing permission.
- **HTTP 429** is retried. Lower `-ThrottleLimit` if retries dominate. Do not go above 30.
- **No prompts** in a completed run usually means the window, the licence, or retention. Try `-Days 30`. Agent transcripts will not appear.
- **PowerShell 5.1** is serial and untested for this version. Use PowerShell 7.

`-CreateApp`, `-GrantMissingPermissions` and `-AddCertificateToApp` are untested live (mock-tested, and `-WhatIf` only). The Windows certificate-store scan and PowerShell 5.1 are untested. Use `-WhatIf` first, and type `YES` only when the printed plan is what you want.
