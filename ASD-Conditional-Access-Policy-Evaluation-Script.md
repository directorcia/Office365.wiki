## Overview

The `asd-ca-get.ps1` script evaluates Conditional Access policies in a Microsoft Entra ID (Azure AD) tenant against the Australian Signals Directorate (ASD) Blueprint for Secure Cloud recommendations. It generates a comprehensive HTML report showing compliance status, gaps, detailed remediation guidance, and areas for improvement.

## Purpose

This script helps organizations:

- ✅ Assess compliance with ASD Blueprint security recommendations
- 🔍 Identify gaps in their Conditional Access policy configuration
- 📊 Prioritize remediation efforts based on risk levels
- 📝 Document their security posture for auditing purposes
- 🛠️ **Receive specific, actionable remediation steps for every non-compliant policy**

## Requirements

### Prerequisites

- PowerShell 5.1 or later (PowerShell 7+ recommended)
- Microsoft.Graph.Authentication PowerShell module (auto-installed if missing)
- Microsoft Entra ID tenant access with appropriate permissions

### Required Permissions

The script requires the following Microsoft Graph API permissions:

- `Policy.Read.All` - Read Conditional Access policies
- `Directory.Read.All` - Read tenant and organization information

### Optional Features (Licensing Dependent)

- **Microsoft Entra ID P2** - For Identity Protection risk-based policies
- **Microsoft Purview Insider Risk Management** - For insider risk conditions
- **Authentication Contexts** - Must be configured for protected information scenarios

## Installation

1. Clone or download the script to your local machine
2. Open PowerShell and navigate to the script directory
3. Run the script - required modules will be installed automatically if missing

```powershell
cd C:\Downloads\source\Office365
.\asd-ca-get.ps1
```

## Key Features

### 🆕 Enhanced Remediation Guidance (v1.1)

**NEW**: The script now provides detailed, actionable remediation steps for ALL policies scoring below 100%, including:

#### High-Scoring Policies (80-99%)
Previously, policies scoring 80%+ were marked as "Compliant" with no remediation guidance. Now:

- **Shows missing points** (e.g., "missing 13/100 points")
- **Names specific policy** to open in Entra portal
- **Provides systematic checklist** of configuration areas to verify
- **Includes specific values** to check (e.g., "4 hours for admins, 8-12 hours for users")

#### Targeted Issue Detection
The script analyzes findings and provides specific guidance for:

- **Partial sign-in risk configuration** → "Update to include all required risk levels (Medium and High)"
- **Policy not enabled** → "Enable the policy after testing in report-only mode"
- **Excessive exclusions** → "Review user exclusions, only exclude break-glass accounts"
- **Limited app scope** → "Verify target resources include all required apps"
- **Session frequency issues** → "Verify duration: 4 hours for admins, 8-12 for users"
- **Platform restrictions** → "Review device platforms for full coverage"

#### Step-by-Step Portal Instructions
For partial and non-compliant policies, remediation includes:

- **Exact navigation paths** (e.g., "Security > Conditional Access > Policies")
- **Specific policy name** to open
- **Field-level guidance** (which checkboxes to select, which dropdowns to configure)
- **Recommended values** (authentication strengths, session durations, risk levels)

### 📊 Detailed Grant Control Mismatch Reporting

When grant controls don't match recommendations, the report shows:

```
✗ Grant controls don't match recommendation
  Expected: Block access
  Current: Require MFA
```

This applies to all grant control types:
- Block access
- Require MFA / Authentication strength (Phishing-resistant MFA)
- Require compliant device
- Require Hybrid Azure AD joined device
- Require approved client app
- Require app protection policy

### 🎨 Visual Differentiation

The report uses color-coded boxes to clearly distinguish information types:

- **Blue boxes** - Best Matching Policy details (existing policy information)
- **Teal/Cyan boxes** - Remediation Steps (actionable guidance to achieve 100%)

This ensures remediation guidance stands out without implying false success.

## Execution Flow

### 1. Module Installation (Lines 29-63)

- Checks for Microsoft.Graph.Authentication module
- Installs missing modules automatically
- Displays installation progress with color-coded status

### 2. Authentication (Lines 65-75)

- Connects to Microsoft Graph API
- Requests consent for required permissions
- Uses interactive browser-based authentication

### 3. Tenant Information Retrieval (Lines 77-97)

- Retrieves tenant display name
- Gets tenant ID
- Obtains primary verified domain
- Handles errors gracefully with fallback values

### 4. Policy Retrieval (Lines 101-111)

