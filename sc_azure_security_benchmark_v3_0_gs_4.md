# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK GS-4

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark GS-4** | 
| Title | GS-4 Define and implement network security strategy | 
| Responsibility | Shared | 
| Category | `Governance and Strategy` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-governance-strategy#gs-4-define-and-implement-network-security-strategy) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_GS-4` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark GS-4`.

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

**Azure Guidance:**
Establish an Azure network security strategy as part of your organization’s overall security strategy for access control. This strategy should include documented guidance, policy, and standards for the following elements:
- Design a centralized/decentralized network management and security responsibility model to deploy and maintain network resources.
- A virtual network segmentation model aligned with the enterprise segmentation strategy.
- An Internet edge and ingress and egress strategy.
- A hybrid cloud and on-premises interconnectivity strategy.
- A network monitoring and logging strategy.
- An up-to-date network security artifacts (such as network diagrams, reference network architecture).

**Implementation and additional context:**
Azure Security Best Practice 11 - Architecture. Single unified security strategy:
https://docs.microsoft.com/azure/cloud-adoption-framework/security/security-top-10#11-architecture-establish-a-single-unified-security-strategy

Azure Security Benchmark - Network Security:
https://docs.microsoft.com/security/benchmark/azure/security-controls-v3-network-security

Azure network security overview:
https://docs.microsoft.com/azure/security/fundamentals/network-overview

Enterprise network architecture strategy: 
https://docs.microsoft.com/azure/cloud-adoption-framework/ready/enterprise-scale/architecture


