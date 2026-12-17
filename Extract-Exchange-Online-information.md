## Purpose

`exo-extract.ps1` extracts Exchange Online configuration, security, and compliance settings and writes them to JSON files for analysis or archiving. Every run produces a full configuration snapshot and an AI-optimised compact summary, with an optional ultra-compact single-page summary (`-Compact`).

All collection cmdlets are **read-only**. The script is compatible with Windows PowerShell 5.1 and PowerShell 7+ on Windows, Linux, and macOS, and requires the `ExchangeOnlineManagement` module (3.x).

---

## High-Level Execution Flow

1. **Parameter parsing and validation**
   - Requires `-TenantDomain` (any accepted domain of the tenant or the tenant ID; use the `.onmicrosoft.com` domain for app-only certificate auth).
   - Rejects conflicting sign-in parameter combinations before connecting (for example, `-Credential` with `-Device` or `-AppId`, or `-CertificateThumbprint` on Linux/macOS where `Connect-ExchangeOnline` requires `-CertificateFilePath`).
   - Expands a leading `~` and resolves relative paths for `-OutputFolder` (alias `-OutputPath`). Defaults to the parent of the script folder and creates the directory if needed.

2. **Connection handling**
   - Checks for an active Exchange Online session via `Get-ConnectionInformation` and `Get-OrganizationConfig`.
   - With `-SkipConnection`, reuses the open session and exits `1` if none is active.
   - Otherwise connects with retry logic using the chosen sign-in method (interactive by default, `-Device`, `-Credential`, or app-only certificate auth via `-AppId`).

3. **Tenant verification (wrong-tenant protection)**
   - Before collecting any data, calls `Get-AcceptedDomain` on the live session and verifies that `-TenantDomain` matches one of the tenant's accepted domains (or the connected tenant ID).
   - On a mismatch, the script stops immediately with **exit code `1`** and writes no files. This applies to `-SkipConnection`, pre-existing sessions, and new sign-ins.

4. **Pre-collection summary**
   - Displays tenant, collector identity (`CollectedBy` UPN or `app:<AppId>`), local user, PowerShell version, module version, output directory, retry settings, and the categories to be collected.

5. **Category collection loop (39 categories)**
   - Collects each category with `-ErrorAction Stop` and transient-only retries (throttling, timeouts, service busy).
   - Uses `-ResultSize Unlimited` on large collections and per-item lookups so results are not silently truncated at 1,000 items.
   - Fetches mailboxes once and reuses the list for mailbox permissions; per-item lookups (mailbox permissions, group members, role group members) use object GUIDs rather than ambiguous display names and retry individually.
   - Records per-category status (`Succeeded`, `Degraded`, `Failed`, or `Skipped`) in `CategoryStatus` and rolls up an overall `DataQuality` summary.
   - Missing or unlicensed Defender for Office 365 cmdlets are recorded as `Skipped` rather than failures.

6. **Summary assembly and JSON export**
   - Sanitises values that break JSON round-tripping (such as `CultureInfo` and deserialised enum objects) so the full JSON stays compact and parses cleanly with `ConvertFrom-Json` in PowerShell 7+.
   - Writes the full summary, the AI-optimised compact summary (resolving policy `IsEnabled` and `RuleState` from the corresponding policy-rule categories), and optionally the ultra-compact summary (`-Compact`).

7. **Final report and exit code**
   - Prints generated filenames, category status counts, `DataQuality`, timings, and actionable errors/warnings.
   - Displays the "ALL CONFIGURATION CATEGORIES COLLECTED" banner only when all categories succeeded.

---

## Parameters

| Parameter | Required | Default | Description |
|---|---|---|---|
| `-TenantDomain` | Yes | — | Tenant accepted domain (e.g. `contoso.onmicrosoft.com`) or tenant ID. Verified against the live session before export. |
| `-OutputFolder` (alias `-OutputPath`) | No | Parent of script folder | Output directory for JSON files. Expands `~` and creates the directory if missing. |
| `-Compact` | No | Off | Also write an ultra-compact single-page summary (`*_ultra-compact.json`). |
| `-MaxRetries` | No | `3` | Retry attempts (`1–10`) for collection commands and per-item lookups (transient errors only). |
| `-SkipConnection` | No | Off | Reuse an existing Exchange Online session without connecting; exits `1` if none exists or tenant mismatches. |
| `-Credential` | No | — | `PSCredential` for delegated, non-interactive sign-in. |
| `-ConnectionRetries` | No | `3` | Connection retry attempts (`1–10`). |
| `-JsonDepth` | No | `64` | JSON serialisation depth (`4–200`). Records a warning if any object exceeds this depth. |
| `-Device` | No | Off | Device-code sign-in (`Connect-ExchangeOnline -Device`) for headless Linux, SSH, or containers. |
| `-AppId` | No | — | Entra application (client) ID for app-only certificate auth (requires `Exchange.ManageAsApp` and an Exchange role such as View-Only Organization Management or Global Reader). |
| `-CertificateThumbprint` | No | — | Certificate thumbprint in the current user store for app-only auth (Windows). Requires `-AppId`. |
| `-CertificateFilePath` | No | — | Path to a `.pfx` file for app-only auth (Windows, Linux, macOS). Requires `-AppId`. |
| `-CertificatePassword` | No | — | `SecureString` password for `-CertificateFilePath`. |
| `-FailOnDegraded` | No | Off | Exit with code `2` if any category is `Degraded` or a non-critical category `Failed` (`Skipped` categories do not trigger exit `2`). |