- Fetches all Conditional Access policies via Graph API
- Uses direct REST API calls (Invoke-MgGraphRequest)
- Displays count of policies found

### 5. Feature Availability Detection (Lines 113-144)

**Authentication Contexts:**
- Queries configured authentication context class references
- Used for protected information policies

**Insider Risk Management:**
- Checks if any policies use insider risk conditions
- Requires Microsoft Purview licensing

### 6. Policy Evaluation (Lines 467-900)

#### Evaluation Process

For each of the 17 ASD recommendations:

**Step 1: Condition-Based Matching**
- Analyzes each policy's actual configuration
- Assigns weighted scores based on condition matches:
  - High weight (40 points): Critical controls (legacy auth blocking, risk-based blocking, strong auth)
  - Medium weight (30 points): Important controls (guest management, location-based, session limits)
  - Low weight (20 points): Supporting controls (terms of use)

**Step 2: Match Threshold**
- Only policies with ≥50% condition match are considered
- Eliminates false matches from unrelated policies

**Step 3: Compliance Scoring**
- Evaluates matched policies against recommendation criteria
- Checks: Users, Applications, Grant Controls, Client Apps, Risk Levels, Locations, Sessions
- Calculates compliance percentage (0-100%)
- **NEW**: Provides detailed "Expected vs Current" comparisons for grant control mismatches

**Step 4: Combined Scoring**
- Combines condition match (40%) + compliance score (60%)
- Selects best matching policy for each recommendation

**Step 5: Status Classification**
- Compliant: ≥80% compliance
- Partial: 50-79% compliance
- Non-Compliant: <50% compliance
- Missing: No matching policy found

### 7. Remediation Generation (Lines 1554-1878) 🆕

**NEW FEATURE**: Intelligent remediation suggestion engine that:

**For Missing Policies (0% compliance):**
- Provides complete policy creation walkthrough
- Lists all required settings and values
- Includes licensing requirements

**For Non-Compliant & Partial Policies (<80%):**
- Analyzes specific findings to identify issues
- Generates targeted remediation based on actual gaps
- Provides exact configuration changes needed

**For High-Scoring Policies (80-99%):**
- Detects subtle configuration gaps causing point loss
- Provides systematic verification checklist
- Shows missing points count for motivation
- Includes specific checks for:
  - Sign-in risk level completeness
  - User exclusion appropriateness
  - Application scope coverage
  - Session control values
  - Device platform coverage
  - Grant control operators (AND vs OR)

**Generic Fallback (when specific issue unclear):**
- Shows policy name and missing points
- Provides portal navigation path
- Offers comprehensive checklist of all sections
- Lists specific values to verify in each section

### 8. HTML Report Generation (Lines 900-1878)

#### Report Structure

```
┌─────────────────────────────────────────┐
│ Header                                   │
│ - Title and ASD Blueprint reference      │
├─────────────────────────────────────────┤
│ Tenant Information                       │
│ - Name, Domain, ID, Date, Policy Count  │
│ - Feature Availability Status            │
├─────────────────────────────────────────┤
│ Executive Summary                        │
│ - Overall Compliance Percentage          │
│ - Status Breakdown (Cards)               │
│ - Priority Issues (Critical/High/Med/Low)│
├─────────────────────────────────────────┤
│ Detailed Evaluation Results              │
│ - Grouped by Category (Collapsible)      │
│   ├─ User Protection (10 policies)       │
│   ├─ Device Protection (3 policies)      │
│   ├─ Admin Protection (1 policy)         │
│   ├─ Location Protection (1 policy)      │
│   └─ Guest Protection (2 policies)       │
│                                          │
│ Each recommendation shows:               │
│ - Priority badge (Critical/High/Med/Low) │
│ - Compliance status badge                │
│ - Compliance score & progress bar        │
│ - Detailed findings list                 │
│ - Expected vs Current comparisons 🆕     │
│ - Best matching policy details (Blue)    │
│ - Remediation steps box (Teal/Cyan) 🆕   │
├─────────────────────────────────────────┤
│ Important Notes                          │
│ - Feature Requirements                   │
│ - Remediation Guidance Enhancement 🆕    │
│ - Evaluation Methodology                 │
├─────────────────────────────────────────┤
│ Footer                                   │
│ - ASD Blueprint reference link           │
│ - Generation timestamp                   │
└─────────────────────────────────────────┘
```

#### Report Features

