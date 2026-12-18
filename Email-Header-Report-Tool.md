## Overview

The Email Header Report Tool is a PowerShell script that analyzes email headers to identify potential spam, phishing, and security concerns in messages processed by Exchange Online and Microsoft 365. This tool provides security administrators and email analysts with a comprehensive report of authentication results, spam filtering decisions, the Received hop chain, and other security-related information embedded in email headers.

## Features

- **RFC 5322 parsing**: Handles folded (multi-line) headers, repeated headers such as Received, CRLF/LF/CR line endings, full .eml files (only the header block is analyzed), UTF-8/UTF-16 files, and RFC 2047 encoded-words in Subject and display names
- **Authentication Analysis**: Evaluates SPF, DKIM (including multiple signatures), DMARC, composite authentication (compauth), ARC, Received-SPF and DKIM-Signature details
- **Spam Filter Analysis**: Examines SCL (Spam Confidence Level), BCL, PCL, X-Forefront-Antispam-Report fields, and mailbox delivery
- **Defender for Office 365 Analysis**: Analyzes Safe Links and Safe Attachments processing results
- **Transport Rule Detection**: Identifies headers that indicate mail flow rule processing
- **Received Hop Chain**: Lists hops in chronological order with sending server, IP address (IPv4 or IPv6), timestamp (UTC) and the delay between hops
- **Risk Assessment**: Provides an overall verdict with color-coded risk indicators
- **Recommendations**: Suggests appropriate actions based on analysis results
- **Multiple output formats**: Console (default), plain text, HTML and JSON. Header content in the HTML report is HTML-encoded, and terminal control characters are removed from output, because email headers are controlled by the sender.

## Requirements

- PowerShell 5.1 or later (Windows PowerShell 5.1, or PowerShell 7+ on Windows, Linux or macOS)
- A text file containing email headers, a saved .eml message, or header text piped to the script

## Usage

