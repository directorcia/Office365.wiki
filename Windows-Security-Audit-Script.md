## Overview

The `win10-def-get.ps1` script is a comprehensive Windows Defender and security configuration audit tool that collects, analyzes, and reports on various security settings, protection features, and system configurations on Windows 10/11 systems.

**Script Version:** 2.0  
**PowerShell Requirements:** 5.1+ or PowerShell 7+  
**Elevation:** Recommended (some features require administrator privileges)

## Features

### Core Security Assessment
- **Attack Surface Reduction (ASR) Rules** - Complete analysis of all 18 ASR rules
- **Microsoft Defender Settings** - Real-time protection, behavior monitoring, scanning preferences
- **Signature and Engine Versions** - Local vs latest available versions from Microsoft
- **Exploit Protection** - DEP, ASLR, CFG, SEHOP, and other mitigations
- **Platform Security** - Device Guard, Credential Guard, Secure Boot, TPM, BitLocker

### Advanced Enterprise Features
- **Microsoft Defender for Endpoint (MDE)** - Onboarding status, service health, connectivity
- **EDR in Block Mode** - Enhanced detection with multiple fallback methods
- **Tamper Protection** - Cloud-managed and local configuration detection
- **Device Health Attestation** - Service status and policy configuration
- **Controlled Folder Access** - Ransomware protection settings
- **Cloud-delivered Protection** - MAPS reporting and cloud block levels

## Command Line Parameters

### Basic Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-Quiet` | Switch | False | Suppress informational output (warnings/errors only) |
| `-OutputMode` | String | 'Console' | Output format: Console, Plain, Object, Json, Csv, Html, Xml |
| `-OutputPath` | String | Auto-generated | File path for Json, Csv, Html and Xml output. A directory is accepted (a timestamped file is created inside it); missing parent folders are created |
| `-SkipOnlineCheck` | Switch | False | Skip web lookup of latest Defender versions |
| `-IncludeRaw` | Switch | False | Include raw Get-MpPreference/Get-MpComputerStatus in output |
| `-SkipSlowChecks` | Switch | False | Skip time-consuming checks (Hyper-V, Windows Update, SMB shares). Alias: `-Fast` |
| `-TimeoutSeconds` | Int | 15 | Timeout (1-300 seconds) for the online lookup of the latest Defender versions |
| `-PassThru` | Switch | False | Also emit the result object to the pipeline when a console or file output mode is used |

### Output Mode Details

- **Console** (default) - Colored console output with status indicators
- **Plain** - Text output without colors (suitable for logging)
- **Object** - Returns PowerShell object for further processing
- **Json** - Exports to JSON file with structured data (also returns the object)
- **Csv** - Flat CSV export with one row per finding (`Section`, `Setting`, `Value`, `State`), including diagnostics
- **Html** - Styled HTML report for documentation, grouped by section, with every dynamic value HTML-encoded
- **Xml** - PowerShell XML export using Export-Clixml

All output modes are built from the same list of findings, so Json, Csv, Html and Xml contain the complete audit rather than only the ASR and version summary. The result object includes `Findings`, `Compliance`, `Diagnostics`, `ComputerName`, `IsAdministrator` and a populated `CredentialGuard` section, in addition to the fields returned by version 1.20. Unavailable optional checks are recorded in `Diagnostics` (shown with `-Verbose`) instead of being silently ignored.

The script only runs on Windows. On macOS or Linux it stops with an error.

## Execution Examples

### Basic Usage
```powershell
# Standard execution with colored console output
.\win10-def-get.ps1

# Quiet mode (only warnings/errors)
.\win10-def-get.ps1 -Quiet

# Fast mode (skip slow checks)
.\win10-def-get.ps1 -SkipSlowChecks
```

### Output Formats
```powershell
# Generate JSON report
.\win10-def-get.ps1 -OutputMode Json -OutputPath "C:\Reports\defender-audit.json"

# Create HTML report
.\win10-def-get.ps1 -OutputMode Html -OutputPath "C:\Reports\security-report.html"

# Export to CSV for analysis
.\win10-def-get.ps1 -OutputMode Csv -OutputPath "C:\Reports\security-data.csv"

# Return object for pipeline processing
$result = .\win10-def-get.ps1 -OutputMode Object
$result.ASR | Where-Object { $_.State -eq 'Enabled' }
```

