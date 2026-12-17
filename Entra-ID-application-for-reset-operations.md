# eid-resetapp-set.ps1

## Purpose

This script creates or updates a Microsoft Entra ID application for reset-style operations and configures it with the Microsoft Graph application permissions required for common administrative actions. It calls the Microsoft Graph REST API directly using an Azure CLI access token instead of relying on Microsoft Graph PowerShell modules.

The script is designed for safer production use by:

- verifying the active Azure CLI tenant when `-TenantId` is specified
- refusing to guess if multiple applications share the same display name (use `-ApplicationId` to disambiguate)
- supporting `-WhatIf` dry-runs and an interactive confirmation prompt before making tenant changes
- supporting unattended execution with `-Force`
- preserving and merging existing redirect URIs and `requiredResourceAccess` permissions when updating an existing application
- building a modern Microsoft Entra admin-consent URL and handling clipboard copy safely on Windows, macOS, and Linux/headless hosts

## Prerequisites

Before running the script, make sure the following are available:

1. PowerShell 5.1 or PowerShell 7+
2. Azure CLI installed and available in `PATH` (`https://aka.ms/azure-cli`)
3. An authenticated Azure CLI session via `az login`
4. Permissions in the target tenant to create or update applications, add client secrets, create service principals, and update application permissions
5. A tenant administrator to open the admin-consent URL and grant consent for the application permissions

## Required Azure CLI authentication

The script uses Azure CLI to obtain a Microsoft Graph access token and tenant ID:

```powershell
az account get-access-token --resource-type ms-graph --query accessToken -o tsv
az account show --query tenantId -o tsv
```

Sign in before running the script:

```powershell
az login
```

If you work across multiple tenants, sign into the target tenant explicitly:

```powershell
az login --tenant <tenant-id>
```

## Script parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `-AppName` | `string` | `'Reset'` | Display name of the Entra ID application to create or update. |
| `-ApplicationId` | `string` (GUID) | *(none)* | Targets a specific existing application by Application (client) ID. Use this if multiple applications share the same display name. |
| `-TenantId` | `string` (GUID) | *(none)* | Expected Entra ID tenant ID. Fails fast before making any Graph request if Azure CLI is signed into a different tenant. |
| `-RedirectUri` | `string` (`https://...`) | `'https://portal.office.com/'` | Web redirect URI ensured on the application and embedded in the admin-consent URL. |
| `-SecretLifetimeDays` | `int` (`1..730`) | *(Graph default)* | Optional client secret lifetime in days. When omitted, Microsoft Graph applies its default expiry. |
| `-SkipSecret` | `switch` | `false` | Skips creating a new client secret (useful when only updating permissions or verifying an existing app). |
| `-Force` | `switch` | `false` | Skips the interactive confirmation prompt and proceeds immediately. |
| `-SkipConsentUrl` | `switch` | `false` | Skips copying the admin-consent URL to the clipboard. |
| `-PassThru` | `switch` | `false` | Returns a structured summary object (`Status`, `TenantId`, `ObjectId`, `ApplicationId`, `AppName`, `SecretText`, `SecretEndDateTime`, `ServicePrincipalId`, `ConsentUrl`, `ClipboardCopied`). |
| `-WhatIf` | `switch` | `false` | Previews the planned create/update action against the resolved tenant without making any Graph write calls. |

## Required Microsoft Graph permissions

The script ensures the following Microsoft Graph (`00000003-0000-0000-c000-000000000000`) application (`Role`) permissions are present in `requiredResourceAccess` without removing any other existing resource entries or permissions:

- `User.EnableDisableAccount.All` (`3011c876-62b7-4ada-afa2-506cbbecc68c`)
- `Directory.ReadWrite.All` (`19dbc75e-c2e2-444c-a770-ec69d8559fc7`)
- `User.ReadWrite.All` (`741f803b-c850-494e-b5df-cde7c675a1ca`)

## Execution flow

1. Validates Azure CLI availability, acquires a Microsoft Graph access token, and resolves the active tenant ID.
2. If `-TenantId` was supplied, verifies the Azure CLI tenant matches before calling Microsoft Graph.
3. Searches Microsoft Graph using a URL-encoded OData filter for an existing application (by `-ApplicationId` if provided, otherwise by `-AppName`). Throws an error if multiple apps share `-AppName`.
4. Honours `-WhatIf`, prompts for confirmation unless `-Force` is set, and stops with zero writes if cancelled.
5. Creates a new application or patches the existing application non-destructively (merging `web.redirectUris` and `requiredResourceAccess`).
6. Adds a client secret via `POST /applications/{id}/addPassword` (unless `-SkipSecret` is set), optionally with `-SecretLifetimeDays`.
7. Ensures a service principal exists for the application.
8. Builds the Microsoft Entra admin-consent URL:
   ```text
   https://login.microsoftonline.com/<tenant-id>/adminconsent?client_id=<app-id>&redirect_uri=https%3A%2F%2Fportal.office.com%2F
   ```
9. Prints the summary (and emits a structured object with `-PassThru`), copies the consent URL to the clipboard unless `-SkipConsentUrl` is set (warning gracefully if no clipboard is available), and clears the in-memory access token in `finally`.

> **Important:** The client secret (`App Secret`) is only returned once by Microsoft Graph. Store it securely immediately after running the script.

## Examples

### Interactive run (default)

```powershell
./eid-resetapp-set.ps1
```

### Dry-run with tenant verification

```powershell
./eid-resetapp-set.ps1 -AppName 'CIAOPS-Reset' -TenantId '3e4b724c-4b60-45e6-a45f-3ee6d15c485b' -SecretLifetimeDays 180 -WhatIf
```

### Unattended run on Linux/headless host with structured output

```powershell
$result = ./eid-resetapp-set.ps1 -AppName 'CIAOPS-Reset' -TenantId '3e4b724c-4b60-45e6-a45f-3ee6d15c485b' -Force -SkipConsentUrl -PassThru
```

### Update permissions on an existing app without rotating its secret

```powershell
./eid-resetapp-set.ps1 -ApplicationId '5148721e-3f55-4863-89ce-0ff89847dbdc' -SkipSecret -Force
```

## Automated tests

Offline Pester 5 unit tests live in `tests/eid-resetapp-set.Tests.ps1` and cover syntax/encoding/help checks, OData URL encoding, non-destructive URI/permission merging, tenant-mismatch and duplicate-app guards, `-WhatIf`, create/update workflows, and clipboard fallback without touching any live tenant.

```powershell
Invoke-Pester -Path ./tests/eid-resetapp-set.Tests.ps1
```

## Source

- Script: [eid-resetapp-set.ps1](https://github.com/directorcia/Office365/blob/master/eid-resetapp-set.ps1)
- Tests: [tests/eid-resetapp-set.Tests.ps1](https://github.com/directorcia/Office365/blob/master/tests/eid-resetapp-set.Tests.ps1)
