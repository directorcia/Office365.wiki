# gdap-partner-check.ps1 Documentation

## Purpose

`gdap-partner-check.ps1` lists the Microsoft Entra cross-tenant access policy partner entries in a tenant and flags unexpected service providers (Cloud Solution Provider, CSP, configurations) for GDAP review.

The script:
- Connects to Microsoft Graph through `Connect-PatronMgGraph` (interactive delegated sign-in by default, or app-only and `-Headless` authentication through `graph-connect-helper.ps1`). If a matching Microsoft Graph session is already open, it reuses that session.
- Reads every page of `GET /v1.0/policies/crossTenantAccessPolicy/partners` (selecting `tenantId` and `isServiceProvider`), with automatic retry on throttling or temporary unavailability (HTTP 429, 503, 504).
- Looks up the display name of each unique partner tenant with `GET /v1.0/tenantRelationships/findTenantInformationByTenantId(tenantId='...')`, unless `-SkipNameLookup` is used. Names are cached, so each partner is looked up once.
- Returns one object per partner with the columns `PartnerName`, `PartnerTenantId`, `IsServiceProvider`, `IsMyPartnerTenant` and `Flag`. Rows flagged `OUTLIER` are returned first.
- Optionally writes the same rows to a CSV file with `-CsvPath`.

The script is read-only against Microsoft Graph. `-WhatIf` and `-Confirm` apply only to the optional local CSV write, not to sign-in or Graph reads.

**Script Version:** Not stated in the script
**PowerShell Requirements:** Windows PowerShell 5.1 or PowerShell 7 (`#Requires -Version 5.1`)
**Module Requirements:** Microsoft.Graph.Authentication, plus `graph-connect-helper.ps1` beside the script. `Patron.Common.ps1` is optional (a warning is shown if it is not found).

> **Important:** The `isServiceProvider` flag identifies a CSP configuration. It does **not** confirm active granular delegated admin privileges (GDAP), the roles granted, expiry dates, or older delegated admin privileges (DAP). Verify outliers in Microsoft 365 admin center > Settings > Partner relationships.

## Reading the output

The script returns objects to the pipeline. There is no formatted console table; format or filter the objects as needed (for example with `Format-Table` or `Where-Object`).

| Column | Meaning |
|--------|---------|
| `PartnerName` | Display name of the partner tenant. Blank if `-SkipNameLookup` is used or the partner tenant ID could not be read; `(name lookup failed)` if the name lookup failed |
| `PartnerTenantId` | Partner tenant ID as returned by Graph |
| `IsServiceProvider` | `True` or `False`; `Unknown` if Graph did not return a Boolean value |
| `IsMyPartnerTenant` | `True` if the partner tenant ID equals `-MyPartnerTenantId`, otherwise `False`; `Unknown` if the partner tenant ID could not be read |
| `Flag` | `OUTLIER` if the row needs review, otherwise blank |

A row is flagged `OUTLIER` when:
- its service-provider flag is `True` and it is not the expected partner (`-MyPartnerTenantId`), or
- its tenant ID or its service-provider flag could not be read.

If `-MyPartnerTenantId` is omitted, every service provider is flagged. The expected partner is also flagged if its service-provider flag is unknown. Rows are sorted with outliers first, then by `PartnerName` and `PartnerTenantId`.

After the rows, the script writes:
- A warning, if there is at least one outlier: `Verify outliers in Microsoft 365 admin center > Settings > Partner relationships.`
- A warning for each partner whose name could not be resolved.
- A summary on the information stream, for example: `Processed 3 partner entries: 1 outlier(s); name lookups skipped: 0, failed: 0.` Use `-InformationAction SilentlyContinue` to hide it.

## Prerequisites

