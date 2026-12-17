# ASD OWA Mailbox Policy Settings Check (`asd-owamail-get.ps1`)

**Script:** [`asd-owamail-get.ps1`](https://github.com/directorcia/Office365/blob/master/asd-owamail-get.ps1)  
**Version:** 2.0  
**Author:** CIAOPS  
**ASD Reference:** [ASD's Blueprint for Secure Cloud — Outlook web app policies](https://blueprint.asd.gov.au/configuration/exchange-online/roles/outlook-web-app-policies/)

---

## Overview

`asd-owamail-get.ps1` audits Exchange Online Outlook on the web (OWA) mailbox policies against the Australian Signals Directorate (ASD) Blueprint for Secure Cloud baseline. The baseline is a JSON file (default fetched from GitHub) in which each top-level property is an OWA mailbox policy name and its child properties are the required setting values. The script reports **PASS**, **FAIL**, **IGNORED**, or **N/A** for every setting and always produces a self-contained HTML report.

It is **strictly read-only** and only calls Exchange Online `Get-*` cmdlets:
- `Get-ConnectionInformation` (session reuse and tenant metadata)
- `Get-OrganizationConfig` (tenant display name and organization domain)
- `Get-AcceptedDomain` (tenant verification when `-TenantId` is specified)
- `Get-OwaMailboxPolicy` (retrieves OWA mailbox policies)

### Key Capabilities

- Reuses an existing Exchange Online session or connects via interactive sign-in, device code (`-UseDeviceCode` / `-Device`), or app-only certificate authentication (`-ClientId` / `-AppId`)
- Verifies `-TenantId` (tenant GUID or any accepted domain) before reading policies or writing any file; exits `1` with zero files written on mismatch
- Disconnects **only** when the script opened the session itself
- Downloads the latest ASD baseline from GitHub, accepts a local/URL custom baseline, and falls back to built-in ASD Blueprint defaults (the run is then flagged **Degraded**)
- HTML-encoded HTML report plus optional CSV, JSON, and detailed log
- Headless-safe: `-NoBrowser`, and the browser is skipped automatically in non-interactive or headless Linux sessions
- CI/CD-friendly exit codes (`0`, `1`, `2`) with `-FailOnNonCompliant`, `-FailOnDegraded`, and `-PassThru`

---

## Requirements

- **PowerShell:** Windows PowerShell 5.1 or PowerShell 7+ (Windows, Linux, macOS)
- **Module:** `ExchangeOnlineManagement` (3.x recommended)
  ```powershell
  Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser
  ```
- **Permissions:** any read-only Exchange Online role, such as Exchange Administrator, Global Administrator, Global Reader, View-Only Organization Management, or Compliance Administrator (or an app-only certificate registration with equivalent read access)
- **Internet access** to download the default baseline (otherwise built-in defaults are used)

---

## Parameters

| Parameter | Alias(es) | Type | Default | Description |
|-----------|-----------|------|---------|-------------|
| `-ExportToCSV` | — | Switch | `False` | Export results to CSV (`Policy,Setting,CurrentValue,RequiredValue,Status`) |
| `-CSVPath` | — | String | `<OutputPath>/asd-owamail-get-<ts>.csv` | Custom CSV path (supports `~` and relative paths) |
| `-ExportJson` | — | Switch | `False` | Export metadata, tenant, summary and checks to JSON |
| `-JsonPath` | — | String | `<OutputPath>/asd-owamail-get-<ts>.json` | Custom JSON path |
| `-BaselinePath` | — | String | GitHub `owamail.json` URL | Local path or HTTP(S) URL of a baseline JSON file |
| `-OutputPath` | `-OutputFolder` | String | Script parent directory | Folder for default HTML, CSV, JSON and log files |
| `-HTMLPath` | `-HtmlReportPath` | String | `<OutputPath>/asd-owamail-get-<ts>.html` | Custom HTML report path |
| `-DetailedLogging` | — | Switch | `False` | Write a detailed log after a successful run |
| `-LogPath` | — | String | `<OutputPath>/asd-owamail-get-<ts>.log` | Custom log path |
| `-IgnoreSettings` | — | String[] | `ChangePasswordEnabled` | Baseline settings to treat as informational (IGNORED). Accepts an array or comma-separated string; `@()` ignores nothing |
| `-IncludeAllPolicies` | — | Switch | `False` | Also evaluate extra custom tenant OWA policies against the baseline Default settings |
| `-NoBrowser` | — | Switch | `False` | Do not open the report (also auto-skipped headless) |
| `-TenantId` | `-Organization`, `-TenantDomain` | String | — | Expected tenant GUID or accepted domain; verified before reading or writing |
| `-SkipConnection` | — | Switch | `False` | Require an existing session; never connect |
| `-UseDeviceCode` | `-Device` | Switch | `False` | Device code sign-in |
| `-ClientId` | `-AppId` | String | — | App (client) ID for certificate authentication |
| `-CertificateThumbprint` | — | String | — | Certificate thumbprint (current user store) |
| `-CertificateFilePath` | — | String | — | PFX file path |
| `-CertificatePassword` | — | SecureString | — | PFX password |
| `-FailOnNonCompliant` | — | Switch | `False` | Exit `2` if compliance is below 100% |
| `-FailOnDegraded` | — | Switch | `False` | Exit `2` if the run is degraded (e.g. baseline fallback) |
| `-PassThru` | — | Switch | `False` | Emit a structured summary object to the pipeline |

---

## Usage Examples

```powershell
# Basic run
.\asd-owamail-get.ps1

# HTML + CSV + JSON into a folder, no browser
.\asd-owamail-get.ps1 -ExportToCSV -ExportJson -OutputPath "~/reports/exo" -NoBrowser

# Reuse an existing session, verify the tenant, fail the pipeline on non-compliance
.\asd-owamail-get.ps1 -TenantId "contoso.onmicrosoft.com" -SkipConnection -NoBrowser -FailOnNonCompliant

# Headless app-only certificate authentication
.\asd-owamail-get.ps1 -ClientId $appId -TenantId "contoso.onmicrosoft.com" `
    -CertificateFilePath "~/exo.pfx" -CertificatePassword $securePass -NoBrowser

# Custom baseline, nothing ignored, include every custom OWA policy
.\asd-owamail-get.ps1 -BaselinePath ".\owamail.json" -IgnoreSettings @() -IncludeAllPolicies -ExportToCSV
```

---

## Baseline

Default source:
```
https://raw.githubusercontent.com/directorcia/bp/main/ASD/Exchange-Online/Roles/owamail.json
```

Schema: a JSON object whose property names are OWA mailbox policy names and whose values are objects of setting names and required values. A `null` required value means "not enforced". A single-element JSON array wrapping this object is also accepted.

```json
{
  "OwaMailboxPolicy-Default": {
    "InstantMessagingEnabled": true,
    "ActiveSyncIntegrationEnabled": false,
    "JournalEnabled": false,
    "PlacesEnabled": false,
    "DirectFileAccessOnPublicComputersEnabled": false,
    "DirectFileAccessOnPrivateComputersEnabled": true,
    "OfflineEnabledWeb": true
  }
}
```

If the baseline cannot be downloaded/read or fails schema validation, the script uses built-in ASD Blueprint defaults, marks the run **Degraded**, shows a banner in the HTML report, and exits `2` when `-FailOnDegraded` is set.

### Status values

| Status | Meaning | Counts as compliant |
|--------|---------|---------------------|
| PASS | Tenant value matches the baseline | Yes |
| FAIL | Tenant value differs, or the baseline policy does not exist in the tenant | No |
| IGNORED | Setting listed in `-IgnoreSettings` | Yes (informational) |
| N/A | Property not present on the tenant policy object | Yes (informational) |

### Aliases and value synonyms

Older baseline names are mapped to current `Get-OwaMailboxPolicy` properties (for example `JournalingEnabled` → `JournalEnabled`, `EmailSignatureEnabled` → `SignaturesEnabled`, `ThemesEnabled` → `ThemeSelectionEnabled`, `OfflineAccessEnabled` → `OfflineEnabledWeb`). `Always` / `Never` style offline values are matched against Exchange Online booleans.

---

## Output Files

- **HTML report** (always): summary cards, tenant details, degraded notice (when applicable), and a per-setting table
- **CSV** (`-ExportToCSV`): `Policy,Setting,CurrentValue,RequiredValue,Status`
- **JSON** (`-ExportJson`): `Metadata`, `Tenant`, `Summary`, `Checks`
- **Log** (`-DetailedLogging`): buffered and written only after a successful run. Nothing is written when parameter validation, connection, tenant verification or permission checks fail.

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Completed (also for non-compliant or degraded runs unless the matching `-FailOn*` switch is set) |
| `1` | Failure: invalid parameters, missing module, connection failure, tenant mismatch, insufficient permissions, no OWA policies returned, or report write error |
| `2` | Non-compliant with `-FailOnNonCompliant`, or degraded with `-FailOnDegraded` |

---

## Troubleshooting

| Issue | Cause | Resolution |
|-------|-------|------------|
| Module not found | `ExchangeOnlineManagement` missing | `Install-Module ExchangeOnlineManagement -Scope CurrentUser` |
| Exit 1, "Tenant mismatch" | Connected session belongs to a different tenant than `-TenantId` | Disconnect/reconnect to the right tenant; no files are written |
| Run flagged Degraded | Baseline could not be loaded | Check connectivity/`-BaselinePath`; built-in defaults were used |
| Policy not found in tenant | Baseline names a policy that is not deployed | FAIL is reported; create the policy or adjust the baseline |
| Setting shows N/A | Property not exposed by this tenant's `Get-OwaMailboxPolicy` | Informational; verify with `Get-OwaMailboxPolicy | Format-List` |
| Browser does not open | Headless/non-interactive session | Expected; open the HTML file manually |

## Security Considerations

- Read-only: the script never modifies tenant configuration.
- Use a trusted baseline source (default is the CIAOPS `bp` repository).
- Review log files before sharing; they can contain policy names and tenant details.

## Related Links

- [ASD's Blueprint for Secure Cloud — Outlook web app policies](https://blueprint.asd.gov.au/configuration/exchange-online/roles/outlook-web-app-policies/)
- [Exchange Online OWA Mailbox Security Controls](https://github.com/directorcia/bp/wiki/Exchange-Online-OWA-Mailbox-Security-Controls)
- [Office365 Repository](https://github.com/directorcia/Office365)
