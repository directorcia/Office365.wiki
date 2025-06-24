# Microsoft Cloud PowerShell Module Updater (o365-update.ps1)

## Overview

The Microsoft Cloud PowerShell Module Updater is a comprehensive PowerShell script designed to automatically update and manage Microsoft Cloud PowerShell modules. This script implements Azure best practices for module management and provides intelligent conflict resolution for seamless automation.

## Features

### 🚀 Core Capabilities

- **Automated Module Updates**: Updates all Microsoft Cloud PowerShell modules to their latest versions
- **Deprecated Module Cleanup**: Automatically removes deprecated modules (AzureAD, MSOnline, etc.) and replaces them with modern alternatives
- **Session Conflict Resolution**: Detects and resolves PowerShell session conflicts that can block module operations
- **Progress Tracking**: Real-time progress indicators with time estimates for large module installations
- **Azure Best Practices**: Implements Microsoft's recommended approaches for module management

### 🔧 Advanced Features

- **Core Module Handling**: Special handling for PowerShellGet and PackageManagement modules
- **Side-by-Side Installation**: Prevents "module in use" conflicts through intelligent installation strategies
- **Background Job Processing**: Optimized installation for large modules with progress tracking
- **Compatibility Checking**: PowerShell version and language mode compatibility validation
- **Comprehensive Logging**: Optional transcript logging for audit trails

## System Requirements

- **PowerShell Version**: 5.1 or higher (PowerShell 7+ recommended)
- **Execution Policy**: RemoteSigned or Unrestricted
- **Administrator Privileges**: Required for system-wide module installation
- **Network Access**: Internet connectivity to PowerShell Gallery
- **Disk Space**: Minimum 2GB free space for large module installations

## Supported Modules

### Active Modules (Automatically Updated)

| Module | Description | Estimated Size |
|--------|-------------|----------------|
| Microsoft.Graph | Microsoft Graph PowerShell SDK | ~280MB |
| Microsoft.Graph.Authentication | Graph Authentication | ~15MB |
| MicrosoftTeams | Teams Management | ~35MB |
| ExchangeOnlineManagement | Exchange Online Management | ~40MB |
| Az | Azure PowerShell Module | ~450MB |
| PnP.PowerShell | SharePoint PnP Module | ~120MB |
| Microsoft.PowerApps.PowerShell | Power Apps Management | ~25MB |
| Microsoft.PowerApps.Administration.PowerShell | Power Apps Administration | ~25MB |
| PowerShellGet | PowerShell Gallery Module | ~10MB |
| PackageManagement | Package Management Module | ~10MB |
| Microsoft.Online.SharePoint.PowerShell | SharePoint Online Management | ~30MB |
| Microsoft.WinGet.Client | Windows Package Manager Client | ~20MB |

### Deprecated Modules (Automatically Removed)

| Deprecated Module | Replacement | Reason |
|-------------------|-------------|---------|
| AzureAD | Microsoft.Graph | Deprecated by Microsoft |
| AzureADPreview | Microsoft.Graph | Deprecated by Microsoft |
| MSOnline | Microsoft.Graph | Deprecated by Microsoft |
| AIPService | Microsoft.Graph | Replaced by Graph Information Protection APIs |
| SharePointPnPPowerShellOnline | PnP.PowerShell | Replaced by new PnP PowerShell |
| WindowsAutoPilotIntune | Microsoft.Graph | Functionality moved to Graph SDK |

## Usage

### Basic Usage

```powershell
.\o365-update.ps1
```

### Advanced Usage

```powershell
# Update with logging
.\o365-update.ps1 -CreateLog

# Check versions only (no updates)
.\o365-update.ps1 -CheckOnly

# Auto-terminate conflicting sessions
.\o365-update.ps1 -TerminateConflicts

# Prompt before installing missing modules
.\o365-update.ps1 -Prompt
```

### Combined Parameters

