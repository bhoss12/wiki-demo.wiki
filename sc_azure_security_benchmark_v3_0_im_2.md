# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK IM-2

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark IM-2** | 
| Title | IM-2 Protect identity and authentication system | 
| Responsibility | Shared | 
| Category | `Identity Management` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-identity-management#im-2-protect-identity-and-authentication-systems) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_IM-2` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark IM-2`.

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
Secure your identity and authentication system as a high priority in your organization's cloud security practice. Common security controls include: 
- Restrict privileged roles and accounts
- Require strong authentication for all privileged access
- Monitor and audit high risk activities

**Azure Guidance:**
Use the Microsoft Entra security baseline and the Microsoft Entra Identity Secure Score to evaluate your Microsoft Entra identity security posture, and remediate security and configuration gaps.
The Microsoft Entra Identity Secure Score evaluates Microsoft Entra ID for the following configurations:
-Use limited administrative roles
- Turn on user risk policy
- Designate more than one global admin
-  Enable policy to block legacy authentication
- Ensure all users can complete multi-factor authentication for secure access
- Require MFA for administrative roles
- Enable self-service password reset
- Do not expire passwords
- Turn on sign-in risk policy
- Do not allow users to grant consent to unmanaged applications

Note: Follow published best practices for all other identity components, including the on-premises Active Directory and any third party capabilities, and the infrastructures (such as operating systems, networks, databases) that host them.



**Implementation and additional context:**
What is the identity secure score in Microsoft Entra ID: https://docs.microsoft.com/azure/active-directory/fundamentals/identity-secure-score

Best Practices for Securing Active Directory: 
https://docs.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory


