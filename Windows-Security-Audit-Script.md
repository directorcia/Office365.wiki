This guide explains how to run, configure, and interpret the Windows security audit script `win10-def-get.ps1`. The script collects Microsoft Defender, Attack Surface Reduction (ASR), and platform security posture, and can export results in multiple formats for reporting and automation.

## Prerequisites
- Windows 10/11 with PowerShell 5.1+ or PowerShell 7+
- Local user permissions:
  - Standard user works for most checks
  - Administrator recommended for full coverage (e.g., PCR7 binding, SMB shares)
- Microsoft Defender cmdlets available (`Defender` features enabled)

## Quick Start
Run from the script folder:

```powershell
# Plain, human-readable output
pwsh -File .\win10-def-get.ps1 -OutputMode Plain

# Default console output
pwsh -File .\win10-def-get.ps1
```

## Parameters
- `-OutputMode <Console|Plain|Object|Json|Csv|Html|Xml>`: Choose how results are presented or exported.
- `-OutputPath <path>`: When using `Json|Csv|Html|Xml`, write the report to this path. Defaults to current directory with a timestamped filename where applicable.
- `-IncludeRaw`: Include raw Defender objects (preferences, versions) in the structured result.
- `-Quiet`: Reduce progress and informational messages.
- `-SkipSlowChecks` (alias: `-Fast`): Skip known slow operations (Windows Update history, DISM Hyper‑V query, SMB share enumeration).

Examples:
```powershell
# JSON export
pwsh -File .\win10-def-get.ps1 -OutputMode Json -OutputPath .\defender-status.json

# CSV export (flattened key/value list)
pwsh -File .\win10-def-get.ps1 -OutputMode Csv -OutputPath .\defender-report.csv

# HTML export
pwsh -File .\win10-def-get.ps1 -OutputMode Html -OutputPath .\defender-report.html

# Fast mode for quick checks
pwsh -File .\win10-def-get.ps1 -Fast -OutputMode Plain
```

## What the Script Checks
- Defender core features: real-time protection, behavior monitoring, IOAV, PUA, cloud protection, sample submission, threat/quarantine counts, intelligence channel
- ASR rules: Uses human-readable rule descriptions and normalized rule states (Enabled/Disabled/Audit)
- Advanced Defender features:
  - EDR in Block Mode: Reads `EDRInBlockMode` with MDE onboarding detection; reports `Not Applicable` if not onboarded
  - Tamper Protection: Reads `IsTamperProtected` with registry fallback
- Platform and hardware security: Secure Boot, BIOS mode (UEFI/Legacy), TPM status, PCR7 binding, TCG log availability
- Virtualization and Hyper‑V: Feature state via CIM (with DISM fallback), Hypervisor presence, VBS/Device Guard signals
- System & compliance:
  - OS info, UAC level, Remote Desktop, local admin accounts
  - Windows Update (last installed) — skipped in `-Fast`
  - SMB shares (non-admin) — skipped in `-Fast`

## Output Modes
- `Console` (default): Colorized, sectioned output for terminals that support color
- `Plain`: Minimal, readable text without color
- `Object`: Returns a rich PowerShell object for scripting
- `Json`: Writes a JSON document with nested sections
- `Csv`: Writes a flattened list of key/value rows grouped by section
- `Html`: Writes a simple report with tables and status coloring
- `Xml`: Writes serialized object via `Export-Clixml`

## Performance and UX
- The script emits progress for longer operations unless `-Quiet` is used:
  - Windows Update history (10–30 seconds typical)
  - Hyper‑V feature check via DISM (on some systems)
  - SMB share enumeration
- Use `-Fast`/`-SkipSlowChecks` to skip the above; outputs will show `(Skipped in Fast mode)` where relevant.

## Status Mapping
- Good: Desired/secure state (e.g., features enabled)
- Warn: Potentially risky state (e.g., features disabled)
- Neutral: Informational or not applicable (e.g., feature not onboarded)

## Common Interpretations
- EDR in Block Mode: `Enabled` requires MDE onboarding and feature active; `Not Applicable` means MDE not onboarded
- Tamper Protection: `Enabled` recommended; `Disabled` should be reviewed
- Hyper‑V Feature: `Not Applicable` on systems where Hyper‑V isn’t available; `Hypervisor Present: Yes` confirms a running hypervisor

## Troubleshooting
- Run PowerShell as Administrator for the most complete results
- If some values show `Unknown`, ensure:
  - Microsoft Defender services and cmdlets are available
  - You have sufficient privileges
  - For EDR in Block Mode, verify MDE onboarding status in `HKLM:\SOFTWARE\Microsoft\Windows Advanced Threat Protection\Status`

## Change Log (highlights)
- Added `-Fast`/`-SkipSlowChecks` to skip time‑consuming checks
- Improved Hyper‑V detection (CIM first, DISM fallback), plus Hypervisor presence line
- Replaced ASR GUIDs with rule descriptions; normalized ASR states
- Corrected EDR in Block Mode and Tamper Protection detection with resilient fallbacks
- Added multi-format exports (Csv, Html, Xml) and fixed object flattening for CSV

## License / Usage
This repository is provided as-is. Review and test in your environment before use in production.