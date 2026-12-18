## Overview

The `find-name-conflict.ps1` script is an ultra-deep diagnostic tool designed to identify why a mailbox name or alias cannot be created in Exchange Online. It performs an exhaustive search across Exchange Online and Azure AD to find any conflicting objects that may be blocking mailbox creation.

**Script:** `find-name-conflict.ps1`  
**Version:** 3.0  
**Author:** CIAOPS  
**Date:** December 18, 2026  
**Source:** https://github.com/directorcia/Office365/blob/master/find-name-conflict.ps1

---

## Common Problem Solved

When attempting to create a shared mailbox in Exchange Online, you may encounter this error:

> **"The name is already being used. Please try another name."**

This error occurs even when you can't find any obvious conflicts. This script performs a comprehensive scan to identify the hidden conflict.

---

## Prerequisites

### Required Software
- **PowerShell 5.1 or later**
- **ExchangeOnlineManagement module** installed

### Required Permissions
- **Exchange Administrator** role, or
- **Global Administrator** role

### Additional Requirements
- Active connection to Exchange Online (script will attempt to connect if not already connected)
- Internet connectivity to Microsoft 365 services
- Valid tenant credentials

---

## Installation

### Install Exchange Online Management Module

If not already installed:

```powershell
Install-Module -Name ExchangeOnlineManagement -Force -AllowClobber
```

### Download the Script

Download `find-name-conflict.ps1` from the CIAOPS repository.

---

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `SearchName` | String | No | The name/alias you're trying to create (e.g., 'treasurer', 'sales', 'info'). If not provided, you'll be prompted interactively. |
| `DomainName` | String | No | Your organization's domain name (e.g., 'contoso.com'). Used for generating suggested email addresses. If not provided, you'll be prompted (or it will auto-detect from Exchange Online). |
| `ExportPath` | String | No | Custom path for exporting findings as Clixml (`.xml`). Defaults to a timestamped file in the system temp directory. |
| `SkipExport` | Switch | No | Skip exporting findings to an XML file. |
| `SkipWhatIf` | Switch | No | Skip the simulated `New-Mailbox -Shared -WhatIf` check. |
| `NoPrompt` | Switch | No | Run non-interactively without `Read-Host` prompts (requires `-SearchName`). |
| `PassThru` | Switch | No | Return the diagnostic finding objects to the PowerShell pipeline. |

---

## Usage Examples

### Example 1: Interactive Mode (Recommended for First-Time Users)

Run the script without parameters and follow the prompts:

```powershell
.\find-name-conflict.ps1
```

You will be prompted to enter:
1. The name/alias you're trying to create
2. Your domain name (or it will auto-detect)

### Example 2: With Parameters (Automated)

Specify both the search name and domain:

```powershell
.\find-name-conflict.ps1 -SearchName "treasurer" -DomainName "contoso.com"
```

### Example 3: Search Name Only

Specify just the search name and let it prompt for or auto-detect the domain:

```powershell
.\find-name-conflict.ps1 -SearchName "sales"
```

### Example 4: Common Use Cases

**Troubleshooting 'treasurer' mailbox:**
```powershell
.\find-name-conflict.ps1 -SearchName "treasurer" -DomainName "company.org"
```

**Troubleshooting 'info' mailbox:**
```powershell
.\find-name-conflict.ps1 -SearchName "info" -DomainName "business.com"
```

**Troubleshooting 'admin' mailbox:**
```powershell
.\find-name-conflict.ps1 -SearchName "admin" -DomainName "domain.com"
```

---

## What the Script Does

The script performs **14 comprehensive checks** to identify conflicts:

### 1. Exchange Online Connection Verification
- Verifies existing connection to Exchange Online
- Automatically attempts to connect if not connected
- Checks for ExchangeOnlineManagement module
- Provides clear error messages if connection fails