1. Windows PowerShell 5.1 or PowerShell 7.
2. Microsoft Graph PowerShell authentication module:

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
```

3. `graph-connect-helper.ps1` saved beside the script. It is required; without it the script stops before connecting to anything. It is available from [directorcia/patron](https://github.com/directorcia/patron).
4. `Patron.Common.ps1` (optional), beside the script or in a parent folder, also from [directorcia/patron](https://github.com/directorcia/patron). If it is not found, the script warns and continues with StrictMode and stop-on-error enabled.
5. A work or school account with a role such as Global Reader or Security Reader, or an app registration with `Policy.Read.All` (and optionally `CrossTenantInformation.ReadBasic.All`) for `-Headless` runs. A tenant admin must consent to `Policy.Read.All` before use.

## Required Permissions and Scope

- `Policy.Read.All` - always requested (unless `-AccessToken` is used).
- `CrossTenantInformation.ReadBasic.All` - also requested unless `-SkipNameLookup` is used.

When `-AccessToken` is supplied, the script does not pass scopes to `Connect-PatronMgGraph`.

## Parameters

The script does not accept positional parameters or pipeline input.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-TenantId` | String | (none) | Entra tenant GUID or verified DNS domain to sign in to. Omit to use the tenant selected during interactive sign-in, a Graph profile, or `PATRON_GRAPH_TENANT_ID` when `-Headless` is used |
| `-MyPartnerTenantId` | Guid | (none) | GUID of your expected CSP partner. Omit to flag every service provider. The empty GUID is rejected |
| `-CsvPath` | String | (none) | File-system path for a CSV copy of the rows. The parent directory must already exist, and the path must not be a directory or another PowerShell provider. An existing file is overwritten unless `-WhatIf` or `-Confirm` prevents the write |
| `-SkipNameLookup` | Switch | False | Leave `PartnerName` blank. Avoids one Graph request per unique partner and does not request the `CrossTenantInformation.ReadBasic.All` scope |
| `-MaxRetries` | Int | 3 | Maximum retries (0-10) for throttled or temporarily unavailable Graph requests (HTTP 429, 503, 504) |
| `-ClientId` | String | (none) | Application (client) ID forwarded to `Connect-PatronMgGraph` |
| `-CertificateThumbprint` | String | (none) | Certificate thumbprint forwarded to `Connect-PatronMgGraph` for app-only sign-in |
| `-Certificate` | X509Certificate2 | (none) | Certificate object forwarded to `Connect-PatronMgGraph` for app-only sign-in |
| `-CertificatePath` | String | (none) | Path to a PFX certificate file forwarded to `Connect-PatronMgGraph`. Alias: `-CertificateFilePath` |
| `-CertificatePassword` | SecureString | (none) | Password for `-CertificatePath`, forwarded to `Connect-PatronMgGraph` |
| `-CertificatePasswordEnvironmentVariable` | String | (none) | Name of the environment variable holding the PFX password, forwarded to `Connect-PatronMgGraph` |
| `-ClientSecret` | SecureString | (none) | Client secret forwarded to `Connect-PatronMgGraph` |
| `-ClientSecretEnvironmentVariable` | String | (none) | Name of the environment variable holding the client secret, forwarded to `Connect-PatronMgGraph` |
| `-ClientSecretCredential` | PSCredential | (none) | Credential holding client ID and secret, forwarded to `Connect-PatronMgGraph` |
| `-AccessToken` | SecureString | (none) | Access token forwarded to `Connect-PatronMgGraph` |
| `-UseDeviceCode` | Switch | False | Use device code flow for interactive sign-in, forwarded to `Connect-PatronMgGraph` |
| `-UseDeviceAuthentication` | Switch | False | Device authentication switch, forwarded to `Connect-PatronMgGraph` |
| `-ForceReconnect` | Switch | False | Force a fresh Microsoft Graph connection even if a matching context exists |
| `-ProfilePath` | String | (none) | Path to a Patron Graph connection profile JSON file, forwarded to `Connect-PatronMgGraph` |
| `-ProfileName` | String | (none) | Named profile within `-ProfilePath`, forwarded to `Connect-PatronMgGraph` |
| `-Headless` | Switch | False | Run unattended without browser prompts or progress bars. Forwarded to `Connect-PatronMgGraph` for certificate, secret, token, profile, or environment-variable sign-in |
| `-WhatIf` | Switch | False | Preview the CSV write without writing the file |
| `-Confirm` | Switch | False | Ask for confirmation before writing the CSV file |

