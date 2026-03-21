# graph-devices-get.ps1

Detailed operation and execution guide for the tenant device reporting script.

## Purpose

This script connects to Microsoft Graph, retrieves all directory devices for the active tenant, displays a sorted table in the console, and can optionally export results to CSV.

It is designed to make tenant context visible during execution so you can confirm you are querying the intended Microsoft Entra tenant.

## Script Location

- graph-devices-get.ps1

## What The Script Collects

For each device returned from Microsoft Graph, the script outputs:

- Displayname
- DeviceID
- OperatingSystem
- Trusttype

Data source endpoint:

- https://graph.microsoft.com/v1.0/devices?$top=999

The script follows paging links so it retrieves all pages, not only the first page.

## Prerequisites

1. PowerShell 5.1+ or PowerShell 7+
2. Microsoft Graph PowerShell SDK installed
3. Permissions to read devices in tenant

Install module (if needed):

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
```

Required Graph scope requested by script:

- Device.Read.All

## Parameters

### debug

Type: switch

Default: false

When enabled:

- Starts a transcript file named graph-devices-get.txt
- Captures host output for troubleshooting

### csv

Type: switch

Default: false

When enabled:

- Exports report to ..\graph-devices.csv

### prompt

Type: switch

Default: false

When enabled:

- Prompts for explicit confirmation of account and tenant context
- If user answers N, script disconnects and re-authenticates so user can choose another account/tenant

### forceLogin

Type: switch

Default: true

When true:

- Disconnects any current Graph session before authentication
- Ensures account picker can appear each run

When false:

- Allows reuse of existing session context

### expectedTenantDomain

Type: string

Default: empty

Optional tenant safety guard without requiring tenant ID.

Example values:

- contoso.com
- fabrikam.com

Behavior:

- Script fetches organization verified domains
- If expectedTenantDomain is not found among verified domains:
  - With prompt enabled: script asks user to re-authenticate
  - Without prompt: script exits with failure

### tenantId

Type: string

Default: empty

Optional explicit tenant lock.

Behavior:

- If provided, Connect-MgGraph is called with this tenant ID
- After sign-in, script verifies actual context tenant matches provided tenant ID
- Mismatch causes immediate exit

## Execution Flow

### 1. Startup and optional transcript

- Initializes status colors and output paths
- Records start time for elapsed runtime
- If debug is enabled, starts transcript logging

### 2. Authentication preparation

- Writes required scope and auth mode to console
- Displays expected tenant domain and requested tenant ID when provided
- Verifies Connect-MgGraph is available locally

### 3. Interactive Graph authentication loop

- Optionally disconnects prior context (forceLogin)
- Signs into Graph with Device.Read.All
- Reads context details using Get-MgContext and prints:
  - Connected account
  - Connected tenant ID
  - Graph environment

### 4. Tenant verification checks

- If tenantId was provided, compares current context tenant ID
- Queries organization profile and prints:
  - Connected tenant name
  - Organization tenant ID
  - Verified domain list
- If expectedTenantDomain was provided, validates against verified domains

### 5. Operator confirmation (optional)

If prompt is enabled:

- User is asked: Use this account and tenant? [Y/N]
- Y continues
- N disconnects and loops back to login

### 6. Device retrieval with paging

- Calls Get-GraphCollection helper
- Requests each page from Graph
- Prints per-page progress:
  - page number
  - page item count
  - running total

### 7. Transform and display

- Converts raw Graph objects into a simplified output object
- Prints progress every 250 processed devices
- Sorts by DisplayName
- Displays table in console

### 8. Optional CSV export

If csv is enabled:

- Writes results to ..\graph-devices.csv
- Prints export completion message

### 9. Cleanup and finish

- Disconnects Graph session
- Prints elapsed time
- Stops transcript if debug enabled

## Typical Commands

### Interactive run with tenant confirmation

```powershell
.\graph-devices-get.ps1 -prompt
```

### Interactive run with verified domain guard

```powershell
.\graph-devices-get.ps1 -prompt -expectedTenantDomain "contoso.com"
```

### Explicit tenant lock with CSV export

```powershell
.\graph-devices-get.ps1 -tenantId "00000000-0000-0000-0000-000000000000" -csv
```

### Reuse existing Graph session (no forced relogin)

```powershell
.\graph-devices-get.ps1 -prompt -forceLogin:$false
```

### Troubleshooting run with transcript + CSV

```powershell
.\graph-devices-get.ps1 -debug -csv -prompt
```

## Console Messages You Should Expect

During normal execution, you should see messages such as:

- Connect to MS Graph
- Connected account = ...
- Connected tenant id = ...
- Connected tenant name = ...
- Verified tenant domain(s) = ...
- Requesting Graph page X ...
- Page X returned Y device object(s). Running total: Z
- Graph returned N raw device record(s)
- Devices returned: N
- Elapsed time: mm:ss

These messages are intentional and help verify tenant context before querying devices.

## Output Artifacts

### Console table

Sorted columns:

- DisplayName
- DeviceId
- OperatingSystem
- Trusttype

### CSV file (optional)

Path:

- ..\graph-devices.csv

### Transcript file (optional)

Path:

- .\graph-devices-get.txt

## Error and Exit Behavior

Script exits with code 1 for failure conditions including:

- Graph SDK not installed
- Authentication failure
- tenantId mismatch (when tenantId provided)
- expectedTenantDomain mismatch (without prompt loop)
- Graph request failure while retrieving devices

## Troubleshooting

### Issue: Devices appear from an unexpected tenant

Recommended run mode:

```powershell
.\graph-devices-get.ps1 -prompt -expectedTenantDomain "yourdomain.com" -forceLogin
```

What to verify in output before device retrieval starts:

- Connected account
- Connected tenant id
- Connected tenant name
- Verified tenant domain list

If incorrect:

- Answer N at account/tenant prompt to re-authenticate
- Select the correct account and tenant in login window

### Issue: Prompt appears repeatedly

Possible reasons:

- expectedTenantDomain does not match signed-in tenant verified domains
- User keeps selecting wrong tenant/account

Action:

- Confirm exact verified domain spelling
- Try with forceLogin enabled

### Issue: No devices returned

Possible causes:

- Tenant has no device objects
- Account lacks sufficient permission
- Wrong tenant context selected

Action:

- Re-run with prompt and expectedTenantDomain
- Validate permissions and tenant selection

## Notes

- The script requests delegated permissions via interactive login.
- Device list is tenant-scoped in Graph, so context verification is critical in multi-tenant admin scenarios.
- The script intentionally disconnects at the end of each run for clean session behavior.
