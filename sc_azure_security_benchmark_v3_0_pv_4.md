# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK PV-4

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark PV-4** | 
| Title | PV-4 Audit and enforce secure configurations for compute resources | 
| Responsibility | Shared | 
| Category | `Posture and Vulnerability Management` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-posture-vulnerability-management#pv-4-audit-and-enforce-secure-configurations-for-compute-resources) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_PV-4` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark PV-4`.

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

:bookmark: This policy metadata has been mapped to 13 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `gcExtOnVMMonitoring` | [ae89ebca-1c92-4898-ac2c-9f63decb045c](def_ae89ebca_1c92_4898_ac2c_9f63decb045c) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `gcExtOnVMWithNoSAMIMonitoring` | [d26f7642-7545-4e18-9b75-8c9bbdee3a9a](def_d26f7642_7545_4e18_9b75_8c9bbdee3a9a) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `windowsGuestConfigBaselinesMonitoring` | [72650e9f-97bc-4b2a-ab5f-9781a9fcecbc](def_72650e9f_97bc_4b2a_ab5f_9781a9fcecbc) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `linuxGuestConfigBaselinesMonitoring` | [fc9b3da7-8347-4380-8e70-0a0361d8dedd](def_fc9b3da7_8347_4380_8e70_0a0361d8dedd) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `VtpmShouldBeEnabledOnSupportedVirtualMachinesMonitoringEffect` | [1c30f9cd-b84c-49cc-aa2c-9288447cc3b3](def_1c30f9cd_b84c_49cc_aa2c_9288447cc3b3) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `previewSecureBootShouldBeEnabledOnSupportedWindowsVirtualMachinesMonitoringEffect` | [97566dd7-78ae-4997-8b36-1c7bfe0d8121](def_97566dd7_78ae_4997_8b36_1c7bfe0d8121) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `GuestAttestationExtensionShouldBeInstalledOnSupportedLinuxVirtualMachinesMonitoringEffect` | [672fe5a1-2fcd-42d7-b85d-902b6e28c6ff](def_672fe5a1_2fcd_42d7_b85d_902b6e28c6ff) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `GuestAttestationExtensionShouldBeInstalledOnSupportedLinuxVirtualMachinesScaleSetsMonitoringEffect` | [a21f8c92-9e22-4f09-b759-50500d1d2dda](def_a21f8c92_9e22_4f09_b759_50500d1d2dda) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `GuestAttestationExtensionShouldBeInstalledOnSupportedWindowsVirtualMachinesMonitoringEffect` | [1cb4d9c2-f88f-4069-bee0-dba239a57b09](def_1cb4d9c2_f88f_4069_bee0_dba239a57b09) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `GuestAttestationExtensionShouldBeInstalledOnSupportedWindowsVirtualMachinesScaleSetsMonitoringEffect` | [f655e522-adff-494d-95c2-52d4f6d56a42](def_f655e522_adff_494d_95c2_52d4f6d56a42) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `LinuxVirtualMachineShouldUseSignedAndTrustedBootComponentEffect` | [13a6c84f-49a5-410a-b5df-5b880c3fe009](def_13a6c84f_49a5_410a_b5df_5b880c3fe009) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `hciSecuredCoreComplianceMonitoringAtCluster` | [5e6bf724-0154-49bc-985f-27b2e07e636b](def_5e6bf724_0154_49bc_985f_27b2e07e636b) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `hciWdacComplianceMonitoringAtCluster` | [dad3a6b9-4451-492f-a95c-69efc6f3fada](def_dad3a6b9_4451_492f_a95c_69efc6f3fada) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Continuously monitor and alert when there is a deviation from the defined configuration baseline in your compute resources. Enforce the desired configuration according to the baseline configuration by denying the non-compliant configuration or deploy a configuration in compute resources. 

**Azure Guidance:**
Use Microsoft Defender for Cloud and Azure Policy guest configuration agent to regularly assess and remediate configuration deviations on your Azure compute resources, including VMs, containers, and others. In addition, you can use Azure Resource Manager templates, custom operating system images, or Azure Automation State Configuration to maintain the security configuration of the operating system.  Microsoft VM templates in conjunction with Azure Automation State Configuration can assist in meeting and maintaining security requirements.

Note: Azure Marketplace VM images published by Microsoft are managed and maintained by Microsoft.



**Implementation and additional context:**
How to implement Microsoft Defender for Cloud vulnerability assessment recommendations:
https://docs.microsoft.com/azure/security-center/security-center-vulnerability-assessment-recommendations

How to create an Azure virtual machine from an ARM template: 
https://docs.microsoft.com/azure/virtual-machines/windows/ps-template

Azure Automation State Configuration overview: 
https://docs.microsoft.com/azure/automation/automation-dsc-overview

Create a Windows virtual machine in the Azure portal: 
https://docs.microsoft.com/azure/virtual-machines/windows/quick-create-portal

Container security in Microsoft Defender for Cloud: 
https://docs.microsoft.com/azure/security-center/container-security