---

## Usage Examples

```powershell
# Interactive sign-in (writes full + compact summaries)
.\exo-extract.ps1 -TenantDomain contoso.onmicrosoft.com

# Headless Linux / SSH device-code sign-in with ultra-compact output
.\exo-extract.ps1 -TenantDomain contoso.onmicrosoft.com -Device -OutputFolder ~/exo-export -Compact

# App-only certificate auth (.pfx) failing CI/automation on degraded data
.\exo-extract.ps1 -TenantDomain contoso.onmicrosoft.com `
    -AppId 11111111-2222-3333-4444-555555555555 `
    -CertificateFilePath ./exo-app.pfx `
    -CertificatePassword (Read-Host -AsSecureString) `
    -FailOnDegraded

# Reuse an existing session (verified against TenantDomain before export)
Connect-ExchangeOnline -Organization contoso.onmicrosoft.com -AppId $appId -CertificateThumbprint $thumb
.\exo-extract.ps1 -TenantDomain contoso.onmicrosoft.com -SkipConnection
```

---

## Collected Categories (39)

### Core Exchange & Mail Flow
- **Organization config** (`Get-OrganizationConfig`) — **Critical**
- **Mailboxes** (`Get-Mailbox -ResultSize Unlimited | Select-Object *`) — **Critical**
- **Mailbox permissions** (`Get-MailboxPermission -ResultSize Unlimited` per mailbox GUID, reusing the mailbox list) — **Critical**
- **Transport rules** (`Get-TransportRule -ResultSize Unlimited`) — **Critical**
- **Accepted domains** (`Get-AcceptedDomain`) — **Critical**
- **Transport config** (`Get-TransportConfig`) — **Critical**
- **Admin audit log config** (`Get-AdminAuditLogConfig`) — **Critical**
- **Exchange RBAC role groups** (`Get-RoleGroup -ResultSize Unlimited` + `Get-RoleGroupMember -ResultSize Unlimited` by GUID) — **Critical**
- **Retention policies** (`Get-RetentionPolicy`) — Non-critical
- **Retention policy tags** (`Get-RetentionPolicyTag`) — Non-critical
- **Mobile device policies** (`Get-MobileDeviceMailboxPolicy`) — Non-critical
- **Inbound connectors** (`Get-InboundConnector -ResultSize Unlimited`) — Non-critical
- **Outbound connectors** (`Get-OutboundConnector`) — Non-critical
- **Remote domains** (`Get-RemoteDomain`) — Non-critical
- **Journaling rules** (`Get-JournalRule`) — Non-critical
- **Sharing policies** (`Get-SharingPolicy`) — Non-critical
- **Email address policies** (`Get-EmailAddressPolicy`) — Non-critical
- **OWA policies** (`Get-OwaMailboxPolicy`) — Non-critical
- **IRM configuration** (`Get-IRMConfiguration`) — Non-critical
- **CAS mailbox settings** (`Get-CASMailbox -ResultSize Unlimited`) — Non-critical
- **Distribution groups + members** (`Get-DistributionGroup -ResultSize Unlimited` + `Get-DistributionGroupMember -ResultSize Unlimited` by GUID) — Non-critical
- **Unified groups + members** (`Get-UnifiedGroup -ResultSize Unlimited` + `Get-UnifiedGroupLinks -ResultSize Unlimited` by GUID) — Non-critical

