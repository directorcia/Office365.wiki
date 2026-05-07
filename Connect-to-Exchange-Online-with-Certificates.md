# o365-connect-exo-cert.ps1 Usage and Execution Guide

This guide explains what the script does, how to run it, and how to troubleshoot common issues.

## Purpose

`o365-connect-exo-cert.ps1` provides two operating modes:

1. Generate a local certificate for Exchange Online app-only authentication.
2. Connect to Exchange Online using certificate authentication.

You must use exactly one mode per run:
- `-GenerateLocalCertificate`
- `-UseCertificateAuth`

If both or neither are set, the script throws an error.

## What the script automates

- ExchangeOnlineManagement module install check and optional install.
- Optional module update check (PowerShell Gallery).
- Certificate generation and export (`.cer`, optionally `.pfx`).
- Optional Entra app provisioning workflow:
  - Find EXO and Graph service principals.
  - Create/reuse app registration.
  - Upload certificate to app key credentials.
  - Grant app roles (`Exchange.ManageAsApp`, `Application.Read.All`).
  - Create/reuse service principal.
  - Add EXO role-group membership.
- Profile map management for easier future connections.

## Prerequisites

- PowerShell 5.1 or PowerShell 7+
- Network access to:
  - login.microsoftonline.com
  - graph.microsoft.com
  - PowerShell Gallery (if install/update is needed)
- Permission to install/update modules (elevation may be required)
- For provisioning:
  - Admin account capable of consent and Exchange role assignment

## Key parameters

### Behavior switches

- `-noprompt`: Non-interactive mode where possible.
- `-noupdate`: Skip module update check.
- `-enableLog`: Create transcript log file.

### Mode switches (required: exactly one)

- `-GenerateLocalCertificate`
- `-UseCertificateAuth`

### Certificate generation options

- `-GeneratedCertSubject` (default: `O365-EXO-AppAuth`)
- `-GeneratedCertYearsValid` (default: `2`)
- `-GeneratedCertOutputPath` (default: parent of script directory)
- `-ExportGeneratedPfx`
- `-GeneratedPfxPassword` (SecureString)

### Connection/provisioning options

- `-Tenant`
- `-ProfileName`
- `-Organization`
- `-AppId`
- `-CertificateThumbprint`
- `-CertificateMapPath` (default: parent of script directory + `o365-exo-cert-auth.json`)
- `-ProvisionEntraApp`
- `-AppDisplayName`
- `-SetupClientId` (default Azure PowerShell public client)
- `-CopyDeviceCodeToClipboard`

## Typical execution paths

## 1) First-time setup: generate cert and provision app

Use this when starting from scratch.

```powershell
.\o365-connect-exo-cert.ps1 -GenerateLocalCertificate -ProvisionEntraApp -Tenant contoso.onmicrosoft.com
```

What happens:

1. Verifies ExchangeOnlineManagement module availability.
2. Optionally checks for module updates unless `-noupdate` is set.
3. Generates self-signed cert in `Cert:\CurrentUser\My`.
4. Exports `.cer` (and optional `.pfx`).
5. Performs device-code Graph authentication.
6. Creates/reuses Entra app and applies permissions.
7. Uploads cert credential to app.
8. Creates/reuses service principal.
9. Grants required app roles.
10. Connects to EXO as admin for role-group assignment.
11. Writes/updates profile map entry.

Important:
- Replication lag can delay effective permissions by 15-30 minutes after provisioning.

## 2) Day-to-day connect with certificate auth

```powershell
.\o365-connect-exo-cert.ps1 -UseCertificateAuth -Tenant contoso.onmicrosoft.com
```

The script:

1. Ensures module is installed.
2. Optionally checks updates (unless `-noupdate`).
3. Imports ExchangeOnlineManagement.
4. Resolves connection values from profile map if available.
5. Validates certificate presence and expiry.
6. Reuses/adjusts existing EXO session if necessary.
7. Connects with `Connect-ExchangeOnline -AppId -CertificateThumbprint -Organization`.
8. Prints connected organization and certificate details.

## Recommended command examples

### Connect quickly and skip update check

```powershell
.\o365-connect-exo-cert.ps1 -UseCertificateAuth -Tenant contoso.onmicrosoft.com -noupdate
```

### Non-interactive connect in automation-friendly mode

```powershell
.\o365-connect-exo-cert.ps1 -UseCertificateAuth -Tenant contoso.onmicrosoft.com -noprompt -noupdate
```

### Generate cert only (no app provisioning)

```powershell
.\o365-connect-exo-cert.ps1 -GenerateLocalCertificate -GeneratedCertSubject "EXO-Automation"
```

### Generate cert and export PFX

```powershell
$pwd = ConvertTo-SecureString "StrongPfxPasswordHere" -AsPlainText -Force
.\o365-connect-exo-cert.ps1 -GenerateLocalCertificate -ExportGeneratedPfx -GeneratedPfxPassword $pwd
```

## Profile map behavior

If `-CertificateMapPath` exists, the script can resolve values automatically:

- `organization`
- `appId`
- `certificateThumbprint`

Filter support:

- `-Tenant`
- `-ProfileName`
- `-Organization`

If multiple profiles match:

- Interactive mode: prompts selection.
- `-noprompt`: throws and asks for more specific filters.

## Output files and default paths

By design, defaults are based on the script location:

- Generated cert output default: parent of script directory
- Profile map default: parent of script directory + `o365-exo-cert-auth.json`
- Transcript (if `-enableLog`): parent of script directory + `o365-connect-exo.txt`

## Error handling notes

The script includes explicit checks and descriptive errors for:

- Invalid mode selection
- Missing module and install refusal
- Missing required connection inputs
- Missing local certificate
- Expired certificate
- Graph/API failures (with retry logic for transient errors)
- Tenant mismatch during provisioning role assignment

If certificate auth fails immediately after provisioning, wait for RBAC/app-role propagation and retry.

## Troubleshooting quick reference

### Problem: module update check slows down connect

Use:

```powershell
-noupdate
```

### Problem: cert not found

Verify local store entry:

```powershell
Get-Item "Cert:\CurrentUser\My\<thumbprint>"
```

### Problem: wrong tenant/session

The script prints actual connected org. If mismatch appears, disconnect and reconnect using the expected `-Tenant`/`-Organization`.

### Problem: app just provisioned but auth still denied

Wait 15-30 minutes for Entra/EXO replication, then retry.

## Security guidance

- Protect exported PFX files and passwords.
- Keep certificate private keys only where needed.
- Use shortest practical certificate validity period.
- Rotate certs before expiry.
- Use `-CopyDeviceCodeToClipboard` only when necessary (shared session risk).

## Exit behavior

- Returns `0` on success.
- Returns `1` on handled script failure.

This makes the script suitable for automation pipelines that check process exit codes.