```powershell
.\o365-update.ps1 -CreateLog -TerminateConflicts -LogPath "C:\Logs\PowerShell\"
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| -Prompt | Switch | Prompts before installing missing modules |
| -CreateLog | Switch | Creates a transcript log of all operations |
| -LogPath | String | Path for log file (default: current directory) |
| -SkipDeprecatedCleanup | Switch | Skips cleanup of deprecated modules |
| -CheckOnly | Switch | Only checks versions without updating |
| -CheckSessions | Switch | Checks for PowerShell session conflicts and exits |
| -TerminateConflicts | Switch | Automatically terminates conflicting PowerShell sessions |

## Execution Workflow

### 1. Initialization Phase

- Validates administrator privileges
- Checks PowerShell version compatibility
- Initializes logging (if requested)
- Displays script version and configuration

### 2. Session Conflict Detection

- Scans for running PowerShell processes
- Identifies potential module conflicts
- Offers resolution options:
  - Manual termination
  - Automatic termination (-TerminateConflicts)
  - Continue with warnings

### 3. Deprecated Module Cleanup

- Identifies deprecated modules
- Estimates removal time
- Removes old modules with progress tracking
- Handles both PowerShellGet and MSI-installed modules

### 4. Core Module Updates

- Special handling for PowerShellGet and PackageManagement
- Implements side-by-side installation to prevent conflicts
- Suppresses "module in use" warnings
- Provides clear user guidance

### 5. Standard Module Processing

- Updates existing modules to latest versions
- Installs missing modules
- Uses optimized installation for large modules
- Displays progress with time estimates

### 6. Completion and Verification

- Summarizes operations performed
- Provides guidance for core module activation
- Offers troubleshooting information
- Stops transcript logging

## Azure Best Practices Implementation

The script implements several Azure best practices for PowerShell module management:

### Network Optimization

- Uses PowerShell Gallery's CDN for faster downloads
- Implements parallel downloads where possible
- Optimizes package source configuration

### Side-by-Side Installation

- Prevents "module in use" conflicts
- Allows updates without closing PowerShell sessions
- Maintains system stability during updates

### Comprehensive Error Handling

- Specific handling for common module conflicts
- Retry logic for transient failures
- Graceful degradation for compatibility issues
- User-friendly error messages

## Session Conflict Resolution

### Detection Process

The script identifies conflicting PowerShell sessions:

- Windows PowerShell (powershell.exe)
- PowerShell Core (pwsh.exe)
- PowerShell ISE (powershell_ise.exe)
- VS Code with PowerShell extensions
- Windows Terminal sessions

### Resolution Options

- **Manual Resolution**: User closes applications manually
- **Interactive Termination**: Script prompts for permission to close
- **Automatic Termination**: -TerminateConflicts parameter handles automatically

### Safety Features

- Never terminates the current PowerShell session
- Uses graceful termination for GUI applications
- Provides clear warnings about data loss risks
- Verifies successful termination

## Progress Tracking

### Time Estimation

The script provides accurate time estimates based on:

- Module size and complexity
- Historical performance data
- Network conditions
- System specifications

### Real-time Updates

- Progress bars for individual modules
- Overall completion percentage
- Estimated time remaining
- Current operation status

### Performance Metrics

- Actual vs. estimated time comparison
- Installation speed analysis
- Variance reporting for future improvements

## Error Handling

### Common Issues and Solutions

| Error Type | Cause | Solution |
|------------|-------|----------|
| Access Denied | Not running as Administrator | Run PowerShell as Administrator |
| Module In Use | PowerShell sessions have modules loaded | Use -TerminateConflicts or close sessions |
| Network Timeout | Slow/unreliable connection | Script automatically retries |
| Disk Space | Insufficient storage | Free up disk space (minimum 2GB) |
| Execution Policy | Restricted PowerShell execution | Set execution policy to RemoteSigned |

### Retry Logic

- Automatic retries for transient network issues
- Configurable retry delays
- Smart backoff strategies
- Maximum retry limits to prevent infinite loops

## Logging and Auditing

### Transcript Logging

Enable with `-CreateLog` parameter to capture:

- All script output and errors
- Module installation/update details
- Session conflict resolution actions
- Performance metrics and timing
- User interactions and responses

### Log Contents

- Timestamp for all operations
- Success/failure status for each module
- Error details and resolution attempts
- Performance benchmarks
- System configuration information

### Log File Format

```
PowerShell transcript start
Start time: 20240624092345
Username: DOMAIN\username
RunAs User: DOMAIN\username
Configuration Name: 
Machine: COMPUTER-NAME (Microsoft Windows NT 10.0.19045.0)
Host Application: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
Process ID: 12345
PSVersion: 5.1.19041.4648
...
```

## Troubleshooting

### Module Installation Issues

**Problem**: Modules fail to install or update

**Solutions**:
- Verify internet connectivity
- Check PowerShell Gallery accessibility
- Run as Administrator
- Clear PowerShell Gallery cache
- Temporarily disable antivirus real-time protection

### Session Conflict Issues

**Problem**: "Module in use" errors persist

**Solutions**:
- Use `-TerminateConflicts` parameter
- Manually close all PowerShell windows
- Restart computer if conflicts persist
- Check for background PowerShell processes

### Permission Issues

**Problem**: Access denied errors

**Solutions**:
- Run PowerShell as Administrator
- Check user account permissions
- Verify execution policy settings
- Review Windows User Account Control settings

## Security Considerations

### Digital Signatures

- All modules are downloaded from the official PowerShell Gallery
- Publisher verification is performed where supported
- TLS 1.2 encryption for all communications

### Execution Safety

- Requires administrator privileges for system-wide installations
- Validates module sources before installation
- Provides clear warnings before terminating processes

### Data Protection

- No sensitive data is logged or transmitted
- User credentials are never requested or stored
- All operations are performed locally

## Version History

### Version 2.8 (Current)

- Eliminated duplicate session conflict prompts
- Enhanced silent mode functionality
- Fixed PowerShell 5.x compatibility issues
- Streamlined user experience

### Version 2.7

- Eliminated "PackageManagement is currently in use" warnings
- Enhanced comprehensive output stream suppression
- Improved Azure best practice implementation
- Added comprehensive preference restoration

### Version 2.6

- Enhanced core module conflict resolution
- Added intelligent conflict resolution function
- Improved side-by-side installation with warning suppression
- Enhanced completion messages

## Contributing

To contribute to this script:

1. Follow Azure PowerShell best practices
2. Test with multiple PowerShell versions
3. Ensure backward compatibility
4. Document new features thoroughly
5. Include appropriate error handling

## Support

For issues and support:

- **GitHub Issues**: [Repository Issues Page]
- **Documentation**: Microsoft PowerShell Documentation
- **PowerShell Gallery**: Official PowerShell Gallery

## License

This script is provided under the MIT License. See the repository for full license terms.

---

**Last Updated**: June 2025  
**Script Version**: 2.8  
**Documentation Version**: 1.0