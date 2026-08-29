# Definition: Mysql Servers Should Use Customer-Managed Keys To Encrypt Data At Rest

## DEFINITION OVERVIEW

### Definition Details

| Property | Value | 
| :--------- | :------ |
| Display Name | **MySQL servers should use customer-managed keys to encrypt data at rest** | 
| Name | 83cef61d-dbd1-4b20-a4fc-5fbc7da10833 | 
| Id | `/providers/Microsoft.Authorization/policyDefinitions/83cef61d-dbd1-4b20-a4fc-5fbc7da10833` | 
| Type | BuiltIn | 
| Description | Use customer-managed keys to manage the encryption at rest of your MySQL servers. By default, the data is encrypted at rest with service-managed keys, but customer-managed keys are commonly required to meet regulatory compliance standards. Customer-managed keys enable the data to be encrypted with an Azure Key Vault key created and owned by you. You have full control and responsibility for the key lifecycle, including rotation and management. | 
| Version | 1.0.4 | 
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
    <td>SQL</td>
  </tr>
  <tr>
    <th>version</th>
    <td>1.0.4</td>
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
  "name": "83cef61d-dbd1-4b20-a4fc-5fbc7da10833",
  "properties": {
    "displayName": "MySQL servers should use customer-managed keys to encrypt data at rest",
    "description": "Use customer-managed keys to manage the encryption at rest of your MySQL servers. By default, the data is encrypted at rest with service-managed keys, but customer-managed keys are commonly required to meet regulatory compliance standards. Customer-managed keys enable the data to be encrypted with an Azure Key Vault key created and owned by you. You have full control and responsibility for the key lifecycle, including rotation and management.",
    "policyType": "BuiltIn",
    "metadata": {
      "category": "SQL",
      "version": "1.0.4"
    },
    "version": "1.0.4",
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
        "equals": "Microsoft.DBforMySQL/servers"
      },
      "then": {
        "effect": "[parameters('effect')]",
        "details": {
          "type": "Microsoft.DBforMySQL/servers/keys",
          "existenceCondition": {
            "allOf": [
              {
                "field": "Microsoft.DBforMySQL/servers/keys/serverKeyType",
                "equals": "AzureKeyVault"
              },
              {
                "field": "Microsoft.DBforMySQL/servers/keys/uri"
              },
              {
                "field": "Microsoft.DBforMySQL/servers/keys/uri",
                "exists": "true"
              }
            ]
          }
        }
      }
    },
    "versions": [
      "1.0.4"
    ]
  },
  "id": "/providers/Microsoft.Authorization/policyDefinitions/83cef61d-dbd1-4b20-a4fc-5fbc7da10833"
}

```


</details>


