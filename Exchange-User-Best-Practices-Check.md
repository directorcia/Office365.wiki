# o365-mx-usr-all.ps1 Documentation

## Purpose

`o365-mx-usr-all.ps1` displays a quick visual best practice summary for all Exchange Online mailboxes. It prints one line per mailbox with a single character for each check (a to p), followed by the mailbox display name, forming a matrix that makes deviations easy to spot.

The script:
- Uses an existing Exchange Online session (for example one created with `o365-connect-exo.ps1` or a certificate connection script). It never connects, disconnects or changes anything in the tenant.
- Reads all mailboxes with `Get-EXOMailbox -ResultSize Unlimited` (requesting the extra properties the checks need), CAS mailbox settings with `Get-EXOCasMailbox`, and the Remote PowerShell setting with `Get-User`. The legacy `Get-Mailbox` and `Get-CASMailbox` cmdlets are used if the REST cmdlets are unavailable.
- Downloads the CIAOPS best practice baseline (or reads a local copy supplied with `-BaselinePath`).
- Optionally writes JSON, CSV or HTML reports, or returns a result object to the pipeline.

The script is read-only. It only calls `Get-*` cmdlets.

**Script Version:** 2.0
**PowerShell Requirements:** 5.1+ or PowerShell 7+
**Module Requirements:** ExchangeOnlineManagement (an existing Exchange Online connection is required)

## Reading the output

Each line looks like:

```
abcdefghijklmnop
U..X..XXX...X...:Break Glass
S..XX.XXX.XX....:Information
abcdefghijklmnop
```

Symbols:
- **.** (green) - the setting matches best practice.
- **X** (red) - the setting does not match best practice.
- **?** (yellow) - the value could not be determined (for example the baseline could not be downloaded, or the mailbox has no CAS settings).
- **S / R / U** - check *a* shows the mailbox type: Shared, Resource or User.

| Letter | Check | Pass when |
|--------|-------|-----------|
| a | Mailbox type | Informational: S = Shared, R = Resource (room/equipment), U = User |
| b | Enabled | `IsMailboxEnabled` is True |
| c | Inactive | `IsInactiveMailbox` is False |
| d | Remote PowerShell Enabled | `RemotePowerShellEnabled` is False |
| e | Retain Deleted Items | `RetainDeletedItemsFor` is at least the baseline value (30 days) |
| f | Deliver to Mailbox and Forward | Matches the baseline (False) |
| g | Litigation Hold Enabled | Matches the baseline (True) |
| h | Archive Mailbox Status | Matches the baseline (Active) |
| i | Auto-expanding Archive Enabled | Matches the baseline (True) |
| j | Hidden From Address Lists Enabled | Matches the baseline (False) |
| k | POP Enabled | Matches the baseline (False) |
| l | IMAP Enabled | Matches the baseline (False) |
| m | EWS Enabled | Matches the baseline (True); blank/organisation default is reported as ? |
| n | EWS Allow Outlook | Not explicitly blocked (blank counts as allowed) |
| o | EWS Allow Mac Outlook | Not explicitly blocked (blank counts as allowed) |
| p | Mailbox Audit Enabled | Matches the baseline (True) |

The check letters are printed before and after the matrix. A summary line shows the number of mailboxes and the Pass, Fail and Unknown counts. Discovery search mailboxes are skipped unless `-IncludeDiscoveryMailboxes` is used.

## Prerequisites

1. PowerShell 5.1+ or PowerShell 7+.
2. Exchange Online PowerShell module:

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