- **Collapsible sections** - Click category headers and recommendations to expand/collapse
- **Expand/Collapse All buttons** - Control all sections at once
- **Color-coded status badges** - Visual indicators for compliance levels
- **Progress bars** - Visual representation of compliance scores
- **Teal/Cyan remediation boxes** 🆕 - Clearly distinguished actionable guidance
- **Responsive design** - Adapts to different screen sizes
- **Print-friendly** - Optimized CSS for printing

### 9. Report Output (Lines 1880-1900)

- Saves HTML report to parent directory
- Filename format: `ASD-CA-Evaluation-Report-YYYYMMDD-HHMMSS.html`
- Opens report in default browser automatically
- Displays summary statistics in console

### 10. Cleanup (Lines 1902-2010)

- Disconnects from Microsoft Graph
- Handles disconnect errors silently

## ASD Blueprint Recommendations

The script evaluates 17 recommendations across 5 categories:

### User Protection (10 policies)

| Recommendation | Description | Priority |
|----------------|-------------|----------|
| USR - B - Block access via legacy auth | Legacy protocol blocking | Critical |
| USR - G - Require strong auth | Phishing-resistant MFA for all | Critical |
| USR - B - Block high-risk sign-ins | Risk-based sign-in blocking | Critical |
| USR - B - Block high-risk users | Risk-based user blocking | High |
| USR - B - Block users with elevated insider risk | Insider risk management | High |
| USR - G - Register security info with strong auth | MFA for security info registration | High |
| USR - G - Risky sign-ins with strong auth | MFA for risky sign-ins | High |
| USR - B - Block access to PROTECTED information | Authentication context enforcement | Medium |
| USR - S - Limit user sessions | Session duration limits | Medium |
| USR - G - Agreement to terms of use | Terms of use requirement | Low |

### Device Protection (3 policies)

| Recommendation | Description | Priority |
|----------------|-------------|----------|
| DEV - G - Compliant devices | Requires compliant devices | High |
| DEV - B - Block access from unapproved devices | Blocks unapproved device access | High |
| DEV - G - Intune enrolment with strong auth | Strong auth for Intune enrollment | Medium |

### Admin Protection (1 policy)

| Recommendation | Description | Priority |
|----------------|-------------|----------|
| ADM - S - Limit admin sessions | Limits administrative session durations | High |

### Location Protection (1 policy)

| Recommendation | Description | Priority |
|----------------|-------------|----------|
| LOC - B - Block access from unapproved countries | Geo-blocking for unauthorized locations | High |

### Guest Protection (2 policies)

| Recommendation | Description | Priority |
|----------------|-------------|----------|
| GST - B - Block guests | Blocks guest access where not needed | Medium |
| GST - G - Guest application access with strong auth | Strong auth for guest access | Medium |

## Priority Levels

Recommendations are classified by priority:

| Priority | Risk Level | Recommended Timeline |
|----------|-----------|---------------------|
| **Critical** | Highest risk - immediate exploitation possible | Within 24-48 hours |
| **High** | Significant risk - should be addressed urgently | Within 1-2 weeks |
| **Medium** | Moderate risk - standard remediation timeline | Within 30 days |
| **Low** | Lower risk - can be addressed in planned updates | Within 90 days |

## Scoring Methodology

### Condition Matching Weights

Different policy aspects have different importance:

| Control Type | Weight | Examples |
|--------------|--------|----------|
| Critical Controls | 40 points | Legacy auth blocking, risk-based controls, strong MFA |
| Important Controls | 30 points | Guest management, location controls, session limits |
| Supporting Controls | 20 points | Terms of use, admin sessions |

### Combined Scoring Formula

```
Final Score = (Condition Match × 0.4) + (Compliance Score × 0.6)
```

This ensures policies are both relevant (condition match) and properly configured (compliance).

### Compliance Thresholds

```
┌──────────────┬────────────┬───────────────────────────────┐
│ Status       │ Score      │ Interpretation                │
├──────────────┼────────────┼───────────────────────────────┤
│ Compliant    │ ≥80%       │ Meets ASD recommendations     │
│ Partial      │ 50-79%     │ Partially configured          │
│ Non-Compliant│ <50%       │ Significant gaps exist        │
│ Missing      │ 0%         │ No matching policy found      │
└──────────────┴────────────┴───────────────────────────────┘
```

**Note**: Even "Compliant" policies (80-99%) now receive remediation guidance to achieve 100% alignment. 🆕

## Output Files

### Report Location

Reports are saved to the parent directory of the script location:

```
Script: C:\Downloads\source\Office365\asd-ca-get.ps1
Report: C:\Downloads\source\ASD-CA-Evaluation-Report-YYYYMMDD-HHMMSS.html
```

### Report Naming Convention

```
ASD-CA-Evaluation-Report-[YYYYMMDD]-[HHMMSS].html

Example: ASD-CA-Evaluation-Report-20251125-143022.html
```

## Console Output

### Successful Execution

```powershell
Checking for required PowerShell modules...
  ✓ Microsoft.Graph.Authentication found
All required modules are installed

Connecting to Microsoft Graph...
Successfully connected to Microsoft Graph

Retrieving tenant information...
Tenant: Contoso Ltd

Evaluating Conditional Access policies for tenant: Contoso Ltd
Retrieving Conditional Access policies...
Found 15 Conditional Access policies

Checking for authentication contexts...
Found 2 authentication context(s)

Checking for Insider Risk Management features...
No policies with Insider Risk conditions found
  Note: Insider Risk Management requires Microsoft Purview and additional licensing

Evaluating: ADM - S - Limit admin sessions
  Status: Compliant (85%)
  Best matching policy: CA001-AdminSessionLimits [Condition Match: 100%]

[... additional evaluations ...]

============================================
     Evaluation Complete!
============================================

Report saved to:
C:\Downloads\source\ASD-CA-Evaluation-Report-20251125-143022.html

Overall Compliance: 72%

Summary:
  ✓ Compliant:     8 / 17
  ⚠ Partial:       5 / 17
  ✗ Non-Compliant: 2 / 17
  ⊘ Missing:       2 / 17

Report opened in default browser

Disconnected from Microsoft Graph
```

## Error Handling

### Common Issues and Resolutions

#### 1. Module Installation Failure

**Error**: Failed to install Microsoft.Graph.Authentication

**Solution**:
```powershell
# Install manually with elevated permissions
Install-Module -Name Microsoft.Graph.Authentication -Scope CurrentUser -Force
```

#### 2. Authentication Failure

**Error**: Failed to connect to Microsoft Graph

**Causes**:
- Insufficient permissions
- Network connectivity issues
- MFA/Conditional Access blocking

**Solution**:
- Verify account has required permissions
- Check network/proxy settings
- Ensure account can satisfy Conditional Access requirements

#### 3. Missing Tenant Information

**Error**: Failed to retrieve tenant information

**Result**: Script continues with "Unknown" values

**Impact**: Report generated but tenant details not shown

#### 4. Policy Retrieval Failure

**Error**: Failed to retrieve Conditional Access policies

**Result**: Script exits

**Solution**: Verify `Policy.Read.All` permission is granted

## Best Practices

### Before Running

1. **Review permissions** - Ensure account has necessary Graph API permissions
2. **Check licensing** - Verify tenant has required licenses for advanced features
3. **Plan timing** - Run during maintenance windows for large tenants
4. **Backup existing policies** - Export current policies before making changes

### After Running

1. **Review report thoroughly** - Examine all findings and priorities
2. **Address Critical issues first** - Focus on highest risk gaps
3. **Follow remediation steps** 🆕 - Use the specific portal instructions provided
4. **Test changes** - Use report-only mode or test policies before enforcement
5. **Document decisions** - Note why certain recommendations may not apply
6. **Schedule regular reviews** - Re-run quarterly or after significant changes

### Troubleshooting

1. **Enable verbose output** - Run with `-Verbose` parameter (if added)
2. **Check Graph API status** - Verify Microsoft 365 service health
3. **Review permissions** - Confirm consent was granted for all required scopes
4. **Test connectivity** - Use `Test-MgGraphConnection` or similar cmdlets

## Advanced Usage

### Running Non-Interactively

For automation or scheduled tasks, consider using:

```powershell
# Connect with certificate-based authentication
Connect-MgGraph -ClientId $AppId -TenantId $TenantId -CertificateThumbprint $Thumbprint

# Run script
.\asd-ca-get.ps1
```

### Filtering Results

The script can be modified to focus on specific categories or priorities:

```powershell
# Filter recommendations before evaluation
$asdRecommendations = $asdRecommendations | Where-Object { $_.Priority -eq "Critical" }
```

### Customizing Report Location

Modify line 900+ to change output directory:

```powershell
# Default (parent directory)
$reportPath = Join-Path (Split-Path $PSScriptRoot -Parent) "ASD-CA-Evaluation-Report-$reportDate.html"

# Custom location
$reportPath = "C:\Reports\ASD-CA-Evaluation-Report-$reportDate.html"
```

