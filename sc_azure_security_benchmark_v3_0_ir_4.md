# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK IR-4

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark IR-4** | 
| Title | IR-4 Detection and analysis - investigate an incident | 
| Responsibility | Shared | 
| Category | `Incident Response` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-incident-response#ir-4-detection-and-analysis---investigate-an-incident) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_IR-4` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark IR-4`.

```mermaid
pie title Resources Compliance State
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#428000', 'pie2': '#FF0000', 'pieTitleTextSize': '20px', 'pieStrokeWidth': '1px', 'pieOuterStrokeWidth': '1px', 'pieLegendTextSize': '14px'}}}%%
"Compliant": 1
"Non-Compliant": 0

```

| Compliant |  Non Compliant |  Conflict |  Exempt |  Compliance Rating |
| :----: | :----: | :----: | :----: | :----: |
|  1 | 0 | 0 | 0 | $\color{#008000}{\textsf 100\\%  \space (1 \space out \space of \space 1)}$ |


:bulb: **Compliance Rating:**

- $\color{green}{\textsf{Green}}$: = 100%
- $\color{orange}{\textsf{Orange}}$: >= 80%
- $\color{red}{\textsf{Red}}$: < 80%

## RELATED RESOURCES

:bookmark: This policy metadata has been mapped to 1 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `networkWatcherShouldBeEnabledMonitoringEffect` | [b6e2945c-0b7b-40f5-9233-7a5323b5cdc6](def_b6e2945c_0b7b_40f5_9233_7a5323b5cdc6) | TRUE | $\color{#008000}{\textsf 100\\%  \space (1 \space out \space of \space 1)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Ensure security operation team can query and use diverse data sources as they investigate potential incidents, to build a full view of what happened. Diverse logs should be collected to track the activities of a potential attacker across the kill chain to avoid blind spots. You should also ensure insights and learnings are captured for other analysts and for future historical reference.

**Azure Guidance:**
The data sources for investigation are the centralized logging sources that are already being collected from the in-scope services and running systems, but can also include:
- Network data: Use network security groups' flow logs, Azure Network Watcher, and Azure Monitor to capture network flow logs and other analytics information.
- Snapshots of running systems:
a) Azure virtual machine's snapshot capability, to create a snapshot of the running system's disk.
b) The operating system's native memory dump capability, to create a snapshot of the running system's memory.
c) The snapshot feature of the Azure services or your software's own capability, to create snapshots of the running systems.

Azure Sentinel provides extensive data analytics across virtually any log source and a case management portal to manage the full lifecycle of incidents. Intelligence information during an investigation can be associated with an incident for tracking and reporting purposes.

**Implementation and additional context:**
Snapshot a Windows machine's disk:
https://docs.microsoft.com/azure/virtual-machines/windows/snapshot-copy-managed-disk

Snapshot a Linux machine's disk:
https://docs.microsoft.com/azure/virtual-machines/linux/snapshot-copy-managed-disk

Microsoft Azure Support diagnostic information and memory dump collection:
https://azure.microsoft.com/support/legal/support-diagnostic-information-collection/

Investigate incidents with Azure Sentinel:
https://docs.microsoft.com/azure/sentinel/tutorial-investigate-cases