### Advanced Usage
```powershell
# Complete audit with raw data included
.\win10-def-get.ps1 -OutputMode Json -IncludeRaw -OutputPath "C:\Audit\complete-audit.json"

# Offline execution (no internet connectivity)
.\win10-def-get.ps1 -SkipOnlineCheck

# Save an HTML report into a folder and keep the result object
$result = .\win10-def-get.ps1 -OutputMode Html -OutputPath "C:\Reports" -PassThru

# Allow up to 30 seconds for the online version lookup
.\win10-def-get.ps1 -TimeoutSeconds 30

# Pipeline processing example
.\win10-def-get.ps1 -OutputMode Object -Quiet | 
    ConvertTo-Json -Depth 6 | 
    Out-File "audit-$(Get-Date -Format 'yyyyMMdd').json"
```

## Script Sections and Operations

### 1. Attack Surface Reduction (ASR) Rules Analysis

**18 ASR Rules Evaluated:**
- Block executable content from email client and webmail
- Block Office applications from creating child processes
- Block Office applications from creating executable content
- Block Office applications from injecting code into other processes
- Block JavaScript/VBScript from launching downloaded executable content
- Block execution of potentially obfuscated scripts
- Block Win32 API calls from Office macros
- Block executable files unless they meet criteria
- Use advanced protection against ransomware
- Block credential stealing from LSASS
- Block process creations from PSExec and WMI
- Block untrusted/unsigned processes from USB
- Block Office communication apps from creating child processes
- Block Adobe Reader from creating child processes
- Block persistence through WMI event subscription
- Block Webshell creation for Servers
- Block abuse of exploited vulnerable signed drivers
- Block rebooting machine in Safe Mode
- Block use of copied or impersonated system tools

**Status Classifications:**
- **Enabled** (Block mode) - ✅ Good
- **Audit** (Audit mode) - ⚠️ Warning
- **Warn** (User prompt) - ⚠️ Warning  
- **Not Enabled** - ❌ Bad

### 2. Defender Settings Analysis

**Core Protection Features:**
- Real-time protection status
- Behavior monitoring
- Cloud-delivered protection levels
- Network protection
- Potentially Unwanted Application (PUA) protection
- Sample submission settings
- Scanning configurations

**Scanning Settings:**
- Archive file scanning
- Email scanning
- Removable drive scanning
- Network file scanning
- Script scanning
- Exclusions (paths, extensions, processes)

### 3. Enterprise Security Features

#### Microsoft Defender for Endpoint (MDE)
**Detection Methods:**
1. Registry onboarding state check
2. Sense service status verification  
3. WdFilter driver status
4. Cloud connectivity validation
5. Organization ID and version reporting

**Enhanced Display Format:**
```
Defender for Endpoint: Onboarded
  └─ OnboardingState: 1
  └─ Last Connected: 2025-09-15 07:57
  └─ OrgId: ef5c5795...
  └─ Sense Service: Running
  └─ WdFilter: Running
  └─ Version: 10.8850.19041.1000
```

#### EDR in Block Mode
**Multi-Method Detection:**
1. Get-MpComputerStatus property check
2. Registry key analysis
3. MDE service validation
4. Cloud block level assessment

#### Tamper Protection
**Comprehensive Detection:**
1. Primary Get-MpComputerStatus check
2. Registry fallback locations
3. Cloud-managed configuration detection
4. Alternative registry paths

#### Credential Guard
**Enhanced Analysis:**
1. VBS (Virtualization-Based Security) enablement
2. LSA configuration validation
3. Runtime status verification via Win32_DeviceGuard
4. Hardware requirements assessment

### 4. Platform Security Assessment

**Security Features Evaluated:**
- **Secure Boot** - UEFI Secure Boot status
- **TPM** - Presence, version, and configuration
- **BitLocker** - Protection status and encryption method
- **Device Guard** - VBS configuration
- **Hyper-V** - Virtualization feature status
- **Windows Hello** - Biometric authentication availability
- **UAC** - User Account Control level
- **Firewall** - Status across all profiles