Common parameters such as `-Verbose` and `-InformationAction` are supported.

### Session handling

- If a Microsoft Graph session is already open, has all the required scopes, matches `-TenantId` (when supplied), and neither `-ForceReconnect` nor explicit app-only authentication (`-AccessToken`, `-ClientSecretCredential` or the other app-only options) is passed, the script reuses that session and leaves it connected when it finishes.
- Otherwise the script connects and disconnects the session it opened when it finishes.
- A progress bar is shown while partner names are resolved, unless `-Headless` or `-SkipNameLookup` is used or there is one partner or fewer.

## Examples

```powershell
# Review all service providers and show the Graph and processing steps
.\gdap-partner-check.ps1 -TenantId contoso.onmicrosoft.com -Verbose

# Return only the rows that need review, excluding a known service provider
# when both check values are readable
.\gdap-partner-check.ps1 -MyPartnerTenantId 11111111-2222-4333-8444-555555555555 |
    Where-Object Flag -eq 'OUTLIER'

# Run unattended with app-only certificate authentication, produce an ID-only
# report, and preview the CSV write without changing a file
.\gdap-partner-check.ps1 -Headless -TenantId contoso.onmicrosoft.com -ClientId 11111111-2222-3333-4444-555555555555 -CertificateThumbprint ABCDEF0123456789ABCDEF0123456789ABCDEF01 -SkipNameLookup -CsvPath '.\GDAP partners [review].csv' -WhatIf
```

## Exit codes

When launched with `pwsh.exe` or `powershell.exe -File`:

| Code | Meaning |
|------|---------|
| 0 | Report completed, even if there are outliers or name lookup warnings |
| 1 | Fatal error (for example `graph-connect-helper.ps1` missing, sign-in failed, partner entries could not be read, or the CSV could not be written) |

Outliers do not change the exit code, so a scheduled run should inspect the returned objects (for example `Where-Object Flag -eq 'OUTLIER'`) rather than rely on the exit code.

## Troubleshooting

- **`graph-connect-helper.ps1` missing** - The script stops before connecting. Download it from [directorcia/patron](https://github.com/directorcia/patron) and save it beside the script.
- **`Patron.Common.ps1` not found** - A warning is shown; the script continues.
- **Microsoft Graph sign-in failed** - Check the tenant and sign-in permissions.
- **Could not read partner entries** - Verify the account's Entra role and `Policy.Read.All` consent.
- **Could not resolve the name of partner** - A warning is shown and the row shows `(name lookup failed)`. Verify `CrossTenantInformation.ReadBasic.All` consent and the partner tenant ID. Use `-SkipNameLookup` if names are not needed.
- **Could not write the partner report** - Check permissions on the CSV path and whether another program has the file open. The parent directory must already exist.

## Version History

The script does not state a version number. It was added to `directorcia/Office365` on 21 December 2026 (commit `04f30b0`).

Changes listed in the script:
- Integrate `Patron.Common.ps1` and `graph-connect-helper.ps1` loaders, `Connect-PatronMgGraph` (`-Headless`/app-only auth), `Invoke-PatronGraphPagedRequest`, `Invoke-PatronGraphRequestRetry`, relative sovereign-cloud URIs, and name caching.
- Use Graph v1.0, expose report parameters and return pipeline objects.

## Additional Information

- Source: [gdap-partner-check.ps1](https://github.com/directorcia/Office365/blob/master/gdap-partner-check.ps1)
- Helper scripts: [directorcia/patron](https://github.com/directorcia/patron)
