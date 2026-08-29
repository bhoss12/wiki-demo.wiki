# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK IR-2

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark IR-2** | 
| Title | IR-2 Preparation - setup incident notification | 
| Responsibility | Shared | 
| Category | `Incident Response` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-incident-response#ir-2-preparation---setup-incident-notification) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_IR-2` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark IR-2`.

```mermaid
pie title Resources Compliance State
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#428000', 'pie2': '#FF0000', 'pieTitleTextSize': '20px', 'pieStrokeWidth': '1px', 'pieOuterStrokeWidth': '1px', 'pieLegendTextSize': '14px'}}}%%
"Compliant": 0
"Non-Compliant": 3

```

| Compliant |  Non Compliant |  Conflict |  Exempt |  Compliance Rating |
| :----: | :----: | :----: | :----: | :----: |
|  0 | 3 | 0 | 0 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 3)}$ |


:bulb: **Compliance Rating:**

- $\color{green}{\textsf{Green}}$: = 100%
- $\color{orange}{\textsf{Orange}}$: >= 80%
- $\color{red}{\textsf{Red}}$: < 80%

## RELATED RESOURCES

:bookmark: This policy metadata has been mapped to 3 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `subscriptionsShouldHaveAContactEmailAddressForSecurityIssuesMonitoringEffect` | [4f4f78b8-e367-4b10-a341-d9a4ad5cf1c7](def_4f4f78b8_e367_4b10_a341_d9a4ad5cf1c7) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `emailNotificationForHighSeverityAlertsShouldBeEnabledMonitoringEffect` | [6e2593d9-add6-4083-9c9b-4b7d2188c899](def_6e2593d9_add6_4083_9c9b_4b7d2188c899) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `emailNotificationToSubscriptionOwnerForHighSeverityAlertsShouldBeEnabledMonitoringEffect` | [0b15565f-aa9e-48ba-8619-45960f2c314d](def_0b15565f_aa9e_48ba_8619_45960f2c314d) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Ensure the security alerts and incident notification from the cloud service provider's platform and your environments can be received by correct contact in your incident response organization. 

**Azure Guidance:**
Set up security incident contact information in Microsoft Defender for Cloud. This contact information is used by Microsoft to contact you if the Microsoft Security Response Center (MSRC) discovers that your data has been accessed by an unlawful or unauthorized party. You also have options to customize incident alert and notification in different Azure services based on your incident response needs.

**Implementation and additional context:**
How to set the Microsoft Defender for Cloud security contact: 
https://docs.microsoft.com/azure/security-center/security-center-provide-security-contact-details


