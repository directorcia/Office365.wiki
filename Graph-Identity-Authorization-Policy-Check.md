# graph-idauthpolicy-get.ps1 Documentation

## Purpose

`graph-idauthpolicy-get.ps1` reads the Microsoft Entra ID authorization policy and the authentication methods policy through Microsoft Graph and compares them with the CIAOPS best practice baseline (`https://raw.githubusercontent.com/directorcia/bp/main/EntraID/authorization.json`).

The script:
- Connects to Microsoft Graph with the read-only `Policy.Read.All` permission, or reuses an existing Graph session.
- Reads `GET /v1.0/policies/authorizationPolicy` and `GET /v1.0/policies/authenticationMethodsPolicy`.
- Downloads the best practice baseline (or reads a local copy supplied with `-BaselinePath`).
- Reports each setting with its current value, the recommended value and a result of **Pass**, **Fail**, **Unknown** or **Info**.
- Lists each authentication method configuration and its state (enabled/disabled) for information.
- Optionally writes JSON, CSV or HTML reports, or returns a result object to the pipeline.

The script is read-only. It never changes tenant settings and does not disconnect a Microsoft Graph session that already existed.

**Script Version:** 2.0
**PowerShell Requirements:** 5.1+ or PowerShell 7+
**Module Requirements:** Microsoft.Graph.Authentication

## Settings compared

Authorization policy:
- Block legacy MSOnline (MSOL) PowerShell (`blockMsolPowerShell`)
- Allow invites from (`allowInvitesFrom`)
- Allowed to sign up for email-based subscriptions (`allowedToSignUpEmailBasedSubscriptions`)
- Allow email-verified users to join organization (`allowEmailVerifiedUsersToJoinOrganization`)
- Allow Self Service Password Reset (`allowedToUseSSPR`)
- Allow user consent for risky apps (`allowUserConsentForRiskyApps`)
- Guest user access (`guestUserRoleId`, shown with a friendly name)
- User consent policies (`permissionGrantPoliciesAssigned`, compared as a set)

Default user role permissions:
- Users can create tenants (`allowedToCreateTenants`)
- Users can register applications (`allowedToCreateApps`)
- Users can create security groups (`allowedToCreateSecurityGroups`)
- Users can read other users (`allowedToReadOtherUsers`)
- Users can read BitLocker keys for owned devices (`allowedToReadBitlockerKeysForOwnedDevice`)

Authentication methods policy (information only):
- Each `authenticationMethodConfigurations` entry and its `state`
- Policy migration state (`policyMigrationState`)

Result meanings:
- **Pass** - the tenant value matches the baseline (case-insensitive; lists compared as sets).
- **Fail** - the tenant value differs from the baseline. The recommended value is shown.
- **Unknown** - Graph did not return the setting, or the authentication methods policy could not be read.
- **Info** - reported for information, or no baseline value was available for comparison.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-Debug` | Switch | False | Create a transcript log at `.\graph-idauthpolicy-get.txt` (overwritten on each run) |
| `-Prompt` | Switch | False | Show the connected account and ask for confirmation before reading the tenant. Any answer other than Y stops the script with exit code 1 |
| `-OutputMode` | String | Console | One of: Console, Plain, Object, Json, Csv, Html |
| `-OutputPath` | String | Auto-generated | Destination file for Json, Csv and Html output. A directory is accepted (a timestamped file is created inside it); missing parent folders are created |
| `-PassThru` | Switch | False | Also emit the result object to the pipeline when a console or file output mode is used |
| `-BaselinePath` | String | (none) | Read the best practice baseline from a local JSON file instead of downloading it |
| `-BaselineUrl` | String | CIAOPS bp repository | URL of the best practice baseline JSON file |
| `-TimeoutSeconds` | Int | 30 | Timeout (1-600 seconds) for the baseline download |
| `-NoConnect` | Switch | False | Do not call `Connect-MgGraph`; use an existing Microsoft Graph session. Stops with an error if none exists |
| `-SkipAuthenticationMethods` | Switch | False | Do not read the authentication methods policy |
| `-FailOnDeviation` | Switch | False | Exit with code 2 when one or more settings differ from the baseline (useful for scheduled checks) |

### Output modes

- **Console** (default) - Colored report grouped by section, with a summary.
- **Plain** - Same report without colors.
- **Object** - Returns the result object (`Summary`, `Findings`, `Diagnostics`, `AuthorizationPolicy`, `AuthenticationMethodsPolicy`, account, tenant and baseline source).
- **Json** - Writes the result object as JSON (UTF-8).
- **Csv** - One row per finding with columns `Section`, `Setting`, `Value`, `Expected`, `State`, plus any diagnostics.
- **Html** - Styled HTML report; all dynamic values are HTML-encoded.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Completed successfully |
| 1 | Stopped by the user at the `-Prompt` confirmation, or an error (not connected, authorization policy could not be read) |
| 2 | `-FailOnDeviation` was used and one or more settings differ from the baseline |

## Examples

```powershell
# Colored console report
.\graph-idauthpolicy-get.ps1

