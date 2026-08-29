# BUILT-IN CONTROL: MICROSOFT CLOUD SECURITY BENCHMARK DP-8

## OVERVIEW

| Property | Value | 
| :--------- | :------ |
| Id | **Microsoft cloud security benchmark DP-8** | 
| Title | DP-8 Ensure security of key and certificate repository | 
| Responsibility | Shared | 
| Category | `Data Protection` | 
| Framework | MICROSOFT CLOUD SECURITY BENCHMARK V3.0 | 
| In Use | `TRUE` | 
| Additional Content | [Read More](https://learn.microsoft.com/security/benchmark/azure/mcsb-data-protection#dp-8-ensure-security-of-key-and-certificate-repository) | 
| Resource Id | `/providers/Microsoft.PolicyInsights/policyMetadata/Azure_Security_Benchmark_v3.0_DP-8` | 
| Source | Azure | 


## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the Security Control `Microsoft cloud security benchmark DP-8`.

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

:bookmark: This policy metadata has been mapped to 6 policy definitions in policy initiatives.

<details>

<summary>Click to expand</summary>

|  Initiative |  Reference Id |  Definition |  Initiative Assigned |  Compliance Rating |
| :----- | :----- | :----- | :----- | :----- |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `keyVaultsAdvancedDataSecurityMonitoringEffect` | [0e6763cc-5078-4e64-889d-ff4d9a839047](def_0e6763cc_5078_4e64_889d_ff4d9a839047) | TRUE | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 1)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `diagnosticsLogsInKeyVaultMonitoring` | [cf820ca0-f99e-4f3e-84fb-66e913812d21](def_cf820ca0_f99e_4f3e_84fb_66e913812d21) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `keyVaultsShouldHavePurgeProtectionEnabledMonitoringEffect` | [0b60c0b2-2dc2-4e1c-b5c9-abbed971de53](def_0b60c0b2_2dc2_4e1c_b5c9_abbed971de53) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `keyVaultsShouldHaveSoftDeleteEnabledMonitoringEffect` | [1e66c121-a66a-4b1f-9b83-0fd99bf0fc2d](def_1e66c121_a66a_4b1f_9b83_0fd99bf0fc2d) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `firewallShouldBeEnabledOnKeyVaultMonitoringEffect` | [55615ac9-af46-4a59-874e-391cc3dfb490](def_55615ac9_af46_4a59_874e_391cc3dfb490) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
|  [1f3afdf9-d0c9-4c3d-847f-89da613e70a8](init_1f3afdf9_d0c9_4c3d_847f_89da613e70a8) | `privateEndpointShouldBeConfiguredForKeyVaultMonitoringEffect` | [a6abeaec-4d90-4a02-805f-6b26c4d3fbe9](def_a6abeaec_4d90_4a02_805f_6b26c4d3fbe9) | TRUE | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ |
</details>

## CUSTOMER ACTIONS

**Security Principle:**
Ensure the security of the key vault service used for the cryptographic key and certificate lifecycle management. Harden your key vault service through access control, network security, logging and monitoring and backup to ensure keys and certificates are always protected using the maximum security.

**Azure Guidance:**
Secure your cryptographic keys and certificates by hardening your Azure Key Vault service through the following controls:
- Restrict the access to keys and certificates in Azure Key Vault using built-in access policies or Azure RBAC to ensure the least privileges principle are in place for management plane access and data plane access. 
- Secure the Azure Key Vault using Private Link and Azure Firewall to ensure the minimal exposure of the service 
- Ensure separation of duties is place for users who manages encryption keys not have the ability to access encrypted data, and vice versa. 
- Use managed identity to access keys stored in the Azure Key Vault in your workload applications.
- Never have the keys stored in plaintext format outside of the Azure Key Vault.
- When purging data, ensure your keys are not deleted before the actual data, backups and archives are purged.
- Backup your keys and certificates using the Azure Key Vault. Enable soft delete and purge protection to avoid accidental deletion of keys. 
- Turn on Azure Key Vault logging to ensure the critical management plane and data plane activities are logged. 

**Implementation and additional context:**
Azure Key Vault overview: 
https://docs.microsoft.com/azure/key-vault/general/overview

Azure Key Vault security best practices:
https://docs.microsoft.com/azure/key-vault/general/best-practices

Use managed identity to access Azure Key Vault:
https://docs.microsoft.com/azure/active-directory/managed-identities-azure-resources/tutorial-windows-vm-access-nonaad





