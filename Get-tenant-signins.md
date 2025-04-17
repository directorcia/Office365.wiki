#Script Overview

The `graph-signins-get.ps1` script is designed to retrieve and report on user sign-in activities from a Microsoft 365 tenant using the Microsoft Graph API. Below is a comprehensive explanation of its operation.

---

## Purpose

This script retrieves sign-in logs from Microsoft 365 to help administrators:

- Monitor authentication activities  
- Track which applications are being used to access the tenant  
- Identify potentially suspicious sign-in patterns  
- Audit user access to cloud resources  

---

## Script Parameters

The script accepts five optional parameters:

- `-debug`: Enables debug logging to a text file  
- `-csv`: Exports the results to a CSV file  
- `-prompt`: Enables interactive prompts for user confirmation during execution  
- `-maxPages`: Limits the number of result pages retrieved (default: 10)  
- `-allPages`: Overrides the page limit to retrieve all available data  

---

## Execution Flow

### 1. Initialization and Setup

- Sets up color variables for different types of messages (system, process, error, warning)  
- Configures the output file path for CSV export  
- If the `-debug` parameter is specified, starts a transcript to log all script activity  

### 2. Microsoft Graph Authentication

- Displays a welcome message  
- Connects to Microsoft Graph API using the `Connect-MgGraph` cmdlet  
- Requests the necessary permissions:  
  - `AuditLog.Read.All`: Required to read sign-in logs  
  - `Directory.Read.All`: Required to access directory information  
- Retrieves and displays the connected account information  
- If the `-prompt` parameter is specified, asks the user to confirm if the connected account is correct  

### 3. Retry Logic Implementation

- Defines a helper function `Invoke-WithRetry` that implements exponential backoff  
- Retries failed operations up to 3 times with increasing wait periods  
- Follows Azure best practices for handling transient network errors  

### 4. Performance Measurement

- Starts a timer to measure overall execution time  
- Uses additional timers to measure individual page retrieval times  

### 5. Data Retrieval with Pagination

- Constructs the Graph API URL for retrieving sign-in logs  
- Selects specific fields to improve performance:
  - `clientAppUsed`: The application used for authentication  
  - `ipAddress`: The IP address of the client  
  - `isInteractive`: Whether the sign-in was interactive or automated  
  - `userPrincipalName`: The user's email address  
  - `createdDateTime`: When the sign-in occurred  
- Implements pagination:
  - Retrieves 100 records per page  
  - Processes each page in a loop  
  - Uses the `@odata.nextLink` value to get the next page  
- Includes page limiting functionality:
  - By default, retrieves only 10 pages  
  - Can be expanded with `-maxPages`  
  - Can retrieve all data with `-allPages`  

### 6. Error Handling

- Implements robust error handling using `try-catch` blocks  
- Displays meaningful error messages for API failures  
- Exits gracefully when errors cannot be recovered from  

### 7. Data Processing

- Creates custom PowerShell objects for each sign-in record  
- For large datasets (over 1000 records), processes data in batches  
- Uses a batch size of up to 5000 records  

### 8. Results Display and Export

- Formats and displays the sign-in data as a table in the console  
- If the `-csv` parameter is specified, exports the data to a CSV file  
- Displays total execution time and number of records retrieved  

### 9. Cleanup

- Displays a completion message  
- If the `-debug` parameter was specified, stops the transcript logging  

---

## Performance Optimizations

The script includes several optimizations:

- **Selective Field Retrieval**: Only requests specific fields from the API  
- **Pagination**: Retrieves data in manageable chunks  
- **Exponential Backoff**: Retry logic for transient failures  
- **Batch Processing**: Processes large datasets in batches  
- **Execution Timing**: Measures and reports performance metrics  

---

## Use Cases

This script is useful for:

- Security auditing and compliance reporting  
- Investigating suspicious sign-in activities  
- Monitoring application usage patterns  
- Generating reports for management or compliance purposes  

---

## Conclusion

The `graph-signins-get.ps1` script is a robust tool for retrieving and analyzing sign-in activities in a Microsoft 365 tenant. It follows Azure best practices for API interaction, error handling, and performance optimization. The script provides administrators with valuable insights into authentication activities while being mindful of performance and resource constraints.