```powershell
.\email-header-report.ps1 -HeaderFilePath "C:\path\to\email_header.txt"
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| HeaderFilePath | String | No* | Path to a text file containing raw email headers, or a full .eml file. Positional. Aliases: Path, LiteralPath |
| HeaderText | String | No* | Header text supplied through the pipeline (for example `Get-Content -Raw header.txt \| .\email-header-report.ps1`) |
| ShowDetails | Switch | No | Show additional details and references for each header. The common `-Verbose` parameter has the same effect |
| ShowRawHeaders | Switch | No | Include the raw (unfolded) header values. Implies -ShowDetails |
| OutputFormat | String | No | Console (default), Text, HTML or JSON |
| OutputPath | String | No | Report file path. Required for Text. HTML and JSON default to email-header-report.html / .json in the current directory. A folder is accepted |
| NoBrowser | Switch | No | Do not open the HTML report in the default browser |
| PassThru | Switch | No | Return the analysis result object to the pipeline |

\* Specify -HeaderFilePath or pipe header text.

> **Note (v2.0):** In v1.x the script declared its own `-Verbose` switch. In v2.0 detailed output is enabled with `-ShowDetails` or the built-in common `-Verbose` parameter, so existing commands that use `-Verbose` still show details.

## How to Extract Email Headers

### From Outlook Desktop
1. Open the email message
2. Click File > Properties
3. The headers appear in the "Internet headers" box
4. Select all and copy to a text file

### From Outlook Web App (OWA)
1. Open the email message
2. Click the three dots (⋯) in the top-right corner
3. Select "View message details" or "View > Message details"
4. Copy the headers to a text file

### From Microsoft 365 Security Portal
1. Navigate to the message in quarantine or Explorer view
2. Select the message and view details
3. Find and copy the headers to a text file

You can also save the message as an .eml file and pass it directly with -HeaderFilePath.

## Understanding the Report

The report is divided into several sections:

### Authentication Analysis
Shows the results of email authentication protocols:
- **SPF (Sender Policy Framework)**: Verifies if the sending server is authorized to send email for the domain
- **DKIM (DomainKeys Identified Mail)**: Validates the digital signature attached to the message
- **DMARC (Domain-based Message Authentication, Reporting, and Conformance)**: Evaluates alignment between the sender's domain and the authenticated domain
- **CompAuth**: Microsoft's composite authentication result, including the reason code
- **ARC (Authenticated Received Chain)**: Preserves authentication results across forwarding and mailing lists
- **Received-SPF** and **DKIM-Signature**: Earlier SPF results and signature details (domain, selector, algorithm)

When several Authentication-Results headers are present, the Microsoft 365 result is used where it can be identified.

### Spam Filtering Analysis
Details how Exchange Online Protection and Microsoft 365 evaluated the message:
- **SCL (Spam Confidence Level)**: Score from -1 to 9 indicating spam probability
- **BCL (Bulk Complaint Level)**: Score from 0 to 9 for bulk email
- **Forefront Anti-Spam Report**: Detailed anti-spam processing information (CIP, CTRY, SFV, CAT, SFS, DIR and others)
- **Delivery Destination**: Where the message was delivered (Inbox, Junk, Quarantine, etc.)

### Safe Attachments Analysis
Shows results from Defender for Office 365 attachment scanning:
- **Clean**: No malicious content detected
- **Block**: Malicious content detected and blocked
- **Replace**: Malicious attachment replaced with a placeholder
- **DynamicDelivery**: Attachment analysis performed with temporary placeholder

### Transport Rules Analysis
Lists headers that indicate mail flow rule processing. Most mail flow rules do not stamp a header, so "NO INDICATION" does not prove that no rule was applied.

### General Message Analysis
Provides additional information about the message:
- **Subject, From, Date**
- **Message ID** and **Network Message ID**
- **Return-Path vs From**: Compares the envelope sender with the display sender
- **Reply-To vs From**: Flags a Reply-To domain that differs from the From domain

### Received Hops
Lists each Received header from oldest to newest, showing the sending host, IP address, receiving host, protocol, timestamp in UTC, and the delay since the previous hop. Negative delays usually indicate clock skew between servers. The total transit time is shown when at least two timestamps can be parsed.

### Analysis Summary
Provides an overall verdict based on all factors:
- **High Risk / Spam or Malicious**: Strong indicators of being spam, phishing or malicious
- **Potential Risk / Likely Spam**: Several characteristics of spam or unwanted mail
- **Likely Legitimate**: Message appears to be legitimate based on key checks
- **Mixed Results / Caution Advised**: Some checks passed, others raised concerns

## Interpreting Key Values

### SCL (Spam Confidence Level)
| Value | Meaning | Typical Action |
|-------|---------|----------------|
| -1 | Trusted sender or filtering skipped | Bypasses spam filtering |
| 0-1 | Not spam | Delivered to inbox |
| 2-4 | Low spam probability | Usually delivered to inbox |
| 5-6 | Spam | Usually delivered to junk folder |
| 7-9 | High confidence spam | Quarantined or moved to junk |

### Authentication Results
| Result | Meaning |
|--------|---------|
| Pass | Authentication successful |
| Fail | Authentication failed |
| SoftFail | Weak failure (typically for SPF) |
| Neutral | No policy assertion |
| None | No policy found |
| PermError | Permanent error in policy |
| TempError | Temporary error during lookup |

## Examples

### Legitimate Message Example
```
AUTHENTICATION
--------------
  [SPF] PASS
  [DKIM (example.com)] PASS
  [DMARC] PASS
  [Composite Auth (CompAuth)] PASS

SPAM FILTERING
--------------
  [SCL (Spam Confidence Level)] 1
    Description: Not spam (message determined to be clean by the content filter).

ANALYSIS SUMMARY & RECOMMENDATIONS
----------------------------------
  MESSAGE VERDICT:
  ──────────────────────────────────────────────────
  LIKELY LEGITIMATE
     This message appears to be legitimate based on key checks.
```

### Spam Message Example
```
AUTHENTICATION
--------------
  [SPF] FAIL
  [DKIM (evil.example)] FAIL
  [DMARC] FAIL
  [Composite Auth (CompAuth)] FAIL

SPAM FILTERING
--------------
  [SCL (Spam Confidence Level)] 9
    Description: High confidence spam (typically quarantined or moved to Junk Email).

ANALYSIS SUMMARY & RECOMMENDATIONS
----------------------------------
  MESSAGE VERDICT:
  ──────────────────────────────────────────────────
  HIGH RISK / SPAM OR MALICIOUS
     This message shows strong indicators of being spam, phishing or malicious.
