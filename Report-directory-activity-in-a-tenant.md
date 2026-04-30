# Directory Audit Report Script Documentation

## Overview

The `graph-diraudit-get.ps1` script retrieves and reports directory audit records from a Microsoft 365 tenant using the Microsoft Graph API. It automatically handles pagination of large result sets and can export audit data to CSV format.

This script is useful for security monitoring, compliance reporting, and understanding administrative activities within your Microsoft 365 environment.

---

## Prerequisites

### Required Components

1. **PowerShell 5.0 or higher** (PowerShell Core 7+ recommended)
2. **Microsoft Graph PowerShell module** - Must be installed before running the script
3. **Azure AD/Entra ID Account** with appropriate permissions
4. **Required Graph API Permissions**:
   - `AuditLog.Read.All` - Read access to audit logs
   - `Directory.Read.All` - Read access to directory objects

### Installation of Microsoft Graph Module

```powershell
# Install Microsoft Graph module (if not already installed)
Install-Module Microsoft.Graph -Scope CurrentUser

# Or update to the latest version
Update-Module Microsoft.Graph
```

### Required Permissions in Azure AD

The account used to run this script must have one of these Azure AD roles:
- **Global Administrator**
- **Security Administrator**
- **Audit Logs Reader**
- **Compliance Administrator**
- **Global Reader** (read-only access)

---

## Parameters

### `-Debug` (Optional Switch)

**Type:** Boolean Switch  
**Default:** `$false`  
**Description:** When specified, the script creates a transcript log file of all execution activity.

**Usage:**
```powershell
.\graph-diraudit-get.ps1 -Debug
```