### 2. All Recipients Scan
- Scans ALL recipient objects in the organization
- Searches for **exact matches** (critical - will block creation)
- Also identifies **partial/word matches** (informational reference)
- Checks: DisplayName, Name, Alias, PrimarySmtpAddress
- Distinguishes between critical exact matches and reference matches

**What to look for:**
- 🚫 **EXACT MATCH** = Will block mailbox creation
- ℹ **Partial match** = Reference only, won't block

### 3. Soft-Deleted Mailboxes (CRITICAL CHECK)
- Searches for soft-deleted mailboxes with matching names
- **Most common cause** of "name already in use" errors
- Mailboxes remain in soft-deleted state for 30 days after deletion

**Why this matters:** Soft-deleted mailboxes retain their names and aliases, blocking creation of new mailboxes with the same name.

**Solution provided:** Commands to permanently delete soft-deleted mailboxes

### 4. Inactive Mailboxes
- Checks for inactive mailboxes (requires retention/litigation hold)
- These can also block name reuse
- Requires appropriate licensing to check

### 5. Deep Mailbox Scan (EXOMailbox)
- Uses `Get-EXOMailbox` for detailed property search
- Includes all properties: DisplayName, Name, Alias, EmailAddresses, LegacyExchangeDN
- Identifies exact vs. partial matches
- Shows Azure AD ObjectId for cross-reference

### 6. Distribution Groups
- Scans all distribution group types
- Checks for exact and partial name matches
- Includes: SecurityGroups, MailUniversalDistributionGroups

### 7. Microsoft 365 Groups (Unified Groups)
- Checks all M365 Groups (Teams-connected groups)
- These groups reserve email addresses
- Can block shared mailbox creation

### 8. Dynamic Distribution Groups
- Checks dynamic distribution groups
- These auto-populate based on rules
- Can have conflicting names/aliases

### 9. Mail Contacts
- Searches for external mail contacts
- These can reserve names and aliases
- Often overlooked in manual searches

### 10. Mail Users
- Checks mail-enabled user objects
- Different from regular mailboxes
- Used for external email routing

### 11. Remote Mailboxes
- Checks for remote mailboxes (hybrid environments)
- Only relevant if you have Exchange hybrid
- Mailboxes hosted on-premises but mail-enabled in cloud

### 12. System and Arbitration Mailboxes
- Searches system mailboxes
- Arbitration mailboxes (used for approval workflows)
- Rarely cause conflicts but checked for completeness

### 13. Public Folder Mailboxes
- Checks public folder mailboxes
- These can reserve names
- Usually named differently but checked anyway

### 14. Azure AD Users (CRITICAL CHECK)
- Searches Azure AD user objects via `Get-User`
- **Critical check** for Name and mailNickname (SamAccountName) conflicts
- Shows all matching fields:
  - DisplayName
  - Name (most common blocker)
  - SamAccountName/mailNickname (Alias equivalent)
  - WindowsEmailAddress
  - UserPrincipalName
- Provides **automated fix commands** for conflicts

**Why this is critical:** The Azure AD `Name` property and `mailNickname` (Alias) are the most common sources of conflicts that block shared mailbox creation.

### 15. Exact Match Filter Check
- Uses `Get-Recipient` with exact filters
- Double-checks for exact DisplayName, Alias, and Name matches
- Shows all email addresses and GUIDs
- Confirms which property is causing the conflict

### 16. Cross-Reference Analysis
- Analyzes all findings to determine which will actually block creation
- Categorizes findings as CRITICAL vs. REFERENCE
- Provides conflict reasons for each finding
- Summary count of critical vs. reference conflicts

### 17. Simulated Creation Test
- Attempts to create the mailbox with `-WhatIf`
- Shows what would happen without actually creating it
- Confirms if name is blocked

---

## Output and Results

### Console Output

The script provides color-coded, formatted output:

| Color | Meaning |
|-------|---------|
| **Cyan** | System messages, section headers, check numbers |
| **Green** | Success messages, no conflicts found |
| **Yellow** | Warnings, prompts, findings |
| **Red** | Critical errors, exact matches that block creation |
| **Gray** | Informational messages, reference items |
| **Magenta** | Summary sections |

