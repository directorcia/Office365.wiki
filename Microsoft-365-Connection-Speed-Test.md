## Overview

The `test-m365-connection-speed.ps1` script is a comprehensive PowerShell tool designed to test network connectivity, DNS resolution times, and HTTP response times to various Microsoft 365 service endpoints. It provides detailed network performance metrics and diagnostics for M365 services including Exchange Online, SharePoint Online, Teams, OneDrive, and other core services.

## Features

### Core Functionality
- **Network Connectivity Testing**: Tests DNS resolution, port connectivity, and HTTPS response times
- **Multiple M365 Services**: Covers all major Microsoft 365 endpoints
- **Bandwidth Testing**: Optional download speed testing using Microsoft endpoints
- **Authentication Testing**: Optional authenticated API call testing
- **Multiple Output Formats**: Console, CSV, JSON, and HTML reports
- **Public IP Detection**: Automatically detects and displays workstation's public IP address
- **Connection Quality Assessment**: Categorizes performance with color-coded quality bands

### Quality Bands
The script uses the following latency thresholds to assess connection quality:

| Quality | Latency Range | Description |
|---------|---------------|-------------|
| **Excellent** | < 100ms | Outstanding performance - ideal for real-time collaboration |
| **Good** | 100-200ms | Very responsive - suitable for most M365 activities |
| **Fair** | 200-300ms | Noticeable delays - minor delays in real-time applications |
| **Poor** | 300-500ms | Significant delays - may affect user experience |
| **Very Poor** | > 500ms | Severe delays - consider network optimization |

## Prerequisites

### PowerShell Requirements
- **PowerShell Version**: 5.1 or higher
- **Execution Policy**: Must allow script execution
- **Administrator Rights**: Not required for basic testing

### Optional Modules (for Authentication Testing)
- `Microsoft.Graph.Authentication` - For Microsoft Graph testing
- `ExchangeOnlineManagement` - For Exchange Online testing
- `Microsoft.Online.SharePoint.PowerShell` - For SharePoint testing
- `MicrosoftTeams` - For Teams testing

### Network Requirements
- **Internet Connectivity**: Required for all tests
- **DNS Resolution**: Must be able to resolve Microsoft 365 domains
- **HTTPS Access**: Port 443 must be accessible
- **Firewall Configuration**: M365 endpoints must not be blocked

## Script Parameters

### Basic Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `TestDuration` | Int | 10 | Duration in seconds for bandwidth testing (5-300) |
| `IncludeBandwidthTest` | Switch | False | Include bandwidth testing using Microsoft endpoints |
| `OutputFormat` | String | "HTML" | Output format: Console, CSV, JSON, or HTML |
| `OutputPath` | String | (none) | Path to save results when using CSV, JSON, or HTML output |
| `DetailedLogging` | Switch | False | Enable detailed logging to temp file |
| `IncludeAuthentication` | Switch | False | Include authentication tests (requires interactive login) |
| `SkipAuthenticationCheck` | Switch | False | Skip checking for existing authentication tokens |

### Parameter Examples
```powershell
# Basic usage with default HTML output
.\test-m365-connection-speed.ps1

# Include bandwidth testing with detailed logging
.\test-m365-connection-speed.ps1 -IncludeBandwidthTest -DetailedLogging

# Generate CSV report with custom output path
.\test-m365-connection-speed.ps1 -OutputFormat CSV -OutputPath "C:\Reports\m365-test.csv"

# Full testing with authentication and 30-second bandwidth test
.\test-m365-connection-speed.ps1 -IncludeAuthentication -IncludeBandwidthTest -TestDuration 30
```

## Tested M365 Services

The script tests the following Microsoft 365 services:

| Service | Primary Endpoint | Secondary Endpoint | Description |
|---------|------------------|-------------------|-------------|
| **Exchange Online** | outlook.office365.com | outlook.office.com | Email and calendar services |
| **SharePoint Online** | sharepoint.com | *.sharepoint.com | Document collaboration |
| **Microsoft Teams** | teams.microsoft.com | teams.live.com | Communication and collaboration |
| **OneDrive for Business** | onedrive.live.com | *.files.1drv.com | File storage and sync |
| **Azure Active Directory** | login.microsoftonline.com | login.windows.net | Authentication services |
| **Office Online** | office.com | www.office.com | Web-based Office applications |
| **Microsoft Graph** | graph.microsoft.com | graph.windows.net | Unified API endpoint |
| **Power Platform** | make.powerapps.com | powerapps.microsoft.com | Low-code development |
| **Microsoft Viva** | myanalytics.microsoft.com | insights.viva.office.com | Employee experience |
| **Microsoft Purview** | compliance.microsoft.com | purview.microsoft.com | Compliance and governance |