**Output File:** `.\graph-diraudit-get.txt` (created in the script's execution directory)

**When to Use:** Troubleshooting, compliance recording, or detailed activity logging.

---

### `-Csv` (Optional Switch)

**Type:** Boolean Switch  
**Default:** `$false`  
**Description:** When specified, exports all retrieved audit records to a CSV file.

**Usage:**
```powershell
.\graph-diraudit-get.ps1 -Csv
```

**Without `-Csv`:** Results are displayed only in the console table format.

**When to Use:** Creating permanent records for analysis, compliance reporting, or sharing results with other teams.

---

### `-Prompt` (Optional Switch)

**Type:** Boolean Switch  
**Default:** `$false`  
**Description:** When specified, prompts the user to confirm the connected Graph account before proceeding with data retrieval.

**Usage:**
```powershell
.\graph-diraudit-get.ps1 -Prompt
```

**Behavior:**
- Displays the connected account email address
- Asks for confirmation: "Is this correct? [Y/N]"
- Accepts responses: `y`, `yes`, `Y`, `YES` (case-insensitive)
- Disconnects and exits if user responds `No`
- Prompts to press Enter before continuing on confirmation

**When to Use:** Multi-tenant environments or when switching between accounts frequently.

---

### `-PageSize` (Optional Parameter)

**Type:** Integer (1-1000)  
**Default:** `1000`  
**Description:** Number of records to retrieve per Graph API call. Controls pagination behavior.

**Usage:**
```powershell
.\graph-diraudit-get.ps1 -PageSize 500
```

**Valid Range:** 1 to 1000  
**Note:** Maximum API limit is 1000 records per request. Default is optimal for most scenarios.

**When to Use:** 
- Reduce if experiencing timeout or memory issues
- Leave at default for normal operations
- Higher values = fewer API calls but more memory usage

---

### `-OutputFile` (Optional Parameter)

**Type:** String (File Path)  
**Default:** `..\graph-diraudit.csv` (parent directory)  
**Description:** Specifies the destination path and filename for CSV export.

**Usage:**
```powershell
.\graph-diraudit-get.ps1 -Csv -OutputFile "C:\Reports\audit-$(Get-Date -Format yyyy-MM-dd).csv"
```

**Requirements:**
- Parent directory must exist before running the script
- Script validates directory existence before starting
- If directory doesn't exist, script exits with error

**When to Use:** Organizing reports in specific locations or timestamping outputs.

---

## Execution Flow

### Step 1: Initialization
```
1. Script validates parameters
2. Checks if output directory exists (if -Csv specified)
3. Starts transcript logging (if -Debug specified)
4. Initializes color variables for console output
5. Sets strict mode and error handling preferences
```

**Console Output:**
```
Tenant directory audit report script - Started
Connect to MS Graph
```

---

### Step 2: Graph API Connection
```
1. Prepares authentication scopes:
   - AuditLog.Read.All
   - Directory.Read.All
2. Initiates Graph connection via Connect-MgGraph
3. Retrieves current context (authenticated account)
4. Displays connected account
```

**Console Output:**
```
Connected account = user@example.onmicrosoft.com
```

**User Action:** If `-Prompt` specified, user confirms the account at this stage.

---

### Step 3: Account Confirmation (if -Prompt specified)
```
1. Displays: "Is this correct? [Y/N]"
2. Waits for user response
3. If "No": Disconnects and exits with code 1
4. If "Yes": Prompts to press Enter to continue
```

**Console Output:**
```
Is this correct? [Y/N]: y

[PROMPT] -- Press Enter to continue
```

---

### Step 4: API Data Retrieval with Pagination
```
1. Constructs Graph API URL:
   https://graph.microsoft.com/v1.0/auditLogs/directoryAudits?$top={PageSize}

2. Initializes ArrayList for results
3. Enters pagination loop:
   a. Makes GET request to Graph API
   b. Adds returned records to results collection
   c. Checks for @odata.nextLink (indicates more pages)
   d. Displays page progress
   e. Repeats until all pages retrieved

4. If error occurs during retrieval:
   - Displays error message with page number
   - Stops execution
```

**Console Output:**
```
Retrieving directory audit records (page size: 1000)...

[Page 1] Retrieved 1000 records (Total: 1000)
[Page 2] Retrieved 987 records (Total: 1987)
```

**Data Handling:** Uses `AddRange()` for efficient list population from potentially large API responses.

---

### Step 5: Data Processing and Display
```
1. Checks if any records were returned
   - If no records: Displays warning message and exits gracefully
   - If records found: Continues processing

2. Sorts records by ActivityDateTime (newest first)

3. Selects specific columns for display:
   - LoggedByService: Service that logged the action
   - ActivityDisplayName: Human-readable activity description
   - Result: Success/Failure status
   - OperationType: Type of operation (Create, Update, Delete, etc.)
   - Category: Category of activity
   - ActivityDateTime: When the activity occurred

4. Formats results as auto-sized table for console display

5. If -Csv specified:
   - Exports sorted records to CSV file
   - Uses UTF-8 encoding
   - Removes PowerShell type information
   - Displays completion message
```

**Console Output:**
```
Processing 1987 audit records...

LoggedByService ActivityDisplayName     Result OperationType Category         ActivityDateTime
--------------- ---------------------- ------ ------------- --------         ----------------
Exchange        Update user            Success             User Management 4/28/2026 10:23:15 AM
AzureAD         Add member to group    Success             Group Management 4/28/2026 10:15:42 AM
...

Exporting 1987 records to CSV: ..\graph-diraudit.csv
CSV export completed successfully
```

---

### Step 6: Completion and Cleanup
```
1. Displays completion message
2. Disconnects from Graph API
3. Stops transcript logging (if -Debug was used)
4. Returns exit code 0 (success) or 1 (error)
```

**Console Output:**
```
Disconnected from Graph
Graph directory audit script - Finished
```

---

## Output Examples

### Console Table Output

```
LoggedByService ActivityDisplayName              Result OperationType       Category         ActivityDateTime
--------------- -------------------------------- ------ ------------------- ------------- ----------------------
Exchange        Update user                     Success User Management      4/29/2026 3:45 PM
AzureAD         Add member to group            Success Group Management     4/29/2026 2:30 PM
SharePoint      Create site                     Success Site Management      4/29/2026 1:15 PM
Teams           Add app to team                 Success Application Manag... 4/28/2026 11:00 AM
```

### CSV Export Format

The CSV file contains the same columns as console output:

```csv
LoggedByService,ActivityDisplayName,Result,OperationType,Category,ActivityDateTime
Exchange,Update user,Success,User Management,4/29/2026 3:45 PM
AzureAD,Add member to group,Success,Group Management,4/29/2026 2:30 PM
SharePoint,Create site,Success,Site Management,4/29/2026 1:15 PM
Teams,Add app to team,Success,Application Management,4/28/2026 11:00 AM
```

---

## Common Usage Scenarios

### Scenario 1: Quick Check of Recent Audit Activity
```powershell
.\graph-diraudit-get.ps1
```
**Result:** Displays latest audit records in console table format.

---

### Scenario 2: Export Audit Records for Compliance Review
```powershell
.\graph-diraudit-get.ps1 -Csv -Prompt
```
**Result:** 
- Confirms connected account before proceeding
- Exports all records to `..\graph-diraudit.csv`
- Displays results in console

---

### Scenario 3: Multi-Tenant Monitoring with Logging
```powershell
# Run for Tenant A
.\graph-diraudit-get.ps1 -Csv -Debug -OutputFile "C:\Reports\tenant-a-audit.csv"

# After disconnecting and connecting to Tenant B
.\graph-diraudit-get.ps1 -Csv -Debug -OutputFile "C:\Reports\tenant-b-audit.csv"
```
**Result:** 
- Creates transcript files for troubleshooting
- Generates tenant-specific CSV reports
- Logs all activities

---

### Scenario 4: Large Result Set with Smaller Pages
```powershell
.\graph-diraudit-get.ps1 -Csv -PageSize 500
```
**Result:** 
- Retrieves data in 500-record chunks
- Uses more API calls but less memory per call
- Useful if experiencing timeouts

---

## Error Handling

### Error Display Format

When an error occurs, the script displays:

```
Error occurred during script execution:
  Exception: {Exception Type}
  Message: {Error Description}
  Line: {Script Line Number}
```

---

### Common Errors and Solutions

#### Error: "Connect-MgGraph: AADSTS65001"
**Cause:** Missing or insufficient permissions  
**Solution:** 
- Verify account has required Azure AD role
- Check that Graph API scopes are properly configured
- Ensure application registration has required permissions

#### Error: "Connect-MgGraph: Module not found"
**Cause:** Microsoft Graph module not installed  
**Solution:**
```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
```

#### Error: "Output directory does not exist"
**Cause:** Parent directory of OutputFile doesn't exist  
**Solution:**
```powershell
# Create the directory first
New-Item -Path "C:\Reports" -ItemType Directory -Force

# Then run script
.\graph-diraudit-get.ps1 -Csv -OutputFile "C:\Reports\audit.csv"
```

#### Error: "Access Denied" during CSV export
**Cause:** No write permissions to output directory  
**Solution:**
- Verify file permissions on output directory
- Use a different output path with write access
- Check if file is locked by another process

#### Error: "No directory audit records returned"
**Cause:** No audit activity in the specified time period  
**Note:** This is a warning, not an error. The script completes successfully but returns no data.

---

## Performance Considerations

### API Call Timing
- Each API call typically takes 1-5 seconds
- Large result sets may take 10-60+ seconds to retrieve
- Page size affects total retrieval time:
  - Larger pages = fewer calls but more data transfer
  - Default 1000 is optimal for most scenarios

### Memory Usage
- Each record uses approximately 2-5 KB in memory
- Large result sets (10,000+ records) may use 20-50 MB
- Reduce PageSize if experiencing memory issues

### Network Considerations
- Requires active internet connection to Graph API
- Works through corporate proxies if configured
- Handles temporary network issues gracefully

---

## Debug Mode Output

When running with `-Debug`, a transcript file is created containing:

```
**********************
Windows PowerShell transcript start
Start time: 20260430T143022.8750000Z
Username: DOMAIN\user
RunAs User: DOMAIN\user
Configuration Name: 
Machine: COMPUTERNAME (Windows 10)
Host Application: C:\Program Files\PowerShell\7\pwsh.exe
Process ID: 12345
PSVersion: 7.4.1
PSEdition: Core
**********************

[All script output]

**********************
Windows PowerShell transcript end
End time: 20260430T143045.1234567Z
**********************
```

**Location:** `.\graph-diraudit-get.txt` (same directory as script)

---

## Exit Codes

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success - Script completed successfully |
| 1 | Error - Script encountered an error and terminated |

---

## Transcript Logging Details

When `-Debug` is specified:

1. **File Location:** `.\graph-diraudit-get.txt` in script execution directory
2. **Format:** Plain text log file with timestamps
3. **Overwrite Behavior:** Each run overwrites the previous log
4. **Content:** All console output, commands, and errors

**To view transcript:**
```powershell
Get-Content .\graph-diraudit-get.txt

# Or open in text editor
notepad .\graph-diraudit-get.txt
```

---

## Security Considerations

### Authentication
- Uses interactive Graph API authentication
- Prompts for credentials on first connection
- Credentials are cached by the OS credential manager
- No credentials stored in script

### Data Protection
- CSV exports stored as plain text files
- No encryption applied to exports
- Ensure CSV files are stored securely if containing sensitive data
- Consider file permissions and access controls

### Audit Trail
- All operations logged in M365 audit logs
- Script actions are recorded in directory audit
- Transcript logs (with -Debug) provide local audit trail

### Best Practices
1. Run from a secure, trusted computer
2. Protect CSV exports containing audit data
3. Use strong authentication (MFA recommended)
4. Regularly review audit logs for unusual activity
5. Implement principle of least privilege for accounts

---

## Troubleshooting Guide

### Script Runs But No Records Returned
**Possible Causes:**
- No audit activity in the current retention period
- Wrong tenant connected
- Insufficient permissions to view all audits

**Solution:**
```powershell
# Verify connected account and tenant
Get-MgContext | Select-Object Account, TenantId, Environment

# Check audit log availability
Get-MgAuditLog -First 1
```

### Connection Takes Long Time
**Possible Causes:**
- Network latency
- Graph API service slow
- Authentication service busy

**Solution:**
- Retry after a few minutes
- Check network connectivity
- Verify Graph service status on Microsoft 365 Service Health

### Script Hangs During Data Retrieval
**Possible Causes:**
- Large number of audit records
- API rate limiting
- Network connectivity issue

**Solution:**
```powershell
# Try with smaller page size
.\graph-diraudit-get.ps1 -PageSize 250

# Check for API throttling
# Press Ctrl+C to cancel and try again later
```

### CSV File Not Created
**Possible Causes:**
- Directory does not exist
- No write permissions
- File locked by another process
- Path too long (Windows limit: 260 characters)

**Solution:**
- Verify directory exists: `Test-Path "C:\Reports"`
- Check permissions: `icacls "C:\Reports"`
- Close any open instances of the CSV file
- Use shorter path or UNC path

---

## Related Resources

### Microsoft Documentation
- [Microsoft Graph API - Directory Audit Logs](https://learn.microsoft.com/en-us/graph/api/directoryaudit-list)
- [Microsoft Graph PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph/)
- [Azure AD Audit Logs](https://learn.microsoft.com/en-us/azure/active-directory/reports-monitoring/concept-audit-logs)

### Support and Community
- GitHub Repository: https://github.com/directorcia/Office365
- Author: CIAOPS
- Support: https://ko-fi.com/ciaops

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0 | 2026-04-30 | Added help documentation, parameter validation, pagination feedback, improved error handling |
| 1.0 | Original | Initial release |

---

## Author Notes

This script is part of the CIAOPS Office365 toolkit. For support or suggestions, please:
- Visit: https://www.ciaops.com
- Support the author: https://ko-fi.com/ciaops
- Become a patron: https://www.ciaops.com/patron
