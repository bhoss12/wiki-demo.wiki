# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK PV-2

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark PV-2** | 
| Title | PV-2 Audit and enforce secure configurations | 
| Responsibility | Shared | 
| Category | `Posture and Vulnerability Management` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-posture-vulnerability-management#pv-2-audit-and-enforce-secure-configurations) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_PV-2` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark PV-2`.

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

:bookmark: This policy metadata has been mapped to 24 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `functionAppDisableRemoteDebuggingMonitoring` | [0e60b895-3786-45da-8377-9c6b4b6ac5f9](def_0e60b895_3786_45da_8377_9c6b4b6ac5f9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `KubernetesClustersShouldNotGrantCAPSYSADMINSecurityCapabilitiesMonitoringEffect` | [d2e7ea85-6b44-4317-a0be-1b951587f626](def_d2e7ea85_6b44_4317_a0be_1b951587f626) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `KubernetesClustersShouldDisableAutomountingAPICredentialsMonitoringEffect` | [423dd1ba-798e-40e4-9c4d-b6902674b423](def_423dd1ba_798e_40e4_9c4d_b6902674b423) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `KubernetesClustersShouldNotUseTheDefaultNamespaceMonitoringEffect` | [9f061a12-e40d-4183-a00e-171812443373](def_9f061a12_e40d_4183_a00e_171812443373) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `azureMachineLearningComputeInstancesshouldUseTheLatestOsImage` | [f110a506-2dcb-422e-bcea-d533fc8c35e2](def_f110a506_2dcb_422e_bcea_d533fc8c35e2) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `AllowedHostPathVolumesInKubernetesCluster` | [098fc59e-46c7-4d99-9b16-64990e543d75](def_098fc59e_46c7_4d99_9b16_64990e543d75) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `AllowedHostNetworkingAndPortsInKubernetesCluster` | [82985f06-dc18-4a48-bc1c-b9f4f0098cfe](def_82985f06_dc18_4a48_bc1c_b9f4f0098cfe) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `AllowedAppArmorProfilesInKubernetesCluster` | [511f5417-5d12-434d-ab2e-816901e72a5e](def_511f5417_5d12_434d_ab2e_816901e72a5e) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `AllowedCapabilitiesInKubernetesCluster` | [c26596ff-4d70-4e6a-9a30-c2506bd2f80c](def_c26596ff_4d70_4e6a_9a30_c2506bd2f80c) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `ReadOnlyRootFileSystemInKubernetesCluster` | [df49d893-a74c-421d-bc95-c663042e5b80](def_df49d893_a74c_421d_bc95_c663042e5b80) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `NoSharingSensitiveHostNamespacesInKubernetes` | [47a1ee2f-2a2a-4576-bf2a-e0e36709c2b8](def_47a1ee2f_2a2a_4576_bf2a_e0e36709c2b8) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `NoPrivilegeEscalationInKubernetesCluster` | [1c6e92c9-99f0-4e55-9cf2-0c234dc48f99](def_1c6e92c9_99f0_4e55_9cf2_0c234dc48f99) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `MustRunAsNonRoot` | [f06ddb64-5fa3-4b77-b166-acb36f7f6042](def_f06ddb64_5fa3_4b77_b166_acb36f7f6042) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `memoryAndCPULimitsInKubernetesCluster` | [e345eecc-fa47-480f-9e88-67dcc122b164](def_e345eecc_fa47_480f_9e88_67dcc122b164) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `allowedServicePortsInKubernetesCluster` | [233a2a17-77ca-4fb1-9b6b-69223d272a44](def_233a2a17_77ca_4fb1_9b6b_69223d272a44) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `privilegedContainersShouldBeAvoided` | [95edb821-ddaf-4404-9732-666045e056b4](def_95edb821_ddaf_4404_9732_666045e056b4) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `ensureAllowedContainerImagesInKubernetesCluster` | [febd0533-8e55-448f-b837-bd0e06f16469](def_febd0533_8e55_448f_b837_bd0e06f16469) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `arcEnabledKubernetesClustersShouldHaveAzurePolicyExtensionInstalled` | [6b2122c1-8120-4ff5-801b-17625a355590](def_6b2122c1_8120_4ff5_801b_17625a355590) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `azurePolicyAddonStatus` | [0a15ec92-a229-4763-bb14-0ea34a568f8d](def_0a15ec92_a229_4763_bb14_0ea34a568f8d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `webAppRestrictCORSAccessMonitoring` | [5744710e-cc2f-4ee8-8809-3b11e89f4bc9](def_5744710e_cc2f_4ee8_8809_3b11e89f4bc9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `functionAppRestrictCORSAccessMonitoring` | [0820b7b9-23aa-4725-a1ce-ae4558f718e5](def_0820b7b9_23aa_4725_a1ce_ae4558f718e5) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `webAppDisableRemoteDebuggingMonitoring` | [cb510bfd-1cba-4d9f-a230-cb0976f4bb71](def_cb510bfd_1cba_4d9f_a230_cb0976f4bb71) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `aPIManagementServiceShouldHaveDirectManagementEndpointDisabled` | [b741306c-968e-4b67-b916-5675e5c709f4](def_b741306c_968e_4b67_b916_5675e5c709f4) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `aPIManagementServicePlatformVersionShouldBeStv2` | [1dc2fc00-2245-4143-99f4-874c937f13ef](def_1dc2fc00_2245_4143_99f4_874c937f13ef) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Continuously monitor and alert when there is a deviation from the defined configuration baseline. Enforce the desired configuration according to the baseline configuration by denying the non-compliant configuration or deploy a configuration. 

**Azure Guidance:**
Use Microsoft Defender for Cloud to configure Azure Policy to audit and enforce configurations of your Azure resources. Use Azure Monitor to create alerts when there is a configuration deviation detected on the resources. 

Use Azure Policy [deny] and [deploy if not exist] rule to enforce secure configuration across Azure resources. 

For resource configuration audit and enforcement not supported by Azure Policy, you may need to write your own scripts or use third-party tooling to implement the configuration audit and enforcement. 

**Implementation and additional context:**
Understand Azure Policy effects: 
https://docs.microsoft.com/azure/governance/policy/concepts/effects

Create and manage policies to enforce compliance: 
https://docs.microsoft.com/azure/governance/policy/tutorials/create-and-manage

Get compliance data of Azure resources:
https://docs.microsoft.com/azure/governance/policy/how-to/get-compliance-data


