## Overview

The `asd-remotedomain-get.ps1` script is a PowerShell tool designed to audit Exchange Online Remote Domain configurations against the Australian Signals Directorate (ASD) Blueprint for Secure Cloud requirements. It performs comprehensive compliance checks, generates detailed HTML reports, and optionally exports results to CSV format.

**Version:** 1.0  
**Author:** CIAOPS  
**Last Updated:** November 4, 2025

## Purpose

This script helps organizations ensure their Exchange Online remote domain settings comply with security best practices outlined in the ASD Blueprint. It specifically checks the "Default" remote domain configuration for:

- Email reply types and automatic forwarding controls
- Message reporting settings
- Character set and text format configurations

## Prerequisites

### Required Modules
- **ExchangeOnlineManagement** PowerShell module
  ```powershell
  Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser
  ```

### Required Permissions
- **Exchange Online Role:** View-Only Organization Management (minimum) or Exchange Administrator
- Valid Microsoft 365/Azure AD credentials with Exchange Online access

### Optional Files
- **Baseline Configuration:** `remote-domains.json` file (placed in parent directory)
  - If not provided, script uses built-in ASD Blueprint defaults

## Script Architecture

### File Structure
```
Parent Directory/
├── office365/
│   └── asd-remotedomain-get.ps1      # Main script
├── remote-domains.json                # Optional baseline (loaded from here)
├── asd-remotedomain-get-[timestamp].html    # Auto-generated report
└── asd-remotedomain-get-[timestamp].csv     # Optional CSV export
```

### Core Components

#### 1. **Parameter Handling**
- `-ExportToCSV` (Switch): Enables CSV export functionality
- `-CSVPath` (String): Custom path for CSV output
- `-BaselinePath` (String): Custom path for baseline JSON file

#### 2. **Module Management**
- `Test-ExchangeModule`: Checks for and loads ExchangeOnlineManagement module
- Validates module availability before execution

#### 3. **Connection Management**
- `Connect-EXO`: Establishes Exchange Online connection
- Tests existing connections before attempting new authentication
- Handles authentication failures gracefully

#### 4. **Baseline Configuration**
- `Get-BaselineSettings`: Loads configuration from JSON or uses defaults
- `Test-BaselineSchema`: Validates JSON structure and required fields
- `Get-BaselineValue`: Safely extracts values with fallback defaults

#### 5. **Compliance Testing**
- `Test-Setting`: Compares current values against baseline requirements
- Handles null values appropriately
- Returns structured compliance results

#### 6. **Reporting**
- `New-HTMLReport`: Generates visually rich HTML compliance reports
- Includes summary statistics, detailed check results, and color-coded status
- `Write-ColorOutput`: Provides color-coded console output

#### 7. **Main Execution**
- `Invoke-RemoteDomainCheck`: Orchestrates the entire compliance check process

## Execution Flow

```mermaid
graph TD
    A[Start Script] --> B[Parse Parameters]
    B --> C[Check Baseline File]
    C --> D{Baseline Found?}
    D -->|Yes| E[Load & Validate JSON]
    D -->|No| F[Use Built-in Defaults]
    E --> G[Validate Module]
    F --> G
    G --> H{Module Available?}
    H -->|No| I[Exit with Error]
    H -->|Yes| J[Connect to Exchange Online]
    J --> K{Connected?}
    K -->|No| I
    K -->|Yes| L[Get Default Remote Domain]
    L --> M[Run Compliance Checks]
    M --> N[Generate HTML Report]
    N --> O{CSV Export Enabled?}
    O -->|Yes| P[Export to CSV]
    O -->|No| Q[Open HTML in Browser]
    P --> Q
    Q --> R[Display Summary]
    R --> S[End Script]
```

## Baseline Configuration Schema

The script supports external baseline configuration via JSON file:

```json
{
  "RemoteDomain": {
    "Name": "Default",
    "DomainName": "*",
    "EmailReplyTypes": {
      "AllowedOOFType": "External",
      "AutoReplyEnabled": false,
      "AutoForwardEnabled": false
    },
    "MessageReporting": {
      "DeliveryReportEnabled": false,
      "NDREnabled": false,
      "MeetingForwardNotificationEnabled": false
    },
    "TextAndCharacterSet": {
      "TNEFEnabled": null,
      "CharacterSet": null,
      "NonMimeCharacterSet": null
    }
  }
}
```

