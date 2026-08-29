# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK ES-1

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark ES-1** | 
| Title | ES-1 Use Endpoint Detection and Response (EDR) | 
| Responsibility | Shared | 
| Category | `Endpoint Security` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-endpoint-security#es-1-use-endpoint-detection-and-response-edr) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_ES-1` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark ES-1`.

```mermaid
pie title Resources Compliance State
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#428000', 'pie2': '#FF0000', 'pieTitleTextSize': '20px', 'pieStrokeWidth': '1px', 'pieOuterStrokeWidth': '1px', 'pieLegendTextSize': '14px'}}}%%
"Compliant": 0
"Non-Compliant": 1

```

| Compliant |  Non Compliant |  Conflict |  Exempt |  Compliance Rating |
| :----: | :----: | :----: | :----: | :----: |
|  0 | 1 | 0 | 0 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |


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
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `virtualMachinesAdvancedThreatProtectionMonitoringEffect` | [4da35fc9-c9e7-4960-aec9-797fe7d9051d](def_4da35fc9_c9e7_4960_aec9_797fe7d9051d) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Enable Endpoint Detection and Response (EDR) capabilities for VMs and integrate with SIEM and security operations processes.

**Azure Guidance:**
Azure Defender for servers (with Microsoft Defender for Endpoint integrated) provides EDR capability to prevent, detect, investigate, and respond to advanced threats. 

Use Microsoft Defender for Cloud to deploy Azure Defender for servers for your endpoint and integrate the alerts to your SIEM solution such as Azure Sentinel. 

**Implementation and additional context:**
Azure Defender for servers introduction:
https://docs.microsoft.com/azure/security-center/defender-for-servers-introduction

Microsoft Defender for Endpoint overview: 
https://docs.microsoft.com/microsoft-365/security/defender-endpoint/microsoft-defender-endpoint?view=o365-worldwide

Microsoft Defender for Cloud feature coverage for machines:
https://docs.microsoft.com/azure/security-center/security-center-services?tabs=features-windows

Connector for Defender for servers integration into SIEM:
https://docs.microsoft.com/azure/security-center/security-center-wdatp?WT.mc_id=Portal-Microsoft_Azure_Security_CloudNativeCompute&tabs=windows