# Confirm the connected account first
.\graph-idauthpolicy-get.ps1 -Prompt

# HTML report in a folder, and return the result object
.\graph-idauthpolicy-get.ps1 -OutputMode Html -OutputPath C:\Reports -PassThru

# CSV report using a local baseline file
.\graph-idauthpolicy-get.ps1 -OutputMode Csv -OutputPath .\authpolicy.csv -BaselinePath .\authorization.json

# Use an existing Graph session and work with the findings
.\graph-idauthpolicy-get.ps1 -NoConnect -OutputMode Object | Select-Object -ExpandProperty Findings

# Scheduled check that fails when settings deviate
.\graph-idauthpolicy-get.ps1 -NoConnect -OutputMode Plain -FailOnDeviation
```

## Required Permissions and Scope

- `Policy.Read.All` (delegated or application).

Version 2.0 no longer requests the write permissions `Policy.ReadWrite.Authorization` and `Policy.ReadWrite.AuthenticationMethod`.

## Prerequisites

1. PowerShell 5.1+ or PowerShell 7+.
2. Microsoft Graph PowerShell authentication module:

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
```

3. Network access to `graph.microsoft.com` and, unless `-BaselinePath` is used, to `raw.githubusercontent.com`.

## Troubleshooting

- **[001]** - Stopped at the `-Prompt` confirmation.
- **[002]** - General error, for example no Microsoft Graph session when `-NoConnect` is used, or the Graph module is missing.
- **[003]** - The best practice baseline could not be loaded. Settings are still reported, marked Info, without comparison.
- **[004]** - The authorization policy could not be read (permissions or connectivity). The script exits with code 1.
- **[005]** - The authentication methods policy could not be read. It is recorded as a diagnostic and the rest of the report is produced.

## Version History

**Version 2.0**
- Fixed the authorization policy being read from `.value`; the policy is a singleton returned at the top level, so every setting was previously blank.
- Fixed authentication methods being listed with mismatched states (parallel arrays indexed separately).
- Fixed the inverted colouring of "Users can read other users".
- Comparisons are now case-insensitive equality instead of regular-expression `-notmatch`.
- Requests only the read-only `Policy.Read.All` scope and uses the v1.0 endpoints.
- Adds guest user access and user consent policy checks.
- Handles a failed baseline download without failing, reports missing settings as Unknown, and is safe under StrictMode 3.0.
- Does not clear the screen and does not disconnect an existing Graph session.
- Adds `-OutputMode`, `-OutputPath`, `-PassThru`, `-BaselinePath`, `-BaselineUrl`, `-TimeoutSeconds`, `-NoConnect`, `-SkipAuthenticationMethods` and `-FailOnDeviation`. The legacy `-Debug` and `-Prompt` switches are kept.
- Comment-based help renders with `Get-Help -Full`; PSScriptAnalyzer clean; UTF-8 with BOM and LF line endings.