### Required Fields
| Field Path | Type | Description |
|------------|------|-------------|
| `RemoteDomain` | Object | Root configuration object |
| `RemoteDomain.Name` | String | Remote domain name (typically "Default") |
| `RemoteDomain.DomainName` | String | Domain pattern (typically "*" for all) |
| `RemoteDomain.EmailReplyTypes` | Object | Email reply configuration container |
| `RemoteDomain.MessageReporting` | Object | Message reporting settings container |
| `RemoteDomain.TextAndCharacterSet` | Object | Text/character configuration container |

### Schema Validation
- Script validates all required fields before using baseline
- Missing fields trigger fallback to built-in defaults
- Detailed validation errors displayed in console

## Compliance Checks Performed

### 1. Email Reply Types
| Setting | Description | Default Baseline |
|---------|-------------|-----------------|
| **AllowedOOFType** | Out of Office automatic reply types | External |
| **AutoReplyEnabled** | Allow automatic replies to external recipients | False |
| **AutoForwardEnabled** | Allow automatic forwarding to external recipients | False |

### 2. Message Reporting
| Setting | Description | Default Baseline |
|---------|-------------|-----------------|
| **DeliveryReportEnabled** | Allow delivery reports to external recipients | False |
| **NDREnabled** | Allow non-delivery reports to external recipients | False |
| **MeetingForwardNotificationEnabled** | Send notifications when meetings forwarded | False |

### 3. Text and Character Set
| Setting | Description | Default Baseline |
|---------|-------------|-----------------|
| **TNEFEnabled** | Use rich-text format (Transport Neutral Encapsulation Format) | Null (follow user settings) |
| **CharacterSet** | MIME character set for outbound messages | Null (default) |
| **NonMimeCharacterSet** | Character set for non-MIME messages | Null (default) |

### 4. Domain Configuration
| Setting | Description | Default Baseline |
|---------|-------------|-----------------|
| **DomainName** | Remote domain pattern | * (all external domains) |

## Output Formats

### Console Output
The script provides real-time, color-coded console output:

- **Cyan**: Informational messages
- **Green**: Success messages and passed checks
- **Yellow**: Warnings
- **Red**: Errors and failed checks

Example:
```
========================================
  CHECK RESULTS
========================================

[✓] DomainName
    Description : Remote Domain (should be *)
    Current     : *
    Required    : *
    Status      : PASS

[✗] AutoForwardEnabled
    Description : Allow automatic forwarding
    Current     : True
    Required    : False
    Status      : FAIL
```

### HTML Report
Auto-generated responsive HTML report includes:

#### Features
- **Summary Dashboard**: Quick overview with pass/fail counts and compliance percentage
- **Domain Information**: Identity, distinguished name, and baseline source
- **Detailed Results Table**: All checks with color-coded status badges
- **Overall Status**: Large visual indicator of compliance state
- **Reference Links**: Direct links to ASD Blueprint documentation
- **Modern UI**: Gradient backgrounds, hover effects, responsive design
- **Print-Friendly**: Optimized CSS for printing

#### Status Indicators
- ✓ **PASS** (Green badge): Setting complies with baseline
- ✗ **FAIL** (Red badge): Setting does not comply with baseline

#### Color Coding
- **100% Compliance**: Green overall status
- **<100% Compliance**: Red overall status
- Individual checks: Green (pass) or red (fail) highlighting

### CSV Export (Optional)
When `-ExportToCSV` is specified:

```csv
Setting,Description,CurrentValue,RequiredValue,Status
DomainName,Remote Domain (should be *),*,*,PASS
AutoForwardEnabled,Allow automatic forwarding,True,False,FAIL
...
```

## Usage Examples

### Basic Usage
Run script with default settings (uses built-in baseline, generates HTML only):
```powershell
.\asd-remotedomain-get.ps1
```

**Behavior:**
- Looks for baseline in parent directory: `..\remote-domains.json`
- Uses built-in defaults if not found
- Generates HTML report in parent directory
- Opens report automatically in default browser

### Export to CSV
Generate both HTML report and CSV export:
```powershell
.\asd-remotedomain-get.ps1 -ExportToCSV
```

**Output:**
- HTML: `..\asd-remotedomain-get-20251104-143022.html`
- CSV: `..\asd-remotedomain-get-20251104-143022.csv`

