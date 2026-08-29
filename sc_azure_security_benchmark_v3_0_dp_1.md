# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK DP-1

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark DP-1** | 
| Title | DP-1 Discover, classify, and label sensitive data | 
| Responsibility | Shared | 
| Category | `Data Protection` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-data-protection#dp-1-discover-classify-and-label-sensitive-data) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_DP-1` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark DP-1`.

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
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `enableDefenderForApis` | [7926a6d1-b268-4586-8197-e8ae90c877d7](def_7926a6d1_b268_4586_8197_e8ae90c877d7) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Establish and maintain an inventory of the sensitive data, based on the defined sensitive data scope. Use tools to discover, classify and label the in- scope sensitive data.

**Azure Guidance:**
Use tools such as Azure Purview, Azure Information Protection and Azure SQL Data Discovery and Classification to centrally scan, classify and label the sensitive data that reside in the Azure, on-premises, Microsoft 365, and other locations.

**Implementation and additional context:**
Data classification overview: 
https://docs.microsoft.com/azure/cloud-adoption-framework/govern/policy-compliance/data-classification

Label your sensitive data using Azure Purview:
https://docs.microsoft.com/azure/purview/create-sensitivity-label

Tag sensitive information using Azure Information Protection: 
https://docs.microsoft.com/azure/information-protection/what-is-information-protection

How to implement Azure SQL Data Discovery: 
https://docs.microsoft.com/azure/sql-database/sql-database-data-discovery-and-classification

Azure Purview data sources:
https://docs.microsoft.com/azure/purview/purview-connector-overview#purview-data-sources


