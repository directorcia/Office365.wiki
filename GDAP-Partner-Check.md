# gdap-partner-check.ps1 Documentation

## Purpose

`gdap-partner-check.ps1` lists the Microsoft Entra cross-tenant access policy partner entries in a tenant and flags unexpected service providers (Cloud Solution Provider, CSP, configurations) for GDAP review.

The script:
- Connects to Microsoft Graph with the Microsoft.Graph.Authentication module: interactive delegated sign-in by default, device code sign-in, or app-only certificate, client secret or access token authentication. If a matching Microsoft Graph session is already open, it reuses that session.
- Reads every page of `GET /v1.0/policies/crossTenantAccessPolicy/partners` (selecting `tenantId` and `isServiceProvider`), with automatic retry on throttling or temporary unavailability (HTTP 429, 503, 504).
- Looks up the display name of each unique partner tenant with `GET /v1.0/tenantRelationships/findTenantInformationByTenantId(tenantId='...')`, unless `-SkipNameLookup` is used. Names are cached, so each partner is looked up once.
- Returns one object per partner with the columns `PartnerName`, `PartnerTenantId`, `IsServiceProvider`, `IsMyPartnerTenant` and `Flag`. Rows flagged `OUTLIER` are returned first.
- Optionally writes the same rows to a CSV file with `-CsvPath`.

The script is standalone: it needs only PowerShell and the Microsoft.Graph.Authentication module. No helper scripts are required.

The script is read-only against Microsoft Graph (GET requests only). `-WhatIf` and `-Confirm` apply only to the optional local CSV write, not to sign-in or Graph reads.

**Script Version:** 2.0
**PowerShell Requirements:** Windows PowerShell 5.1 or PowerShell 7 (`#Requires -Version 5.1`)
**Module Requirements:** Microsoft.Graph.Authentication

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
- A summary on the information stream, for example: `Processed 3 partner entries: 1 outlier(s); name lookups skipped: 0, failed: 0; rows without a readable tenant ID: 0.` Use `-InformationAction SilentlyContinue` to hide it.

In the summary:
- `name lookups skipped` counts rows whose name lookup was skipped because `-SkipNameLookup` was used.
- `failed` counts partners whose name lookup failed.
- `rows without a readable tenant ID` counts rows whose partner tenant ID was missing or not a valid GUID, so no name lookup was possible.

## Prerequisites

1. Windows PowerShell 5.1 or PowerShell 7.
2. Microsoft Graph PowerShell authentication module:

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
```

3. A work or school account with a role such as Global Reader or Security Reader, or an app registration with `Policy.Read.All` (and optionally `CrossTenantInformation.ReadBasic.All`) for `-Headless` runs. A tenant admin must consent to `Policy.Read.All` before use.

No helper scripts are required.

## Required Permissions and Scope

- `Policy.Read.All` - always requested for interactive and device code sign-in.
- `CrossTenantInformation.ReadBasic.All` - also requested unless `-SkipNameLookup` is used.

For app-only sign-in (certificate or client secret), the app registration needs the equivalent application permissions. When `-AccessToken` is supplied, the token determines the permissions.

## Parameters

The script does not accept positional parameters or pipeline input.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-TenantId` | String | (none) | Entra tenant GUID or verified DNS domain to sign in to. Omit to use the tenant of an existing Microsoft Graph session or the tenant selected during interactive sign-in. Required for certificate and client secret sign-in |
| `-MyPartnerTenantId` | Guid | (none) | GUID of your expected CSP partner. Omit to flag every service provider. The empty GUID is rejected |
| `-CsvPath` | String | (none) | File-system path for a CSV copy of the rows. The parent directory must already exist, and the path must not be a directory or another PowerShell provider. An existing file is overwritten unless `-WhatIf` or `-Confirm` prevents the write |
| `-SkipNameLookup` | Switch | False | Leave `PartnerName` blank. Avoids one Graph request per unique partner and does not request the `CrossTenantInformation.ReadBasic.All` scope |
| `-MaxRetries` | Int | 3 | Maximum retries (0-10) for throttled or temporarily unavailable Graph requests (HTTP 429, 503, 504) |
| `-ClientId` | String | (none) | Application (client) ID of the app registration. Required for certificate thumbprint, certificate and client secret sign-in. Can also be used with interactive or device code sign-in |
| `-CertificateThumbprint` | String | (none) | Thumbprint of a certificate in the current user's or local machine's certificate store, for app-only sign-in. Requires `-ClientId` and `-TenantId` |
| `-Certificate` | X509Certificate2 | (none) | Certificate object with a private key, for app-only sign-in. Requires `-ClientId` and `-TenantId` |
| `-CertificatePath` | String | (none) | Path to a PFX certificate file with a private key, for app-only sign-in. Requires `-ClientId` and `-TenantId`. The loaded certificate is disposed when the script finishes. Alias: `-CertificateFilePath` |
| `-CertificatePassword` | SecureString | (none) | Password for the PFX file in `-CertificatePath`. Omit for a PFX file without a password |
| `-CertificatePasswordEnvironmentVariable` | String | (none) | Name of an environment variable that holds the password for the PFX file in `-CertificatePath` |
| `-ClientSecret` | SecureString | (none) | Client secret for app-only sign-in. Requires `-ClientId` and `-TenantId` |
| `-ClientSecretEnvironmentVariable` | String | (none) | Name of an environment variable that holds the client secret for app-only sign-in. Requires `-ClientId` and `-TenantId` |
| `-ClientSecretCredential` | PSCredential | (none) | Credential whose user name is the application (client) ID and whose password is the client secret, for app-only sign-in. Requires `-TenantId` |
| `-AccessToken` | SecureString | (none) | Microsoft Graph access token |
| `-UseDeviceCode` | Switch | False | Use device code flow for delegated sign-in. Alias: `-UseDeviceAuthentication` |
| `-ForceReconnect` | Switch | False | Do not reuse an existing Microsoft Graph session; sign in again |
| `-Headless` | Switch | False | Run unattended without browser prompts or progress bars. Requires an existing Microsoft Graph session or non-interactive authentication (certificate, client secret or access token) |
| `-WhatIf` | Switch | False | Preview the CSV write without writing the file |
| `-Confirm` | Switch | False | Ask for confirmation before writing the CSV file |

