# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK IM-1

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark IM-1** | 
| Title | IM-1 Use centralized identity and authentication system | 
| Responsibility | Shared | 
| Category | `Identity Management` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-identity-management#im-1-use-centralized-identity-and-authentication-system) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_IM-1` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark IM-1`.

```mermaid
pie title Resources Compliance State
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#428000', 'pie2': '#FF0000', 'pieTitleTextSize': '20px', 'pieStrokeWidth': '1px', 'pieOuterStrokeWidth': '1px', 'pieLegendTextSize': '14px'}}}%%
"Compliant": 1
"Non-Compliant": 0

```

| Compliant |  Non Compliant |  Conflict |  Exempt |  Compliance Rating |
| :----: | :----: | :----: | :----: | :----: |
|  0 | 0 | 0 | 0 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |


:bulb: **Compliance Rating:**

- $\color{green}{\textsf{Green}}$: = 100%
- $\color{orange}{\textsf{Orange}}$: >= 80%
- $\color{red}{\textsf{Red}}$: < 80%

## RELATED RESOURCES

:bookmark: This policy metadata has been mapped to 17 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `aadAuthenticationInSqlServerMonitoring` | [1f314764-cb73-4fc9-b863-8eca98ac36e9](def_1f314764_cb73_4fc9_b863_8eca98ac36e9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `storageAccountsShouldPreventSharedKeyAccessExARO` | [05f95bb8-8ef8-4cef-8cad-5d30f9912850](def_05f95bb8_8ef8_4cef_8cad_5d30f9912850) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `storageAccountsShouldPreventSharedKeyAccess` | [8c6a50c6-9ffd-4ae7-986f-5fa6111f9a54](def_8c6a50c6_9ffd_4ae7_986f_5fa6111f9a54) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `vPNGatewaysShouldUseOnlyAzureActiveDirectoryAzureADAuthenticationForPointtositeUsers` | [21a6bc25-125e-4d13-b82d-2e19b7208ab7](def_21a6bc25_125e_4d13_b82d_2e19b7208ab7) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `cognitiveServicesAccountsShouldHaveLocalAuthenticationMethodsDisabled` | [71ef260a-8f18-47b7-abcb-62d0673d94dc](def_71ef260a_8f18_47b7_abcb_62d0673d94dc) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `synapseWorkspaceDisablingADOnlyAuthMonitoring` | [6ea81a52-5ca7-4575-9669-eaa910b7edf8](def_6ea81a52_5ca7_4575_9669_eaa910b7edf8) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `synapseWorkspaceADOnlyEnabledMonitoring` | [2158ddbe-fefa-408e-b43f-d4faef8ff3b8](def_2158ddbe_fefa_408e_b43f_d4faef8ff3b8) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `storageAccountsShouldPreventSharedKeyAccessExDataBricks` | [fd9903f1-38c2-4d36-8e44-5c1c20c561e8](def_fd9903f1_38c2_4d36_8e44_5c1c20c561e8) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlManagedInstanceDisablingADOnlyAuthMonitoring` | [0c28c3fb-c244-42d5-a9bf-f35f2999577b](def_0c28c3fb_c244_42d5_a9bf_f35f2999577b) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `postgreSqlServerADAdminisMonitoring` | [b4dec045-250a-48c2-b5cc-e0c4eec8b5b4](def_b4dec045_250a_48c2_b5cc_e0c4eec8b5b4) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlServerDisableADOnlyAuthMonitoring` | [b3a22bc9-66de-45fb-98fa-00f5df42f41a](def_b3a22bc9_66de_45fb_98fa_00f5df42f41a) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlServerADOnlyEnabledMonitoring` | [abda6d70-9778-44e7-84a8-06713e6db027](def_abda6d70_9778_44e7_84a8_06713e6db027) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `azureMachineLearningComputesShouldHaveLocalAuthenticationMethodsDisabled` | [e96a9a5f-07ca-471b-9bc5-6a0f33cbd68f](def_e96a9a5f_07ca_471b_9bc5_6a0f33cbd68f) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `azureCosmosDbAccountsShouldHaveLocalAuthenticationMethodsDisabledMonitoringEffect` | [5450f5bd-9c72-4390-a9c4-a7aba4edfdd2](def_5450f5bd_9c72_4390_a9c4_a7aba4edfdd2) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `aadAuthenticationInServiceFabricMonitoring` | [b54ed75b-3e1a-44ac-a333-05ba39b99ff0](def_b54ed75b_3e1a_44ac_a333_05ba39b99ff0) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlManagedInstanceADOnlyEnabledMonitoring` | [78215662-041e-49ed-a9dd-5385911b3a1f](def_78215662_041e_49ed_a9dd_5385911b3a1f) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `postgreSqlFlexibleServersEnableEntraOnlyAuthenticationMonitoring` | [fa498b91-8a7e-4710-9578-da944c68d1fe](def_fa498b91_8a7e_4710_9578_da944c68d1fe) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Use a centralized identity and authentication system to govern your organization's identities and authentications for cloud and non-cloud resources. 

**Azure Guidance:**
Microsoft Entra ID is Azure's identity and authentication management service. You should standardize on Microsoft Entra ID to govern your organization's identity and authentication in:
- Microsoft cloud resources, such as the Azure Storage, Azure Virtual Machines (Linux and Windows), Azure Key Vault, PaaS, and SaaS applications.
- Your organization's resources, such as applications on Azure, third-party applications running on your corporate network resources, and third-party SaaS applications. 
- Your enterprise identities in Active Directory by synchronization to Microsoft Entra ID to ensure a consistent and centrally managed identity strategy.

Note: As soon as it is technically feasible, you should migrate on-premises Active Directory based applications to Microsoft Entra ID. This could be a Microsoft Entra Enterprise Directory, Business to Business configuration, or Business to consumer configuration.


**Implementation and additional context:**
Tenancy in Microsoft Entra ID: 
https://docs.microsoft.com/azure/active-directory/develop/single-and-multi-tenant-apps

How to create and configure a Microsoft Entra instance: 
https://docs.microsoft.com/azure/active-directory/fundamentals/active-directory-access-create-new-tenant

Define Microsoft Entra ID tenants: 
https://azure.microsoft.com/resources/securing-azure-environments-with-azure-active-directory/

Use external identity providers for an application: 
https://docs.microsoft.com/azure/active-directory/b2b/identity-providers