```

### HTML and JSON Reports
```powershell
# HTML report in a subfolder, without opening a browser
.\email-header-report.ps1 -HeaderFilePath .\message.eml -OutputFormat HTML -OutputPath .\reports\message.html -NoBrowser

# JSON for automation, plus the result object
.\email-header-report.ps1 -HeaderFilePath .\header.txt -OutputFormat JSON -OutputPath .\header.json -PassThru

# Plain-text report
.\email-header-report.ps1 -HeaderFilePath .\header.txt -OutputFormat Text -OutputPath .\header-report.txt
```

## Troubleshooting

### Script Errors
- Ensure you're using PowerShell 5.1 or higher
- Verify the header file exists and is readable
- Check that the header file contains valid email headers
- Lines that are not valid header fields are listed under "Parsing warnings" and skipped

### Missing Information
- Some headers might not be present depending on:
  - Email routing path
  - Microsoft 365 subscription level
  - Security features enabled in your tenant
  - Age of the message (older messages might use different headers)

### False Positives/Negatives
- The tool analyzes only what's present in the headers
- It doesn't re-evaluate the message content
- Discrepancies may occur if policies changed after message delivery

## Advanced Usage

### Redirecting Output
You can redirect the console output to a file:
```powershell
.\email-header-report.ps1 -HeaderFilePath "C:\path\to\header.txt" > "report.txt"
```

### Piping Header Text
```powershell
Get-Content -Raw "C:\path\to\header.txt" | .\email-header-report.ps1
Get-Clipboard -Raw | .\email-header-report.ps1 -ShowDetails
```

### Incorporating into Other Scripts
```powershell
$result = & "C:\path\to\email-header-report.ps1" -HeaderFilePath $headerPath -OutputFormat JSON -OutputPath "$headerPath.json" -PassThru
$result.Verdict
$result.SCL
$result.Hops
```

## References

- [Microsoft 365 Security Documentation](https://learn.microsoft.com/en-us/microsoft-365/security/)
- [Exchange Online Protection (EOP)](https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/eop-about)
- [Anti-spam message headers in Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/message-headers-eop-mdo)
- [Spam confidence levels (SCL)](https://learn.microsoft.com/en-us/defender-office-365/anti-spam-spam-confidence-level-scl-about)
- [Bulk Complaint Level (BCL) values](https://learn.microsoft.com/en-us/defender-office-365/anti-spam-bulk-complaint-level-bcl-about)
- [How Microsoft 365 uses SPF](https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/how-office-365-uses-spf-to-prevent-spoofing)
- [How Microsoft 365 uses DKIM](https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/how-office-365-uses-dkim-to-validate-outbound-email)
- [How Microsoft 365 uses DMARC](https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/use-dmarc-to-validate-email)
- [RFC 5322 (Internet Message Format)](https://www.rfc-editor.org/rfc/rfc5322)
- [RFC 7208 (SPF)](https://www.rfc-editor.org/rfc/rfc7208)
- [RFC 6376 (DKIM)](https://www.rfc-editor.org/rfc/rfc6376)
- [RFC 7489 (DMARC)](https://www.rfc-editor.org/rfc/rfc7489)
- [RFC 8601 (Authentication-Results)](https://www.rfc-editor.org/rfc/rfc8601)
- [RFC 8617 (ARC)](https://www.rfc-editor.org/rfc/rfc8617)

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0 | 2026-12-19 | Fixed startup failure on PowerShell 7 caused by a duplicate -Verbose parameter; fixed folded headers (such as Authentication-Results, Received-SPF and DKIM-Signature) not being read; added ARC, multiple DKIM results, Received hop chain with delays, IPv4/IPv6 extraction and encoded-word decoding; added Text, HTML and JSON output with HTML encoding of header content; added pipeline input, -ShowDetails, -OutputFormat, -OutputPath, -NoBrowser and -PassThru; removed Clear-Host and global variables; comment-based help now renders; PSScriptAnalyzer clean |
| 1.1 | 2025-05-27 | Added support for improved DMARC analysis, enhanced result display, and expanded recommendations |
| 1.0 | 2024-04-15 | Initial release |

## License

This script is provided as-is with no warranties. Use at your own risk.