Common parameters such as `-Verbose` and `-InformationAction` are supported.

Only one authentication method can be used at a time. `-CertificatePassword` and `-CertificatePasswordEnvironmentVariable` can only be used with `-CertificatePath`.

### Session handling

- If a Microsoft Graph session is already open, has all the required scopes, matches `-TenantId` (when supplied), and neither `-ForceReconnect` nor explicit app-only or token authentication (`-AccessToken`, certificate or client secret options) is passed, the script reuses that session and leaves it connected when it finishes.
- Tenant matching: when `-TenantId` is a GUID, it is compared with the session tenant ID. When `-TenantId` is a DNS domain, the session matches if the signed-in account ends with `@` followed by that domain, or if the domain is one of the verified domains of the session tenant (checked with a read-only `GET /v1.0/organization?$select=id,verifiedDomains` request).
- An existing app-only session is reused without checking delegated scopes.
- Otherwise the script connects and disconnects only the session it opened when it finishes. A session that was already open is never disconnected, and nothing is disconnected if sign-in fails.
- With `-Headless`, if there is no reusable session and no non-interactive authentication is supplied, the script stops with an error instead of prompting for sign-in.
- A progress bar is shown while partner names are resolved, unless `-Headless` or `-SkipNameLookup` is used or there is one partner or fewer.

### Retries and paging

- Graph requests that return HTTP 429, 503 or 504 are retried up to `-MaxRetries` times. The script waits for the `Retry-After` value when Graph supplies one; otherwise it waits 2, 4, 8, ... seconds (exponential backoff, capped at 60 seconds).
- All pages are read by following `@odata.nextLink`. Next links are converted to relative URIs, so sovereign clouds are supported.
- Other Graph errors are not retried and stop the script with exit code 1.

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

# Run unattended with a PFX file whose password is read from an environment variable
.\gdap-partner-check.ps1 -Headless -TenantId contoso.onmicrosoft.com -ClientId 11111111-2222-3333-4444-555555555555 -CertificatePath '.\app.pfx' -CertificatePasswordEnvironmentVariable APP_PFX_PASSWORD
```

## Exit codes

When launched with `pwsh.exe` or `powershell.exe -File`:

| Code | Meaning |
|------|---------|
| 0 | Report completed, even if there are outliers or name lookup warnings |
| 1 | Fatal error (for example invalid or conflicting authentication options, `-Headless` without a session or non-interactive authentication, sign-in failed, partner entries could not be read, or the CSV could not be written) |

Outliers do not change the exit code, so a scheduled run should inspect the returned objects (for example `Where-Object Flag -eq 'OUTLIER'`) rather than rely on the exit code.

## Troubleshooting

- **Headless mode needs an existing Microsoft Graph session...** - `-Headless` was used without a reusable session and without certificate, client secret or access token authentication. Supply app-only authentication, or connect with `Connect-MgGraph` first.
- **Specify only one authentication method** - More than one of certificate, client secret, access token or device code was supplied.
- **Certificate and client secret sign-in require -TenantId / -ClientId** - Supply both for app-only sign-in.
- **Could not load the certificate** - Check the PFX path, that the file contains a private key, and its password.
- **Environment variable '...' is not set or is empty** - Set the environment variable named by `-CertificatePasswordEnvironmentVariable` or `-ClientSecretEnvironmentVariable`.
- **Microsoft Graph sign-in failed** - Check the tenant and sign-in permissions.
- **Could not read partner entries** - Verify the account's Entra role and `Policy.Read.All` consent.
- **Could not resolve the name of partner** - A warning is shown and the row shows `(name lookup failed)`. Verify `CrossTenantInformation.ReadBasic.All` consent and the partner tenant ID. Use `-SkipNameLookup` if names are not needed.
- **Could not write the partner report** - Check permissions on the CSV path and whether another program has the file open. The parent directory must already exist.

## Version History

**2.0**
- Standalone: no external helper scripts are required. Connection, retry and paging are handled by built-in functions, and the connection profile parameters were removed.
- Session reuse now matches a DNS domain `-TenantId` against the signed-in account or the tenant's verified domains, instead of comparing it with the session tenant GUID.
- Disconnects only a session that this script opened.
- `-Headless` without an existing session or non-interactive authentication stops with a clear error instead of prompting.
- The summary counts rows without a readable tenant ID separately from name lookups skipped by `-SkipNameLookup`.
- Comment-based help moved above the `#Requires` statements, with version, author and the wiki link.

**Earlier version** (added to `directorcia/Office365` on 21 December 2026, commit `04f30b0`)
- Initial version: Graph v1.0 partner listing, retry on HTTP 429, 503 and 504, name caching, and pipeline output.

## Additional Information

- Source: [gdap-partner-check.ps1](https://github.com/directorcia/Office365/blob/master/gdap-partner-check.ps1)
