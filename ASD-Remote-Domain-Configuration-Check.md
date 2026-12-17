# ASD Remote Domain Configuration Check (`asd-remotedomain-get.ps1`)

**Script:** [`asd-remotedomain-get.ps1`](https://github.com/directorcia/Office365/blob/master/asd-remotedomain-get.ps1)  
**Version:** 2.0  
**Author:** CIAOPS  
**ASD Reference:** [ASD's Blueprint for Secure Cloud — Remote Domains](https://blueprint.asd.gov.au/configuration/exchange-online/mail-flow/remote-domains/)

---

## Overview

`asd-remotedomain-get.ps1` audits **all** Exchange Online Remote Domain configurations in a tenant — including the `Default` remote domain (`*`) and any custom remote domains — against the Australian Signals Directorate (ASD) Blueprint for Secure Cloud baseline.

It is **strictly read-only** and only calls Exchange Online `Get-*` cmdlets:
- `Get-ConnectionInformation` (session reuse and tenant metadata)
- `Get-OrganizationConfig` (tenant display name and organization domain)
- `Get-AcceptedDomain` (tenant verification when `-TenantId` is specified)
- `Get-RemoteDomain` (retrieves all remote domain configurations)

### Key Capabilities

- Audits 10 ASD Blueprint security settings per remote domain
- Downloads the latest ASD baseline JSON from GitHub by default, with local custom baseline support and built-in ASD Blueprint fallback defaults
- Reuses an existing Exchange Online session or connects via interactive sign-in, device code (`-UseDeviceCode` / `-Device`), or app-only certificate authentication (`-ClientId` / `-AppId`)
- Verifies `-TenantId` (tenant GUID or any accepted domain) before reading remote domains or writing any file — exits `1` with zero files written on mismatch
- Disconnects from Exchange Online **only** when the script opened the session itself
- Generates a self-contained HTML compliance report (XSS-encoded) and optional CSV, JSON, and detailed log exports
- Headless-safe: supports `-NoBrowser` and automatically skips browser launch in non-interactive or headless Linux sessions
- CI/CD friendly exit codes (`0`, `1`, `2`) with `-FailOnNonCompliant`, `-FailOnDegraded`, and `-PassThru`

---

## Requirements

- **PowerShell:** Windows PowerShell 5.1 or PowerShell 7+ (Windows, Linux, or macOS)
- **Module:** `ExchangeOnlineManagement` (3.x recommended):
  ```powershell
  Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser
  ```
- **Permissions:** Any read-only Exchange Online role, including:
  - Exchange Administrator
  - Global Administrator
  - Global Reader
  - View-Only Organization Management
  - Compliance Administrator
  - Or an app-only certificate registration with Exchange `Exchange.ManageAsApp` + View-Only Organization Management / Exchange Reader permissions

---

## Parameters

| Parameter | Alias(es) | Type | Default | Description |
|-----------|-----------|------|---------|-------------|
| `-ExportToCSV` | — | Switch | `False` | Export check results to a CSV file alongside the HTML report |
| `-CSVPath` | — | String | `<OutputPath>/asd-remotedomain-get-<ts>.csv` | Custom CSV file path (supports `~` and relative paths) |
| `-ExportJson` | — | Switch | `False` | Export structured metadata, tenant info, summary, and checks to JSON |
| `-JsonPath` | — | String | `<OutputPath>/asd-remotedomain-get-<ts>.json` | Custom JSON file path |
| `-BaselinePath` | — | String | GitHub `remote-domains.json` URL | Local file path or HTTP(S) URL to a baseline JSON file |
| `-OutputPath` | `-OutputFolder` | String | Script parent directory | Output directory for default HTML, CSV, JSON, and log files |
| `-HTMLPath` | `-HtmlReportPath` | String | `<OutputPath>/asd-remotedomain-get-<ts>.html` | Custom HTML report file path |
| `-DetailedLogging` | — | Switch | `False` | Write a detailed execution log file after a successful run |
| `-LogPath` | — | String | `<OutputPath>/asd-remotedomain-get-<ts>.log` | Custom log file path |
| `-NoBrowser` | — | Switch | `False` | Do not open the HTML report in the default browser (also auto-skipped headless) |
| `-TenantId` | `-Organization`, `-TenantDomain` | String | — | Expected tenant GUID or accepted domain; verified before reading or writing |
| `-SkipConnection` | — | Switch | `False` | Require an existing active Exchange Online session; never call `Connect-ExchangeOnline` |
| `-UseDeviceCode` | `-Device` | Switch | `False` | Connect using device code flow |
| `-ClientId` | `-AppId` | String | — | Application (client) ID for app-only certificate authentication |
| `-CertificateThumbprint` | — | String | — | Certificate thumbprint in the current user store for app-only auth |
| `-CertificateFilePath` | — | String | — | Path to a PFX certificate file for app-only auth |
| `-CertificatePassword` | — | SecureString | — | Password for the PFX file specified by `-CertificateFilePath` |
| `-FailOnNonCompliant` | — | Switch | `False` | Exit with code `2` if overall compliance is below 100% |
| `-FailOnDegraded` | — | Switch | `False` | Exit with code `2` if the run was degraded (e.g. baseline fallback) |
| `-PassThru` | — | Switch | `False` | Emit a structured summary object to the pipeline |

---

## Usage Examples

### Basic Interactive Run
```powershell
.\asd-remotedomain-get.ps1
```

### Export HTML, CSV, and JSON to a Specific Folder (No Browser)
```powershell
.\asd-remotedomain-get.ps1 -ExportToCSV -ExportJson -OutputPath "~/reports/exo" -NoBrowser
```

### Reuse an Existing Session with Tenant Verification & Strict Compliance Gate
```powershell
.\asd-remotedomain-get.ps1 -TenantId "contoso.onmicrosoft.com" -SkipConnection -NoBrowser -FailOnNonCompliant
```

### Headless App-Only Certificate Authentication
```powershell
.\asd-remotedomain-get.ps1 `
    -ClientId $appId `
    -TenantId "contoso.onmicrosoft.com" `
    -CertificateFilePath "~/exo.pfx" `
    -CertificatePassword $securePass `
    -ExportToCSV -ExportJson -NoBrowser
```

### Custom Local Baseline JSON with Detailed Logging
```powershell
.\asd-remotedomain-get.ps1 -BaselinePath ".\custom-remote-domains.json" -ExportToCSV -DetailedLogging
```

---

## Compliance Checks

Each remote domain returned by `Get-RemoteDomain` is evaluated against 10 ASD Blueprint settings:

| # | Setting | ASD Default | Notes |
|---|---------|-------------|-------|
| 1 | `DomainName` | `*` | Enforced for `Default` (or explicitly listed custom domains in baseline); other custom domains are informational PASS (`Not enforced`) |
| 2 | `AllowedOOFType` | `External` | Baseline `ExternalOnly` is normalized to Exchange Online's `External` |
| 3 | `AutoReplyEnabled` | `False` | Prevents automatic replies from leaking availability/internal info |
| 4 | `AutoForwardEnabled` | `False` | **Critical:** blocks automatic external forwarding / data exfiltration |
| 5 | `DeliveryReportEnabled` | `False` | Prevents delivery confirmation leakage to external senders |
| 6 | `NDREnabled` | `False` | Mapped from `NDRRequired` (or `NDREnabled`) in baseline JSON |
| 7 | `MeetingForwardNotificationEnabled` | `False` | Prevents meeting forward notifications to external senders |
| 8 | `TNEFEnabled` | `null` | Follow user settings (`null` in baseline = not enforced) |
| 9 | `CharacterSet` | `null` | MIME character set (`null` in baseline = not enforced) |
| 10 | `NonMIMECharacterSet` | `null` | Non-MIME character set (`null` in baseline = not enforced) |

### Baseline Schema

The default baseline is downloaded from:
```
https://raw.githubusercontent.com/directorcia/bp/main/ASD/Exchange-Online/Mail-flow/remote-domains.json
```

Custom baselines may be either a JSON array (one or more domain records) or a single JSON object. If the baseline cannot be downloaded or fails schema validation, the script falls back to its built-in ASD Blueprint defaults, flags the run as **Degraded**, displays a degraded banner in the HTML report, and exits with code `2` if `-FailOnDegraded` is set.

```json
[
  {
    "Identity": "Default",
    "DomainName": "*",
    "AllowedOOFType": "ExternalOnly",
    "AutoReplyEnabled": false,
    "AutoForwardEnabled": false,
    "DeliveryReportEnabled": false,
    "NDRRequired": false,
    "MeetingForwardNotificationEnabled": false,
    "TNEFEnabled": null,
    "CharacterSet": null,
    "NonMIMECharacterSet": null
  }
]
```

---

## Output Files

- **HTML Report** (always generated): Self-contained report with summary cards, tenant metadata, degraded notice (when applicable), per-domain compliance tables, and ASD reference links.
- **CSV Export** (`-ExportToCSV`): Backward-compatible 7-column CSV:
  `Domain,DomainName,Setting,Description,CurrentValue,RequiredValue,Status`
- **JSON Export** (`-ExportJson`): Structured JSON containing `Metadata`, `Tenant`, `Summary`, and `Domains`.
- **Detailed Log** (`-DetailedLogging`): Buffered in memory and written only after a successful run (zero files are written on auth, permission, or tenant-mismatch failures).

---

## Exit Codes

| Exit Code | Meaning |
|-----------|---------|
| `0` | Completed cleanly (also returned for non-compliant or degraded runs when `-FailOnNonCompliant` / `-FailOnDegraded` are not set) |
| `1` | Failure: invalid parameter combination, missing module, connection failure, tenant mismatch, insufficient permissions, no remote domains returned, or report write error |
| `2` | Non-compliant (`< 100%`) with `-FailOnNonCompliant`, or degraded run with `-FailOnDegraded` |

---

## Related Links

- [ASD's Blueprint for Secure Cloud — Remote Domains](https://blueprint.asd.gov.au/configuration/exchange-online/mail-flow/remote-domains/)
- [Exchange Online Remote Domain Security Controls](https://github.com/directorcia/bp/wiki/Exchange-Online-Remote-Domain-Security-Controls)
- [Office365 Repository](https://github.com/directorcia/Office365)