### Output Sections

1. **Header** - Script title and purpose
2. **Interactive Prompts** - Requests for search name and domain (if not provided)
3. **Search Info** - Displays what you're searching for
4. **14 Diagnostic Checks** - Each numbered with results
5. **Summary** - Total findings, critical vs. reference counts
6. **Resolution Steps** - Numbered action plan to fix conflicts
7. **Export Notification** - Location of exported results

### Exported Results File

**File Location:** `%TEMP%\NameConflict_YYYYMMDD_HHMMSS.xml`

**Contents:**
- All findings in structured XML format
- Can be re-imported for analysis:
  ```powershell
  $results = Import-Clixml "C:\Temp\NameConflict_20251014_143022.xml"
  $results | Format-Table
  ```

---

## Understanding the Results

### No Conflicts Found

```
✓ NO CONFLICTS FOUND!

The name 'treasurer' appears to be available.

You should be able to create your shared mailbox with:
  New-Mailbox -Shared -Name 'treasurer' -Alias 'treasurer' -PrimarySmtpAddress 'treasurer@contoso.com'
```

**Next Steps:**
- Try creating the mailbox
- If still fails, wait 5-10 minutes for replication
- Check for reserved names (admin, postmaster, etc.)

### Partial Matches Only (Reference Items)

```
✓ NO CRITICAL CONFLICTS FOUND!

Only partial/reference matches were found - these should NOT block creation.
```

**Meaning:** Objects were found that contain your search term as part of their name, but don't have an exact match on critical fields. These should not block creation.

### Critical Conflicts Found

```
╔════════════════════════════════════════════════════════════════════════════════╗
║                         CONFLICTS IDENTIFIED                                   ║
╚════════════════════════════════════════════════════════════════════════════════╝
```

Followed by:
- List of conflicting objects grouped by type
- Detailed information about each conflict
- Resolution steps numbered 1, 2, 3...

---

## Resolution Steps

When conflicts are found, the script provides automated resolution commands:

### 1. Azure AD User Conflicts (Most Common)

**Problem:** User account has Name or mailNickname matching your desired mailbox name

**Solution provided by script:**
```powershell
# Fix Name property
Set-User -Identity 'user@contoso.com' -Name 'John Doe'

# Fix mailNickname/Alias
Set-Mailbox -Identity 'user@contoso.com' -Alias 'john.doe'

# Verify changes
Get-User -Identity 'user@contoso.com' | Select-Object DisplayName, Name, SamAccountName, UserPrincipalName
```

### 2. Soft-Deleted Mailboxes (Critical)

**Problem:** A deleted mailbox still exists in soft-deleted state

**Solution provided by script:**
```powershell
Remove-Mailbox -Identity 'treasurer@contoso.com' -PermanentlyDelete -Confirm:$false
```

**Important:** Wait 5-10 minutes after deletion before trying to create new mailbox

### 3. Existing Mailboxes

**Option 1 - Remove:**
```powershell
Remove-Mailbox -Identity 'treasurer@contoso.com' -Confirm:$false
```

**Option 2 - Rename:**
```powershell
Set-Mailbox -Identity 'treasurer@contoso.com' -Alias 'new-alias-name'
```

### 4. Distribution Groups

**Remove Unified Group (M365 Group):**
```powershell
Remove-UnifiedGroup -Identity 'treasurer@contoso.com' -Confirm:$false
```

**Remove Distribution Group:**
```powershell
Remove-DistributionGroup -Identity 'treasurer@contoso.com' -Confirm:$false
```

### 5. Wait for Synchronization

After making ANY changes:
1. Wait **5-10 minutes** for Azure AD and Exchange Online synchronization
2. Re-run this diagnostic script to verify conflict is resolved
3. Then attempt to create your shared mailbox

