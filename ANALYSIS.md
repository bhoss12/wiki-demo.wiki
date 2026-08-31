# APP 1 DEV POLICY ANALYSIS

## INTRODUCTION

This page contains analysis and recommendations for the Azure policy resources that are applicable to the following subscriptions:

- Azure subscription 1




## POLICY CONTROL COVERAGE

:memo: This section provides an overview of the policy control coverage for the environment.

<blockquote>

[!NOTE]

- The `Initiative Categories` column indicates the Azure services that the policies in the security control are targeting.
- This information is fetched from the `category` field in the policy initiative metadata.
- If the data is not accurate, make sure the `category` field in the policy initiative metadata is correctly populated.

</blockquote>

The following unique control IDs have mapped to assigned policies:

### MICROSOFT CLOUD SECURITY BENCHMARK V3.0 - Compliance Summary

<details>

<summary>Click to expand</summary>

:memo: This section provides an overview of the policy compliance status for the security framework `MICROSOFT CLOUD SECURITY BENCHMARK V3.0`.

```mermaid
pie title Resource Compliance State
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#428000', 'pie2': '#FF0000', 'pieTitleTextSize': '20px', 'pieStrokeWidth': '1px', 'pieOuterStrokeWidth': '1px', 'pieLegendTextSize': '14px'}}}%%
"Compliant": 1
"Non-Compliant": 62

```

