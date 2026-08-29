# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK NS-1

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark NS-1** | 
| Title | NS-1 Establish network segmentation boundaries | 
| Responsibility | Shared | 
| Category | `Network Security` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-network-security#ns-1-establish-network-segmentation-boundaries) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_NS-1` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark NS-1`.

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

:bookmark: This policy metadata has been mapped to 4 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `networkSecurityGroupsOnSubnetsMonitoring` | [e71308d3-144b-4262-b144-efdc3cc90517](def_e71308d3_144b_4262_b144_efdc3cc90517) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `networkSecurityGroupsOnVirtualMachinesMonitoring` | [f6de0be7-9a8a-4b8a-b349-43cf02d22f7c](def_f6de0be7_9a8a_4b8a_b349_43cf02d22f7c) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `networkSecurityGroupsOnInternalVirtualMachinesMonitoring` | [bb91dfba-c30d-4263-9add-9c2384e659a6](def_bb91dfba_c30d_4263_9add_9c2384e659a6) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `nextGenerationFirewallMonitoring` | [9daedab3-fb2d-461e-b861-71790eead4f6](def_9daedab3_fb2d_461e_b861_71790eead4f6) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Ensure that your virtual network deployment aligns to your enterprise segmentation strategy defined in the GS-2 security control. Any workload that could incur higher risk for the organization should be in isolated virtual networks. 
Examples of high-risk workload include:
- An application storing or processing highly sensitive data.
- An external network-facing application accessible by the public or users outside of your organization.
- An application using insecure architecture or containing vulnerabilities that cannot be easily remediated.

To enhance your enterprise segmentation strategy, restrict or monitor traffic between internal resources using network controls. For specific, well-defined applications (such as a 3-tier app), this can be a highly secure "deny by default, permit by exception" approach by restricting the ports, protocols, source, and destination IPs of the network traffic. If you have many applications and endpoints interacting with each other, blocking traffic may not scale well, and you may only be able to monitor traffic. 

**Azure Guidance:**
Create a virtual network (VNet) as a fundamental segmentation approach in your Azure network, so resources such as VMs can be deployed into the VNet within a network boundary. To further segment the network, you can create subnets inside VNet for smaller sub-networks.

Use network security groups (NSG) as a network layer control to restrict or monitor traffic by port, protocol, source IP address, or destination IP address.  

You can also use application security groups (ASGs) to simplify complex configuration. Instead of defining policy based on explicit IP addresses in network security groups, ASGs enable you to configure network security as a natural extension of an application's structure, allowing you to group virtual machines and define network security policies based on those groups. 

**Implementation and additional context:**
Azure Virtual Network concepts and best practices:
https://docs.microsoft.com/azure/virtual-network/concepts-and-best-practices

Add, change, or delete a virtual network subnet:
https://docs.microsoft.com/azure/virtual-network/virtual-network-manage-subnet

How to create a network security group with security rules:
https://docs.microsoft.com/azure/virtual-network/tutorial-filter-network-traffic

Understand and use application security groups:
https://docs.microsoft.com/azure/virtual-network/network-security-groups-overview#application-security-groups