## Test Components

### 1. DNS Resolution Testing
- **Purpose**: Measures how quickly domain names resolve to IP addresses
- **Target**: < 20ms for optimal performance
- **Common Issues**: Slow DNS servers, DNS filtering, network configuration

### 2. Port Connectivity Testing
- **Purpose**: Verifies TCP connection to port 443 (HTTPS)
- **Target**: < 100ms for local networks, < 300ms for remote
- **Common Issues**: Firewall blocking, proxy configuration, network routing

### 3. HTTPS Response Testing
- **Purpose**: Measures SSL/TLS handshake and HTTP response time
- **Method**: HEAD request (fallback to GET if needed)
- **Target**: < 200ms for good performance
- **Common Issues**: SSL certificate issues, server load, network latency

### 4. Bandwidth Testing (Optional)
- **Purpose**: Measures download speed using Microsoft endpoints
- **Method**: Multiple requests over specified duration
- **Endpoints**: microsoft.com, office.com, portal.azure.com
- **Metrics**: Download speed in Mbps, total data transferred

### 5. Authentication Testing (Optional)
- **Purpose**: Tests authenticated API calls to M365 services
- **Requirements**: Interactive login, appropriate PowerShell modules
- **Services**: Microsoft Graph, Exchange Online, SharePoint, Teams

## Execution Process

### Phase 1: Initialization
1. **Parameter Validation**: Validates input parameters and ranges
2. **Logging Setup**: Configures detailed logging if requested
3. **Module Checking**: Verifies optional modules for authentication testing
4. **Public IP Detection**: Determines workstation's public IP address

### Phase 2: Network Testing
1. **Service Iteration**: Tests each M365 service endpoint sequentially
2. **DNS Resolution**: Resolves each endpoint's domain name
3. **Port Testing**: Establishes TCP connection on port 443
4. **HTTPS Testing**: Performs HTTP request and measures response time
5. **Progress Reporting**: Updates progress bar and displays real-time results

### Phase 3: Bandwidth Testing (Optional)
1. **Endpoint Selection**: Uses predefined Microsoft endpoints
2. **Download Testing**: Performs multiple requests over specified duration
3. **Speed Calculation**: Calculates average download speed in Mbps
4. **Results Collection**: Stores bandwidth metrics for reporting

### Phase 4: Authentication Testing (Optional)
1. **Module Verification**: Checks for required PowerShell modules
2. **Interactive Login**: Prompts for user credentials if needed
3. **API Testing**: Tests authenticated calls to each service
4. **Token Validation**: Verifies authentication status

### Phase 5: Results Processing
1. **Data Aggregation**: Combines all test results
2. **Quality Assessment**: Applies quality bands to latency measurements
3. **Statistical Calculation**: Computes averages, minimums, maximums
4. **Report Generation**: Creates output in specified format

## Output Formats

### Console Output
- **Real-time Progress**: Shows testing progress with color-coded status
- **Summary Statistics**: Displays overall performance metrics
- **Quality Assessment**: Shows connection quality with explanations
- **Recommendations**: Provides actionable advice based on results

### HTML Report
- **Professional Layout**: Modern, responsive design with Microsoft branding
- **Interactive Elements**: Hover effects, color-coded tables
- **Visual Indicators**: Progress bars for bandwidth, color-coded latency
- **Comprehensive Legends**: Explains quality bands and test components
- **Recommendations Section**: Tailored advice based on test results

### CSV Export
- **Structured Data**: Comma-separated values for analysis
- **Headers**: Service, Endpoint, Status, DNS, Port, HTTPS, Total Latency
- **Import Ready**: Compatible with Excel, Power BI, and other tools
- **Timestamp Information**: Includes test execution time

### JSON Export
- **Machine Readable**: Structured data for API consumption
- **Nested Objects**: Detailed breakdown of each test component
- **Metadata Included**: Test parameters, execution time, summary statistics
- **Integration Ready**: Suitable for monitoring systems and dashboards

## Performance Benchmarks

### Latency Expectations
- **Local Network**: < 50ms total latency
- **Broadband Internet**: 50-150ms total latency
- **Corporate Network**: 100-300ms total latency
- **Mobile/Satellite**: 300-800ms total latency

### DNS Resolution Targets
- **Excellent**: < 10ms
- **Good**: 10-50ms
- **Acceptable**: 50-100ms
- **Poor**: > 100ms

### Bandwidth Expectations
- **Basic Productivity**: 1-2 Mbps
- **Standard Office Use**: 2-5 Mbps
- **Video Conferencing**: 5-10 Mbps
- **Heavy Collaboration**: 10+ Mbps