---

## Common Scenarios

### Scenario 1: Recently Deleted Mailbox

**Symptom:** You deleted a mailbox last week, now can't create one with the same name

**Cause:** Mailbox is soft-deleted (retained for 30 days)

**Solution:**
1. Script will identify the soft-deleted mailbox
2. Run provided `Remove-Mailbox -PermanentlyDelete` command
3. Wait 5-10 minutes
4. Create new mailbox

### Scenario 2: User Account with Same Name

**Symptom:** Error says name is in use, but you don't see a mailbox

**Cause:** An Azure AD user object has the `Name` property set to your desired mailbox name

**Solution:**
1. Script identifies the user account
2. Script provides `Set-User` command to change Name property
3. Run the command
4. Wait 5-10 minutes
5. Create new mailbox

### Scenario 3: mailNickname Conflict

**Symptom:** Can't create mailbox with specific alias

**Cause:** Another object has the same mailNickname (SamAccountName)

**Solution:**
1. Script identifies the conflicting object
2. Script provides `Set-Mailbox -Alias` command
3. Run the command to change the conflicting object's alias
4. Wait for sync
5. Create new mailbox

### Scenario 4: Distribution Group Conflict

**Symptom:** Name blocked by existing group

**Cause:** Distribution group or M365 Group with same name/alias

**Solution:**
1. Script identifies the group
2. Decide: rename or remove the group
3. Run provided command
4. Wait for sync
5. Create new mailbox

### Scenario 5: No Obvious Conflict

**Symptom:** Script finds no conflicts, but creation still fails

**Possible Causes:**
- **Reserved name:** Some names are reserved by Microsoft (admin, postmaster, administrator)
- **Replication delay:** Recent deletion hasn't fully propagated (wait 30 minutes)
- **Special characters:** Name contains invalid characters
- **Permission issues:** Your account lacks proper permissions

**Troubleshooting:**
1. Try a completely different name to test permissions
2. Wait 30 minutes and try again
3. Check name against Microsoft reserved names list
4. Verify your admin role assignments

---

## Understanding Match Types

### Exact Match vs. Partial Match

The script distinguishes between different types of matches:

#### Exact Match (🚫 BLOCKS CREATION)
- Property value **exactly equals** the search name
- Examples:
  - DisplayName = "treasurer" (when searching "treasurer")
  - Name = "treasurer"
  - Alias = "treasurer"
  - PrimarySmtpAddress = "treasurer@contoso.com"

**These WILL block mailbox creation**

#### Partial Match (ℹ Reference Only)
- Property value **contains** the search term as a word
- Examples:
  - DisplayName = "Assistant Treasurer" (when searching "treasurer")
  - Name = "Treasurer Department"
  - Alias = "treasurer-team"

**These typically WON'T block mailbox creation**

#### Word Boundary Matching
The script uses word boundary matching to avoid false positives:
- Searching "sure" WON'T match "treasurer" (not a word boundary)
- Searching "treasurer" WILL match "Assistant Treasurer" (word boundary)

---

## Troubleshooting

### Script Won't Connect to Exchange Online

**Error:** "Not connected to Exchange Online"

**Solutions:**
1. Ensure ExchangeOnlineManagement module is installed:
   ```powershell
   Install-Module -Name ExchangeOnlineManagement -Force
   ```
2. Manually connect first:
   ```powershell
   Connect-ExchangeOnline
   ```
3. Check internet connectivity
4. Verify your credentials and MFA setup
5. Check for Conditional Access policies blocking connection

### Script Runs But Finds Nothing

**Possible Causes:**
1. **Not enough permissions:** Your account may not have permission to see all objects
2. **Wrong search term:** Ensure you're searching for the exact name that's failing
3. **Case sensitivity:** Script is case-insensitive, but verify spelling
4. **Timing issue:** Object might have been recently removed (try again in 10 minutes)

