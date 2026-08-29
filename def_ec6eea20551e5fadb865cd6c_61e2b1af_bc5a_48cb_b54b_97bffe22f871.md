# Definition: Vijaya- Private Endpoint Connections On Batch Accounts Should Be Enabled

## DEFINITION OVERVIEW

### Definition Details

| Property | Value | 
| :--------- | :------ |
| Display Name | **Vijaya- Private endpoint connections on Batch accounts should be enabled** | 
| Name | ec6eea20551e5fadb865cd6c | 
| Id | `/subscriptions/61e2b1af-bc5a-48cb-b54b-97bffe22f871/providers/Microsoft.Authorization/policyDefinitions/ec6eea20551e5fadb865cd6c` | 
| Type | Custom | 
| Description | Private endpoint connections allow secure communication by enabling private connectivity to Batch accounts without a need for public IP addresses at the source or destination. Learn more about private endpoints in Batch at https://docs.microsoft.com/azure/batch/private-connectivity. | 
| Version | 1.0.0 | 
| Mode | Indexed | 
| Effects | `AuditIfNotExists`, `Disabled` | 
| Default Effect | `AuditIfNotExists` | 
| In Use | ``TRUE`` | 


### Definition Metadata

<details>

<summary>Click to expand</summary>

<table>
  <tr>
    <th>category</th>
    <td>Batch</td>
  </tr>
  <tr>
    <th>version</th>
    <td>1.0.0</td>
  </tr>
</table>

</details>

## RELATED RESOURCES

### Initiatives

:bookmark: This policy definition is not a member of any policy initiatives.

### Assignments

:bookmark: The following policy assignments are assigning this policy definition directly or related initiatives:

|  Name |  Display Name |  Description |
| :----- | :----- | :----- |
|  [80ba13642a495ac09ee8eecf](assign_80ba13642a495ac09ee8eecf_61e2b1af_bc5a_48cb_b54b_97bffe22f871) | Vijaya- Private endpoint connections on Batch accounts should be enabled |  |


## DEFINITION PARAMETERS

<details>

<summary>Click to expand</summary>

### effect

- **Display Name:** `Effect`
- **Description:** `Enable or disable the execution of the policy`
- **Type:** `String`
- **Allowed Values:** `AuditIfNotExists`, `Disabled`
- **Default Value:** `AuditIfNotExists`



</details>

## RAW POLICY DEFINITION

<details>

<summary>Click to expand</summary>

```json
{
  "name": "ec6eea20551e5fadb865cd6c",
  "properties": {
    "displayName": "Vijaya- Private endpoint connections on Batch accounts should be enabled",
    "description": "Private endpoint connections allow secure communication by enabling private connectivity to Batch accounts without a need for public IP addresses at the source or destination. Learn more about private endpoints in Batch at https://docs.microsoft.com/azure/batch/private-connectivity.",
    "policyType": "Custom",
    "metadata": {
      "category": "Batch",
      "version": "1.0.0"
    },
    "mode": "Indexed",
    "parameters": {
      "effect": {
        "allowedValues": [
          "AuditIfNotExists",
          "Disabled"
        ],
        "defaultValue": "AuditIfNotExists",
        "metadata": {
          "description": "Enable or disable the execution of the policy",
          "displayName": "Effect"
        },
        "type": "String"
      }
    },
    "policyRule": {
      "if": {
        "field": "type",
        "equals": "Microsoft.Batch/batchAccounts"
      },
      "then": {
        "effect": "[parameters('effect')]",
        "details": {
          "type": "Microsoft.Batch/batchAccounts/privateEndpointConnections",
          "existenceCondition": {
            "field": "Microsoft.Batch/batchAccounts/privateEndpointConnections/privateLinkServiceConnectionState.status",
            "equals": "Approved"
          }
        }
      }
    }
  },
  "id": "/subscriptions/61e2b1af-bc5a-48cb-b54b-97bffe22f871/providers/Microsoft.Authorization/policyDefinitions/ec6eea20551e5fadb865cd6c"
}

```


</details>


