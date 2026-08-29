# Subscription: Azure subscription 1

## SUBSCRIPTION OVERVIEW

<table>
  <tr>
    <th>Name</th>
    <td><b>Azure subscription 1</b></td>
  </tr>
  <tr>
    <th>Subscription Id</th>
    <td><code>61e2b1af-bc5a-48cb-b54b-97bffe22f871</code></td>
  </tr>
  <tr>
    <th>Parent Management Group</th>
    <td>9490256362</td>
  </tr>
  <tr>
    <th>Quota Id</th>
    <td>FreeTrial_2014-09-01</td>
  </tr>
  <tr>
    <th>State</th>
    <td>$\color{#008000}{\textsf Enabled}$</td>
  </tr>
</table>

## SUBSCRIPTION TAGS

:bookmark: No tags are defined for this subscription.

## POLICY COMPLIANCE SUMMARY

:memo: This section provides an overview of the policy compliance status for the subscription `Azure subscription 1`.

```mermaid
pie title Resources Compliance State
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#428000', 'pie2': '#FF0000', 'pieTitleTextSize': '20px', 'pieStrokeWidth': '1px', 'pieOuterStrokeWidth': '1px', 'pieLegendTextSize': '14px'}}}%%
"Compliant": 5
"Non-Compliant": 3

```

| Compliant |  Non Compliant |  Conflict |  Exempt |  Compliance Rating |
| :----: | :----: | :----: | :----: | :----: |
|  5 | 3 | 0 | 0 | $\color{#FF0000}{\textsf 62\\%  \space (5 \space out \space of \space 8)}$ |


:bulb: **Compliance Rating:**

- $\color{green}{\textsf{Green}}$: = 100%
- $\color{orange}{\textsf{Orange}}$: >= 80%
- $\color{red}{\textsf{Red}}$: < 80%

## MANAGEMENT GROUP HIERARCHY

<blockquote>

[!NOTE]

- This diagram illustrates the location of the subscription in the Management Group hierarchy.
- Any Azure Policy assignments created on the parent management groups and the subscription itself are applicable to the subscription.

</blockquote>

<details>

<summary>Click to expand</summary>

```mermaid
flowchart TD
linkStyle default interpolate stepAfter
classDef subscription fill:#d9f7be,stroke:#389e0d
classDef managementGroup fill:#bae7ff,stroke:#1890ff
    mg_9490256362["Dev
Policy Assignments: 0"]
    class mg_9490256362 managementGroup
    sub_61e2b1af_bc5a_48cb_b54b_97bffe22f871["Azure subscription 1
Policy Assignments: 4"]
    class sub_61e2b1af_bc5a_48cb_b54b_97bffe22f871 subscription
    mg_9490256362 --> sub_61e2b1af_bc5a_48cb_b54b_97bffe22f871
```

</details>



## POLICY ASSIGNMENTS

The following Policy Assignments are effective for the subscription:

### MANAGEMENT GROUP SCOPED POLICY ASSIGNMENTS

### SUBSCRIPTION SCOPED POLICY ASSIGNMENTS

:bookmark: **4** Policy Assignments are created on the scope of the subscription `Azure subscription 1` or resource groups in the subscription:

<details>

<summary>Click to expand</summary>

| Name | Display Name | Description | Compliance % | Exclusion Scopes |
| :--- | :----------- | :---------- | :----------: | :--------------- |
| [SecurityCenterBuiltIn](assign_securitycenterbuiltin_61e2b1af_bc5a_48cb_b54b_97bffe22f871) | ASC Default (subscription: 61e2b1af-bc5a-48cb-b54b-97bffe22f871) | This is the default set of policies monitored by Azure Security Center. It was automatically assigned as part of onboarding to Security Center. The default assignment contains only audit policies. For more information please visit https://aka.ms/ascpolicies | $\color{#FF0000}{\textsf 0\\%  \space (0 \space out \space of \space 3)}$ | ``null`` || [119d0309643c5e3a8b1df90b](assign_119d0309643c5e3a8b1df90b_61e2b1af_bc5a_48cb_b54b_97bffe22f871) | vijaya-Audit when a given service principal is not assigned to the Key Vault data plane | ``null`` | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | ``null`` || [3433f4d0d2c1596db20a26f5](assign_3433f4d0d2c1596db20a26f5_61e2b1af_bc5a_48cb_b54b_97bffe22f871) | vijay Add a tag to resources | ``null`` | $\color{#008000}{\textsf 100\\%  \space (7 \space out \space of \space 7)}$ | ``null`` || [80ba13642a495ac09ee8eecf](assign_80ba13642a495ac09ee8eecf_61e2b1af_bc5a_48cb_b54b_97bffe22f871) | Vijaya- Private endpoint connections on Batch accounts should be enabled | ``null`` | $\color{#008000}{\textsf 100\\%  \space (0 \space out \space of \space 0)}$ | ``null`` |

:bulb: **Compliance Rating:**

- $\color{green}{\textsf{Green}}$: = 100%
- $\color{orange}{\textsf{Orange}}$: >= 80%
- $\color{red}{\textsf{Red}}$: < 80%


</details>



## POLICY EXEMPTIONS

:bookmark: No Policy Exemptions are effective for the subscription.