### 5. System Information

**Platform Details:**
- BIOS mode (UEFI/Legacy)
- PCR7 configuration for measured boot
- TCG event log availability
- Hypervisor presence
- Windows Update status
- Network shares enumeration

## Output Interpretation

### Status Color Coding (Console Mode)

- **🟢 Green (Good)** - Optimal security configuration
- **🟡 Yellow (Warn)** - Needs attention or suboptimal setting
- **🔴 Red (Bad)** - Security risk or disabled protection
- **⚪ White (Neutral)** - Informational or not applicable

### Compliance Scoring

The script calculates an overall security compliance percentage based on:
- Core Defender protection features
- ASR rule enablement
- Real-time protection status
- Network protection configuration

**Scoring Thresholds:**
- **≥80%** - Good (Green)
- **60-79%** - Warning (Yellow)  
- **<60%** - Bad (Red)

## Manual Verification Commands

For troubleshooting "Unknown" statuses, run these elevated PowerShell commands:

```powershell
# MDE Verification
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows Advanced Threat Protection\Status' | 
    Select-Object OnboardingState, LastConnected, OrgId, SenseVersion
Get-Service -Name 'Sense', 'WdFilter' | Select-Object Name, Status, StartType

# Tamper Protection
Get-MpComputerStatus | Select-Object IsTamperProtected, TamperProtectionSource

# Credential Guard
Get-CimInstance -ClassName Win32_DeviceGuard | 
    Select-Object SecurityServicesConfigured, SecurityServicesRunning

# VBS Status
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\DeviceGuard' | 
    Select-Object EnableVirtualizationBasedSecurity, RequirePlatformSecurityFeatures

# Device Health Attestation
Get-Service -Name 'DeviceHealthAttestationService' -ErrorAction SilentlyContinue | 
    Select-Object Status, StartType
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\DeviceHealthAttestation' -ErrorAction SilentlyContinue
```

## Performance Considerations

### Fast Mode (`-SkipSlowChecks`)
Skips these time-consuming operations:
- Hyper-V feature detection (10-60 seconds)
- Windows Update history query (10-30 seconds)
- SMB share enumeration (variable)

**Estimated Execution Times:**
- **Normal Mode:** 30-90 seconds
- **Fast Mode:** 5-15 seconds
- **Offline Mode:** 10-30 seconds

## Common Issues and Solutions

### "Unknown" Status Troubleshooting

#### EDR in Block Mode: Unknown
**Causes:**
- Machine not onboarded to MDE
- Running on Windows Home edition
- Insufficient registry permissions

**Solution:**
```powershell
# Check MDE onboarding
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows Advanced Threat Protection\Status'
```

#### Tamper Protection: Unknown
**Causes:**
- Not running as administrator
- Cloud-managed configuration
- Older Windows version

**Solution:**
```powershell
# Run as administrator
Get-MpComputerStatus | Select-Object IsTamperProtected
```

#### Credential Guard: Unknown
**Causes:**
- Hardware doesn't support VBS
- Not Windows Pro/Enterprise
- UEFI/Secure Boot not configured

**Solution:**
```powershell
# Check hardware requirements
Get-CimInstance -ClassName Win32_DeviceGuard
```

### Permission Requirements

**Elevated Privileges Needed For:**
- Registry security keys
- Service status queries
- Device Guard information
- TPM details
- BitLocker status

**Network Connectivity Required For:**
- Latest signature version lookup
- Microsoft security intelligence updates
- Cloud protection verification

## Integration and Automation

### Scheduled Execution
```powershell
# Create scheduled task for weekly security audit
$Action = New-ScheduledTaskAction -Execute 'PowerShell.exe' -Argument '-File "C:\Scripts\win10-def-get.ps1" -OutputMode Json -OutputPath "C:\Reports\weekly-audit.json" -Quiet'
$Trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 6AM
Register-ScheduledTask -TaskName "WeeklySecurityAudit" -Action $Action -Trigger $Trigger
```

