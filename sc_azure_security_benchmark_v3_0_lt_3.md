# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK LT-3

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark LT-3** | 
| Title | LT-3 Enable logging for security investigation | 
| Responsibility | Shared | 
| Category | `Logging and Threat Detection` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-logging-threat-detection#lt-3-enable-logging-for-security-investigation) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_LT-3` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark LT-3`.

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

:bookmark: This policy metadata has been mapped to 16 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInIoTHubMonitoring` | [383856f8-de7f-44a2-81fc-e5135b5c2aa4](def_383856f8_de7f_44a2_81fc_e5135b5c2aa4) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInStreamAnalyticsMonitoring` | [f9be5368-9bf5-4b84-9e0a-7850da98bb46](def_f9be5368_9bf5_4b84_9e0a_7850da98bb46) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInServiceBusMonitoring` | [f8d36e2f-389b-4ee4-898d-21aeb69a0f45](def_f8d36e2f_389b_4ee4_898d_21aeb69a0f45) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInSearchServiceMonitoring` | [b4330a05-a843-4bc8-bf9a-cacce50c67f4](def_b4330a05_a843_4bc8_bf9a_cacce50c67f4) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInLogicAppsMonitoring` | [34f95f76-5386-4de7-b824-0d8478470c9d](def_34f95f76_5386_4de7_b824_0d8478470c9d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInKeyVaultMonitoring` | [cf820ca0-f99e-4f3e-84fb-66e913812d21](def_cf820ca0_f99e_4f3e_84fb_66e913812d21) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInEventHubMonitoring` | [83a214f7-d01a-484b-91a9-ed54470c9a6a](def_83a214f7_d01a_484b_91a9_ed54470c9a6a) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInDataLakeStoreMonitoring` | [057ef27e-665e-4328-8ea3-04b3122bd9fb](def_057ef27e_665e_4328_8ea3_04b3122bd9fb) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInDataLakeAnalyticsMonitoring` | [c95c74d9-38fe-4f0d-af86-0c7d626a315c](def_c95c74d9_38fe_4f0d_af86_0c7d626a315c) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInBatchAccountMonitoring` | [428256e6-1fac-4f48-a757-df34c2b3336d](def_428256e6_1fac_4f48_a757_df34c2b3336d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlServerAuditingMonitoring` | [a6fb4358-5bf4-4ad7-ba82-2cd2f41ce5e9](def_a6fb4358_5bf4_4ad7_ba82_2cd2f41ce5e9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticLogsInAppServicesShouldBeEnabledMonitoringEffect` | [91a78b24-f231-4a8a-8da9-02c35b2b6510](def_91a78b24_f231_4a8a_8da9_02c35b2b6510) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticLogsInAzureAIServicesResourcesShouldBeEnabledMonitoring` | [1b4d1c4e-934c-4703-944c-27c82c06bebb](def_1b4d1c4e_934c_4703_944c_27c82c06bebb) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `resourceLogsInAzureMachineLearningWorkspacesShouldBeEnabled` | [afe0c3be-ba3b-4544-ba52-0c99672a8ad6](def_afe0c3be_ba3b_4544_ba52_0c99672a8ad6) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `resourceLogsInAzureDatabricksWorkspacesShouldBeEnabled` | [138ff14d-b687-4faa-a81c-898c91a87fa2](def_138ff14d_b687_4faa_a81c_898c91a87fa2) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInKubernetesMonitoring` | [245fc9df-fa96-4414-9a0b-3738c2f7341c](def_245fc9df_fa96_4414_9a0b_3738c2f7341c) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Enable logging for your cloud resources to meet the requirements for security incident investigations and security response and compliance purposes. 

**Azure Guidance:**
Enable logging capability for resources at the different tiers, such as logs for Azure resources, operating systems and applications inside in your VMs and other log types. 

Be mindful about different type of logs for security, audit, and other operation logs at the management/control plane and data plane tiers. There are three types of the logs available at the Azure platform:
- Azure resource log: Logging of operations that are performed within an Azure resource (the data plane). For example, getting a secret from a key vault or making a request to a database. The content of resource logs varies by the Azure service and resource type.
- Azure activity log: Logging of operations on each Azure resource at the subscription layer, from the outside (the management plane). You can use the Activity Log to determine the what, who, and when for any write operations (PUT, POST, DELETE) taken on the resources in your subscription. There is a single Activity log for each Azure subscription.
- Microsoft Entra logs: Logs of the history of sign-in activity and audit trail of changes made in the Microsoft Entra ID for a particular tenant.

You can also use Microsoft Defender for Cloud and Azure Policy to enable resource logs and log data collecting on Azure resources.

**Implementation and additional context:**
Understand logging and different log types in Azure:
https://docs.microsoft.com/azure/azure-monitor/platform/platform-logs-overview

Understand Microsoft Defender for Cloud data collection:
https://docs.microsoft.com/azure/security-center/security-center-enable-data-collection

Enable and configure antimalware monitoring:
https://docs.microsoft.com/azure/security/fundamentals/antimalware#enable-and-configure-antimalware-monitoring-using-powershell-cmdlets

Operating systems and application logs inside in your compute resources: 
https://docs.microsoft.com/azure/azure-monitor/agents/data-sources#operating-system-guest


