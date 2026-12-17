# Microsoft 365 Incident Response Playbook (`m365-ir.ps1`)

[m365-ir.ps1](https://github.com/directorcia/Office365/blob/master/m365-ir.ps1) is an interactive Microsoft 365 incident-response command playbook covering Exchange Online, Microsoft Graph (Entra ID), and Microsoft Purview Security & Compliance PowerShell.

## How to use this playbook

`m365-ir.ps1` is a **section-by-section command reference**, not an automated end-to-end script. It contains placeholder values (such as `admin@contoso.com` and `phishing@malicious.com`) and containment commands (revoking sessions, removing permissions, resetting passwords, deleting messages).

- Running `./m365-ir.ps1` directly returns immediately with a warning so placeholder and containment commands are never executed accidentally.
- Open `m365-ir.ps1` in VS Code or PowerShell ISE, update the variables for the affected user/tenant, and run individual sections (e.g. highlight + `F8`).
- Run `Get-Help ./m365-ir.ps1 -Full` for usage notes and official Microsoft Learn incident-response links.

## What the playbook covers

1. **Audit readiness & connections** — Verifying Unified Audit Log and mailbox auditing, connecting to Exchange Online, Microsoft Graph, and Security & Compliance PowerShell.
2. **Mail & threat investigation** — Message trace, phishing sender searches, inbox rules, mailbox forwarding, delegation/folder permissions (`${userUPN}:\Calendar`), and audit log searches (`Search-UnifiedAuditLog`).
3. **Entra ID & identity investigation** — Sign-in logs (UTC ISO-8601 filter), risky sign-ins, OAuth app consent grants, MFA methods, and directory role memberships.
4. **Containment & recovery** — Revoking sign-in sessions, disabling compromised accounts, generating a 20-character cryptographic password (compatible with Windows PowerShell 5.1 and PowerShell 7+), enforcing per-user MFA via Microsoft Graph (`beta/users/{id}/authentication/requirements`), removing malicious inbox rules/delegations, and purging phishing messages.
5. **Timeline & helper functions** — Building a combined CSV incident timeline and running the `Test-AccountSecurity` helper function.

## Requirements

- Windows PowerShell 5.1 or PowerShell 7+
- Modules as needed for the sections you run:
  - `ExchangeOnlineManagement`
  - `Microsoft.Graph` (replaces retired `MSOnline` / `AzureADIncidentResponse`)
- Appropriate Microsoft 365 / Entra ID administrative roles for the investigation or containment actions being executed.

## Disclaimer

Script provided as is. Use at own risk. No guarantees or warranty provided. Always validate containment commands against the specific incident scope before executing them in a production tenant.
