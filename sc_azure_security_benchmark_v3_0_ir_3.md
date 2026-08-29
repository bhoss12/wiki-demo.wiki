# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK IR-3

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark IR-3** | 
| Title | IR-3 Detection and analysis - create incidents based on high-quality alerts | 
| Responsibility | Shared | 
| Category | `Incident Response` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-incident-response#ir-3-detection-and-analysis---create-incidents-based-on-high-quality-alerts) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_IR-3` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark IR-3`.

```mermaid
pie title Resources Compliance State
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#428000', 'pie2': '#FF0000', 'pieTitleTextSize': '20px', 'pieStrokeWidth': '1px', 'pieOuterStrokeWidth': '1px', 'pieLegendTextSize': '14px'}}}%%
"Compliant": 0
"Non-Compliant": 11

```

| Compliant |  Non Compliant |  Conflict |  Exempt |  Compliance Rating |
| :----: | :----: | :----: | :----: | :----: |
|  0 | 11 | 0 | 0 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 11)}$ |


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
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlServersAdvancedDataSecurityMonitoringEffect` | [7fe3b40f-802b-4cdd-8bd4-fd799c948cc2](def_7fe3b40f_802b_4cdd_8bd4_fd799c948cc2) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `AzureDefenderForOpenSourceRelationalDatabasesShouldBeEnabledMonitoringEffect` | [0a9fbe0d-c5c4-4da8-87d8-f4fd77338835](def_0a9fbe0d_c5c4_4da8_87d8_f4fd77338835) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `AzureDefenderForResourceManagerShouldBeEnabledMonitoringEffect` | [c3d20c29-b36d-48fe-808b-99a87530ad99](def_c3d20c29_b36d_48fe_808b_99a87530ad99) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `virtualMachinesAdvancedThreatProtectionMonitoringEffect` | [4da35fc9-c9e7-4960-aec9-797fe7d9051d](def_4da35fc9_c9e7_4960_aec9_797fe7d9051d) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `containersAdvancedThreatProtectionMonitoringEffect` | [1c988dd6-ade4-430f-a608-2a3e5b0a6d38](def_1c988dd6_ade4_430f_a608_2a3e5b0a6d38) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `appServicesAdvancedThreatProtectionMonitoringEffect` | [2913021d-f2fd-4f3d-b958-22354e2bdbcb](def_2913021d_f2fd_4f3d_b958_22354e2bdbcb) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlServersVirtualMachinesAdvancedDataSecurityMonitoringEffect` | [6581d072-105e-4418-827f-bd446d56421b](def_6581d072_105e_4418_827f_bd446d56421b) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `MicrosoftDefenderCSPMShouldBeEnabledMonitoringEffect` | [1f90fc71-a595-4066-8974-d4d0802e8ef0](def_1f90fc71_a595_4066_8974_d4d0802e8ef0) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `defenderForStorageShouldBeEnabledMonitoring` | [640d2586-54d2-465f-877f-9ffc1d2109f4](def_640d2586_54d2_465f_877f_9ffc1d2109f4) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `enableDefenderForApis` | [7926a6d1-b268-4586-8197-e8ae90c877d7](def_7926a6d1_b268_4586_8197_e8ae90c877d7) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `keyVaultsAdvancedDataSecurityMonitoringEffect` | [0e6763cc-5078-4e64-889d-ff4d9a839047](def_0e6763cc_5078_4e64_889d_ff4d9a839047) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlManagedInstanceAdvancedDataSecurityMonitoring` | [abfb7388-5bf4-4ad7-ba99-2cd2f41cebb9](def_abfb7388_5bf4_4ad7_ba99_2cd2f41cebb9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `SQLServerTargetedAutoprovisioningShouldBeEnabledForSQLServersOnMachinesPlan` | [c6283572-73bb-4deb-bf2c-7a2b8f7462cb](def_c6283572_73bb_4deb_bf2c_7a2b8f7462cb) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `mySqlFlexibleServersAdvancedDataSecurityMonitoring` | [3bc8a0d5-38e0-4a3d-a657-2cb64468fc34](def_3bc8a0d5_38e0_4a3d_a657_2cb64468fc34) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `postgreSqlFlexibleServersAdvancedDataSecurityMonitoring` | [d38668f5-d155-42c7-ab3d-9b57b50f8fbf](def_d38668f5_d155_42c7_ab3d_9b57b50f8fbf) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `synapseWorkspaceAdvancedDataSecurityMonitoring` | [d31e5c31-63b2-4f12-887b-e49456834fa1](def_d31e5c31_63b2_4f12_887b_e49456834fa1) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlServerAdvancedDataSecurityMonitoring` | [abfb4388-5bf4-4ad7-ba82-2cd2f41ceae9](def_abfb4388_5bf4_4ad7_ba82_2cd2f41ceae9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Ensure you have a process to create high-quality alerts and measure the quality of alerts. This allows you to learn lessons from past incidents and prioritize alerts for analysts, so they don't waste time on false positives.

High-quality alerts can be built based on experience from past incidents, validated community sources, and tools designed to generate and clean up alerts by fusing and correlating diverse signal sources.

**Azure Guidance:**
Microsoft Defender for Cloud provides high-quality alerts across many Azure assets. You can use the Microsoft Defender for Cloud data connector to stream the alerts to Azure Sentinel. Azure Sentinel lets you create advanced alert rules to generate incidents automatically for an investigation.

Export your Microsoft Defender for Cloud alerts and recommendations using the export feature to help identify risks to Azure resources. Export alerts and recommendations either manually or in an ongoing, continuous fashion.

**Implementation and additional context:**
How to configure export: 
https://docs.microsoft.com/azure/security-center/continuous-export

How to stream alerts into Azure Sentinel: 
https://docs.microsoft.com/azure/sentinel/connect-azure-security-center


