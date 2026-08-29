# Definition: Azure Machine Learning Workspaces Should Be Encrypted With A Customer-Managed Key

## DEFINITION OVERVIEW

### Definition Details

| Property | Value | 
| :--------- | :------ |
| Display Name | **Azure Machine Learning workspaces should be encrypted with a customer-managed key** | 
| Name | ba769a63-b8cc-4b2d-abf6-ac33c7204be8 | 
| Id | `/providers/Microsoft.Authorization/policyDefinitions/ba769a63-b8cc-4b2d-abf6-ac33c7204be8` | 
| Type | BuiltIn | 
| Description | Manage encryption at rest of Azure Machine Learning workspace data with customer-managed keys. By default, customer data is encrypted with service-managed keys, but customer-managed keys are commonly required to meet regulatory compliance standards. Customer-managed keys enable the data to be encrypted with an Azure Key Vault key created and owned by you. You have full control and responsibility for the key lifecycle, including rotation and management. Learn more at https://aka.ms/azureml-workspaces-cmk. | 
| Version | 1.1.0 | 
| Mode | Indexed | 
| Effects | `Audit`, `Deny`, `Disabled` | 
| Default Effect | `Audit` | 
| In Use | ``TRUE`` | 


### Definition Metadata

<details>

<summary>Click to expand</summary>

<table>
  <tr>
    <th>category</th>
    <td>Machine Learning</td>
  </tr>
  <tr>
    <th>version</th>
    <td>1.1.0</td>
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
- **Allowed Values:** `Audit`, `Deny`, `Disabled`
- **Default Value:** `Audit`



</details>

## RAW POLICY DEFINITION

<details>

<summary>Click to expand</summary>

```json
{
  "name": "ba769a63-b8cc-4b2d-abf6-ac33c7204be8",
  "properties": {
    "displayName": "Azure Machine Learning workspaces should be encrypted with a customer-managed key",
    "description": "Manage encryption at rest of Azure Machine Learning workspace data with customer-managed keys. By default, customer data is encrypted with service-managed keys, but customer-managed keys are commonly required to meet regulatory compliance standards. Customer-managed keys enable the data to be encrypted with an Azure Key Vault key created and owned by you. You have full control and responsibility for the key lifecycle, including rotation and management. Learn more at https://aka.ms/azureml-workspaces-cmk.",
    "policyType": "BuiltIn",
    "metadata": {
      "category": "Machine Learning",
      "version": "1.1.0"
    },
    "version": "1.1.0",
    "mode": "Indexed",
    "parameters": {
      "effect": {
        "allowedValues": [
          "Audit",
          "Deny",
          "Disabled"
        ],
        "defaultValue": "Audit",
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
            "equals": "Microsoft.MachineLearningServices/workspaces"
          },
          {
            "not": {
              "field": "kind",
              "equals": "project"
            }
          },
          {
            "not": {
              "field": "Microsoft.MachineLearningServices/workspaces/encryption.status",
              "equals": "enabled"
            }
          }
        ]
      },
      "then": {
        "effect": "[parameters('effect')]"
      }
    },
    "versions": [
      "1.1.0",
      "1.0.3"
    ]
  },
  "id": "/providers/Microsoft.Authorization/policyDefinitions/ba769a63-b8cc-4b2d-abf6-ac33c7204be8"
}

```


</details>