**Solutions:**
- Verify you have Exchange Administrator or Global Administrator role
- Double-check the exact name that's failing
- Try searching for a partial name
- Wait and re-run

### False Positives (Partial Matches)

**Problem:** Script shows many findings, but none seem to exactly match

**Explanation:** Script shows both exact matches (critical) and partial matches (reference)

**Solution:**
- Look for items marked "EXACT MATCH" or "BLOCKS CREATION"
- Ignore items marked "Partial" or "Reference only"
- Check the summary section for critical vs. reference counts

### Permission Errors During Scan

**Error:** "Access Denied" or similar during specific checks

**Explanation:** Some checks require specific permissions or licenses

**Impact:** These errors can be ignored if other checks complete successfully

**Examples:**
- Inactive mailboxes require retention policies
- Some cmdlets may not be available in all licenses

### Changes Don't Take Effect

**Problem:** Made recommended changes, but still can't create mailbox

**Cause:** Azure AD and Exchange Online synchronization delay

**Solution:**
1. Wait 5-10 minutes minimum
2. Re-run this diagnostic script to verify conflict is gone
3. If conflict still shows, wait up to 30 minutes
4. Check if you have multiple domain controllers (longer sync time)

---

## Best Practices

### Before Running the Script

1. ✅ **Gather Information:** Know the exact name/alias that's failing
2. ✅ **Note the Error:** Copy the exact error message you're receiving
3. ✅ **Check Permissions:** Ensure you have admin rights
4. ✅ **Connect First:** Consider connecting to Exchange Online manually first
5. ✅ **Test Connection:** Run `Get-OrganizationConfig` to verify connectivity

### While Running the Script

1. ✅ **Read the Output:** Don't skip sections, read what's being checked
2. ✅ **Note Exact Matches:** Focus on "EXACT MATCH" findings
3. ✅ **Save the Output:** Export location is shown at the end
4. ✅ **Copy Commands:** Copy the provided resolution commands
5. ✅ **Take Screenshots:** Capture the summary section for documentation

### After Running the Script

1. ✅ **Review Summary:** Check the diagnostic summary section
2. ✅ **Execute Fixes One by One:** Don't run all commands at once
3. ✅ **Wait Between Changes:** Allow 5-10 minutes for sync after each change
4. ✅ **Re-run Diagnostic:** Verify conflict is resolved before creating mailbox
5. ✅ **Document Changes:** Keep a record of what was changed

### For Recurring Issues

1. ✅ **Create Naming Convention:** Establish standards to avoid conflicts
2. ✅ **Clean Up Regularly:** Remove old soft-deleted mailboxes
3. ✅ **Use Prefixes/Suffixes:** Consider using "shared-" prefix for shared mailboxes
4. ✅ **Maintain Inventory:** Keep a list of reserved names
5. ✅ **Automate Cleanup:** Schedule periodic cleanup of soft-deleted items

---

## Advanced Usage

### Running Against Multiple Names

Create a wrapper script to check multiple names:

```powershell
$namesToCheck = @("treasurer", "secretary", "info", "sales")

foreach ($name in $namesToCheck) {
    Write-Host "`n`n=== Checking: $name ===" -ForegroundColor Cyan
    .\find-name-conflict.ps1 -SearchName $name -DomainName "contoso.com"
    Start-Sleep -Seconds 5
}
```

### Automated Remediation

**Warning:** Review carefully before running automated fixes!

```powershell
# Run diagnostic and capture output
$results = .\find-name-conflict.ps1 -SearchName "treasurer" -DomainName "contoso.com"

# Review the XML export
$findings = Import-Clixml "C:\Temp\NameConflict_*.xml" | Sort-Object LastWriteTime | Select-Object -Last 1

# Implement fixes based on findings (with caution!)
foreach ($finding in $findings) {
    if ($finding.Type -like "*SOFT-DELETED*") {
        Write-Host "Would remove: $($finding.Object.PrimarySmtpAddress)"
        # Uncomment to execute:
        # Remove-Mailbox -Identity $finding.Object.PrimarySmtpAddress -PermanentlyDelete -Confirm:$false
    }
}
```

