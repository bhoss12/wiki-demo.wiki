# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK ES-3

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark ES-3** | 
| Title | ES-3 Ensure anti-malware software and signatures are updated | 
| Responsibility | Shared | 
| Category | `Endpoint Security` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-endpoint-security#es-3-ensure-anti-malware-software-and-signatures-are-updated) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_ES-3` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark ES-3`.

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

:warning: This policy metadata is defined in the following **1** initiatives but it has not been mapped to any member policies.

<details>

<summary>Click to expand</summary>

|  Initiative |  Type |  Initiative Assigned |
| :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) |  |  |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Ensure anti-malware signatures are updated rapidly and consistently for the anti-malware solution.

**Azure Guidance:**
Follow recommendations in Microsoft Defender for Cloud: "Compute & Apps" to keep all endpoints up to date with the latest signatures. Microsoft Antimalware will automatically install the latest signatures and engine updates by default. For Linux, ensure the signatures are updated in the third-party anti-malware solution.

**Implementation and additional context:**
How to deploy Microsoft Antimalware for Cloud Services and virtual machine:  
https://docs.microsoft.com/azure/security/fundamentals/antimalware

Endpoint protection assessment and recommendations in Microsoft Defender for Cloud: 
https://docs.microsoft.com/azure/security-center/security-center-endpoint-protection