### Security Policies & Policy Rules
- **DKIM signing config** (`Get-DkimSigningConfig`) — **Critical**
- **Connection filter policy** (`Get-HostedConnectionFilterPolicy`) — **Critical**
- **Outbound spam policy** (`Get-HostedOutboundSpamFilterPolicy`) — **Critical**
- **Anti-spam policies** (`Get-HostedContentFilterPolicy`) — **Critical**
- **Anti-malware policies** (`Get-MalwareFilterPolicy`) — **Critical**
- **Anti-phishing policies** (`Get-AntiPhishPolicy`) — **Critical**
- **ATP policies** (`Get-AtpPolicyForO365`) — **Critical** *(Defender for Office 365; `Skipped` if unlicensed)*
- **Safe Links policies** (`Get-SafeLinksPolicy`) — Non-critical *(Defender for Office 365; `Skipped` if unlicensed)*
- **Safe Attachments policies** (`Get-SafeAttachmentPolicy`) — Non-critical *(Defender for Office 365; `Skipped` if unlicensed)*
- **Anti-spam rules** (`Get-HostedContentFilterRule`) — Non-critical
- **Anti-malware rules** (`Get-MalwareFilterRule`) — Non-critical
- **Anti-phishing rules** (`Get-AntiPhishRule`) — Non-critical
- **EOP preset policy rules** (`Get-EOPProtectionPolicyRule`) — Non-critical
- **Safe Links rules** (`Get-SafeLinksRule`) — Non-critical *(Defender for Office 365; `Skipped` if unlicensed)*
- **Safe Attachments rules** (`Get-SafeAttachmentRule`) — Non-critical *(Defender for Office 365; `Skipped` if unlicensed)*
- **Defender preset policy rules** (`Get-ATPProtectionPolicyRule`) — Non-critical *(Defender for Office 365; `Skipped` if unlicensed)*
- **Built-in protection rules** (`Get-ATPBuiltInProtectionRule`) — Non-critical *(Defender for Office 365; `Skipped` if unlicensed)*

---

## Output Files (JSON Only)

Filenames include a sanitised tenant domain and timestamp (`yyyyMMdd_HHmmss`).

1. **Full summary** — `exo_summary_<tenant>_<timestamp>.json`
   - Complete configuration data for all collected categories, plus `CategoryStatus` (status, count, duration, attempts, errors, `ItemErrors`), `DataQuality`, `TenantVerification`, `AuthType`, `ConnectionMethod`, `CollectedBy`, `CollectedByLocalUser`, and export metadata.
   - Safe to parse back with `ConvertFrom-Json` in both PowerShell 5.1 and PowerShell 7+.

2. **Compact summary** — `exo_summary_<tenant>_<timestamp>_compact.json`
   - AI-optimised selection of security-relevant fields and samples (first 200 mailboxes, 400 mailbox permissions, 100 transport rules, 50 retention policies/tags, 50 role groups, 75 distribution/unified groups, 25 of most other policies).
   - Resolves policy `IsEnabled` and `RuleState` from the collected rule categories and includes key posture fields such as `ForwardingSmtpAddress`, litigation hold, DKIM selector key sizes, outbound auto-forwarding, SMTP AUTH, and Safe Links per-workload settings.

3. **Ultra-compact summary** *(only when `-Compact` is specified)* — `exo_summary_<tenant>_<timestamp>_ultra-compact.json`
   - Minimal single-page snapshot with counts, security policy totals, `DataQuality`, and critical category health indicators.

---

## Exit Codes

| Exit code | Meaning |
|---|---|
| `0` | All critical categories collected (`Degraded` or non-critical `Failed` categories still exit `0` unless `-FailOnDegraded` is set). |
| `1` | Fatal error: invalid parameters, no active session (with `-SkipConnection`), tenant mismatch, a critical category `Failed`, or the full summary could not be written. |
| `2` | `-FailOnDegraded` was specified and at least one category was `Degraded` or a non-critical category `Failed`. |

---

## Data Quality & Error Handling

- Each category in `CategoryStatus` has one of four statuses:
  - **`Succeeded`** — collected cleanly with no item-level errors.
  - **`Degraded`** — category collected, but one or more per-item lookups (such as a mailbox's permissions or a group's members) failed after retries; failed items are listed in `ItemErrors` and marked with `MembersCollected = $false` instead of appearing as an empty list.
  - **`Failed`** — the category command failed (terminating or non-terminating error).
  - **`Skipped`** — the cmdlet is unavailable in the session (for example, Defender for Office 365 cmdlets on a tenant without that licence).
- Treat `Degraded`, `Failed`, or `Skipped` categories as incomplete or unknown, never as "none configured".

---

## Intended Use Cases

- Compliance review and archiving
- Configuration drift analysis
- Security posture and policy review
- AI-assisted analysis of Exchange Online configuration (see `Analysis/Exchange/prompt-long.txt`)
