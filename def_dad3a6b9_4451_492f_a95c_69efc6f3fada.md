# Definition: [Preview]: Azure Stack Hci Servers Should Have Consistently Enforced Application Control Policies

## DEFINITION OVERVIEW

### Definition Details

| Property | Value | 
| :--------- | :------ |
| Display Name | **[Preview]: Azure Stack HCI servers should have consistently enforced application control policies** | 
| Name | dad3a6b9-4451-492f-a95c-69efc6f3fada | 
| Id | `/providers/Microsoft.Authorization/policyDefinitions/dad3a6b9-4451-492f-a95c-69efc6f3fada` | 
| Type | BuiltIn | 
| Description | At a minimum, apply the Microsoft WDAC base policy in enforced mode on all Azure Stack HCI servers. Applied Windows Defender Application Control (WDAC) policies must be consistent across servers in the same cluster. | 
| Version | 1.0.0-preview | 
| Mode | Indexed | 
| Effects | `Audit`, `Disabled`, `AuditIfNotExists` | 
| Default Effect | `AuditIfNotExists` | 
| In Use | ``TRUE`` | 


### Definition Metadata

<details>

<summary>Click to expand</summary>

<table>
  <tr>
    <th>category</th>
    <td>Stack HCI</td>
  </tr>
  <tr>
    <th>preview</th>
    <td>True</td>
  </tr>
  <tr>
    <th>version</th>
    <td>1.0.0-preview</td>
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
- **Allowed Values:** `Audit`, `Disabled`, `AuditIfNotExists`
- **Default Value:** `AuditIfNotExists`



</details>

## RAW POLICY DEFINITION

<details>

<summary>Click to expand</summary>

```json
{
  "name": "dad3a6b9-4451-492f-a95c-69efc6f3fada",
  "properties": {
    "displayName": "[Preview]: Azure Stack HCI servers should have consistently enforced application control policies",
    "description": "At a minimum, apply the Microsoft WDAC base policy in enforced mode on all Azure Stack HCI servers. Applied Windows Defender Application Control (WDAC) policies must be consistent across servers in the same cluster.",
    "policyType": "BuiltIn",
    "metadata": {
      "category": "Stack HCI",
      "preview": true,
      "version": "1.0.0-preview"
    },
    "version": "1.0.0-preview",
    "mode": "Indexed",
    "parameters": {
      "effect": {
        "allowedValues": [
          "Audit",
          "Disabled",
          "AuditIfNotExists"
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
        "allOf": [
          {
            "field": "type",
            "equals": "Microsoft.AzureStackHCI/clusters"
          },
          {
            "field": "Microsoft.AzureStackHCI/clusters/reportedProperties.clusterVersion",
            "greater": "10.0.20350"
          }
        ]
      },
      "then": {
        "effect": "[parameters('effect')]",
        "details": {
          "type": "Microsoft.AzureStackHCI/clusters/securitySettings",
          "existenceCondition": {
            "allOf": [
              {
                "field": "Microsoft.AzureStackHCI/clusters/securitySettings/securityComplianceStatus.wdacCompliance",
                "in": [
                  "Compliant",
                  "Pending"
                ]
              }
            ]
          }
        }
      }
    },
    "versions": [
      "1.0.0-preview"
    ]
  },
  "id": "/providers/Microsoft.Authorization/policyDefinitions/dad3a6b9-4451-492f-a95c-69efc6f3fada"
}

```


</details>


