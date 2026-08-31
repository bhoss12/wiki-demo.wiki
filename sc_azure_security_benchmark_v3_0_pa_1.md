# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK PA-1

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark PA-1** | 
| Title | PA-1 Separate and limit highly privileged/administrative users | 
| Responsibility | Shared | 
| Category | `Privileged Access` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-privileged-access#pa-1-separate-and-limit-highly-privilegedadministrative-users) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_PA-1` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark PA-1`.

```mermaid
pie title Resources Compliance State
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#428000', 'pie2': '#FF0000', 'pieTitleTextSize': '20px', 'pieStrokeWidth': '1px', 'pieOuterStrokeWidth': '1px', 'pieLegendTextSize': '14px'}}}%%
"Compliant": 1
"Non-Compliant": 3

```

| Compliant |  Non Compliant |  Conflict |  Exempt |  Compliance Rating |
| :----: | :----: | :----: | :----: | :----: |
|  1 | 3 | 0 | 0 | $\color{#FF0000}{\textsf 25\\%  \space (1 \space out \space of \space 4)}$ |


:bulb: **Compliance Rating:**

- $\color{green}{\textsf{Green}}$: = 100%
- $\color{orange}{\textsf{Orange}}$: >= 80%
- $\color{red}{\textsf{Red}}$: < 80%

## RELATED RESOURCES

:bookmark: This policy metadata has been mapped to 4 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `identityDesignateMoreThanOneOwnerMonitoring` | [09024ccc-0c5f-475e-9457-b7c0d9ed487b](def_09024ccc_0c5f_475e_9457_b7c0d9ed487b) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `identityRemoveDeprecatedAccountWithOwnerPermissionsMonitoringNew` | [0cfea604-3201-4e14-88fc-fae4c427a6c5](def_0cfea604_3201_4e14_88fc_fae4c427a6c5) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `identityRemoveExternalAccountWithOwnerPermissionsMonitoringNew` | [339353f6-2387-4a45-abe4-7f529d121046](def_339353f6_2387_4a45_abe4_7f529d121046) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `identityDesignateLessThanOwnersMonitoring` | [4f11b553-d42e-4e3a-89be-32ca364cad4c](def_4f11b553_d42e_4e3a_89be_32ca364cad4c) | TRUE | $\color{#008000}{\textsf 100\\%  \space (1 \space out \space of \space 1)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Ensure you are identifying all high business impact accounts. Limit the number of privileged/administrative accounts in your cloud's control plane, management plane and data/workload plane. 

**Azure Guidance:**
Microsoft Entra ID is Azure's default identity and access management service. The most critical built-in roles in Microsoft Entra ID are Global Administrator and Privileged Role Administrator, because users assigned to these two roles can delegate administrator roles. With these privileges, users can directly or indirectly read and modify every resource in your Azure environment:
- Global Administrator / Company Administrator: Users with this role have access to all administrative features in Microsoft Entra ID, as well as services that use Microsoft Entra identities.
- Privileged Role Administrator: Users with this role can manage role assignments in Microsoft Entra ID, as well as within Microsoft Entra Privileged Identity Management (PIM). In addition, this role allows management of all aspects of PIM and administrative units.

Outside of the Microsoft Entra ID, Azure has built-in roles that can be critical for privileged access at the resource level.
- Owner: Grants full access to manage all resources, including the ability to assign roles in Azure RBAC.
- Contributor: Grants full access to manage all resources, but does not allow you to assign roles in Azure RBAC, manage assignments in Azure Blueprints, or share image galleries.
- User Access Administrator: Lets you manage user access to Azure resources.
Note: You may have other critical roles that need to be governed if you use custom roles in the Microsoft Entra ID level or resource level with certain privileged permissions assigned. 

Ensure that you also restrict privileged accounts in other management, identity, and security systems that have administrative access to your business-critical assets, such as Active Directory Domain Controllers (DCs), security tools, and system management tools with agents installed on business critical systems. Attackers who compromise these management and security systems can immediately weaponize them to compromise business critical assets.

**Implementation and additional context:**
Administrator role permissions in Microsoft Entra ID: 
https://docs.microsoft.com/azure/active-directory/users-groups-roles/directory-assign-admin-roles

Use Azure Privileged Identity Management security alerts: 
https://docs.microsoft.com/azure/active-directory/privileged-identity-management/pim-how-to-configure-security-alerts

Securing privileged access for hybrid and cloud deployments in Microsoft Entra ID: 
https://docs.microsoft.com/azure/active-directory/users-groups-roles/directory-admin-roles-secure


