# o365-connect-pnp-cert.ps1 Operation, Usage, and Execution Guide

## Purpose
This script provides certificate-based authentication for SharePoint Online using PnP PowerShell.

It supports two modes:
- GenerateLocalCertificate: Create a self-signed certificate on the local machine and optionally provision an Entra app registration.
- UseCertificateAuth: Connect to SharePoint Online using an existing app registration and local certificate.

## What the Script Does Internally
At runtime, the script performs these high-level steps:

1. Validates mode selection
- Exactly one mode must be selected:
  - -GenerateLocalCertificate
  - -UseCertificateAuth

2. Ensures PnP.PowerShell is available
- Installs module if missing.
- Optionally updates module unless -noupdate is used.

3. Runs selected mode
- Generate mode:
  - Creates local cert in Cert:\CurrentUser\My.
  - Exports .cer (and optional .pfx).
  - If -ProvisionEntraApp is set:
    - Authenticates to Graph with device code.
    - Resolves tenant SharePoint root site URL.
    - Creates or reuses app registration.
    - Uploads cert to app registration.
    - Ensures service principal exists.
    - Grants Sites.FullControl.All and Graph Application.Read.All app roles.
    - Writes/updates profile map JSON for later reuse.
- Connect mode:
  - Resolves profile values from map file if needed.
  - Validates local cert exists and is not expired.
  - Connects with Connect-PnPOnline using client ID + cert thumbprint.
  - Shows connected site and local cert details.
  - Attempts optional Entra cert matching details from Graph.

4. Handles errors safely
- Disconnects current PnP connection on connection-stage failures.
- Prints replication-lag guidance for fresh role grants.

## Prerequisites
- Windows PowerShell 5.1 or PowerShell 7+.
- Permission to install/update PowerShell modules (admin elevation may be requested).
- PnP.PowerShell module.
- For provisioning:
  - An admin account able to create app registrations and grant app role assignments.
  - Consent for Graph delegated scopes requested in device code flow.

## Important Defaults and File Locations
The script resolves defaults relative to where the script is located.

If script path is:
- C:\Downloads\source\ciaops\o365-connect-pnp-cert.ps1

Then defaults become:
- GeneratedCertOutputPath: C:\Downloads\source
- CertificateMapPath: C:\Downloads\source\o365-pnp-cert-auth.json
- Optional transcript log (when -enableLog): C:\Downloads\source\o365-connect-spo.txt

## Parameter Quick Reference

### Common switches
- -noprompt
  - Non-interactive mode. Missing required values cause immediate errors.
- -noupdate
  - Skips online check for newer PnP.PowerShell version.
- -enableLog
  - Writes transcript log file.

### Generate mode
- -GenerateLocalCertificate
- -GeneratedCertSubject (default: O365-PNP-AppAuth)
- -GeneratedCertYearsValid (default: 2)
- -GeneratedCertOutputPath
- -ExportGeneratedPfx
- -GeneratedPfxPassword
- -ProvisionEntraApp
- -Tenant
- -AppDisplayName
- -SiteUrl
- -SetupClientId (default: 1950a258-227b-4e31-a9cf-717495945fc2)
- -CopyDeviceCodeToClipboard

### Connect mode
- -UseCertificateAuth
- -Tenant
- -SiteUrl
- -AppId
- -CertificateThumbprint
- -ProfileName
- -CertificateMapPath

## Step-by-Step: First-Time Setup and Provisioning
Use this when creating a new certificate and Entra app.

1. Open PowerShell in the script folder.
2. Run the script in generate + provision mode.
3. Complete device code sign-in when prompted.
4. Wait for provisioning summary.
5. Wait 15-30 minutes for app role replication before first connect test.

Example:
~~~powershell
.\o365-connect-pnp-cert.ps1 \
  -GenerateLocalCertificate \
  -ProvisionEntraApp \
  -Tenant "ciaops365.com" \
  -CopyDeviceCodeToClipboard \
  -noupdate
~~~

Notes:
- Site URL is now resolved from Graph verified domains when possible.
- If tenant format cannot be resolved reliably, provide -SiteUrl explicitly.

## Step-by-Step: Connect Using Certificate Auth
Use this after setup is complete.

Option A: Let profile map fill values
~~~powershell
.\o365-connect-pnp-cert.ps1 -UseCertificateAuth -Tenant "ciaops365.com" -noupdate
~~~