## Troubleshooting

### Common Issues and Solutions

#### High DNS Resolution Times
- **Cause**: Slow DNS servers, DNS filtering
- **Solution**: Change DNS servers (8.8.8.8, 1.1.1.1), check DNS configuration
- **Command**: `nslookup outlook.office365.com 8.8.8.8`

#### Port Connectivity Failures
- **Cause**: Firewall blocking, proxy issues
- **Solution**: Check firewall rules, configure proxy bypass for M365
- **Command**: `Test-NetConnection outlook.office365.com -Port 443`

#### HTTPS Response Timeouts
- **Cause**: SSL/TLS issues, certificate problems
- **Solution**: Update Windows, check certificate store, disable SSL inspection
- **Command**: `curl -v https://outlook.office365.com`

#### Authentication Failures
- **Cause**: Missing modules, expired tokens, MFA requirements
- **Solution**: Install required modules, re-authenticate, check MFA settings
- **Command**: `Install-Module Microsoft.Graph.Authentication`

### Network Optimization Tips

#### DNS Optimization
- Use fast, reliable DNS servers (Cloudflare: 1.1.1.1, Google: 8.8.8.8)
- Implement DNS caching on local network
- Consider DNS over HTTPS (DoH) for security

#### Routing Optimization
- Use Microsoft 365 network connectivity principles
- Implement local internet breakout for M365 traffic
- Avoid unnecessary proxy/inspection for trusted M365 endpoints

#### Firewall Configuration
- Whitelist M365 IP ranges and FQDNs
- Allow direct routing for M365 traffic
- Implement quality of service (QoS) for real-time applications

## Security Considerations

### Data Privacy
- **No Credentials Stored**: Script does not store or log credentials
- **Temporary Logging**: Detailed logs stored in temp directory only
- **Network Testing Only**: Does not access user data or content

### Authentication Safety
- **Interactive Only**: Authentication requires user interaction
- **Module Dependencies**: Uses official Microsoft PowerShell modules
- **Token Handling**: Relies on secure token storage in PowerShell modules

### Network Security
- **Read-Only Testing**: Script performs only read operations
- **Standard Protocols**: Uses standard HTTPS and DNS protocols
- **No Data Exfiltration**: Does not send data outside normal M365 endpoints

## Best Practices

### Testing Schedule
- **Regular Testing**: Run weekly during business hours
- **Baseline Establishment**: Create performance baselines for comparison
- **Issue Tracking**: Document and track performance changes over time

### Result Analysis
- **Trend Monitoring**: Look for patterns in performance degradation
- **Comparative Analysis**: Compare results across different locations/times
- **Threshold Alerting**: Set up monitoring for performance thresholds

### Network Optimization
- **Incremental Testing**: Test after each network change
- **A/B Comparison**: Test before and after optimizations
- **Documentation**: Maintain records of network changes and their impact

## Integration Options

### Monitoring Systems
- **SCOM Integration**: Import results into System Center Operations Manager
- **Azure Monitor**: Send metrics to Azure Monitor workspace
- **Third-party Tools**: Export to Nagios, SolarWinds, or other monitoring platforms

### Automation
- **Scheduled Tasks**: Run automatically using Windows Task Scheduler
- **PowerShell Workflows**: Integrate into larger automation workflows
- **CI/CD Pipelines**: Include in deployment validation processes

### Reporting
- **Power BI**: Import CSV/JSON results for dashboard creation
- **Excel Analysis**: Use CSV exports for detailed Excel analysis
- **Custom Applications**: Consume JSON output in custom monitoring applications

## Version Information

- **Author**: CIAOPS
- **Version**: 1.0
- **Created**: July 2025
- **PowerShell Version**: 5.1+
- **Last Updated**: July 2025

## Related Documentation

- [Microsoft 365 Network Connectivity Principles](https://docs.microsoft.com/en-us/microsoft-365/enterprise/office-365-network-connectivity-principles)
- [Microsoft 365 Network Connectivity Assessment](https://connectivity.office.com)
- [Office 365 URLs and IP Address Ranges](https://docs.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges)
- [Microsoft 365 Network Planning and Performance Tuning](https://docs.microsoft.com/en-us/microsoft-365/enterprise/network-planning-and-performance)

## Support and Feedback

For issues, suggestions, or contributions:
- Review the troubleshooting section above
- Check Microsoft 365 service health status
- Verify network connectivity to Microsoft endpoints
- Consult Microsoft 365 documentation for service-specific issues

---

*This documentation provides comprehensive guidance for using the Microsoft 365 Connection Speed Test Script effectively and safely in enterprise environments.*
