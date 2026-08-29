# APP 1 DEV POLICY SUMMARY

## INTRODUCTION

The **`APP 1 DEV POLICY`** Wiki provides an detailed information of the policy `assignments`, `initiatives`, `definitions`, and `exemptions` that impact the following [Azure subscriptions](SUBSCRIPTIONS) that are hosting the application:


- [Azure subscription 1](sub_61e2b1af_bc5a_48cb_b54b_97bffe22f871)

The intended audience for this wiki are the `application owners`, `application and security architects`, `developers` and `support staff` for a particular application that consumes resources in the subscriptions listed above.

The application team can use this wiki to understand the restriction and requirements for deploying resources to the application landing zones.

## OVERVIEW

### Overall Policy Compliance Summary

:memo: This section provides an overview of the overall policy compliance status for the **[1](SUBSCRIPTIONS)** subscriptions that are hosting the application.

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

### Active Policy Resources

:bookmark: The following Azure Policy resources are active for the in-scope subscriptions:

|  Resource Type |  Count |  Description |
| :----- | :----- | :----- |
|  Policy Assignments | [4](ASSIGNMENTS) | Assignments applicable to the selected subscriptions. |
|  Assigned Policy Initiatives | [1](INITIATIVES) | Assigned initiatives. |
|  Assigned Policy Definitions | [227](DEFINITIONS) | Definitions that are directly assigned or member of assigned policy initiatives. |
|  Policy Exemptions | 0 | Exemptions applicable to the selected subscriptions. |


### Policy Categories

:bookmark: **1** unique categories have been identified from the category metadata property of the assigned policy initiatives:

<details>

<summary>Click to expand Category Details</summary>

|  Category |  Initiatives |
| :----- | :----: |
|  Security Center | 1 |


</details>

### Analysis

:bulb: The [ANALYSIS](ANALYSIS) page provides an analysis of the current policy coverage for all the subscriptions that are part of the application.


