## Overview

`asd-ca-get.ps1` evaluates the Conditional Access (CA) policies in a Microsoft Entra ID tenant against the [ASD Blueprint for Secure Cloud](https://blueprint.asd.gov.au/configuration/entra-id/protection/conditional-access/) Conditional Access recommendations. It writes a self-contained HTML report with the status, score, findings and remediation steps for each of the 17 ASD recommendations, and can also write the results as JSON for automation.

- **Script:** [asd-ca-get.ps1](https://github.com/directorcia/Office365/blob/master/asd-ca-get.ps1)
- **Version:** 2.1 (2026-12-17)
- **Read-only:** the script only sends Microsoft Graph `GET` requests. It never creates, changes or deletes policies or any other tenant setting.
- **Platforms:** Windows PowerShell 5.1 and PowerShell 7+ on Windows, Linux and macOS.

---

## Requirements

### Module

- `Microsoft.Graph.Authentication` (installed for the current user automatically unless `-SkipModuleInstall` is used).

### Permissions

| Permission (delegated scope or application permission) | Used for | Required |
|---|---|---|
| `Policy.Read.All` | CA policies, authentication contexts, authentication strengths | Yes |
| `Directory.Read.All` (or `Organization.Read.All` / `User.Read`) | Tenant name, ID and verified domains | Recommended (needed to verify a domain passed to `-TenantId`) |
| `Agreement.Read.All` | Terms of Use agreements | Optional (shown as incomplete data when missing) |

Interactive and device code sign-in request `Policy.Read.All`, `Directory.Read.All` and `Agreement.Read.All`. The signed-in account also needs a role that can read CA policies, such as **Global Reader**, **Security Reader** or **Conditional Access Administrator**.

### Licensing-dependent features

| Feature | Licence | Recommendations affected |
|---|---|---|
| Sign-in / user risk | Entra ID P2 | USR - B - Block high-risk sign-ins, USR - B - Block high-risk users, USR - G - Risky sign-ins with strong auth |
| Authentication strengths, authentication contexts, Terms of Use | Entra ID P1/P2 | USR - G - Require strong auth, USR - G - Register security info with strong auth, USR - B - Block access to PROTECTED information, USR - G - Agreement to terms of use |
| Insider risk condition | Microsoft Purview Insider Risk Management | USR - B - Block users with elevated insider risk |

---

## Parameters

| Parameter | Description |
|---|---|
| `-OutputPath` | HTML report path. Accepts a file path or an existing folder, relative paths and `~` (for example `~/reports`). For a folder, or when omitted, the file is named `ASD-CA-Evaluation-Report-yyyyMMdd-HHmmss.html`. The default folder is the script folder. Missing folders are created. |
| `-NoBrowser` | Do not open the report in the default browser. |
| `-SkipModuleInstall` | Exit with code `1` instead of installing a missing module. |
| `-TenantId` | Expected tenant: tenant ID (GUID) or any verified domain. The script stops with exit code `1`, before writing any file, if the signed-in tenant is different or cannot be verified. Also used as the sign-in tenant. Required for certificate sign-in. |
| `-UseDeviceCode` (alias `-Device`) | Device code sign-in for headless or remote sessions. |
| `-ClientId` (alias `-AppId`) | Application (client) ID for app-only certificate sign-in. Use with `-TenantId` and `-CertificateThumbprint` or `-CertificateFilePath`. |
| `-CertificateThumbprint` | Certificate in the current user's certificate store. |
| `-CertificateFilePath` | `.pfx` certificate file (works on Linux and macOS). |
| `-CertificatePassword` | `SecureString` password for `-CertificateFilePath`. |
| `-SkipConnection` | Reuse the current `Connect-MgGraph` session and never sign in. Exits `1` when there is no session. |
| `-ExportJson` | Also write the results as JSON next to the report (same name, `.json`). |
| `-FailOnDegraded` | Exit with code `2` when the report was written but some supporting data could not be read. |

Full help: `Get-Help .\asd-ca-get.ps1 -Full`

---

## Usage

```powershell
# Interactive sign-in (browser; falls back to device code if the local listener fails)
.\asd-ca-get.ps1

# Device code sign-in to a specific tenant, report saved in ~/reports, no browser
.\asd-ca-get.ps1 -UseDeviceCode -TenantId contoso.onmicrosoft.com -OutputPath ~/reports -NoBrowser

# Unattended app-only run (certificate in the user store) with JSON output
.\asd-ca-get.ps1 -ClientId <app-id> -TenantId contoso.onmicrosoft.com -CertificateThumbprint <thumbprint> -NoBrowser -ExportJson -FailOnDegraded

# App-only with a .pfx file (Linux/macOS)
$pfxPassword = Read-Host -AsSecureString -Prompt 'PFX password'
.\asd-ca-get.ps1 -ClientId <app-id> -TenantId <tenant-guid> -CertificateFilePath ./app.pfx -CertificatePassword $pfxPassword -NoBrowser

# Reuse an existing Microsoft Graph session (left connected afterwards)
Connect-MgGraph -Scopes Policy.Read.All, Directory.Read.All, Agreement.Read.All
.\asd-ca-get.ps1 -SkipConnection -TenantId contoso.onmicrosoft.com
```

---

## Execution flow

1. **Module check:** confirms `Microsoft.Graph.Authentication` is available (installs it unless `-SkipModuleInstall`).
2. **Connection:**
   - `-SkipConnection` reuses the current session.
   - Without sign-in parameters, an existing session that already has `Policy.Read.All` (and matches a GUID `-TenantId`) is reused.
   - Otherwise the script signs in (interactive, device code or app-only certificate).
   - The script only disconnects at the end (or on any error) when it made the connection itself, so your own sessions stay connected.
3. **Tenant verification:** reads `/v1.0/organization` and, when `-TenantId` is given, checks it against the tenant ID and verified domains. A mismatch, or a tenant that cannot be verified, stops the run with exit code `1` and no files written.
4. **Data collection** (all pages are read by following `@odata.nextLink`; throttling (429) and 5xx responses are retried with back-off):
   - `/v1.0/identity/conditionalAccess/policies` (required; failure = exit code `1`)
   - `/v1.0/identity/conditionalAccess/authenticationContextClassReferences`
   - `/v1.0/policies/authenticationStrengthPolicies`
   - `/v1.0/identityGovernance/termsOfUse/agreements`
   - Each supporting source is recorded as read or failed. A failed source (for example HTTP 403 because `Agreement.Read.All` was not granted) is shown as **Could not be read** in the report and listed under **Incomplete data**. It is no longer reported as "Not configured".
5. **Evaluation:** each policy is matched to each recommendation, scored, and the best match is chosen (see [Scoring](#scoring)).
6. **Report:** writes the HTML report (UTF-8; all tenant and policy text is HTML-encoded) and, with `-ExportJson`, the JSON results.
7. **Exit:** prints the summary and any incomplete data, disconnects if it connected, and returns the exit code.

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Report written. |
| `1` | Fatal error: module missing or not installable, sign-in failed, no session with `-SkipConnection`, tenant mismatch or tenant could not be verified, CA policies could not be read, or the report could not be written. |
| `2` | Report written but supporting data was incomplete and `-FailOnDegraded` was used. |

---

## ASD Blueprint recommendations

| Category | Recommendation | Priority |
|---|---|---|
| Admin Protection | ADM - S - Limit admin sessions | High |
| Device Protection | DEV - B - Block access from unapproved devices | High |
| Device Protection | DEV - G - Compliant devices | High |
| Device Protection | DEV - G - Intune enrolment with strong auth | Medium |
| Guest Protection | GST - B - Block guests | Medium |
| Guest Protection | GST - G - Guest application access with strong auth | Medium |
| Location Protection | LOC - B - Block access from unapproved countries | High |
| User Protection | USR - B - Block access to PROTECTED information | Medium |
| User Protection | USR - B - Block access via legacy auth | Critical |
| User Protection | USR - B - Block high-risk sign-ins | Critical |
| User Protection | USR - B - Block high-risk users | Critical |
| User Protection | USR - B - Block users with elevated insider risk | High |
| User Protection | USR - G - Agreement to terms of use | Low |
| User Protection | USR - G - Register security info with strong auth | High |
| User Protection | USR - G - Require strong auth | Critical |
| User Protection | USR - G - Risky sign-ins with strong auth | High |
| User Protection | USR - S - Limit user sessions | Medium |

Matching does not depend on policy names; it uses each policy's conditions and controls.

---

## Scoring

- **Condition match (40%)**: how well a policy's conditions target the recommendation (for example legacy client app types, high sign-in risk, the Intune Enrollment app `d4ebce55-015a-49b5-a083-c84d1797ae8c`, guests, authentication contexts). Only policies with a match of 50% or more are evaluated.
- **Policy compliance (60%)**: every criterion in the recommendation (users, applications, grant controls, client apps, sign-in risk, user risk, locations, session controls, user actions, device platforms) is worth 100 points. Policies that are not `enabled` (report-only or disabled) have their score halved.
- **Combined score** = condition match × 0.4 + compliance × 0.6. The policy with the highest combined score is the best match.

| Status | Combined score |
|---|---|
| Compliant | 80% or more |
| Partial | 50-79% |
| Non-Compliant | below 50% |
| Missing | no matching policy (counted as Non-Compliant in the summary) |

The ASD Blueprint does not prescribe thresholds. Adjust `$complianceThreshold` and `$partialThreshold` in the script if you need stricter or more lenient results.

### Evaluation rules worth knowing

- **Phishing-resistant MFA:** an authentication strength counts as phishing-resistant when it is the built-in **Phishing-resistant MFA** strength (ID `00000000-0000-0000-0000-000000000004`) or when every allowed method is `windowsHelloForBusiness`, `fido2` or `x509CertificateMultiFactor`. Microsoft Authenticator passwordless sign-in (`deviceBasedPush`) is **not** phishing-resistant.
- **Grant access (session policies):** a policy with no blocking control satisfies "Grant access", including session-only policies that have no grant controls (for example a sign-in frequency policy for admin roles).
- **Grant operator:** when a policy has several grant controls, the `AND` / `OR` operator is read from `grantControls.operator`.
- **Risk levels:** "Medium, High" recommendations accept policies that target medium and/or high risk; "High" recommendations expect high only.
- **Guests:** both `includeGuestsOrExternalUsers` and the `GuestsOrExternalUsers` value in `includeUsers` are recognised.
- **Insider risk:** `insiderRiskLevels` is a comma-separated value (for example `moderate,elevated`); any value that includes `elevated` matches.
- **Exclusions:** for "All users" policies, excluding up to two user accounts (emergency access / break-glass accounts, as ASD and Microsoft recommend) is not a significant exclusion. More than two excluded users, more than five excluded groups or more than three excluded roles reduce the users score by half.
- **Unapproved devices:** "Block access OR Require compliant device" accepts either control.

---

## Output

### HTML report

`ASD-CA-Evaluation-Report-yyyyMMdd-HHmmss.html` (or the `-OutputPath` file):

- Tenant information (name, default domain, tenant ID, report date, policy count) and feature availability (authentication contexts, insider risk, authentication strengths, Terms of Use: configured / not configured / could not be read).
- An **Incomplete data** panel listing any source that could not be read and why.
- Executive summary: overall compliance, Compliant / Partial / Non-Compliant counts, and open issues by priority.
- Per-recommendation cards grouped by category: status, combined score and breakdown, findings, remediation steps and the best matching policy (name, state, ID).

### JSON results (`-ExportJson`)

Same base name with a `.json` extension:

| Property | Content |
|---|---|
| `ScriptVersion`, `GeneratedAt` | Script version and ISO 8601 timestamp |
| `Tenant` | `Name`, `Id`, `Domain` |
| `DataSources` | `Name`, `Status` (`Succeeded`/`Failed`), `Count`, `Message` for each Graph source |
| `DataComplete` | `true` when every source was read |
| `Summary` | Totals, status counts, overall compliance and issue counts by priority |
| `Results` | One entry per recommendation: key, name, category, priority, status, scores, best matching policy (name, ID, state), matching policy count and findings |

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Failed to retrieve Conditional Access policies: Access denied (HTTP 403)` (exit 1) | The session lacks `Policy.Read.All` or the account lacks a reader role. Grant the permission (admin consent) and a role such as Global Reader. |
| `Cannot verify -TenantId ...` (exit 1) | Tenant details could not be read, so a domain cannot be checked. Grant `Directory.Read.All` / `Organization.Read.All`, or pass the tenant ID GUID instead. |
| `Tenant mismatch ...` (exit 1) | The session is signed in to a different tenant. Disconnect (`Disconnect-MgGraph`) or pass the right `-TenantId`. |
| Terms of Use shows **Could not be read** | `Agreement.Read.All` was not granted. Grant it, or accept the incomplete data. |
| Browser sign-in fails on a server or container | Use `-UseDeviceCode` (the script also falls back to device code automatically when the local listener fails). |

---

## Security considerations

- Read-only Graph `GET` requests only; no policies are created or changed.
- The report contains tenant configuration details; store it with appropriate access controls.
- Credentials are never stored; certificate passwords are accepted only as `SecureString`.
- Sessions created by the script are disconnected at the end of the run (including on errors); existing sessions are left as they were.

---

## Change log

### Version 2.1 (2026-12-17)

- Fixed summary counts: a status or priority with exactly one recommendation was shown as 7 or 8 (the number of keys in a hashtable). Results are now objects, which also fixes sorting and averaging in Windows PowerShell 5.1.
- Reads every page of CA policies, authentication contexts, authentication strengths and Terms of Use (`@odata.nextLink`), with retries for throttling and transient errors.
- Grant controls operator is read from `operator` (was the non-existent `_Operator`, so AND policies were reported as OR).
- Session-only "Grant access" policies (for example ADM - S - Limit admin sessions) are scored correctly.
- "Medium, High" risk recommendations no longer expect high risk only.
- Guests targeted with `includeUsers = GuestsOrExternalUsers` are recognised.
- `deviceBasedPush` is no longer treated as phishing-resistant; the built-in strength is detected by its ID.
- Comma-separated `insiderRiskLevels` values are matched.
- One or two break-glass account exclusions are no longer flagged as significant exclusions.
- Authentication strengths are read from the v1.0 endpoint.
- Supporting data that could not be read (for example Terms of Use without `Agreement.Read.All`) is reported as incomplete data instead of "Not configured"; `Agreement.Read.All` is now requested.
- Added `-TenantId` (wrong-tenant protection), `-UseDeviceCode`, app-only certificate sign-in, `-SkipConnection`, `-ExportJson` and `-FailOnDegraded`; defined exit codes.
- Existing Microsoft Graph sessions are no longer disconnected; sessions opened by the script are disconnected on every exit path.
- Tenant, policy and finding text is HTML-encoded in the report.
- `-OutputPath` accepts folders and `~`.
- Saved as UTF-8 with BOM so Windows PowerShell 5.1 displays the symbols correctly.
- Complete comment-based help (every parameter, examples, outputs, exit codes and a link to this page).
- Added an offline Pester 5 test suite (`tests/asd-ca-get.Tests.ps1`).

### Version 2.0 (2025-11-26)

- Device code fallback, policy state, exclusion, operator, authentication strength and risk level checks, normalised scoring, configurable thresholds and feature availability tracking.

### Version 1.1 / 1.0 (2025-11-25)

- Initial release with 17 ASD recommendations, condition-based matching, remediation guidance and the HTML report.

---

## References

- [ASD Blueprint for Secure Cloud - Conditional Access](https://blueprint.asd.gov.au/configuration/entra-id/protection/conditional-access/)
- [Microsoft Graph - conditionalAccessPolicy](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicy)
- [Authentication strengths](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-strengths)
- [Emergency access accounts](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access)
