# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK DP-5

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark DP-5** | 
| Title | DP-5 Use customer-managed key option in data at rest encryption when required | 
| Responsibility | Shared | 
| Category | `Data Protection` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-data-protection#dp-5-use-customer-managed-key-option-in-data-at-rest-encryption-when-required) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_DP-5` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark DP-5`.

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

:bookmark: This policy metadata has been mapped to 11 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `ensureServerTDEIsEncryptedWithYourOwnKeyMonitoring` | [0a370ff3-6cab-4e85-8995-295fd854c5b8](def_0a370ff3_6cab_4e85_8995_295fd854c5b8) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `ensureManagedInstanceTDEIsEncryptedWithYourOwnKeyMonitoring` | [ac01ad65-10e5-46df-bdd9-6b0cad13e1d2](def_ac01ad65_10e5_46df_bdd9_6b0cad13e1d2) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `cognitiveServicesAccountsShouldEnableDataEncryptionWithACustomerManagedKeyMonitoringEffect` | [67121cc7-ff39-4ab8-b7e3-95b84dab487d](def_67121cc7_ff39_4ab8_b7e3_95b84dab487d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `azureCosmosDbAccountsShouldUseCustomerManagedKeysToEncryptDataAtRestMonitoringEffect` | [1f905d99-2ab7-462c-a6b0-f709acca6c8f](def_1f905d99_2ab7_462c_a6b0_f709acca6c8f) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `storageAccountsShouldUseCustomerManagedKeyForEncryptionMonitoringEffect` | [6fac406b-40ca-413b-bf8e-0bf964659c25](def_6fac406b_40ca_413b_bf8e_0bf964659c25) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `storageAccountsShouldUseCustomerManagedKeyForEncryptionExAROMonitoringEffect` | [f5c8be13-ecfa-4ed7-beee-fcd8a6d9519d](def_f5c8be13_ecfa_4ed7_beee_fcd8a6d9519d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `containerRegistriesShouldBeEncryptedWithACustomerManagedKeyMonitoringEffect` | [5b9159ae-1701-4a6f-9a7a-aa9c8ddd0580](def_5b9159ae_1701_4a6f_9a7a_aa9c8ddd0580) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `azureMachineLearningWorkspacesShouldBeEncryptedWithACustomerManagedKeyMonitoringEffect` | [ba769a63-b8cc-4b2d-abf6-ac33c7204be8](def_ba769a63_b8cc_4b2d_abf6_ac33c7204be8) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `bringYourOwnKeyDataProtectionShouldBeEnabledForMySqlServersMonitoringEffect` | [83cef61d-dbd1-4b20-a4fc-5fbc7da10833](def_83cef61d_dbd1_4b20_a4fc_5fbc7da10833) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `bringYourOwnKeyDataProtectionShouldBeEnabledForPostgreSqlServersMonitoringEffect` | [18adea5e-f416-4d0f-8aa8-d24321e3e274](def_18adea5e_f416_4d0f_8aa8_d24321e3e274) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `hciDataAtRestEncryptedComplianceMonitoringAtCluster` | [ee8ca833-1583-4d24-837e-96c2af9488a4](def_ee8ca833_1583_4d24_837e_96c2af9488a4) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
If required for regulatory compliance, define the use case and service scope where customer-managed key option is needed. Enable and implement data at rest encryption using customer-managed key in services.


**Azure Guidance:**
Azure also provides encryption option using keys managed by yourself (customer-managed keys) for certain services. However, using customer-managed key option requires additional operational efforts to manage the key lifecycle. This may include encryption key generation, rotation, revoke and access control, etc. 

**Implementation and additional context:**
Encryption model and key management table: 
https://docs.microsoft.com/azure/security/fundamentals/encryption-models

Services that support encryption using customer-managed key: https://docs.microsoft.com/azure/security/fundamentals/encryption-models#supporting-services

How to configure customer managed encryption keys in Azure Storage: https://docs.microsoft.com/azure/storage/common/storage-encryption-keys-portal


