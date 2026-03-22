# intune-policy-get.ps1 — Execution and Operations Guide

## Overview

`intune-policy-get.ps1` produces a consolidated policy inventory from Microsoft Intune / Endpoint Manager using Microsoft Graph.

It retrieves policy names from five categories:

1. Intune Compliance
2. Intune Configuration
3. Intune App Protection
4. Intune App Configuration (Targeted)
5. Endpoint Policies (Intents)

The script prints a sorted table to the console and can optionally export results to CSV.

---

## Script Inputs

The script supports the following parameters:

- `-csv` (switch)
  - When provided, exports the collected policy list to CSV.
- `-debug` (switch)
  - When provided, starts a transcript log at `./intune-policy-get.txt`.
- `-outputFile` (string)
  - CSV output path.
  - Default: `..\intune-policy-report.csv`

### Example invocations

```powershell
# Console report only
.\intune-policy-get.ps1

# Console + CSV export
.\intune-policy-get.ps1 -csv

# CSV export to a custom path
.\intune-policy-get.ps1 -csv -outputFile ".\reports\intune-policies.csv"

# Enable transcript logging
.\intune-policy-get.ps1 -debug
```

---

## Prerequisites

1. PowerShell session with internet access to Microsoft Graph.
2. Microsoft Graph PowerShell SDK installed (`Connect-MgGraph` must be available).
3. Account with consent for the scopes requested by the script:
   - `DeviceManagementConfiguration.Read.All`
   - `DeviceManagementApps.Read.All`

### Install SDK (if needed)

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
```

---

## Authentication and Connection Behavior

The script intentionally optimizes startup and avoids unnecessary reauthentication.

### Connection flow

1. Verifies `Connect-MgGraph` exists.
2. Reads current Graph context via `Get-MgContext`.
3. Checks whether an existing session already has required scopes (`Test-GraphContextHasScopes`).
4. If yes, reuses the session.
5. If no, runs:

```powershell
Connect-MgGraph -Scopes DeviceManagementConfiguration.Read.All,DeviceManagementApps.Read.All -NoWelcome
```

6. Prints the connected account.

### Why this matters

- Faster repeated runs in the same shell.
- Reduced sign-in prompts.
- Explicit least-privilege scope usage for policy reporting.

---

## Data Retrieval Model

The script uses two helper functions to make retrieval resilient and complete:

### `Invoke-WithRetry`

- Wraps transient operations with retry + exponential backoff.
- Defaults:
  - `MaxRetries = 3`
  - `InitialBackoffSeconds = 2`
- Backoff timing:
  - Retry 1 wait: 2 seconds
  - Retry 2 wait: 4 seconds

### `Get-GraphCollection`

- Fetches a Graph collection endpoint.
- Follows `@odata.nextLink` until all pages are retrieved.
- Returns a single combined list of objects.

### `Get-PolicyObjects`

- Executes a category-specific query.
- Normalizes output to:
  - `Category`
  - `Name`
- Filters out empty policy names.
- On category failure, logs a warning and continues with other categories.

---

## Graph Endpoints Called

All current endpoints are Graph `beta` and use `$select=displayName` to reduce payload size:

- Intune Compliance  
  `https://graph.microsoft.com/beta/deviceManagement/deviceCompliancePolicies?$select=displayName`

- Intune Configuration  
  `https://graph.microsoft.com/beta/deviceManagement/deviceConfigurations?$select=displayName`

- Intune App Protection  
  `https://graph.microsoft.com/beta/deviceAppManagement/managedAppPolicies?$select=displayName`

- Intune App Configuration (Targeted)  
  `https://graph.microsoft.com/beta/deviceAppManagement/targetedManagedAppConfigurations?$select=displayName`

- Endpoint Policies (Intents)  
  `https://graph.microsoft.com/beta/deviceManagement/intents?$select=displayName`

---

## Execution Sequence (Step-by-Step)

1. Parse parameters.
2. Initialize message colors and failure state.
3. If `-debug`, start transcript logging.
4. Validate Graph SDK availability.
5. Build required scope list.
6. Reuse existing Graph session if valid; otherwise connect.
7. Initialize an in-memory list for all policies.
8. Query each category endpoint using retry + paging.
9. Normalize each returned item into `Category`/`Name` records.
10. Merge all categories into one collection.
11. Sort and display table output.
12. If `-csv`, export sorted results to CSV UTF-8.
13. Print completion message.
14. In `finally`, stop transcript (if started).
15. Exit with code `1` if failure occurred; otherwise normal success.

---

## Output Format

### Console output

- Header: `Policy summary`
- Table columns:
  - `Category`
  - `Name`

### CSV output (`-csv`)

- UTF-8 encoded file at `-outputFile` path.
- Columns:
  - `Category`
  - `Name`
- Sorted by `Category`, then `Name`.

---

## Error Handling Behavior

### Fatal errors (script terminates with non-zero exit)

- Graph SDK command missing.
- Authentication/connect failure.
- Any uncaught exception in main execution block.

### Non-fatal errors (script continues)

- Individual category retrieval failure inside `Get-PolicyObjects`.
- In this case, warning is printed and remaining categories continue.

### Logging behavior

- With `-debug`, transcript captures command/output stream to `./intune-policy-get.txt`.
- Transcript start/stop issues are handled safely to avoid hard failure.

---

## Operational Notes

1. **Uses Graph beta endpoints**
   - Schemas and behavior can change.
   - Revalidate after major Graph changes.

2. **Scope consent**
   - First run may require admin consent depending on tenant policy.

3. **Large tenants**
   - Pagination is automatic, so all pages are collected.

4. **Session reuse**
   - Running multiple scripts in one shell can be faster because existing token context is reused.

---

## Troubleshooting

### `Connect-MgGraph` not found

Install the SDK:

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
```

### Consent or insufficient privileges errors

- Confirm account has required Intune/Graph permissions.
- Ensure app consent includes:
  - `DeviceManagementConfiguration.Read.All`
  - `DeviceManagementApps.Read.All`

### Network/transient Graph failures

- Retry logic is already applied.
- Re-run the script if failure persists.
- Validate proxy/firewall rules for `graph.microsoft.com`.

### Empty output

- Verify Intune policies exist in tenant.
- Ensure the signed-in account can read device management data.

---

## Change Management Recommendations

When modifying this script in the future:

1. Keep helper functions (`Invoke-WithRetry`, `Get-GraphCollection`) shared and consistent.
2. Prefer `v1.0` endpoints where equivalent coverage exists; keep `beta` only when required.
3. Preserve normalized output model (`Category`, `Name`) for predictable downstream processing.
4. Add new policy categories through `Get-PolicyObjects` blocks to keep behavior uniform.

---

## Quick Run Checklist

- [ ] Microsoft Graph SDK installed
- [ ] Required Graph scopes consented
- [ ] Can sign in with `Connect-MgGraph`
- [ ] Script runs and displays `Policy summary`
- [ ] Optional CSV output generated when `-csv` is used
