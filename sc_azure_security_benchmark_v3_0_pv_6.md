# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK PV-6

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark PV-6** | 
| Title | PV-6 Rapidly and automatically remediate vulnerabilities | 
| Responsibility | Shared | 
| Category | `Posture and Vulnerability Management` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-posture-vulnerability-management#pv-6-rapidly-and-automatically-remediate-vulnerabilities) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_PV-6` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark PV-6`.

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

:bookmark: This policy metadata has been mapped to 6 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `systemUpdatesV2Monitoring` | [f85bf3e0-d513-442e-89c3-1784ad63382b](def_f85bf3e0_d513_442e_89c3_1784ad63382b) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `systemUpdatesAutoAssessmentMode` | [bd876905-5b84-4f73-ab2d-2e7a7c4568d9](def_bd876905_5b84_4f73_ab2d_2e7a7c4568d9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `sqlDbVulnerabilityAssesmentMonitoring` | [feedbf84-6b99-488c-acc2-71c829aa5ffc](def_feedbf84_6b99_488c_acc2_71c829aa5ffc) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `serverSqlDbVulnerabilityAssesmentMonitoring` | [6ba6d016-e7c3-4842-b8f2-4992ebc0d72d](def_6ba6d016_e7c3_4842_b8f2_4992ebc0d72d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `azureContainerRegistryVulnerabilityAssessment` | [090c7b07-b4ed-4561-ad20-e9075f3ccaff](def_090c7b07_b4ed_4561_ad20_e9075f3ccaff) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `kubernetesRunningImagesVulnerabilityMDVMAssessment` | [17f4b1cc-c55c-4d94-b1f9-2978f6ac2957](def_17f4b1cc_c55c_4d94_b1f9_2978f6ac2957) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Rapidly and automatically deploy patches and updates to remediate vulnerabilities in your cloud resources. Use the appropriate risk-based approach to prioritize the remediation of the vulnerabilities. For example, more severe vulnerabilities in a higher value asset should be addressed as a higher priority. 

**Azure Guidance:**
Use Azure Automation Update Management or a third-party solution to ensure that the most recent security updates are installed on your Windows and Linux VMs. For Windows VMs, ensure Windows Update has been enabled and set to update automatically.

For third-party software, use a third-party patch management solution or System Center Updates Publisher for Configuration Manager.

Prioritize which updates to deploy first using a common risk scoring program (such as Common Vulnerability Scoring System) or the default risk ratings provided by your third-party scanning tool and tailor to your environment. You should also consider which applications present a high security risk and which ones require high uptime.

**Implementation and additional context:**
How to configure Update Management for virtual machines in Azure: 
https://docs.microsoft.com/azure/automation/update-management/overview

Manage updates and patches for your Azure VMs: 
https://docs.microsoft.com/azure/automation/update-management/manage-updates-for-vm


