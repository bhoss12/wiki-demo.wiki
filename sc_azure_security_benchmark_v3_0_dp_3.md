# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK DP-3

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark DP-3** | 
| Title | DP-3 Encrypt sensitive data in transit | 
| Responsibility | Shared | 
| Category | `Data Protection` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-data-protection#dp-3-encrypt-sensitive-data-in-transit) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_DP-3` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark DP-3`.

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

:bookmark: This policy metadata has been mapped to 15 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `secureTransferToStorageAccountMonitoring` | [404c3081-a854-4457-ae30-26a93ef643f9](def_404c3081_a854_4457_ae30_26a93ef643f9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInRedisCacheMonitoring` | [22bee202-a82f-4305-9a2a-6d7f44d4dedb](def_22bee202_a82f_4305_9a2a_6d7f44d4dedb) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `functionAppEnforceHttpsMonitoring` | [6d555dd1-86f2-4f1c-8ed7-5abae7c6cbab](def_6d555dd1_86f2_4f1c_8ed7_5abae7c6cbab) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `webAppEnforceHttpsMonitoring` | [a4af4a39-4135-47fb-b175-47fbdf85311d](def_a4af4a39_4135_47fb_b175_47fbdf85311d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `enforceSSLConnectionShouldBeEnabledForPostgresqlDatabaseServersMonitoringEffect` | [d158790f-bfb0-486c-8631-2dc6b4e8e6af](def_d158790f_bfb0_486c_8631_2dc6b4e8e6af) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `enforceSSLConnectionShouldBeEnabledForMysqlDatabaseServersMonitoringEffect` | [e802a67a-daf5-4436-9ea6-f6d821dd0c5d](def_e802a67a_daf5_4436_9ea6_f6d821dd0c5d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `latestTLSVersionShouldBeUsedInYourWebAppMonitoringEffect` | [f0e6e85b-9b9f-4a4b-b67b-f730d42f1b0b](def_f0e6e85b_9b9f_4a4b_b67b_f730d42f1b0b) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `latestTLSVersionShouldBeUsedInYourFunctionAppMonitoringEffect` | [f9d614c5-c173-4d56-95a7-b4437057d193](def_f9d614c5_c173_4d56_95a7_b4437057d193) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `fTPSOnlyShouldBeRequiredInYourFunctionAppMonitoringEffect` | [399b2637-a50f-4f95-96f8-3a145476eb15](def_399b2637_a50f_4f95_96f8_3a145476eb15) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `fTPSShouldBeRequiredInYourWebAppMonitoringEffect` | [4d24b6d4-5e53-4a4f-a7f4-618fa573ee4b](def_4d24b6d4_5e53_4a4f_a7f4_618fa573ee4b) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `kubernetesClustersShouldBeAccessibleOnlyOverHTTPSMonitoringEffect` | [1a5b4dca-0b6f-4cf5-907c-56316bc1bf3d](def_1a5b4dca_0b6f_4cf5_907c_56316bc1bf3d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `windowsWebServersShouldBeConfiguredToUseSecureCommunicationProtocolsMonitoringEffect` | [5752e6d6-1206-46d8-8ab1-ecc2f71a8112](def_5752e6d6_1206_46d8_8ab1_ecc2f71a8112) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `aPIManagementServiceShouldUseEncryptedProtocols` | [ee7495e7-3ba7-40b6-bfee-c29e22cc75d4](def_ee7495e7_3ba7_40b6_bfee_c29e22cc75d4) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `azureSQLDatabaseShouldBeRunningTLSVersion12OrNewer` | [32e6bbec-16b6-44c2-be37-c5b672d103cf](def_32e6bbec_16b6_44c2_be37_c5b672d103cf) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `hciDataInTransitComplianceMonitoringAtCluster` | [36f0d6bc-a253-4df8-b25b-c3a5023ff443](def_36f0d6bc_a253_4df8_b25b_c3a5023ff443) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Protect the data in transit against 'out of band' attacks (such as traffic capture) using encryption to ensure that attackers cannot easily read or modify the data. 

Set the network boundary and service scope where data in transit encryption is mandatory inside and outside of the network. While this is optional for traffic on private networks, this is critical for traffic on external and public networks. 

**Azure Guidance:**
Enforce secure transfer in services such as Azure Storage, where a native data in transit encryption feature is built in. 

Enforce HTTPS for workload web application and services by ensuring that any clients connecting to your Azure resources use transportation layer security (TLS) v1.2 or later. For remote management of VMs, use SSH (for Linux) or RDP/TLS (for Windows) instead of an unencrypted protocol. 

Note: Data in transit encryption is enabled for all Azure traffic traveling between Azure datacenters. TLS v1.2 or later is enabled on most Azure PaaS services by default.

**Implementation and additional context:**
Double encryption for Azure data in transit: 
https://docs.microsoft.com/azure/security/fundamentals/double-encryption#data-in-transit

Understand encryption in transit with Azure: 
https://docs.microsoft.com/azure/security/fundamentals/encryption-overview#encryption-of-data-in-transit

Information on TLS Security: 
https://docs.microsoft.com/security/engineering/solving-tls1-problem

Enforce secure transfer in Azure storage:
https://docs.microsoft.com/azure/storage/common/storage-require-secure-transfer?toc=/azure/storage/blobs/toc.json#require-secure-transfer-for-a-new-storage-account


