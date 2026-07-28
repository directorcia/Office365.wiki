# Entra ID application provisioning and user re-enable script

## Overview

This document explains the operation and execution of the PowerShell script [eid-resetapp-set-direct.ps1](eid-resetapp-set-direct.ps1).

The script performs two related tasks:

1. It provisions or updates a Microsoft Entra application by calling the Microsoft Graph REST API directly.
2. Optionally, it can re-enable a specific disabled user by either UPN or object ID.

The script uses an interactive device-code sign-in flow, so it does not depend on Azure CLI.

## What the script does

At a high level, the script performs the following actions:

1. Starts an interactive Microsoft sign-in experience through the Microsoft Entra device-code flow.
2. Acquires an access token for Microsoft Graph.
3. Decodes the tenant identifier from the token.
4. Searches for an existing Entra application with the requested display name.
5. Prompts for confirmation before making any tenant-changing changes.
6. Creates or updates the application.
7. Adds a client secret.
8. Ensures a service principal exists.
9. Applies a set of Microsoft Graph permissions.
10. Optionally looks up and re-enables a specific user account.
11. Outputs a summary and optionally copies the admin-consent URL to the clipboard.

## Prerequisites

Before running the script, ensure the following are available:

- PowerShell 7 or later
- A browser available on the machine where the script is run
- Permission to create or update applications and service principals in the target tenant
- Permission to re-enable users, if using the re-enable function
- Access to Microsoft Graph with the required delegated permissions

## Parameters

The script accepts the following parameters:

- AppName: The display name of the Entra application to create or update. If omitted, the script uses the default name "Reset-Operations-App".
- Force: Skips the confirmation prompt and proceeds immediately.
- SkipConsentUrl: Prevents the script from copying the admin-consent URL to the clipboard.
- TenantId: The tenant identifier or "organizations". The default is "organizations".
- UserPrincipalName: The UPN of the user to re-enable. Used with -ReEnableUser.
- UserObjectId: The object ID of the user to re-enable. Used with -ReEnableUser.
- ReEnableUser: When supplied, the script will attempt to re-enable the specified user after the app provisioning steps.

Examples:

```powershell
.\eid-resetapp-set-direct.ps1 -AppName "MyApp" -Force
```

```powershell
.\eid-resetapp-set-direct.ps1 -AppName "MyApp" -ReEnableUser -UserPrincipalName "user@contoso.com"
```

```powershell
.\eid-resetapp-set-direct.ps1 -AppName "MyApp" -ReEnableUser -UserObjectId "00000000-0000-0000-0000-000000000000"
```

## Execution flow

### 1. Parameter setup

The script begins by defining parameters for the app name, confirmation behavior, consent URL handling, tenant selection, and optional user re-enable target.

If no app name is supplied, the script uses a descriptive default name:

```powershell
Reset-Operations-App
```

### 2. Authentication

The script calls a function named Get-GraphAccessToken, which:

- sends a request to the Microsoft Entra device-code endpoint,
- prints the sign-in instructions to the console,
- waits for the user to complete sign-in in a browser,
- and polls for an access token.

This avoids the need for Azure CLI.

### 3. Token handling

Once the token is received, the script stores it in a script-scoped variable and decodes the tenant ID from the token payload. The tenant ID is later used in the consent URL.

### 4. Application lookup

The script searches Microsoft Graph for an application whose displayName matches the requested name.

- If found, it updates the existing application.
- If not found, it creates a new one.

This makes the script repeatable and safer to run more than once.

### 5. Confirmation step

Before any create or update action is performed, the script asks for confirmation unless the -Force switch is supplied.

This is an important safeguard because the provisioning actions change the tenant configuration.

### 6. Application creation or update

The script performs one of two actions:

- If the app exists, it patches the existing application and updates its redirect URI.
- If the app does not exist, it creates a new application with the requested display name.

### 7. Secret creation

After the application object is present, the script adds a client secret by calling the Graph addPassword endpoint.

The value returned by Microsoft Graph is displayed to the operator so it can be copied and stored securely.

### 8. Service principal handling

The script then ensures that a service principal exists for the application. This is often required for consent and permission assignment workflows.

### 9. Permission assignment

The script assigns a set of Microsoft Graph application permissions to the application object. These permissions include broad administrative permissions and should be reviewed carefully before use in production.

### 10. Optional user re-enable flow

When -ReEnableUser is supplied, the script:

- resolves the target user using either -UserPrincipalName or -UserObjectId,
- checks whether the account is already enabled,
- prompts for confirmation before making a change,
- and updates the account to set accountEnabled = true.

### 11. Consent URL output

Finally, the script builds an admin-consent URL and prints it in the output. If consent URL copying is enabled, it also places the URL on the clipboard for convenience.

## Security and operational notes

- The script writes the client secret to the console. Treat it as a sensitive secret and store it securely.
- The script uses broad Graph permissions. Review them before using the script in a production environment.
- The confirmation prompt is a safeguard, but it should not replace proper change management and approval controls.
- Because the script creates or updates tenant resources and can change account state, it should be used only by authorized administrators.

## Example run

```powershell
.\eid-resetapp-set-direct.ps1 -AppName "MyResetApp" -ReEnableUser -UserPrincipalName "user@contoso.com"
```

The script will:

1. prompt for browser-based sign-in,
2. create or update the application,
3. re-enable the specified user if needed,
4. display the client secret,
5. and provide the admin-consent URL.

## Troubleshooting

If the script fails during authentication:

- confirm that the browser sign-in completes successfully,
- verify that the account has permission to access the target tenant,
- and ensure the tenant identifier is correct.

If the script fails during Graph operations:

- confirm that the account has the required administrative privileges,
- verify that the application creation and permission assignment limits in the tenant allow the action,
- and review the error output carefully.