### Custom Baseline File
Use organization-specific baseline configuration:
```powershell
.\asd-remotedomain-get.ps1 -BaselinePath "C:\Baselines\prod-remote-domains.json"
```

**Use Case:**
- Different environments (dev, test, prod) with different requirements
- Custom security policies beyond ASD Blueprint
- Multi-tenant scenarios with varying compliance needs

### Custom CSV Location
Specify custom output path for CSV:
```powershell
.\asd-remotedomain-get.ps1 -ExportToCSV -CSVPath "C:\Reports\ExchangeCompliance\remote-domains-$(Get-Date -Format 'yyyy-MM-dd').csv"
```

### Combined Parameters
Full customization example:
```powershell
.\asd-remotedomain-get.ps1 `
    -BaselinePath ".\baselines\dev-environment.json" `
    -ExportToCSV `
    -CSVPath "C:\Compliance\Reports\dev-remote-domains.csv"
```

## Error Handling

### Module Not Found
```
ExchangeOnlineManagement module not found!
Install it with: Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser
```
**Resolution:** Install the required module

### Connection Failure
```
Failed to connect to Exchange Online: [error details]
```
**Resolution:** 
- Verify credentials
- Check network connectivity
- Ensure appropriate permissions
- Verify MFA setup if required

### Baseline JSON Errors
```
Failed to parse baseline JSON: Unexpected character encountered
Error at line 12: "EmailReplyTypes": {
Falling back to built-in defaults
```
**Resolution:**
- Validate JSON syntax (use JSONLint or similar)
- Check for missing commas, brackets, or quotes
- Verify encoding (should be UTF-8)

### Schema Validation Failure
```
Baseline JSON schema validation FAILED!
Missing required fields:
  - RemoteDomain.EmailReplyTypes: Email reply types configuration
  - RemoteDomain.MessageReporting: Message reporting configuration
```
**Resolution:**
- Add missing required fields to JSON
- Refer to baseline schema section above

### Remote Domain Not Found
```
Default remote domain not found!
```
**Resolution:**
- Verify Exchange Online connection
- Confirm tenant has remote domains configured
- Check if "Default" remote domain exists: `Get-RemoteDomain`

## Best Practices

### 1. Baseline Management
- **Version Control**: Store baseline JSON files in source control
- **Environment Separation**: Maintain separate baselines for dev/test/prod
- **Documentation**: Comment complex requirements in accompanying docs
- **Regular Updates**: Review baselines when ASD Blueprint updates

### 2. Execution Scheduling
- **Regular Audits**: Schedule monthly compliance checks
- **Change Monitoring**: Run after configuration changes
- **Pre-Production**: Test in dev environment first
- **Automation**: Consider Task Scheduler or Azure Automation

### 3. Report Management
- **Archive Reports**: Keep historical reports for audit trails
- **Naming Conventions**: Use consistent timestamp formats
- **Secure Storage**: Protect reports containing configuration details
- **Review Process**: Establish formal review and remediation workflow

### 4. Remediation Workflow
1. **Review Failures**: Analyze all non-compliant settings
2. **Risk Assessment**: Evaluate impact of changes
3. **Change Approval**: Follow change management process
4. **Implement Changes**: Update Exchange Online configuration
5. **Re-test**: Run script again to verify compliance
6. **Document**: Record changes and baseline updates

### 5. Security Considerations
- **Least Privilege**: Use view-only roles when possible
- **Credential Management**: Avoid storing credentials in scripts
- **Report Access**: Restrict access to compliance reports
- **Audit Logging**: Enable audit logging for script execution

## Troubleshooting

### Issue: Script Hangs During Connection
**Symptoms:** Script stops at "Connecting to Exchange Online..."
**Causes:**
- MFA prompt not visible
- Network timeout
- Proxy issues

**Solutions:**
- Check for hidden authentication windows
- Verify network connectivity
- Configure proxy settings if needed
- Use `-Verbose` parameter for detailed output

### Issue: HTML Report Shows Incorrect Status
**Symptoms:** Report displays "FAIL" for compliant settings
**Causes:**
- Type mismatch (string vs boolean)
- Null value handling
- Baseline incorrect

**Solutions:**
- Verify baseline JSON data types match Exchange Online
- Check for string "False" vs boolean `false`
- Review Get-BaselineValue function logic

### Issue: CSV Export Fails
**Symptoms:** Error message when generating CSV
**Causes:**
- File already open
- Permission denied
- Invalid path

**Solutions:**
- Close CSV if open in Excel
- Run PowerShell as administrator
- Verify write permissions on output directory
- Check path exists (create if needed)

## Security Implications

### Why These Settings Matter

#### Auto-Forward Prevention
- **Risk**: Automatic forwarding can leak sensitive data to external parties
- **ASD Requirement**: Disabled to prevent unauthorized data exfiltration
- **Impact**: Users must manually forward if needed (creates audit trail)

#### Auto-Reply Restrictions
- **Risk**: Automatic replies can confirm email addresses and presence
- **ASD Requirement**: Limited to prevent information disclosure
- **Impact**: Reduces attack surface for reconnaissance

#### Message Reporting Controls
- **Risk**: Delivery/NDR reports may leak internal infrastructure details
- **ASD Requirement**: Disabled for external recipients
- **Impact**: Reduces information available to potential attackers

## Compliance and Auditing

### ASD Blueprint Alignment
This script implements checks from:
- **Document**: ASD's Blueprint for Secure Cloud
- **Section**: Exchange Online → Mail Flow → Remote Domains
- **URL**: https://blueprint.asd.gov.au/configuration/exchange-online/mail-flow/remote-domains/

### Audit Trail
The script creates an audit trail through:
1. **Timestamped Reports**: Each execution generates dated files
2. **Detailed Results**: Complete configuration snapshot
3. **Baseline Tracking**: Documents which baseline was used
4. **CSV Exports**: Machine-readable format for analysis

### Integration Points
- **SIEM Integration**: Parse CSV exports into security tools
- **Ticketing Systems**: Auto-create tickets for non-compliant items
- **Dashboards**: Visualize compliance trends over time
- **Change Management**: Attach reports to change requests

## Advanced Scenarios

### Scheduled Execution
Create scheduled task to run monthly:
```powershell
$action = New-ScheduledTaskAction -Execute 'PowerShell.exe' `
    -Argument '-ExecutionPolicy Bypass -File "C:\Scripts\asd-remotedomain-get.ps1" -ExportToCSV'

$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 9am

Register-ScheduledTask -Action $action -Trigger $trigger `
    -TaskName "ASD Remote Domain Compliance Check" `
    -Description "Monthly Exchange Online remote domain compliance audit"
```

### Multi-Tenant Management
Run checks across multiple tenants:
```powershell
$tenants = @(
    @{Name="Contoso"; BaselinePath=".\baselines\contoso.json"},
    @{Name="Fabrikam"; BaselinePath=".\baselines\fabrikam.json"}
)

foreach ($tenant in $tenants) {
    Write-Host "Checking $($tenant.Name)..."
    
    # Disconnect previous session
    Disconnect-ExchangeOnline -Confirm:$false -ErrorAction SilentlyContinue
    
    # Run check with tenant-specific baseline
    .\asd-remotedomain-get.ps1 -BaselinePath $tenant.BaselinePath -ExportToCSV
}
```

### Automated Remediation
Extend script to fix non-compliant settings:
```powershell
# After running compliance check
$results = Invoke-RemoteDomainCheck -Requirements $asdRequirements

$nonCompliant = $results | Where-Object { -not $_.Compliant }

if ($nonCompliant) {
    Write-Host "Found $($nonCompliant.Count) non-compliant settings"
    
    # Example: Fix auto-forward if non-compliant
    if ($nonCompliant.Setting -contains "AutoForwardEnabled") {
        Set-RemoteDomain -Identity "Default" -AutoForwardEnabled $false
        Write-Host "Fixed: AutoForwardEnabled set to False"
    }
}
```

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-04 | Initial release with full ASD Blueprint compliance checking |

## References

- [ASD's Blueprint for Secure Cloud](https://blueprint.asd.gov.au/)
- [Exchange Online Remote Domains](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/remote-domains/remote-domains)
- [ExchangeOnlineManagement Module](https://learn.microsoft.com/en-us/powershell/exchange/exchange-online-powershell-v2)
- [CIAOPS GitHub Repository](https://github.com/directorcia/office365)

## Support and Contributions

- **Issues**: Report bugs or request features on GitHub
- **Author**: CIAOPS
- **Repository**: https://github.com/directorcia/office365
- **License**: Check repository for licensing information

---

**Document Version:** 1.0  
**Last Updated:** November 4, 2025  
**Maintained By:** CIAOPS