## Limitations

1. **Name-independent matching** - Does not rely on policy naming conventions
2. **Feature detection** - Best-effort detection of advanced features (Insider Risk, Auth Contexts)
3. **Single tenant** - Evaluates one tenant per execution
4. **Read-only** - Does not modify existing policies
5. **Manual remediation** - Does not auto-create missing policies (provides detailed guidance instead) 🆕
6. **Licensing awareness** - Some recommendations require specific licenses

## Security Considerations

### Permissions

- Uses read-only Graph API permissions
- Does not modify or create policies
- Interactive authentication preferred for security
- Certificate-based auth recommended for automation

### Data Handling

- Generates local HTML report only
- No data sent to external services
- Report contains sensitive tenant information
- Store reports securely with appropriate access controls

### Credentials

- Does not store credentials
- Relies on Microsoft Graph SDK authentication
- Session tokens managed by PowerShell SDK
- Disconnects after execution

## Compliance Notes

### ASD Blueprint Alignment

This script evaluates policies against the [ASD Blueprint for Secure Cloud](https://blueprint.asd.gov.au/configuration/entra-id/protection/conditional-access/) recommendations as of November 2025.

### Regulatory Frameworks

While designed for ASD Blueprint, findings may align with:

- **Essential Eight** - Maturity Level 2 & 3 requirements
- **ISO 27001** - Access control standards
- **NIST CSF** - Identity and access management
- **CIS Controls** - Account management controls

### Audit Trail

- Report timestamp shows evaluation date/time
- Tenant information identifies evaluated environment
- Compliance scores provide historical tracking
- Can be used for audit evidence

## Support and Updates

### Documentation

- **ASD Blueprint**: [https://blueprint.asd.gov.au/](https://blueprint.asd.gov.au/)
- **Microsoft Graph API**: [https://learn.microsoft.com/graph/](https://learn.microsoft.com/graph/)
- **Conditional Access**: [https://learn.microsoft.com/entra/identity/conditional-access/](https://learn.microsoft.com/entra/identity/conditional-access/)

### Script Maintenance

- Review quarterly for ASD Blueprint updates
- Check for Graph API changes or deprecations
- Update recommendation weights based on threat landscape
- Test with new Microsoft Entra ID features

### Contributing

For issues or improvements:

1. Document the issue or enhancement
2. Test proposed changes thoroughly
3. Update this documentation accordingly
4. Consider backward compatibility

## Change Log

### Version 1.1 (2025-11-25) 🆕

**Major Enhancements:**
- ✨ **Comprehensive Remediation Engine**: ALL policies <100% now receive specific remediation guidance
- 📊 **Detailed Grant Control Mismatches**: Shows "Expected vs Current" comparisons for grant controls
- 🎯 **Intelligent Issue Detection**: Analyzes findings to provide targeted remediation
- 🗺️ **Portal Navigation Steps**: Exact paths and field-level guidance for Entra portal
- 🎨 **Visual Differentiation**: Teal/Cyan remediation boxes distinct from blue policy info boxes
- 💡 **High-Score Remediation**: Policies scoring 80-99% get specific guidance (previously only <80%)
- 🔍 **Missing Points Display**: Shows exact points missing (e.g., "missing 13/100 points")
- ✅ **Systematic Checklists**: Comprehensive verification steps for near-compliant policies

**Technical Improvements:**
- Enhanced remediation suggestion generation (Lines 1554-1878)
- Added grant control translation for human-readable output
- Improved HTML report styling with distinct color schemes
- Added fallback remediation logic for edge cases

### Version 1.0 (2025-11-25)

- Initial release
- 17 ASD Blueprint recommendations
- Condition-based policy matching
- Interactive HTML report generation
- Feature availability detection
- Comprehensive error handling

## References

1. [ASD Blueprint for Secure Cloud](https://blueprint.asd.gov.au/)
2. [Conditional Access Documentation](https://learn.microsoft.com/entra/identity/conditional-access/)
3. [Microsoft Graph API - Conditional Access](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicy)
4. [Authentication Strength](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-strengths)
5. [Identity Protection](https://learn.microsoft.com/entra/id-protection/)
6. [Insider Risk Management](https://learn.microsoft.com/purview/insider-risk-management)

---

**Author**: CIAOPS  
**Version**: 1.1  
**Last Updated**: 2025-11-25  
**License**: Review repository for license details  
**Script Location**: [GitHub - directorcia/Office365](https://github.com/directorcia/Office365)