### Group Policy Deployment
1. Copy script to network share
2. Create GPO with scheduled task
3. Configure output to central reporting location
4. Set appropriate execution permissions

### SIEM Integration
```powershell
# Example: Convert to Splunk-friendly format
.\win10-def-get.ps1 -OutputMode Object -Quiet | 
    ConvertTo-Json -Compress | 
    Add-Content "C:\Logs\defender-audit.json"
```

### PowerBI Reporting
```powershell
# Generate CSV for PowerBI consumption
.\win10-def-get.ps1 -OutputMode Csv -OutputPath "\\reports\defender-$(Get-Date -Format 'yyyyMMdd').csv"
```

## Best Practices

### Regular Execution
- **Daily:** In high-security environments
- **Weekly:** Standard enterprise deployment
- **Monthly:** Home/SOHO environments
- **After Changes:** Security policy modifications

### Report Retention
- Keep historical reports for trend analysis
- Archive reports older than 90 days
- Maintain baseline configurations for comparison

### Security Considerations
- Store reports in secure locations
- Limit access to security audit data
- Review for sensitive information before sharing
- Use encryption for report storage/transmission

## Troubleshooting Guide

### Script Won't Execute
```powershell
# Check execution policy
Get-ExecutionPolicy
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Verify PowerShell version
$PSVersionTable.PSVersion
```

### Performance Issues
```powershell
# Use fast mode
.\win10-def-get.ps1 -SkipSlowChecks

# Run offline
.\win10-def-get.ps1 -SkipOnlineCheck
```

### Access Denied Errors
```powershell
# Run as administrator
Start-Process PowerShell -Verb RunAs
```

## Version History and Updates

**Version 2.0 Changes:**
- HTML report encodes all dynamic values (computer name, exclusions, share names, findings, diagnostics)
- Json, Csv, Html and Xml output now include every audit finding; CSV has one row per finding
- Fixed `-SkipSlowChecks` failing when reporting skipped SMB share enumeration
- Fixed the compliance score, which never counted enabled boolean Defender protections as good
- Fixed "Remediation scheduled full scan day" showing the real-time scan direction
- Fixed the `UI Lockdown Mode` value being inverted
- Fixed `CredentialGuard` in the result object always being empty
- Replaced silent empty catch blocks with recorded diagnostics
- Replaced `Get-WmiObject` with CIM and removed `Invoke-Expression`
- Added a Windows-only platform check, a timeout for the online version lookup, `-TimeoutSeconds` and `-PassThru`
- `-OutputPath` accepts a directory and creates missing folders
- Reports `Unknown` instead of `Enabled` when Defender preferences cannot be read
- Enabled StrictMode 3.0, comment-based help renders correctly, PSScriptAnalyzer clean, UTF-8 with BOM and LF line endings

**Version 1.20 Enhancements:**
- Enhanced EDR in Block Mode detection
- Improved Tamper Protection analysis
- Advanced Credential Guard detection
- Better MDE onboarding status reporting
- Comprehensive Exploit Protection assessment
- Detailed Ransomware Protection evaluation
- Enhanced Cloud-delivered Protection analysis
- Hierarchical detail display format

**Future Considerations:**
- Microsoft Defender for Business integration
- Azure AD security policy reporting
- Intune configuration compliance
- Zero Trust architecture assessment

## Support and Maintenance

### Regular Updates Needed For:
- New ASR rule additions
- Windows feature updates
- Registry key changes
- API modifications
- New security features

### Monitoring Microsoft Resources:
- [Microsoft Security Intelligence](https://www.microsoft.com/en-us/wdsi/defenderupdates)
- [Attack Surface Reduction Rules Reference](https://learn.microsoft.com/microsoft-365/security/defender-endpoint/attack-surface-reduction-rules-reference)
- [Windows Security Documentation](https://learn.microsoft.com/en-us/windows/security/)

## Contributing

To contribute improvements or report issues:
1. Test changes in isolated environment
2. Validate against multiple Windows versions
3. Ensure backward compatibility
4. Document new features thoroughly
5. Submit pull requests with detailed descriptions

---

*This documentation corresponds to script version 2.0. Always refer to the script header comments for the most current information.*