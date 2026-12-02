# My Enterprise LAB Architecture

[View my original PNETLab LAB topology](PNETLab-Enterprise-LAB.png). The logical diagram follows the visible wired topology and identifies planned relationships. Exact forwarding paths and security policies remain subject to LAB validation.

```mermaid
%%{init: {"htmlLabels":false,"flowchart":{"htmlLabels":false,"nodeSpacing":42,"rankSpacing":45,"padding":20,"wrappingWidth":220}}}%%
flowchart TB
    subgraph MGMT["Dedicated Management"]
        PC["MGMT-PC"] --- MSW["ISE-MGMT-SW"]
    end
    subgraph HQ["HQ Enterprise LAB"]
        C1["NXOS-9500v-1"] ---|"vPC planned"| C2["NXOS-9500v-2"]
        A1["C9K-UADP-01"]
        A2["C9K-UADP-02"]
        C1 --- A1
        C1 --- A2
        C2 --- A1
        C2 --- A2
        A1 --- ISE["Cisco ISE 3.4.0"]
        A1 --- WIN["Win-SRV-2022"]
        A2 --- CORP["Windows wired<br/>endpoints"]
        A2 --- LINUX["Linux_Server-24"]
        A2 --- MAB["Android_Tablet"]
    end
    subgraph SEC["Enterprise Firewalls"]
        FTD["Cisco_FTD"]
        PA["PaloAlto_FW"]
        FG["Fortinet_FW"]
    end
    subgraph WAN["WAN and Branch LAB"]
        INT["Simulated<br/>Internet"]
        XR["xrv9k-ISP"]
        BR["C8K-Branch"] --- BSW["C9K-SW-Branch"]
        BSW --- BPC["Branch wired<br/>endpoints"]
        REM["Remote_Employee_<br/>Win11"] --- INT
        XR --- BR
    end
    MSW -.- C1
    MSW -.- C2
    MSW -.- FTD
    MSW -.- PA
    MSW -.- FG
    C1 --- FTD
    C2 --- PA
    C1 --- FG
    C2 --- FG
    FTD --- INT
    PA --- XR
    REM -.->|"Planned VPN"| FTD
    PA -.->|"Planned IPsec"| BR
```

## Dedicated Management Architecture

This is the intended management topology. Interface and VLAN identifiers are omitted; planned device links are not represented as verified.

```mermaid
%%{init: {"htmlLabels":false,"flowchart":{"htmlLabels":false,"nodeSpacing":42,"rankSpacing":45,"padding":20,"wrappingWidth":220}}}%%
flowchart TB
    PC["Management Workstation"]
    SW["Dedicated Management<br/>Switch"]
    FTD["Cisco FTD Management"]
    NX1["Nexus Core 01"]
    NX2["Nexus Core 02"]
    PA["Palo Alto Management"]
    FGT["FortiGate Management"]
    PC --- SW
    SW --- FTD
    SW --- NX1
    SW --- NX2
    SW --- PA
    SW --- FGT
```

## Implementation Stage Lifecycle

```mermaid
%%{init: {"htmlLabels":false,"flowchart":{"htmlLabels":false,"nodeSpacing":42,"rankSpacing":45,"padding":20,"wrappingWidth":220}}}%%
flowchart TD
    A["Stage A - Network<br/>Underlay and<br/>Foundation"]
    B["Stage B - Windows<br/>Server and Cisco ISE"]
    C["Stage C - Firewalls<br/>and Remote<br/>Connectivity"]
    D["Stage D - ISE Security<br/>Policies"]
    E["Stage E - Upgrade and<br/>Migration"]
    F["Final Enterprise<br/>Acceptance"]
    A --> GA{"Stage A Accepted?"}
    GA -->|"Yes"| B
    GA -->|"No"| A
    B --> GB{"Stage B Accepted?"}
    GB -->|"Yes"| C
    GB -->|"No"| B
    C --> GC{"Stage C Accepted?"}
    GC -->|"Yes"| D
    GC -->|"No"| C
    D --> GD{"Stage D Accepted?"}
    GD -->|"Yes"| E
    GD -->|"No"| D
    E --> GE{"Migration Accepted?"}
    GE -->|"Yes"| F
    GE -->|"No"| E
```

## Current Stage A

```mermaid
%%{init: {"htmlLabels":false,"flowchart":{"htmlLabels":false,"nodeSpacing":42,"rankSpacing":45,"padding":20,"wrappingWidth":220}}}%%
flowchart TD
    A["Stage A -<br/>Infrastructure<br/>Foundation<br/>2 of 107 LABs accepted"]
    A --> P1["Phase 01 - Inventory<br/>and Recovery<br/>2 of 21 accepted -<br/>Current"]
    P1 --> P2["Phase 02 - Physical<br/>and Management<br/>Connectivity<br/>0 of 17 accepted"]
    P2 --> P3["Phase 03 - VLANs and<br/>Layer 2<br/>0 of 22 accepted"]
    P3 --> P4["Phase 04 - Layer 3 and<br/>Routing<br/>0 of 21 accepted"]
    P4 --> P5["Phase 05 - Nexus vPC<br/>and Resilience<br/>0 of 26 accepted"]
    P1 --> L1["A01-LAB-01 -<br/>Management Switch<br/>Accepted"]
    L1 --> L2["A01-LAB-02 -<br/>Management Workstation<br/>Accepted"]
    L2 --> L3["A01-LAB-03 - Nexus<br/>Core Switch<br/>Next - Read-only<br/>Discovery"]
```

[A01-LAB-01](../LABs/Stage-A/Phase-01/A01-LAB-01/README.md) | [A01-LAB-02](../LABs/Stage-A/Phase-01/A01-LAB-02/README.md)

## Next LAB - A01-LAB-03

![Original PNETLab management and core detail](PNETLab-Management-LAB.png)

The next read-only inventory targets NXOS-9500v-1. Only the management workstation, management switch and target core are relevant to this view. The next LAB has not started.

```mermaid
%%{init: {"htmlLabels":false,"flowchart":{"htmlLabels":false,"nodeSpacing":42,"rankSpacing":45,"padding":20,"wrappingWidth":220}}}%%
flowchart TB
    PC["MGMT-PC"] --- SW["ISE-MGMT-SW"]
    SW -.- CORE["NXOS-9500v-1"]
```
