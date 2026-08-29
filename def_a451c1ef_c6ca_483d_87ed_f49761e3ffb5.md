# Definition: Audit Usage Of Custom Rbac Roles

## DEFINITION OVERVIEW

### Definition Details

| Property | Value | 
| :--------- | :------ |
| Display Name | **Audit usage of custom RBAC roles** | 
| Name | a451c1ef-c6ca-483d-87ed-f49761e3ffb5 | 
| Id | `/providers/Microsoft.Authorization/policyDefinitions/a451c1ef-c6ca-483d-87ed-f49761e3ffb5` | 
| Type | BuiltIn | 
| Description | Audit built-in roles such as 'Owner, Contributer, Reader' instead of custom RBAC roles, which are error prone. Using custom roles is treated as an exception and requires a rigorous review and threat modeling | 
| Version | 1.0.1 | 
| Mode | All | 
| Effects | `Audit`, `Disabled` | 
| Default Effect | `Audit` | 
| In Use | ``TRUE`` | 


### Definition Metadata

<details>

<summary>Click to expand</summary>

<table>
  <tr>
    <th>category</th>
    <td>General</td>
  </tr>
  <tr>
    <th>version</th>
    <td>1.0.1</td>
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
- **Allowed Values:** `Audit`, `Disabled`
- **Default Value:** `Audit`



</details>

## RAW POLICY DEFINITION

<details>

<summary>Click to expand</summary>

```json
{
  "name": "a451c1ef-c6ca-483d-87ed-f49761e3ffb5",
  "properties": {
    "displayName": "Audit usage of custom RBAC roles",
    "description": "Audit built-in roles such as 'Owner, Contributer, Reader' instead of custom RBAC roles, which are error prone. Using custom roles is treated as an exception and requires a rigorous review and threat modeling",
    "policyType": "BuiltIn",
    "metadata": {
      "category": "General",
      "version": "1.0.1"
    },
    "version": "1.0.1",
    "mode": "All",
    "parameters": {
      "effect": {
        "allowedValues": [
          "Audit",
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
            "equals": "Microsoft.Authorization/roleDefinitions"
          },
          {
            "field": "Microsoft.Authorization/roleDefinitions/type",
            "equals": "CustomRole"
          }
        ]
      },
      "then": {
        "effect": "[parameters('effect')]"
      }
    },
    "versions": [
      "1.0.1"
    ]
  },
  "id": "/providers/Microsoft.Authorization/policyDefinitions/a451c1ef-c6ca-483d-87ed-f49761e3ffb5"
}

```


</details>


