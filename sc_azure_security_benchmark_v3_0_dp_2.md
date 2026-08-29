# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK DP-2

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark DP-2** | 
| Title | DP-2 Monitor anomalies and threats targeting sensitive data | 
| Responsibility | Shared | 
| Category | `Data Protection` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-data-protection#dp-2-monitor-anomalies-and-threats-targeting-sensitive-data) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_DP-2` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark DP-2`.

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

:bookmark: This policy metadata has been mapped to 6 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `enableDefenderForApis` | [7926a6d1-b268-4586-8197-e8ae90c877d7](def_7926a6d1_b268_4586_8197_e8ae90c877d7) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlServersAdvancedDataSecurityMonitoringEffect` | [7fe3b40f-802b-4cdd-8bd4-fd799c948cc2](def_7fe3b40f_802b_4cdd_8bd4_fd799c948cc2) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlServersVirtualMachinesAdvancedDataSecurityMonitoringEffect` | [6581d072-105e-4418-827f-bd446d56421b](def_6581d072_105e_4418_827f_bd446d56421b) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `AzureDefenderForOpenSourceRelationalDatabasesShouldBeEnabledMonitoringEffect` | [0a9fbe0d-c5c4-4da8-87d8-f4fd77338835](def_0a9fbe0d_c5c4_4da8_87d8_f4fd77338835) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `defenderForStorageShouldBeEnabledMonitoring` | [640d2586-54d2-465f-877f-9ffc1d2109f4](def_640d2586_54d2_465f_877f_9ffc1d2109f4) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlManagedInstanceAdvancedDataSecurityMonitoring` | [abfb7388-5bf4-4ad7-ba99-2cd2f41cebb9](def_abfb7388_5bf4_4ad7_ba99_2cd2f41cebb9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Monitor for anomalies around sensitive data, such as unauthorized transfer of data to locations outside of enterprise visibility and control. This typically involves monitoring for anomalous activities (large or unusual transfers) that could indicate unauthorized data exfiltration. 

**Azure Guidance:**
Use Azure Information protection (AIP) to monitor the data that has been classified and labeled.

Use Azure Defender for Storage, Azure Defender for SQL and Azure Cosmos DB to alert on anomalous transfer of information that might indicate unauthorized transfers of sensitive data information. 

Note: If required for compliance of data loss prevention (DLP), you can use a host based DLP solution from Azure Marketplace or a  Microsoft 365 DLP solution to enforce detective and/or preventative controls to prevent data exfiltration.

**Implementation and additional context:**
Enable Azure Defender for SQL: 
https://docs.microsoft.com/azure/azure-sql/database/azure-defender-for-sql 

Enable Azure Defender for Storage: 
https://docs.microsoft.com/azure/storage/common/storage-advanced-threat-protection?tabs=azure-security-center


