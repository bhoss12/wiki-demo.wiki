# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK PA-4

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark PA-4** | 
| Title | PA-4 Review and reconcile user access regularly | 
| Responsibility | Shared | 
| Category | `Privileged Access` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-privileged-access#pa-4-review-and-reconcile-user-access-regularly) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_PA-4` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark PA-4`.

```mermaid
pie title Resources Compliance State
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#428000', 'pie2': '#FF0000', 'pieTitleTextSize': '20px', 'pieStrokeWidth': '1px', 'pieOuterStrokeWidth': '1px', 'pieLegendTextSize': '14px'}}}%%
"Compliant": 0
"Non-Compliant": 5

```

| Compliant |  Non Compliant |  Conflict |  Exempt |  Compliance Rating |
| :----: | :----: | :----: | :----: | :----: |
|  0 | 5 | 0 | 0 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 5)}$ |


:bulb: **Compliance Rating:**

- $\color{green}{\textsf{Green}}$: = 100%
- $\color{orange}{\textsf{Orange}}$: >= 80%
- $\color{red}{\textsf{Red}}$: < 80%

## RELATED RESOURCES

:bookmark: This policy metadata has been mapped to 5 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `identityRemoveDeprecatedAccountWithOwnerPermissionsMonitoringNew` | [0cfea604-3201-4e14-88fc-fae4c427a6c5](def_0cfea604_3201_4e14_88fc_fae4c427a6c5) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `identityRemoveDeprecatedAccountMonitoringNew` | [8d7e1fde-fe26-4b5f-8108-f8e432cbc2be](def_8d7e1fde_fe26_4b5f_8108_f8e432cbc2be) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `identityRemoveExternalAccountWithOwnerPermissionsMonitoringNew` | [339353f6-2387-4a45-abe4-7f529d121046](def_339353f6_2387_4a45_abe4_7f529d121046) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `identityRemoveExternalAccountWithWritePermissionsMonitoringNew` | [94e1c2ac-cbbe-4cac-a2b5-389c812dee87](def_94e1c2ac_cbbe_4cac_a2b5_389c812dee87) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `identityRemoveExternalAccountWithReadPermissionsMonitoringNew` | [e9ac8f8e-ce22-4355-8f04-99b911d6be52](def_e9ac8f8e_ce22_4355_8f04_99b911d6be52) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Conduct regular review of privileged account entitlements. Ensure the access granted to the accounts are valid for administration of control plane, management plane, and workloads. 

**Azure Guidance:**
Review all privileged accounts and the access entitlements in Azure including such as Azure tenant, Azure services, VM/IaaS, CI/CD processes, and enterprise management and security tools. 

Use Microsoft Entra access reviews to review Microsoft Entra roles and Azure resource access roles, group memberships, access to enterprise applications. Microsoft Entra reporting can also provide logs to help discover stale accounts, accounts not being used for certain amount of time.

In addition, Microsoft Entra Privileged Identity Management can be configured to alert when an excessive number of administrator accounts are created for a specific role, and to identify administrator accounts that are stale or improperly configured. 

**Implementation and additional context:**
Create an access review of Azure resource roles in Privileged Identity Management (PIM):
https://docs.microsoft.com/azure/active-directory/privileged-identity-management/pim-resource-roles-start-access-review

How to use Microsoft Entra identity and access reviews: 
https://docs.microsoft.com/azure/active-directory/governance/access-reviews-overview