3. An existing Exchange Online connection, for example with [o365-connect-exo.ps1](https://github.com/directorcia/Office365/blob/master/o365-connect-exo.ps1) or a certificate connection script.
4. Network access to the CIAOPS baseline service, unless `-BaselinePath` is used.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-ExcludeSettings` | String[] | (none) | Letters (a-p) of checks to skip, for example `dhl`. Can be passed positionally: `.\o365-mx-usr-all.ps1 dhl` |
| `-Select` | Switch | False | Choose individual mailboxes from a grid view (`Out-GridView`, Windows desktop only) |
| `-Prompt` | Switch | False | Pause after each mailbox until ENTER is pressed |
| `-Debug` | Switch | False | Create a transcript log at `..\o365-mx-usr-all.txt` (parent folder, overwritten on each run) |
| `-Verbose` | Switch | False | Show progress messages and the meaning of each check letter |
| `-OutputMode` | String | Console | One of: Console, Plain, Object, Json, Csv, Html |
| `-OutputPath` | String | Auto-generated | Destination file for Json, Csv and Html output. A directory is accepted (a timestamped file is created inside it); missing parent folders are created |
| `-PassThru` | Switch | False | Also emit the result object to the pipeline when a console or file output mode is used |
| `-BaselinePath` | String | (none) | Read the best practice baseline from a local JSON file instead of downloading it |
| `-BaselineUrl` | String | CIAOPS baseline service | URL of the best practice baseline JSON |
| `-TimeoutSeconds` | Int | 30 | Timeout (1-600 seconds) for the baseline download |
| `-IncludeDiscoveryMailboxes` | Switch | False | Include discovery search mailboxes |
| `-FailOnDeviation` | Switch | False | Exit with code 3 when one or more checks fail (useful for scheduled checks) |

### Output modes

- **Console** (default) - Colored matrix with a summary.
- **Plain** - Same matrix without colors.
- **Object** - Returns the result object (`Summary`, `Mailboxes` with per-check `Value`, `Expected` and `Result`, `Diagnostics`, baseline source).
- **Json** - Writes the result object as JSON (UTF-8).
- **Csv** - One row per mailbox with the symbols and one column per check.
- **Html** - Styled HTML matrix; all dynamic values are HTML-encoded.

## Examples

```powershell
# Colored matrix for all mailboxes
.\o365-mx-usr-all.ps1

# Skip Remote PowerShell, archive status and IMAP checks
.\o365-mx-usr-all.ps1 dhl

# Choose mailboxes from a grid view
.\o365-mx-usr-all.ps1 -Select

# Show the meaning of each letter
.\o365-mx-usr-all.ps1 -Verbose

# HTML report
.\o365-mx-usr-all.ps1 -OutputMode Html -OutputPath C:\Reports -PassThru

# CSV report using a local baseline
.\o365-mx-usr-all.ps1 -OutputMode Csv -OutputPath .\mailbox-audit.csv -BaselinePath .\exchange-users.json

# Work with the results in the pipeline
.\o365-mx-usr-all.ps1 -OutputMode Object | Select-Object -ExpandProperty Mailboxes
```

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Completed successfully |
| 1 | Prerequisite or general error (module missing, not connected to Exchange Online, `-Select` without `Out-GridView`) |
| 2 | Mailboxes could not be retrieved |
| 3 | `-FailOnDeviation` was used and one or more checks failed |

## Troubleshooting

- **[001]** - The Exchange Online module is missing or there is no Exchange Online connection.
- **[002]** - The best practice baseline could not be downloaded or read. Baseline comparisons are reported as Unknown (?).
- **[003]** - Mailboxes could not be retrieved. The script exits with code 2.
- **[004]** - `-Select` was used but `Out-GridView` is not available.
- **[005]** - Unexpected error.

## Version History

**Version 2.0**
- Fixed most checks showing false failures: `Get-EXOMailbox` returns only default properties unless `-Properties` is supplied, so retention, forwarding, litigation hold, archive, hidden-from-GAL and audit values were missing. The same applied to `EwsAllowOutlook` and `EwsAllowMacOutlook` on `Get-EXOCasMailbox`.
- Fixed `-Select`: the grid only returned display name and UPN, so the selected mailboxes lost all other properties. Selections are now mapped back to the full mailbox objects.
- Fixed a terminating error under StrictMode when `RemotePowerShellEnabled` was not present on the user object.
- EWS disabled is now shown as a failure (X) instead of ?.
- Scheduling mailboxes are shown as U (they report `IsShared = True`), and mailboxes without CAS settings are reported as Unknown without noisy errors.
- Only discovery search mailboxes are skipped; user mailboxes whose name contains "Discovery" are no longer excluded.
- Missing values and a failed baseline download are reported as Unknown instead of failure.
- Does not clear the screen and never disconnects the Exchange Online session.
- Reads CAS and user data in bulk instead of one call per mailbox.
- Adds `-OutputMode`, `-OutputPath`, `-PassThru`, `-BaselinePath`, `-BaselineUrl`, `-TimeoutSeconds`, `-IncludeDiscoveryMailboxes` and `-FailOnDeviation`. The existing `-ExcludeSettings` (including positional letters), `-Select`, `-Prompt`, `-Debug` and `-Verbose` behaviour is kept.
- Comment-based help renders with `Get-Help -Full`; PSScriptAnalyzer clean; UTF-8 with BOM and LF line endings.

## Additional Information

- Blog post: [Exchange user best practices script](https://blog.ciaops.com/2021/06/09/exchange-user-best-practices-script/)
- Source: [o365-mx-usr-all.ps1](https://github.com/directorcia/Office365/blob/master/o365-mx-usr-all.ps1)