### Integration with Monitoring

Export results to a central location for tracking:

```powershell
.\find-name-conflict.ps1 -SearchName "treasurer" -DomainName "contoso.com"

# Copy results to network share
$latestResult = Get-ChildItem $env:TEMP\NameConflict_*.xml | Sort-Object LastWriteTime | Select-Object -Last 1
Copy-Item $latestResult -Destination "\\server\share\diagnostics\"
```

### Scheduled Proactive Checking

Run periodically to identify potential conflicts before they cause issues:

```powershell
# Check common shared mailbox names weekly
$commonNames = @("info", "support", "sales", "admin", "reception")

$task = {
    foreach ($name in $commonNames) {
        .\find-name-conflict.ps1 -SearchName $name -DomainName "company.com"
    }
}

# Register scheduled task (requires admin rights)
# Configure appropriately for your environment
```

---

## Technical Details

### How Conflicts Occur

When creating a shared mailbox, Exchange Online checks:

1. **Name property** in Azure AD
2. **mailNickname** (Alias) in Azure AD
3. **DisplayName** in directory
4. **PrimarySmtpAddress** in directory
5. **Soft-deleted objects** in recycle bin

If ANY of these match exactly, creation fails.

### Why Soft-Deleted Items Block Creation

- Soft-deleted mailboxes remain in the system for 30 days
- They retain all properties including Name and Alias
- This prevents accidental data loss and allows recovery
- They must be permanently deleted to free up the name

### Azure AD vs Exchange Online Properties

| Azure AD Property | Exchange Online Property | Blocks Creation |
|------------------|-------------------------|----------------|
| Name | Name | ✅ Yes |
| mailNickname | Alias | ✅ Yes |
| displayName | DisplayName | ⚠️ Sometimes |
| proxyAddresses | EmailAddresses | ✅ Yes (for SMTP) |
| userPrincipalName | UserPrincipalName | ❌ No |

### Synchronization Timing

- **Azure AD changes:** 5-10 minutes to propagate
- **Exchange Online changes:** 5-10 minutes to propagate
- **Cross-service sync:** Up to 30 minutes in some cases
- **Soft-delete purge:** Immediate for name release after permanent delete

---

## Error Messages Explained

### "The name is already being used"

**Cause:** Exact match on Name or Alias property

**Fix:** Run this script to identify the conflicting object

### "The proxy address is already being used"

**Cause:** Email address already assigned to another object

**Fix:** Script will identify the object with that email address

### "The operation couldn't be performed because object couldn't be found"

**Cause:** Object was recently deleted but still being referenced

**Fix:** Wait 10-30 minutes and retry

### "Access is denied"

**Cause:** Insufficient permissions

**Fix:** Verify you have Exchange Administrator or Global Administrator role

---

## Comparison with Manual Checking

### Manual Method Limitations

Traditional manual checking:
```powershell
Get-Mailbox -Identity "treasurer"
Get-DistributionGroup -Identity "treasurer"
Get-UnifiedGroup -Identity "treasurer"
```

**Problems:**
- Misses soft-deleted mailboxes
- Doesn't check Azure AD Name property
- Doesn't find partial matches in DisplayNames
- Doesn't check all recipient types
- Requires multiple commands
- No automated resolution guidance

### This Script's Advantages

- ✅ **Comprehensive:** Checks 14 different object types
- ✅ **Includes Soft-Deleted:** Finds the most common cause
- ✅ **Azure AD Integration:** Checks user Name and mailNickname
- ✅ **Exact vs Partial:** Distinguishes critical from reference matches
- ✅ **Automated Fixes:** Provides copy-paste commands
- ✅ **Single Command:** One script does everything
- ✅ **Interactive:** Guides you through the process
- ✅ **Exportable:** Results saved for documentation

---

## Support and Resources

