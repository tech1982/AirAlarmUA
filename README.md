# AirAlarmUA Logic App Documentation

## Overview

`airalarmua-to-teams-status` is an Azure Logic App in resource group `AirAlarmUA` that updates a Microsoft Teams user's presence and status message when an air alarm event is received for Kyiv, Ukraine.

The workflow uses:

- An HTTP request trigger
- A system-assigned managed identity
- Microsoft Graph HTTP calls authenticated with that managed identity

Current exported resource details:

- Logic App name: `airalarmua-to-teams-status`
- Resource group: `AirAlarmUA`
- Subscription ID: `e2668da5-33b1-4212-992d-5f08925030ab`
- Azure region: `germanywestcentral`
- State at export time: `Disabled`
- Managed identity type: `SystemAssigned`

## What The Workflow Does

The Logic App accepts an HTTP payload with these fields:

- `alarmType`
- `createdAt`
- `regionId`
- `status`

The workflow currently has these built-in configuration values:

- Target region code: `31` (Kyiv)
- Working hours start: `12` UTC
- Working hours end: `21` UTC
- Target Teams user object ID: `ee348451-b758-4394-8823-336bb9ac8e2a`
- Alarm group name variable: `Alarms in UA` (currently not used in any action)

Behavior:

1. The HTTP trigger receives an alarm event.
2. The workflow checks whether `regionId` matches `31`.
3. If the region is not Kyiv, the workflow does nothing meaningful.
4. If the region is Kyiv and `status` is `Activate`:
   - It sets the Teams status message for the target user.
   - It sets the Teams preferred presence to `Busy`.
5. If the region is Kyiv and `status` is not `Activate`:
   - It treats the event as alarm ended.
   - If `createdAt` falls within working hours, it:
     - Sets a closing status message.
     - Clears the preferred presence.
   - If outside working hours, it:
     - Sets a closing status message.
     - Sets preferred presence to `Away`.

## Mermaid Azure Logic App Flow

```mermaid
flowchart TD
    A[HTTP Request Trigger<br/>alarmType, createdAt, regionId, status] --> B[Initialize Variables<br/>RegionCode=31<br/>WorkHours=12-21 UTC<br/>Target User ID]
    B --> C{regionId == 31?}
    C -- No --> D[No action]
    C -- Yes --> E{status == Activate?}

    E -- Yes --> F[Set Teams Status Message<br/>Graph setStatusMessage]
    F --> G[Set Teams Presence Busy<br/>Graph setUserPreferredPresence]

    E -- No --> H{createdAt within<br/>working hours?}
    H -- Yes --> I[Set Alarm Over Status Message]
    I --> J[Clear Preferred Presence<br/>Graph clearUserPreferredPresence]

    H -- No --> K[Set Alarm Over Status Message]
    K --> L[Set Presence Away<br/>Graph setUserPreferredPresence]

    M[System-Assigned Managed Identity] -.authenticates.-> F
    M -.authenticates.-> G
    M -.authenticates.-> I
    M -.authenticates.-> J
    M -.authenticates.-> K
    M -.authenticates.-> L
```

## Microsoft Graph Calls Used

The workflow uses managed identity authentication for these endpoints:

- `POST /users/{id}/presence/setUserPreferredPresence`
- `POST /users/{id}/presence/clearUserPreferredPresence`
- `POST /users/{id}/presence/setStatusMessage`

Notes:

- The activate path currently uses the Graph `beta` endpoint for `setStatusMessage`.
- The deactivate paths use `v1.0` for `setStatusMessage`.
- The workflow uses a hardcoded user object ID, not a dynamic group lookup.

## Required Azure And Entra Permissions

### Required for the Logic App identity

The current managed identity has this Microsoft Graph application permission assigned:

- `Presence.ReadWrite.All`

That permission is the one this workflow needs for the presence and status message operations it performs.

### Likely not required for the current exported workflow

These permissions appear in historical notes, but they are not required by the workflow as currently exported:

- `Group.Read.All`
- `User.Read.All`

Reason:

- The workflow does not query group membership.
- The workflow does not look up users dynamically.
- The target user object ID is already hardcoded in `AlarmGroupMemberID`.

### Required operator access

To deploy or repair this setup, the operator typically needs:

- Azure access to the Logic App resource
- Permission to enable or disable the Logic App managed identity
- Permission in Microsoft Entra ID to grant Microsoft Graph application roles to the managed identity service principal

## Current Identity Notes

Do not rely on old hardcoded managed identity object IDs from screenshots or previous scripts.

Managed identities can be recreated, which changes the service principal object ID. Always look up the current principal ID from Azure before assigning permissions.

At export time, the Logic App resource reported this managed identity principal ID:

- `0ee06f6d-4240-4e00-8c9f-1f38afceee28`

## Setup And Verification With Azure CLI

