# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK GS-7

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark GS-7** | 
| Title | GS-7 Define and implement logging, threat detection and incident response strategy | 
| Responsibility | Shared | 
| Category | `Governance and Strategy` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-governance-strategy#gs-7-define-and-implement-logging-threat-detection-and-incident-response-strategy) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_GS-7` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark GS-7`.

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
Establish a logging, threat detection and incident response strategy to rapidly detect and remediate threats and meeting compliance requirements. Security operations (SecOps / SOC) team should prioritize high quality alerts and seamless experiences so that they can focus on threats rather than log integration and manual steps.

This strategy should include documented policy, procedure and standards for the following aspects:
- The security operations (SecOps) organization's role and responsibilities
- A well-defined and regularly tested incident response plan and handling process aligning with NIST or other industry frameworks.
- Communication and notification plan with your customers, suppliers, and public parties of interest.
- Preference of using extended detection and response (XDR) capabilities like Azure Defender capabilities to detect threats in the various areas. 
- Use of Azure native capability (e.g., as Microsoft Defender for Cloud) and third-party platforms for incident handling, such as logging and threat detection, forensics, and attack remediation and eradication. 
- Define key scenarios (such as threat detection, incident response, and compliance) and set up log capture and retention to meet the scenario requirements. 
- Centralized visibility of and correlation information about threats, using SIEM, native Azure threat detection capability, and other sources.
- Post-incident activities, such as lessons learned and evidence retention.

**Implementation and additional context:**
Azure Security Benchmark - Logging and threat detection: 
https://docs.microsoft.com/azure/security/benchmarks/security-benchmark-v3-logging-threat-detection

Azure Security Benchmark - Incident response: 
https://docs.microsoft.com/azure/security/benchmarks/security-benchmark-v3-incident-response

Azure Security Best Practice 4 - Process. Update Incident Response Processes for Cloud: 
https://aka.ms/AzSec4

Azure Adoption Framework, logging, and reporting decision guide: 
https://docs.microsoft.com/azure/cloud-adoption-framework/decision-guides/logging-and-reporting/

Azure enterprise scale, management, and monitoring: 
https://docs.microsoft.com/azure/cloud-adoption-framework/ready/enterprise-scale/management-and-monitoring


