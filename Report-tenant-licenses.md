# Script = graph-licenses-get.ps1
# Microsoft 365 License Retrieval PowerShell Script Documentation

This PowerShell script retrieves and displays information about the licenses available in a Microsoft 365 tenant using the Microsoft Graph API. Below is a detailed explanation of its operation and purpose:

## URL Definition
The script defines the URL for the Microsoft Graph API endpoint to get subscribed SKUs (licenses):  
`https://graph.microsoft.com/beta/subscribedSkus`

---

## Making the Graph Request
1. Prints a message indicating that it is making a request to Microsoft Graph for all licenses.
2. Uses `Invoke-MgGraphRequest` to send a `GET` request to the defined URL, storing the results in the `$results` variable.
3. Catches exceptions if an error occurs during the request:
   - Prints the error message in **red**.
   - Exits the script gracefully.

---

## Processing the Results
1. Initializes an empty array `$licenseSummary` to store license details.
2. Iterates over each item in `$results` to extract and organize license information:
   - Creates a custom object with:
     - **License Part Number** (`skupartnumber`)
     - **Available Licenses** (`prepaidunits.enabled`)
     - **Assigned Licenses** (`consumedunits`)
   - Adds the custom object to the `$licenseSummary` array.

---

## Displaying the License Summary
1. Sorts the `$licenseSummary` array by `skupartnumber`.
2. Selects key properties:
   - License
   - Available
   - Assigned
3. Formats and displays the sorted summary as a table.

---

## Output to CSV
1. If the `$csv` variable is set:
   - Prints a message indicating that data will be output to a CSV file.
   - Exports the `$licenseSummary` array to the specified `$outputFile` in CSV format (without type information).

---

## Finishing Up
1. Prints a message indicating that the script has completed.
2. If the `$debug` variable is set, stops the transcript logging.

---

## Purpose
The script's primary goal is to:
- Connect to Microsoft Graph.
- Retrieve information about the licenses available in a Microsoft 365 tenant.
- Present the data in a user-friendly format, either on-screen or as a CSV file.

---