### 1. Sign in and select the subscription

```bash
az login
az account set --subscription e2668da5-33b1-4212-992d-5f08925030ab
```

### 2. Confirm the Logic App exists

```bash
az logic workflow show \
  --resource-group AirAlarmUA \
  --name airalarmua-to-teams-status \
  --subscription e2668da5-33b1-4212-992d-5f08925030ab \
  -o json
```

### 3. Get the current managed identity principal ID

```bash
LOGIC_APP_NAME="airalarmua-to-teams-status"
RESOURCE_GROUP="AirAlarmUA"
SUBSCRIPTION_ID="e2668da5-33b1-4212-992d-5f08925030ab"

SP_ID=$(az resource list \
  --resource-group "$RESOURCE_GROUP" \
  --subscription "$SUBSCRIPTION_ID" \
  --name "$LOGIC_APP_NAME" \
  --resource-type Microsoft.Logic/workflows \
  --query "[0].identity.principalId" \
  --output tsv)

echo "$SP_ID"
```

### 4. Resolve the Microsoft Graph app role ID for `Presence.ReadWrite.All`

```bash
GRAPH_RESOURCE_ID=$(az ad sp show \
  --id 00000003-0000-0000-c000-000000000000 \
  --query id \
  --output tsv)

APP_ROLE_ID=$(az ad sp show \
  --id 00000003-0000-0000-c000-000000000000 \
  --query "appRoles[?value=='Presence.ReadWrite.All' && contains(allowedMemberTypes, 'Application')].id | [0]" \
  --output tsv)

echo "$GRAPH_RESOURCE_ID"
echo "$APP_ROLE_ID"
```

### 5. Assign the Graph app role to the managed identity

```bash
az rest \
  --method post \
  --uri "https://graph.microsoft.com/v1.0/servicePrincipals/$SP_ID/appRoleAssignments" \
  --body "{\"principalId\":\"$SP_ID\",\"resourceId\":\"$GRAPH_RESOURCE_ID\",\"appRoleId\":\"$APP_ROLE_ID\"}" \
  --headers "Content-Type=application/json"
```

### 6. Verify the assigned Graph roles

```bash
az rest \
  --method get \
  --uri "https://graph.microsoft.com/v1.0/servicePrincipals/$SP_ID/appRoleAssignments" \
  --output json
```

## Trigger Payload

Expected request body:

```json
{
  "alarmType": "Air",
  "createdAt": "2026-04-17T15:30:00Z",
  "regionId": "31",
  "status": "Activate"
}
```

Important details:

- `regionId` is treated as the Kyiv filter and should match `31`
- `status` is expected to be `Activate` for alarm start
- Any non-`Activate` value currently follows the alarm-ended path

## Operational Notes

### Status message content

When an alarm is active, the workflow sets a status message similar to:

`Auto-Response: Due to an ongoing {alarmType} alarm in my current location, Kyiv, Ukraine, there may be delays in my responses. Your patience is appreciated.`

When an alarm ends, the workflow sets:

`{alarmType} alarm is over.`

### Presence behavior

- Active alarm: `Busy`
- Alarm ended during working hours: clear preferred presence
- Alarm ended outside working hours: set presence to `Away`

### Current limitations

- Only one hardcoded Teams user is updated
- Only Kyiv region is handled
- The `AlarmGroupName` and `AlarmGroupID` variables are not currently used
- Non-Kyiv events do not produce a useful audit action
- The Logic App was exported in `Disabled` state, so it must be enabled before it can process requests

## Security Requirements And Recommendations

### 1. Treat the workflow callback URL as a secret

The manual HTTP trigger URL contains a signature token. Anyone with that full URL can invoke the workflow. Store it like a secret and rotate/regenerate it if it has been shared too broadly.

### 2. Prefer managed identity over client secrets

This Logic App already uses managed identity for Microsoft Graph calls. That is the correct design for this workflow. A separate app registration and client secret should not be required for the exported workflow.

### 3. Rotate any exposed client secret

If the sample client secret shared in earlier notes is real, rotate or delete it immediately and remove it from any scripts, notes, chat logs, or repositories.

### 4. Keep Graph permissions minimal

Only grant the Graph application role the workflow actually needs. Based on the current definition, `Presence.ReadWrite.All` is the relevant permission.

## Suggested Improvements

- Replace the hardcoded target user ID with a parameter or Key Vault-backed configuration
- Move region code and working hours into workflow parameters instead of embedded variables
- Standardize on Graph `v1.0` if the required status message API supports the exact behavior you want
- Add monitoring and alerting for failed Graph calls
- Add request validation or an upstream authentication layer in front of the HTTP trigger
- Document who owns the target Teams account and who approves status automation changes

## Files In This Folder

- `airalarmua-to-teams-status.workflow.json`: exported Azure Logic App resource
- `README.md`: this documentation