Option B: Provide all connection values directly
~~~powershell
.\o365-connect-pnp-cert.ps1 \
  -UseCertificateAuth \
  -Tenant "ciaops365.com" \
  -SiteUrl "https://ciaops365e1.sharepoint.com" \
  -AppId "<app-id-guid>" \
  -CertificateThumbprint "<40-char-thumbprint>" \
  -noupdate
~~~

## Profile Map Behavior
Profile map stores reusable connection metadata, typically in:
- C:\Downloads\source\o365-pnp-cert-auth.json

Entry shape:
~~~json
{
  "profiles": [
    {
      "name": "O365-PNP-AppAuth",
      "tenant": "ciaops365.com",
      "siteUrl": "https://ciaops365e1.sharepoint.com",
      "appId": "c84ea669-472c-42c0-bdb3-1458e2f485e0",
      "certificateThumbprint": "AB870AFCD23441C78DCD63B0FF13ABB3DDBB452D"
    }
  ]
}
~~~

Selection rules in connect mode:
- Filters by -ProfileName, -Tenant, and -SiteUrl when supplied.
- If multiple matches and prompts are enabled, you select one.
- If multiple matches and -noprompt is used, script throws and asks for more specific filters.

## Common Execution Patterns

### Fully non-interactive provisioning
Provide all values required for no-prompt execution:
~~~powershell
.\o365-connect-pnp-cert.ps1 \
  -GenerateLocalCertificate \
  -ProvisionEntraApp \
  -Tenant "ciaops365.com" \
  -SiteUrl "https://ciaops365e1.sharepoint.com" \
  -GeneratedCertSubject "O365-PNP-AppAuth" \
  -GeneratedCertYearsValid 2 \
  -noprompt \
  -noupdate
~~~

### Export PFX as well as CER
~~~powershell
$pwd = Read-Host "Enter PFX password" -AsSecureString
.\o365-connect-pnp-cert.ps1 \
  -GenerateLocalCertificate \
  -ExportGeneratedPfx \
  -GeneratedPfxPassword $pwd
~~~

## Understanding Output
Typical successful connect output includes:
- Connected SharePoint site URL.
- Local certificate details:
  - Friendly name
  - Subject
  - Thumbprint
  - Validity dates
- Optional Entra app cert matching details if Graph app permission is available.

If you see:
- Entra ID cert details skipped: this app lacks Graph read permission for applications.

That means SharePoint connection is still valid. Only optional app-read details are missing.

## Troubleshooting

### 1) Prompt asks for SharePoint root URL unexpectedly
Cause:
- Tenant hint was not derivable in that execution path.

Fix:
- Provide -SiteUrl explicitly, or use a tenant value that Graph can resolve after sign-in.

### 2) Provisioning succeeded but connect gets access or permission errors
Cause:
- Entra app role assignments can take 15-30 minutes to replicate.

Fix:
- Wait and retry.

### 3) Certificate not found locally
Message:
- Certificate with thumbprint ... not found in Cert:\CurrentUser\My

Fix:
- Import PFX into current user personal store, or regenerate on this machine.

### 4) Entra cert details skipped due to insufficient privileges
Cause:
- App lacks Graph Application.Read.All (Application) grant/consent.

Fix:
- Grant Graph Application.Read.All app role assignment to the app service principal and admin consent.

### 5) Multiple profile matches in no-prompt mode
Cause:
- Profile map has overlapping entries.

Fix:
- Add -ProfileName, -Tenant, or -SiteUrl to narrow to one.

## Security and Operational Notes
- Protect any exported PFX with a strong password.
- Prefer least privilege and only grant required app permissions.
- Use transcript logging (-enableLog) for change tracking and diagnostics.
- Rotate certificates before expiry.
- Avoid clipboard code copy on shared or RDP sessions unless required.

## Recommended Runbook
For repeatable operations, use this sequence:

1. Provision once
- Generate cert + provision Entra app + write profile map.

2. Wait for replication
- Allow up to 30 minutes.

3. Connect routinely
- Use -UseCertificateAuth with profile filters.

4. Monitor certificate age
- Replace cert before expiry and update app registration/profile map.

5. Keep module current
- Remove -noupdate periodically to get latest PnP fixes.
