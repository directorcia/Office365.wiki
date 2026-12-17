## Overview

`m365-inactiveusers-get.ps1` reports inactive, never-signed-in, disabled and unlicensed users in a Microsoft 365 (Microsoft Entra ID) tenant. It reads every user through Microsoft Graph, works out when each user last signed in (interactive **and** non-interactive), and writes a CSV export and a searchable HTML dashboard, with an optional JSON export for automation.

The script is **read-only**: it only sends Microsoft Graph `GET` requests and never changes users, licences or settings.

- **Script:** [m365-inactiveusers-get.ps1](https://github.com/directorcia/Office365/blob/master/m365-inactiveusers-get.ps1)
- **Version:** 2.0
- **Runs on:** Windows PowerShell 5.1 and PowerShell 7+ on Windows, Linux and macOS

## What it reports

| Category | Meaning |
|---|---|
| **Active** | Enabled account whose most recent sign-in is within `-InactiveDays` (default 90). |
| **Inactive (enabled)** | Enabled account whose most recent sign-in is older than `-InactiveDays`. |
| **Never Logged On (enabled)** | Sign-in data is readable for the tenant, and the account has no sign-in timestamp at all. |
| **Sign-in data unavailable (enabled)** | Sign-in activity could not be read (see [Requirements](#requirements)). Status is **Unknown**, never "Never Logged On". |
| **Disabled** | `accountEnabled` is false. Counted on its own and kept out of the Active, Inactive, Never and Unknown totals. The activity status is still shown. |
| **Licensed & Inactive/Never** | Enabled, licensed accounts that are inactive or have never signed in. These are good candidates for reclaiming licences. |
| **Unlicensed** | No licences assigned. |
| **External/Guest** | `userType` is Guest. |

Active + Inactive + Never Logged On + Unknown + Disabled always adds up to the total number of users processed.

### How inactivity is worked out

The script reads all three `signInActivity` timestamps and uses the **most recent valid one**:

- `lastSignInDateTime`: the last interactive sign-in
- `lastNonInteractiveSignInDateTime`: the last non-interactive sign-in, such as a token refresh from Outlook, Teams or a mobile app
- `lastSuccessfulSignInDateTime`: the last successful sign-in of either kind

So a user who works every day in Outlook but has not typed a password for months is reported as **Active**, not Inactive. The interactive and non-interactive timestamps still appear as separate columns, so you can see how each user signs in.

When sign-in activity cannot be read, every account is reported as **Unknown**. The run is marked **degraded**, and the HTML report, the JSON `DataQuality` section and the console all explain why. With `-FailOnDegraded`, a degraded run exits with code `2`.

`DaysSinceLastSignIn` is shown as `0` for a sign-in earlier today, and is empty (HTML: `N/A`) only when there is no sign-in date.

## Requirements

### PowerShell and modules
- Windows PowerShell 5.1 or PowerShell 7+ (Windows, Linux or macOS)
- `Microsoft.Graph.Authentication` (installed for the current user automatically when it is missing, unless you use `-SkipModuleInstall`)

### Licensing
- **Microsoft Entra ID P1 or P2** in the tenant. Microsoft Graph returns `signInActivity` only to tenants with P1/P2. Without it, the script still runs, but all activity is **Unknown** (degraded).

### Permissions
Use these as delegated scopes or as application permissions with admin consent:

| Permission | Used for | Needed? |
|---|---|---|
| `User.Read.All` (or `Directory.Read.All`) | Users, account state, licence assignments | Required |
| `AuditLog.Read.All` | `signInActivity` (last sign-in dates) | Required for accurate results; without it the run is degraded |
| `Directory.Read.All` (or `Organization.Read.All`) | Tenant name, ID and verified domains (`/organization`), licence SKU names (`/subscribedSkus`) | Recommended. Required when you use `-TenantId` |

Delegated sign-in also needs an Entra role that can read sign-in activity, such as **Reports Reader**, **Security Reader** or **Global Reader**.

The interactive and device code sign-ins request `User.Read.All`, `Directory.Read.All` and `AuditLog.Read.All`.

### Graph requests (all `GET`)
- `/v1.0/organization`: tenant details and `-TenantId` verification
- `/v1.0/subscribedSkus`: licence names. Optional: when it can't be read, SKU IDs are shown instead.
- `/v1.0/users?$select=...,signInActivity&$top=999`: all pages, following `@odata.nextLink`

Throttling (HTTP 429) and transient server errors (5xx) are retried up to 4 times with exponential back-off.

## Sign-in options

| Method | How |
|---|---|
| Interactive browser (default) | `.\m365-inactiveusers-get.ps1`. Falls back to device code when the local browser listener fails. |
| Device code | `-UseDeviceCode` (alias `-Device`). For headless, SSH or remote sessions. |
| App-only certificate (thumbprint) | `-ClientId <appId> -TenantId <tenant> -CertificateThumbprint <thumbprint>` |
| App-only certificate (PFX file) | `-ClientId <appId> -TenantId <tenant> -CertificateFilePath ./app.pfx -CertificatePassword (Read-Host -AsSecureString)` |
| Existing session | An existing `Connect-MgGraph` session is reused automatically when it has the required permissions (and matches a GUID `-TenantId`). `-SkipConnection` always reuses the current session and never signs in. |

The script **only disconnects sessions it opened itself**. It always does this in a `finally` block, including after errors and early exits. A session you opened beforehand stays connected.

### Tenant safety
With `-TenantId` (a tenant GUID or any verified domain), the script checks the signed-in tenant against `/v1.0/organization` **before reading users or writing any file**. When the tenant is different, or cannot be read, the script exits with code `1` and writes no file.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `InactiveDays` (alias `DaysInactive`) | Int (1-365) | `90` | Days without a sign-in before an account counts as inactive. |
| `IncludeGuests` | Switch | On | Include guest users. Use `-IncludeGuests:$false` to exclude them. |
| `GenerateHtmlReport` | Switch | On | Write the HTML report. Use `-GenerateHtmlReport:$false` to skip it. |
| `OpenReportInBrowser` | Switch | On | Open the HTML report when the run finishes. The browser is never opened in a non-interactive session or on Linux without a display. |
| `NoBrowser` | Switch | Off | Don't open the browser (same as `-OpenReportInBrowser:$false`). |
| `OutputPath` (alias `OutputFolder`) | String | Script folder | Folder or file path. Supports relative paths and `~`. See [Output files](#output-files). |
| `ExportCsv` | Switch | On | Write the CSV export. Use `-ExportCsv:$false` to skip it. |
| `ExportJson` | Switch | Off | Also write a JSON file with metadata, data quality, summary and users. |
| `TenantId` | String | | Expected tenant (GUID or verified domain). Verified before anything is read or written. Also the sign-in tenant; required for certificate sign-in. |
| `UseDeviceCode` (alias `Device`) | Switch | Off | Device code sign-in. |
| `ClientId` (alias `AppId`) | String | | App (client) ID for app-only certificate sign-in. |
| `CertificateThumbprint` | String | | Certificate thumbprint in the current user's certificate store. |
| `CertificateFilePath` | String | | Path to a `.pfx` file. |
| `CertificatePassword` | SecureString | | Password of the `.pfx` file. |
| `SkipConnection` | Switch | Off | Reuse the current Graph session and never sign in. Exits `1` when there is no session. |
| `SkipModuleInstall` | Switch | Off | Don't install `Microsoft.Graph.Authentication` when it is missing; exit `1` instead. |
| `FailOnDegraded` | Switch | Off | Exit `2` when reports were written but some data could not be read. |
| `PassThru` | Switch | Off | Also write the per-user result objects to the pipeline. |
| `DebugMode` | Switch | Off | Write per-user processing details (all timestamps, licences) to the console and log. |

`-UseDeviceCode`, the certificate parameters and `-SkipConnection` are separate parameter sets, so you can only use one sign-in method at a time.

## Usage examples

```powershell
# Default: interactive sign-in, 90 days, guests included, CSV + HTML next to the script, opens the browser
.\m365-inactiveusers-get.ps1

# 30-day threshold, members only, write to ~/reports, don't open a browser
.\m365-inactiveusers-get.ps1 -InactiveDays 30 -IncludeGuests:$false -NoBrowser -OutputPath ~/reports

# Device code sign-in to an expected tenant, with JSON export
.\m365-inactiveusers-get.ps1 -UseDeviceCode -TenantId contoso.onmicrosoft.com -ExportJson

# Unattended app-only run (exit code 2 if sign-in activity or tenant details could not be read)
$password = Read-Host -AsSecureString -Prompt 'PFX password'
.\m365-inactiveusers-get.ps1 -ClientId 00000000-0000-0000-0000-000000000000 -TenantId contoso.onmicrosoft.com -CertificateFilePath ./app.pfx -CertificatePassword $password -NoBrowser -FailOnDegraded

# Named output files: ./reports/contoso.html, contoso.csv, contoso.json, contoso-log.txt
.\m365-inactiveusers-get.ps1 -OutputPath ./reports/contoso.html -ExportJson -NoBrowser

# Reuse your own session and work with the results in PowerShell (your session stays connected)
Connect-MgGraph -Scopes User.Read.All,Directory.Read.All,AuditLog.Read.All
$users = .\m365-inactiveusers-get.ps1 -SkipConnection -GenerateHtmlReport:$false -PassThru
$users | Where-Object { $_.ReviewCategory -eq 'Inactive' -and -not $_.IsUnlicensed } |
    Select-Object DisplayName, UserPrincipalName, LastSignIn, LastInteractiveSignIn, Licenses
```

## Output files

By default, files go in the folder that contains the script and use a timestamp (`yyyy-MM-dd-HHmm`):

| File | When |
|---|---|
| `inactive-users-YYYY-MM-DD-HHMM.csv` | Unless `-ExportCsv:$false` |
| `inactive-users-report-YYYY-MM-DD-HHMM.html` | Unless `-GenerateHtmlReport:$false` |
| `inactive-users-YYYY-MM-DD-HHMM.json` | With `-ExportJson` |
| `check-inactive-users-YYYY-MM-DD-HHMM.txt` | Run log, written with the reports |

`-OutputPath` accepts:
- **A folder**: an existing folder, a path ending in `/` or `\`, or a path without a file extension. The default file names are used, and missing folders are created.
- **A file**, for example `./reports/contoso.html`: the HTML report uses that name, and the other files use `contoso.csv`, `contoso.json` and `contoso-log.txt`.

**No file is written when the script exits with code `1`** (sign-in failure, tenant mismatch, users unreadable). All files are UTF-8, and times are the local time of the computer running the script.

### CSV / PassThru columns
The first 10 columns are the same, in the same order, as in earlier versions:

| Column | Description |
|---|---|
| `DisplayName`, `UserPrincipalName`, `UserType` | Identity (Member/Guest) |
| `AccountEnabled` | `True` / `False` |
| `ActivityStatus` | `Active`, `Inactive`, `Never Logged On` or `Unknown` |
| `LastSignIn` | Most recent sign-in of any kind; `Never` or `Unknown` |
| `DaysSinceLastSignIn` | Whole days since `LastSignIn` (`0` = today) |
| `IsUnlicensed`, `Licenses` | Licence state, for example `Licensed (2): EMSPREMIUM, SPE_E3` or `No licenses assigned` |
| `CreatedDate` | Account creation date |
| `AccountState` | `Enabled` / `Disabled` |
| `ReviewCategory` | `Active`, `Inactive`, `Never Logged On`, `Sign-in data unavailable` or `Disabled` |
| `LastInteractiveSignIn`, `LastNonInteractiveSignIn`, `LastSuccessfulSignIn` | The individual `signInActivity` timestamps |
| `LicenseCount`, `LicenseSkus` | Number and SKU part numbers of assigned licences |
| `GroupAssignedLicenseCount` | Licences assigned through group-based licensing |
| `LicenseAssignmentErrors` | Licence assignment errors, for example `EMSPREMIUM (CountViolation)` |
| `UserId` | Entra object ID |

### HTML report
- The header shows the **tenant name, default domain and tenant ID**, and separately the account or app that ran the report (**Connected as**).
- A data quality banner says whether everything was read, or lists what could not be read.
- Summary cards: Active, Inactive (enabled), Never Logged In (enabled), Sign-in Data Unavailable, Disabled, Licensed & Inactive/Never, Unlicensed, Guests, Total.
- Searchable tables per category, with last sign-in, days since, last interactive and non-interactive sign-in, licences (including assignment errors), user type, account state and created date.
- Every value from Microsoft Graph (tenant name, display names, UPNs, messages) is HTML-encoded.

### JSON (`-ExportJson`)
```json
{
  "Metadata":    { "ScriptVersion": "2.0", "GeneratedUtc": "...", "TenantName": "...", "TenantId": "...",
                   "ConnectedAs": "...", "InactiveDays": 90, "SignInDataAvailable": true, ... },
  "DataQuality": { "Complete": true, "Issues": [] },
  "Summary":     { "TotalUsers": 0, "ActiveUsers": 0, "InactiveUsers": 0, "NeverLoggedOn": 0,
                   "UnknownActivity": 0, "DisabledUsers": 0, "UnlicensedUsers": 0,
                   "LicensedInactiveUsers": 0, "LicenseAssignmentErrors": 0, "GuestUsers": 0, "GuestsExcluded": 0 },
  "Users":       [ { ...same columns as the CSV... } ]
}
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Completed. Also returned for a degraded run when `-FailOnDegraded` is not used. |
| `1` | Failed: module missing, sign-in failed, `-SkipConnection` without a session, tenant mismatch or tenant unreadable with `-TenantId`, users could not be read, or the reports could not be written. **No files are written.** |
| `2` | Reports written, but some data could not be read (sign-in activity or tenant details), and `-FailOnDegraded` was used. |

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| All users show **Unknown**, with "Sign-in activity could not be read (HTTP 403)" | The tenant has no Entra ID P1/P2, or the session lacks `AuditLog.Read.All`. Delegated sign-in also needs a role such as Reports Reader or Global Reader. Grant the permission or role, or license the tenant, and run the script again. |
| "Tenant details could not be read" | Grant `Directory.Read.All` or `Organization.Read.All`. With `-TenantId` this stops the run (exit 1). Without it, the run is degraded. |
| "Tenant mismatch" | The session is signed in to a different tenant from `-TenantId`. Sign in to the right tenant (or remove `-TenantId`). No file was written. |
| "Users could not be read" | Grant `User.Read.All` or `Directory.Read.All`. |
| Licences show as GUIDs | `/subscribedSkus` could not be read. Grant `Directory.Read.All` or `Organization.Read.All` to see SKU names. |
| Browser doesn't open | The script doesn't open a browser in non-interactive sessions, on Linux without `DISPLAY`/`WAYLAND_DISPLAY`, or with `-NoBrowser`. The report path is printed. |
| Your existing session was not reused | It lacks `User.Read.All`/`Directory.Read.All` plus `AuditLog.Read.All`, or it is for a different tenant. Use `-SkipConnection` to force reuse. |

## Scheduled / unattended use

Use app-only certificate sign-in with `-NoBrowser` and `-FailOnDegraded`, and check the exit code:

```powershell
pwsh -NoProfile -File ./m365-inactiveusers-get.ps1 -ClientId <appId> -TenantId contoso.onmicrosoft.com -CertificateThumbprint <thumbprint> -OutputPath /reports/inactive -ExportJson -NoBrowser -FailOnDegraded
if ($LASTEXITCODE -ne 0) { Write-Warning "Inactive users report exit code $LASTEXITCODE" }
```

The app registration needs the **application** permissions `User.Read.All`, `AuditLog.Read.All` and `Directory.Read.All` (or `Organization.Read.All`), with admin consent.

## Getting help

```powershell
Get-Help .\m365-inactiveusers-get.ps1 -Full
```

## Version history

### 2.0
- Fixed a parser error (unclosed blocks in the HTML report function) that stopped the script running on PowerShell 5.1 and 7. The file is now saved as UTF-8 with BOM.
- Inactivity now uses the most recent interactive, non-interactive or successful sign-in. Unreadable sign-in data is reported as **Unknown** (degraded) instead of "Never Logged On", and disabled accounts are counted separately.
- Fixed `0` days showing as "N/A". Licence SKU names, group-based assignments and assignment errors are now shown, and the tenant name is shown separately from the signed-in account.
- Added `-TenantId` verification, device code and app-only certificate sign-in, `-SkipConnection`, and safe session reuse and disconnect.
- Added `-OutputPath`, `-NoBrowser`, `-ExportCsv`, `-ExportJson`, `-FailOnDegraded`, `-PassThru` and `-SkipModuleInstall`, plus exit codes `0`/`1`/`2`.
- Added Graph retries for 429 and 5xx errors with paging, HTML encoding of every value, full comment-based help, and offline Pester tests (`tests/m365-inactiveusers-get.Tests.ps1`).

## Support

- **Source:** https://github.com/directorcia/Office365/blob/master/m365-inactiveusers-get.ps1
- **Issues:** https://github.com/directorcia/Office365/issues
- **Microsoft docs:** [signInActivity resource](https://learn.microsoft.com/en-us/graph/api/resources/signinactivity), [How to detect inactive user accounts](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-manage-inactive-user-accounts)

Script provided as is. Use at own risk. No guarantees or warranty provided.