| Compliant |  Non Compliant |  Conflict |  Exempt |  Compliance Rating |
| :----: | :----: | :----: | :----: | :----: |
|  1 | 62 | 0 | 0 | $\color{#FF0000}{\textsf 2\\%  \space (1 \space out \space of \space 63)}$ |


:bulb: **Compliance Rating:**

- $\color{green}{\textsf{Green}}$: = 100%
- $\color{orange}{\textsf{Orange}}$: >= 80%
- $\color{red}{\textsf{Red}}$: < 80%



|  Name |  Title |  Security Control Category |  Policy Count |  Compliance Rating |  Initiative Categories |
| :----- | :----- | :----- | :----- | :----- | :----- |
|  `AMicrosoft cloud security benchmark IR-5` | [IR-5 Detection and analysis - prioritize incidents](sc_azure_security_benchmark_v3_0_ir_5) | Incident Response | 17 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 11)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark DP-1` | [DP-1 Discover, classify, and label sensitive data  ](sc_azure_security_benchmark_v3_0_dp_1) | Data Protection | 1 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark DP-2` | [DP-2 Monitor anomalies and threats targeting sensitive data](sc_azure_security_benchmark_v3_0_dp_2) | Data Protection | 6 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 5)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark DP-8` | [DP-8 Ensure security of key and certificate repository ](sc_azure_security_benchmark_v3_0_dp_8) | Data Protection | 6 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark ES-1` | [ES-1 Use Endpoint Detection and Response (EDR)](sc_azure_security_benchmark_v3_0_es_1) | Endpoint Security | 1 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark IR-2` | [IR-2 Preparation - setup incident notification](sc_azure_security_benchmark_v3_0_ir_2) | Incident Response | 3 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 3)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark IR-3` | [IR-3 Detection and analysis - create incidents based on high-quality alerts](sc_azure_security_benchmark_v3_0_ir_3) | Incident Response | 17 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 11)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark LT-1` | [LT-1 Enable threat detection capabilities](sc_azure_security_benchmark_v3_0_lt_1) | Logging and Threat Detection | 20 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 11)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark LT-2` | [LT-2 Enable threat detection for identity and access management](sc_azure_security_benchmark_v3_0_lt_2) | Logging and Threat Detection | 19 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 10)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark PA-4` | [PA-4 Review and reconcile user access regularly](sc_azure_security_benchmark_v3_0_pa_4) | Privileged Access | 5 | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 5)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark PA-1` | [PA-1 Separate and limit highly privileged/administrative users](sc_azure_security_benchmark_v3_0_pa_1) | Privileged Access | 4 | $\color{#FF0000}{\textsf 25\\%  \space (1 \space out \space of \space 4)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark AM-2` | [AM-2 Use only approved services ](sc_azure_security_benchmark_v3_0_am_2) | Asset Management | 3 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark AM-3` | [AM-3 Ensure security of asset lifecycle management ](sc_azure_security_benchmark_v3_0_am_3) | Asset Management | 1 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark BR-1` | [BR-1 Ensure regular automated backups](sc_azure_security_benchmark_v3_0_br_1) | Backup and Recovery | 4 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark BR-2` | [BR-2 Protect backup and recovery data](sc_azure_security_benchmark_v3_0_br_2) | Backup and Recovery | 4 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark DP-3` | [DP-3 Encrypt sensitive data in transit](sc_azure_security_benchmark_v3_0_dp_3) | Data Protection | 15 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark DP-4` | [DP-4 Enable data at rest encryption by default](sc_azure_security_benchmark_v3_0_dp_4) | Data Protection | 8 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark DP-5` | [DP-5 Use customer-managed key option in data at rest encryption when required](sc_azure_security_benchmark_v3_0_dp_5) | Data Protection | 11 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark DP-6` | [DP-6 Use a secure key management process](sc_azure_security_benchmark_v3_0_dp_6) | Data Protection | 3 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark DP-7` | [DP-7 Use a secure certificate management process](sc_azure_security_benchmark_v3_0_dp_7) | Data Protection | 1 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark DS-6` | [DS-6 Enforce security of workload throughout DevOps lifecycle](sc_azure_security_benchmark_v3_0_ds_6) | DevOps Security | 2 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark ES-2` | [ES-2 Use modern anti-malware software](sc_azure_security_benchmark_v3_0_es_2) | Endpoint Security | 1 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark IM-1` | [IM-1 Use centralized identity and authentication system](sc_azure_security_benchmark_v3_0_im_1) | Identity Management | 17 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark IM-3` | [IM-3 Manage application identities securely and automatically](sc_azure_security_benchmark_v3_0_im_3) | Identity Management | 3 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark IM-4` | [IM-4 Authenticate server and services](sc_azure_security_benchmark_v3_0_im_4) | Identity Management | 4 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark IM-6` | [IM-6 Use strong authentication controls](sc_azure_security_benchmark_v3_0_im_6) | Identity Management | 1 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark IM-8` | [IM-8 Restrict the exposure of credential and secrets](sc_azure_security_benchmark_v3_0_im_8) | Identity Management | 2 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark IR-4` | [IR-4 Detection and analysis - investigate an incident](sc_azure_security_benchmark_v3_0_ir_4) | Incident Response | 1 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark LT-3` | [LT-3 Enable logging for security investigation](sc_azure_security_benchmark_v3_0_lt_3) | Logging and Threat Detection | 16 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark LT-6` | [LT-6 Configure log storage retention](sc_azure_security_benchmark_v3_0_lt_6) | Logging and Threat Detection | 1 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark NS-1` | [NS-1 Establish network segmentation boundaries ](sc_azure_security_benchmark_v3_0_ns_1) | Network Security | 4 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark NS-2` | [NS-2 Secure cloud services with network controls](sc_azure_security_benchmark_v3_0_ns_2) | Network Security | 44 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark NS-3` | [NS-3 Deploy firewall at the edge of enterprise network](sc_azure_security_benchmark_v3_0_ns_3) | Network Security | 4 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark NS-5` | [NS-5 Deploy DDOS protection](sc_azure_security_benchmark_v3_0_ns_5) | Network Security | 1 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark NS-6` | [NS-6 Deploy web application firewall](sc_azure_security_benchmark_v3_0_ns_6) | Network Security | 2 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark NS-8` | [NS-8 Detect and disable insecure services and protocols](sc_azure_security_benchmark_v3_0_ns_8) | Network Security | 2 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark PA-2` | [PA-2 Avoid standing access for accounts and permissions](sc_azure_security_benchmark_v3_0_pa_2) | Privileged Access | 1 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark PA-7` | [PA-7 Follow just enough administration (least privilege) principle](sc_azure_security_benchmark_v3_0_pa_7) | Privileged Access | 4 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark PV-2` | [PV-2 Audit and enforce secure configurations](sc_azure_security_benchmark_v3_0_pv_2) | Posture and Vulnerability Management | 24 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark PV-4` | [PV-4 Audit and enforce secure configurations for compute resources](sc_azure_security_benchmark_v3_0_pv_4) | Posture and Vulnerability Management | 13 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark PV-5` | [PV-5 Perform vulnerability assessments](sc_azure_security_benchmark_v3_0_pv_5) | Posture and Vulnerability Management | 4 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |
|  `Microsoft cloud security benchmark PV-6` | [PV-6 Rapidly and automatically remediate vulnerabilities](sc_azure_security_benchmark_v3_0_pv_6) | Posture and Vulnerability Management | 6 | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | <ul><li>`Security Center`</li></ul> |


[:arrow_up: Back to Top](#policy-control-coverage)

</details>

:bulb: **Compliance Rating:**

- $\color{green}{\textsf{Green}}$: 100%
- $\color{orange}{\textsf{Orange}}$: Above 80%
- $\color{red}{\textsf{Red}}$: Below 80%