### CIAOPS Resources
- **Website:** https://www.ciaops.com
- **GitHub:** https://github.com/directorcia/ciaops
- **Patron:** http://www.ciaopspatron.com

### Microsoft Documentation
- [Exchange Online Recipients](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/recipients-in-exchange-online)
- [Shared Mailboxes](https://learn.microsoft.com/en-us/microsoft-365/admin/email/create-a-shared-mailbox)
- [Soft-Deleted Mailboxes](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/delete-or-restore-mailboxes)
- [Exchange Online PowerShell](https://learn.microsoft.com/en-us/powershell/exchange/exchange-online-powershell)

### Community Support
- Microsoft Tech Community
- Reddit r/sysadmin
- Stack Overflow

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0 | 2025-10-14 | Enhanced exact vs. partial match detection, improved Azure AD user conflict detection, automated fix commands, better visual formatting |
| 1.x | Earlier | Initial versions |

---

## License and Disclaimer

**Script provided as is. Use at own risk. No guarantees or warranty provided.**

This script is provided free of charge by CIAOPS. Always review commands before executing them in your production environment. The author and CIAOPS are not responsible for any issues arising from the use of this script.

---

## FAQ

### Q: How long does the script take to run?
**A:** Typically 2-5 minutes depending on organization size and number of objects.

### Q: Can I run this script multiple times?
**A:** Yes, it's read-only and doesn't make any changes. It only identifies conflicts.

### Q: Will this script fix the problem automatically?
**A:** No, it identifies the problem and provides commands for YOU to run. Always review before executing fixes.

### Q: What if I see "Partial match - Reference only"?
**A:** These are informational and typically won't block creation. Focus on "EXACT MATCH" items.

### Q: Can I use wildcards in the search name?
**A:** No, provide the exact name you're trying to create. The script will find partial matches automatically.

### Q: What's the difference between Name and Alias?
**A:** 
- **Name:** Azure AD object name (critical property)
- **Alias:** Email alias / mailNickname (critical property)
- Both must be unique across the organization

### Q: Why do I need to wait 5-10 minutes after making changes?
**A:** Azure AD and Exchange Online need time to synchronize changes across all servers and services.

### Q: Can this script run against Exchange Server (on-premises)?
**A:** No, it's designed specifically for Exchange Online in Microsoft 365.

### Q: What if the script finds no conflicts but I still get an error?
**A:** The name might be reserved by Microsoft, or there's a replication delay. Try waiting 30 minutes or use a different name.

### Q: Is it safe to permanently delete soft-deleted mailboxes?
**A:** Only if you're certain you don't need to recover the data. Soft-deleted mailboxes can be recovered for 30 days.

### Q: Can I check multiple names at once?
**A:** Not directly, but you can run the script multiple times or create a wrapper script (see Advanced Usage section).

---

*Last Updated: October 14, 2025*  
*Script Version: 2.0*

---

## Version 3.0 Changes (18 December 2026)

- Fixed `PrimarySmtpAddress` check using `-eq "$SearchName@*"` (changed to `-like "$SearchName@*"`) and added proxy `EmailAddresses` conflict detection (`smtp:$SearchName@*`).
- Fixed automatic variable overwrite (`$matches` -> `$recipientHits`).
- Escaped regex metacharacters (`[regex]::Escape`) and OPATH filter single quotes so names containing dots, plus signs, or apostrophes work safely.
- Connected to Exchange Online before auto-detecting the default accepted domain via `Get-AcceptedDomain`.
- Fixed cross-platform XML export (`[System.IO.Path]::GetTempPath()`) and corrected the printed export filename.
- Added `-ExportPath`, `-SkipExport`, `-SkipWhatIf`, `-NoPrompt`, and `-PassThru` parameters for headless and pipeline use.
- Hardened with `Set-StrictMode -Version 3.0`, UTF-8 with BOM encoding, and 0 PSScriptAnalyzer findings (down from 297).
