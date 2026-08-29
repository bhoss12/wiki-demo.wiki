# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK BR-1

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark BR-1** | 
| Title | BR-1 Ensure regular automated backups | 
| Responsibility | Shared | 
| Category | `Backup and Recovery` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-backup-recovery#br-1-ensure-regular-automated-backups) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_BR-1` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark BR-1`.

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

:bookmark: This policy metadata has been mapped to 4 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `azureBackupShouldBeEnabledForVirtualMachinesMonitoringEffect` | [013e242c-8828-4970-87b3-ab247555486d](def_013e242c_8828_4970_87b3_ab247555486d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `georedundantBackupShouldBeEnabledForAzureDatabaseForMariadbMonitoringEffect` | [0ec47710-77ff-4a3d-9181-6aa50af424d0](def_0ec47710_77ff_4a3d_9181_6aa50af424d0) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `georedundantBackupShouldBeEnabledForAzureDatabaseForPostgresqlMonitoringEffect` | [48af4db5-9b8b-401c-8e74-076be876a430](def_48af4db5_9b8b_401c_8e74_076be876a430) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `georedundantBackupShouldBeEnabledForAzureDatabaseForMysqlMonitoringEffect` | [82339799-d096-41ae-8538-b108becf0970](def_82339799_d096_41ae_8538_b108becf0970) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Ensure backup of business-critical resources, either during resource creation or enforced through policy for existing resources.

**Azure Guidance:**
For Azure Backup supported resources, enable Azure Backup and configure the backup source (such as Azure VMs, SQL Server, HANA databases, or File Shares) on the desired frequency and retention period. For Azure VM, you can use Azure Policy to have backup automatically enabled using Azure Policy.

For resources not supported by Azure Backup, enable the backup as part of its resource creation. Where applicable, use built-in policies (Azure Policy) to ensure that your Azure resources are configured for backup. 

**Implementation and additional context:**
How to enable Azure Backup:
https://docs.microsoft.com/azure/backup/

Auto-Enable Backup on VM Creation using Azure Policy:
https://docs.microsoft.com/azure/backup/backup-azure-auto-enable-backup


