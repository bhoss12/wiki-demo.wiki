# Definition: Guest Accounts With Write Permissions On Azure Resources Should Be Removed

## DEFINITION OVERVIEW

### Definition Details

| Property | Value | 
| :--------- | :------ |
| Display Name | **Guest accounts with write permissions on Azure resources should be removed** | 
| Name | 94e1c2ac-cbbe-4cac-a2b5-389c812dee87 | 
| Id | `/providers/Microsoft.Authorization/policyDefinitions/94e1c2ac-cbbe-4cac-a2b5-389c812dee87` | 
| Type | BuiltIn | 
| Description | External accounts with write privileges should be removed from your subscription in order to prevent unmonitored access. | 
| Version | 1.0.0 | 
| Mode | All | 
| Effects | `AuditIfNotExists`, `Disabled` | 
| Default Effect | `AuditIfNotExists` | 
| In Use | ``TRUE`` | 


### Definition Metadata

<details>

<summary>Click to expand</summary>

<table>
  <tr>
    <th>category</th>
    <td>Security Center</td>
  </tr>
  <tr>
    <th>version</th>
    <td>1.0.0</td>
  </tr>
</table>

</details>

## RELATED RESOURCES

### Initiatives

:bookmark: This policy definition is part of the following policy initiatives:

|  Name |  Display Name |  Description |
| :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | Microsoft cloud security benchmark | The Microsoft cloud security benchmark initiative represents the policies and controls implementing security recommendations defined in Microsoft cloud security benchmark, see https://aka.ms/azsecbm. This also serves as the Microsoft Defender for Cloud default policy initiative. You can directly assign this initiative, or manage its policies and compliance results within Microsoft Defender for Cloud. |


### Assignments

:bookmark: The following policy assignments are assigning this policy definition directly or related initiatives:

|  Name |  Display Name |  Description |
| :----- | :----- | :----- |
|  [SecurityCenterBuiltIn](assign_securitycenterbuiltin_61e2b1af_bc5a_48cb_b54b_97bffe22f871) | ASC Default (subscription: 61e2b1af-bc5a-48cb-b54b-97bffe22f871) | This is the default set of policies monitored by Azure Security Center. It was automatically assigned as part of onboarding to Security Center. The default assignment contains only audit policies. For more information please visit https://aka.ms/ascpolicies |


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
  "name": "94e1c2ac-cbbe-4cac-a2b5-389c812dee87",
  "properties": {
    "displayName": "Guest accounts with write permissions on Azure resources should be removed",
    "description": "External accounts with write privileges should be removed from your subscription in order to prevent unmonitored access.",
    "policyType": "BuiltIn",
    "metadata": {
      "category": "Security Center",
      "version": "1.0.0"
    },
    "version": "1.0.0",
    "mode": "All",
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
        "equals": "Microsoft.Resources/subscriptions"
      },
      "then": {
        "effect": "[parameters('effect')]",
        "details": {
          "type": "Microsoft.Security/assessments",
          "name": "0354476c-a12a-4fcc-a79d-f0ab7ffffdbb",
          "existenceCondition": {
            "field": "Microsoft.Security/assessments/status.code",
            "in": [
              "NotApplicable",
              "Healthy"
            ]
          }
        }
      }
    },
    "versions": [
      "1.0.0"
    ]
  },
  "id": "/providers/Microsoft.Authorization/policyDefinitions/94e1c2ac-cbbe-4cac-a2b5-389c812dee87"
}

```


</details>


