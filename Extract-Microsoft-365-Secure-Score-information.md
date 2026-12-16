## Overview

`o365-secure-score-extract.ps1` (in `Analysis/Secure Score/` of the Office365 repository) is a read-only PowerShell script that extracts Microsoft 365 security posture data for one or more tenants and writes it to UTF-8 JSON for analysis, reporting, or upload to an AI tool. For each tenant it collects:

- Secure Score latest snapshot and recent history
- Secure Score control profiles joined to the latest control scores, classified as open, fully achieved, addressed with points remaining, not applicable, or unknown
- Conditional Access policies, with built-in Entra role names resolved
- Identity Security Defaults status
- MFA registration activity events for the last 30 days
- Per-user MFA adoption counts (members-only and all-users figures)

It writes a full JSON file, an optional smaller compact JSON file sized for AI tools, and returns one summary object per tenant to the pipeline. The script only reads from Microsoft Graph and never changes the tenant.

Script: [Analysis/Secure Score/o365-secure-score-extract.ps1](https://github.com/directorcia/Office365/blob/master/Analysis/Secure%20Score/o365-secure-score-extract.ps1)

## Prerequisites

- **PowerShell**
  - Windows PowerShell 5.1 or PowerShell 7+ (Windows, macOS, Linux). `#requires -Version 5.1` is enforced.
- **Microsoft.Graph.Authentication module**
  - Only the authentication module is needed (all data is read with `Invoke-MgGraphRequest`).
  - Install with: `Install-Module Microsoft.Graph.Authentication -Scope CurrentUser`
- **Microsoft Graph permissions**
  - Delegated scopes (interactive or device-code sign-in), or the same names as application permissions with admin consent (certificate sign-in):

| Permission | Used for |
|---|---|
| `SecurityEvents.Read.All` | Secure Score and Secure Score control profiles |
| `Policy.Read.All` | Conditional Access policies and Security Defaults |
| `Reports.Read.All` | MFA registration activity and registration details reports |
| `Directory.Read.All` | Tenant verification (organization and verified domains) |
| `AuditLog.Read.All` | Per-user MFA adoption (`userRegistrationDetails`) |

- **Microsoft 365 tenant**
  - An account (or app registration) in the target tenant that already holds, or can consent to, the scopes above.
- Conditional Access role names are resolved from a local table, so no extra permission is needed for that.

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `TenantDomain` | string | Yes | | Primary or verified domain (for example `contoso.onmicrosoft.com`) or Entra tenant GUID. Accepts pipeline input for multi-tenant runs. Aliases: `Tenant`, `Domain`, `TenantId`. |
| `DataFile` | string | No | auto | Output path for the full JSON file. A leading `~` expands to the home folder. If omitted, or when several tenants are piped in, a timestamped name is generated (inside `DataFile` when it is an existing folder or ends with a separator). Aliases: `OutputPath`, `OutFile`. |
| `ScoreHistoryCount` | int | No | 5 | Number of Secure Score history snapshots to retrieve (1 to 90). |
| `Compact` | switch | No | off | Also writes a smaller `*_compact.json` file for AI tools and upload-limited workflows. |
| `GraphBaseUri` | string | No | `https://graph.microsoft.com` | Bare `https://<host>` address (no path, version, port, query or fragment). Only five Microsoft Graph hosts are allowed: `graph.microsoft.com`, `graph.microsoft.us`, `dod-graph.microsoft.us`, `microsoftgraph.chinacloudapi.cn`, `graph.microsoft.de`. Prefer `-Environment` for national clouds. |
| `MaxRetries` | int | No | 3 | Retry attempts (0 to 10) for transient Graph errors (408, 429, 500, 502, 503, 504). |
| `InitialBackoffMs` | int | No | 1000 | Initial exponential backoff in milliseconds (100 to 60000) when no `Retry-After` header is returned. |
| `TranscriptPath` | string | No | | File path for `Start-Transcript` logging. Also started automatically with `-Debug`. Alias: `LogPath`. |
| `ForceReconnect` | switch | No | off | Disconnects and signs in again even if a matching Graph session already exists. |
| `UseDeviceCode` | switch | No | off | Delegated device-code sign-in for headless, SSH, Linux and container sessions. Cannot be combined with certificate parameters. |
| `ClientId` | string (GUID) | With certificate | | Application (client) ID of your app registration. Required with `-CertificateThumbprint` or `-CertificateName`; optional with interactive or device-code sign-in. |
| `CertificateThumbprint` | string | No | | 40-character thumbprint of a certificate in the certificate store. Selects app-only certificate sign-in (requires `-ClientId`). |
| `CertificateName` | string | No | | Certificate subject name, as an alternative to `-CertificateThumbprint` (requires `-ClientId`). |
| `CompactConditionalAccessLimit` | int | No | 50 | Maximum Conditional Access policies written to the compact file (0 to 1000, `0` = no limit). |
| `ExcludeNotApplicable` | switch | No | off | Leaves control profiles that do not apply to the tenant out of `SecureScoreControls.All` in the full file. Counts are unchanged. |
| `Redact` | switch | No | off | Redacts user identifiers before anything is written to disk (see [Redaction](#redaction--redact)). |
| `Environment` | string | No | | National cloud passed to `Connect-MgGraph`: `Global`, `USGov`, `USGovDoD`, `China`, `Germany`. Selects the matching Graph host unless `-GraphBaseUri` is given. |
| `FailOnDegraded` | switch | No | off | Exit code `2` when every tenant was extracted but a stage was `Degraded` or `NoData`. |

The script also supports the common parameters, including `-WhatIf` and `-Confirm` (`SupportsShouldProcess`), `-Verbose` and `-Debug`.

### Sign-in modes

| Mode | How to select it | Notes |
|---|---|---|
| Interactive (delegated) | Default | Reuses an existing Graph session when any verified domain or the tenant GUID matches and the scopes are already consented. |
| Device code (delegated) | `-UseDeviceCode` | No local browser needed. |
| Certificate (app-only) | `-ClientId` with `-CertificateThumbprint` or `-CertificateName` | The app registration needs the five permissions above as **application** permissions with admin consent. The MFA registration activity report is delegated-only, so that stage is `Skipped` for app-only sign-ins (per-user MFA adoption is still collected). `CollectedBy` is recorded as `<AppName> (<ClientId>) [AppOnly]`. |

## How It Works

1. **Initialization**
   - Validates parameters (domain or GUID, Graph host allowlist, certificate options) and checks that `Microsoft.Graph.Authentication` is installed.
   - Connects to Microsoft Graph with the required scopes (or reuses a matching session) and verifies the tenant against its verified domains and tenant ID.

2. **Data Collection Stages**

| Stage | `StageStatus` key | Graph endpoint | On failure |
|---|---|---|---|
| 1. Secure Score history | `SecureScore` | `beta/security/secureScores` | Core: stops that tenant, keeps `*_partial.json` |
| 2. Secure Score control profiles | `ControlProfiles` | `beta/security/secureScoreControlProfiles` | Core: stops that tenant, keeps `*_partial.json` |
| 3. Conditional Access policies | `ConditionalAccess` | `v1.0/identity/conditionalAccess/policies` | Degraded, export still written |
| 4. Security Defaults | `SecurityDefaults` | `v1.0/policies/identitySecurityDefaultsEnforcementPolicy` | Degraded, export still written |
| 5. MFA registration activity (30 days) | `MfaRegistrationActivity` | `beta/reports/authenticationMethods/userRegistrationActivity(period='d30')` | Degraded; `Skipped` for app-only sign-in |
| 6. Per-user MFA adoption | `MfaAdoption` | `beta/reports/authenticationMethods/userRegistrationDetails` | Degraded, export still written |

   - Each stage is recorded in `StageStatus` with `Status` (`Succeeded`, `Degraded`, `Skipped` or `NoData`), `Error`, `Reason` and `ItemCount`. When `-Compact` is used a `CompactExport` entry is added.
   - If Graph returns no Secure Score snapshots (for example a new tenant), the `SecureScore` stage is `NoData`, not `Succeeded`, and no control is scored. Empty open-control lists then do not mean the tenant is clean.
   - `DataQuality` summarises the run: `Complete` (false when any stage is `Degraded` or `NoData`), `DegradedStages`, `NoDataStages`, `SkippedStages` and a `Note`. Treat a degraded, no-data or skipped data set as unknown, not as empty or clean.
   - A `*_partial.json` checkpoint is written after each stage and removed once the final file is saved.

3. **Output Generation**
   - Saves the full JSON file and, with `-Compact`, the compact file. Parent folders are created when needed.
   - Emits a summary object per tenant.

4. **Completion**
   - Displays file paths, sizes, and a run summary (processed, skipped, failed, elapsed).
   - When several tenants are piped in, a failing tenant does not stop the others; failures are listed at the end and a terminating error is raised.

## Control classification

Control profiles are joined to the latest Secure Score `controlScores` (`controlName` equals the profile `id`). `pointsAvailable` is the profile `maxScore` minus the current score, floored at 0.

- **Control state:** only the latest `controlStateUpdates` entry, by `updatedDateTime`, decides the state. Microsoft Graph state names are used: `Ignored`, `ThirdParty` and `Reviewed` are addressed; `Default` (or no state) is open, so a control set back to `Default` is open again. The legacy names `completed`, `riskAccepted` and `alternativeMitigation` from earlier versions are still treated as addressed. Matching ignores case, spaces and punctuation. Each scored profile gains `effectiveState` and `effectiveStateUpdatedDateTime`.

| Classification | Rule | Field |
|---|---|---|
| Open | Scored, `pointsAvailable` > 0, not addressed | `Open`, `OpenControlCount`, `TopOpen` |
| Addressed with points remaining | Scored, `pointsAvailable` > 0, addressed | `AddressedWithPointsRemaining` |
| Fully achieved | Scored and already at full marks | `FullyAchievedCount` |
| Not applicable | Catalog profile with no entry in the latest `controlScores` | `NotApplicableCount` |
| Unknown | Scored control with no known maximum score (for example no matching profile) | `UnknownMaxCount`, `Unknown` |

- `TopOpen` holds the top 25 open controls, ordered by `pointsAvailable` descending, then by rank (rank 0 or null last).
- `TotalPointsAvailable` is the sum of `pointsAvailable` across scored controls, including addressed gaps.
- `TotalProfileCount` (`TotalCount` in the compact file) is the whole control-profile catalog, not the scored set.

## MFA figures

- `MfaRegistrationSummary` holds registration **activity events** for the last 30 days. It is not a point-in-time registration status; `MfaRegistrationSummaryDescription` explains this in the file.
- `MfaAdoptionSummary` is a current snapshot from `userRegistrationDetails`. Only counts are stored, never per-user data.
  - **Members-only figures (use these for adoption rates):** `MemberUserCount`, `MemberMfaRegisteredCount`, `MemberMfaRegisteredPercent`, `MemberMfaCapableCount`, `MemberMfaCapablePercent`, `MemberPasswordlessCapableCount`, `MemberAdminCount`, `MemberAdminWithoutMfaCount`.
  - **Guests:** `GuestUserCount`, `GuestMfaRegisteredCount`.
  - **All users (include guests):** `TotalUsers`, `MfaRegisteredCount`, `MfaRegisteredPercent`, `MfaCapableCount`, `MfaCapablePercent`, `PasswordlessCapableCount`, `SsprEnabledCount`, `SsprRegisteredCount`, `SsprCapableCount`, `AdminCount`, `AdminMfaRegisteredCount`, `AdminMfaCapableCount`, `AdminsWithoutMfaCount`, plus `MethodsRegisteredCounts`, `DefaultMfaMethodCounts` and `UserTypeCounts`.
  - In tenants with many guests the all-users percentage can be far lower than the members-only figure. Disabled accounts are still counted because the report does not expose `accountEnabled` (see `MemberFiguresNote`).

## Conditional Access role resolution

Each Conditional Access policy gains `ResolvedRoles` with `IncludeRoles` and `ExcludeRoles` as `Id` and `Name` pairs. Names come from a local table of 139 built-in Microsoft Entra role template IDs, so no extra Graph permission or call is needed. Custom roles, or roles added after the table was built, are named `Unknown or custom role`.

## Output

- **Full Data File**: all collected data.
  - Filename: `[Tenant]_ss_[yyyyMMdd_HHmmss].json` (non-alphanumeric characters in the tenant become `-`), or the `-DataFile` path.
  - Top-level properties: `Tenant`, `CollectionDate`, `TenantId`, `CollectedBy`, `SecureScore` (`Latest`, `History`, `HistoryOrdering`), `SecureScoreControls`, `ConditionalAccess`, `SecurityDefaults`, `MfaRegistrationSummary`, `MfaRegistrationSummaryDescription`, `MfaAdoptionSummary`, `MfaAdoptionSummaryDescription`, `StageStatus`, `Redacted`, `ExportOptions`, `DataQuality`.
  - `ExportOptions` records `Redacted`, `ExcludeNotApplicable` and `GraphEnvironment`.
- **Compact Data File** (optional, `-Compact`): same base name with `_compact`, for example `[Tenant]_ss_[timestamp]_compact.json`.
  - Keeps the latest score, a history summary (count, oldest and newest date), control counts, `TopOpen` (25) and `Unknown` controls, Conditional Access policies (first `-CompactConditionalAccessLimit`, with `ConditionalAccessTotalCount` and `ConditionalAccessTruncated`), Security Defaults, both MFA summaries, `StageStatus`, `Redacted`, `ExportOptions` and `DataQuality`.
  - Drops the generic per-control description and lists it in `ExportOptions.CompactTrimmedFields` (`SecureScore.Latest.controlScores[].description`). In live tenant tests the compact file was about 28 to 33% smaller than before this change.
  - `implementationCost` and `userImpact` are normalised to `Low`, `Moderate`, `High` or `Unknown` (`Medium` becomes `Moderate`).
- **`-ExcludeNotApplicable`**: removes not-applicable profiles from `SecureScoreControls.All` in the full file only. `NotApplicableCount` and `TotalProfileCount` are unchanged. In live tenant tests the full file was about 48 to 49% smaller.
- **Summary object** (pipeline): `Tenant`, `TenantId`, `CollectedBy`, `CollectionDate`, `FullDataFile`, `FullSizeKB`, `CompactDataFile`, `CompactSizeKB`, `LatestScore`, `MaxScore`, `OpenControlCount`, `ScoredControlCount`, `FullyAchievedCount`, `AddressedWithPointsRemaining`, `NotApplicableCount`, `UnknownMaxCount`, `TotalPointsAvailable`, `ConditionalAccessCount`, `SecurityDefaultsEnabled`, `MfaRecordCount`, `MfaAdoptionUserCount`, `MfaRegisteredCount`, `MfaCapableCount`, `MfaMemberUserCount`, `MfaMemberRegisteredCount`, `MfaMemberRegisteredPercent`, `MfaMemberCapableCount`, `MfaMemberCapablePercent`, `MfaMemberAdminWithoutMfaCount`, `MfaGuestUserCount`, `StagesSucceeded`, `StagesDegraded`, `StagesSkipped`, `StagesNoData`, `StageErrors`, `Redacted`, `ElapsedSeconds`.

### Redaction (`-Redact`)

`-Redact` is off by default. When used, before anything is written to disk:

- User GUIDs in Conditional Access `includeUsers` and `excludeUsers` become stable placeholders such as `[redacted-user-1]` (keywords such as `All`, `None` and `GuestsOrExternalUsers` are kept).
- `controlStateUpdates` `updatedBy` and `comment` values become `[redacted]`.
- The user name part of `CollectedBy` is replaced (for example `[redacted]@contoso.com`).
- Both files record `Redacted = true`.

Not changed: group, role, application and location identifiers, the tenant domain and tenant ID, output file names, Conditional Access policy names, and console or transcript output (which can show the signed-in account). Review a redacted file before sharing it.

### Exit codes

| `$LASTEXITCODE` | Meaning |
|---|---|
| `0` | All requested tenants were extracted (default, even if a stage was degraded) |
| `1` | At least one tenant failed (after every piped tenant was attempted) |
| `2` | Only with `-FailOnDegraded`: every tenant succeeded but a stage was `Degraded` or `NoData` (a `Skipped` stage does not count) |

## Error Handling & Debugging

- Transient Graph errors (408, 429, 500, 502, 503, 504) are retried up to `-MaxRetries` times. `Retry-After` is honoured as delta-seconds or an HTTP date (capped at 120 seconds); otherwise exponential backoff starts at `-InitialBackoffMs`, capped at 60 seconds, with jitter. `Microsoft.Graph.Authentication` 2.x also retries 429/5xx internally.
- Permission errors (for example HTTP 403) on non-core stages mark that stage `Degraded` with the error in `StageStatus` instead of being hidden.
- Use `-Verbose` for detailed progress and `-Debug` for debug output plus an automatic transcript. On Windows PowerShell 5.1, `-Debug` does not prompt at each message.
- If a core stage fails, the `*_partial.json` checkpoint is kept for recovery.
- Secure Score, control profiles and both MFA reports use Microsoft Graph **beta** endpoints, so their shape can change.

## Example Usage

```powershell
# Basic usage (auto-generates output file)
.\o365-secure-score-extract.ps1 -TenantDomain 'contoso.onmicrosoft.com'

# Specify output file and generate compact summary as well
.\o365-secure-score-extract.ps1 -TenantDomain 'contoso.com' -DataFile 'C:\Reports\Secure Score\contoso.json' -Compact -Verbose

# Several tenants over the pipeline, with a transcript
'tenant1.onmicrosoft.com', 'tenant2.onmicrosoft.com' | .\o365-secure-score-extract.ps1 -Compact -TranscriptPath 'C:\Logs\extract.log'

# Device-code sign-in (no browser on this machine), output under the home folder
./o365-secure-score-extract.ps1 -TenantDomain 'contoso.onmicrosoft.com' -UseDeviceCode -DataFile '~/reports/contoso.json'

# Unattended app-only certificate sign-in
./o365-secure-score-extract.ps1 -TenantDomain 'contoso.onmicrosoft.com' -ClientId '00000000-0000-0000-0000-000000000000' -CertificateThumbprint 'A1B2C3D4E5F60718293A4B5C6D7E8F9012345678' -Compact

# Smaller, redacted files to share with a reviewer or AI tool
./o365-secure-score-extract.ps1 -TenantDomain 'contoso.onmicrosoft.com' -UseDeviceCode -Compact -Redact -ExcludeNotApplicable -DataFile '~/reports/contoso.json'

# US Government cloud, exit code 2 if any stage is degraded or has no data
.\o365-secure-score-extract.ps1 -TenantDomain 'contoso.us' -Environment USGov -FailOnDegraded

# Preview without connecting or writing files
.\o365-secure-score-extract.ps1 -TenantDomain 'contoso.onmicrosoft.com' -WhatIf
```

## AI prompt files

The same folder holds prompts to use with the JSON export in an AI tool:

| File | Purpose |
|---|---|
| `prompt-short.txt` | Short prioritised action plan |
| `prompt-long.txt` | Detailed, educational analysis for administrators |
| `prompt-asd.txt` | Assessment against ASD cloud security guidance (the Blueprint) |
| `prompt-e8.txt` | Assessment against the ACSC Essential Eight |

The prompts tell the AI tool to use the members-only MFA figures and to treat `Degraded`, `NoData` or `Skipped` stages as unknown rather than clean.

## Testing

Offline Pester 5 tests (all Graph calls mocked, 109 tests) are in [tests/o365-secure-score-extract.Tests.ps1](https://github.com/directorcia/Office365/blob/master/tests/o365-secure-score-extract.Tests.ps1):

```powershell
Invoke-Pester -Path ./tests/o365-secure-score-extract.Tests.ps1
```

## Additional Notes

- **Security**: Output files contain tenant configuration (policy names, group and role IDs, user counts). Use `-Redact` and review files before sharing them.
- **Read-only**: The script only issues Graph GET requests and never changes the tenant.
- **Compatibility**: Existing JSON property names are unchanged between versions; new properties are additive, so tools and prompts built on earlier exports keep working.
- **Performance**: Data collection time depends on tenant size and network speed (Secure Score is typically 5 to 30 seconds).
- **Support**: For Microsoft Graph permission issues, check `StageStatus` for the failing stage and make sure your account or app has the required consented scopes.

---

For further customization or troubleshooting, run `Get-Help .\o365-secure-score-extract.ps1 -Full` and review the script's inline comments and debug output.
