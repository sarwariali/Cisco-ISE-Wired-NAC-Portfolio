# My Enterprise LAB Architecture

The following diagram represents my intended enterprise architecture, including planned components. Exact forwarding paths, addressing, interface assignments and security policies remain subject to LAB validation.

```mermaid
flowchart TB
    subgraph MGMT["Dedicated Management Infrastructure"]
        MGMTPC["Management Workstation"]
        MGMTSW["Management Switch"]
        MGMTPC --- MGMTSW
    end
    subgraph HQ["Headquarters Enterprise Infrastructure"]
        NX1["Nexus Core 01"]
        NX2["Nexus Core 02"]
        SW1["Catalyst Access 01"]
        SW2["Catalyst Access 02"]
        ISE["Cisco ISE 3.4 to 3.5"]
        WIN["Windows Server 2022"]
        CORP["Corporate Wired Endpoints"]
        OTHER["Contractor, Guest and MAB Endpoints"]
        NX1 --- NX2
        NX1 --- SW1
        NX1 --- SW2
        NX2 --- SW1
        NX2 --- SW2
        SW1 --- ISE
        SW1 --- WIN
        SW1 --- CORP
        SW2 --- OTHER
    end
    subgraph SECURITY["Enterprise Security Infrastructure"]
        FTD["Cisco FTD and FDM"]
        PA["Palo Alto Firewall"]
        FGT["FortiGate Firewall"]
    end
    subgraph EXTERNAL["WAN and Remote Connectivity"]
        WAN["Simulated Internet and ISP"]
        C8K["Branch Catalyst 8000V"]
        BRANCH["Branch LAN"]
        REMOTE["Remote Windows 11 Endpoint"]
    end
    MGMTSW -.-> NX1
    MGMTSW -.-> NX2
    MGMTSW -.-> FTD
    MGMTSW -.-> PA
    MGMTSW -.-> FGT
    NX1 --- FTD
    NX2 --- PA
    FGT --- HQ
    FTD --- WAN
    PA --- WAN
    WAN --- C8K
    C8K --- BRANCH
    REMOTE -.->|"Planned Secure Client VPN"| WAN
    PA -.->|"Planned Site-to-Site IPsec"| C8K
```

## Dedicated Management Architecture

This is the intended management topology. Interface and VLAN identifiers are omitted; planned device links are not represented as verified.

```mermaid
flowchart TB
    PC["Management Workstation"]
    SW["Dedicated Management Switch"]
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
flowchart TD
    A["Stage A - Network Underlay and Foundation"]
    B["Stage B - Windows Server and Cisco ISE"]
    C["Stage C - Firewalls and Remote Connectivity"]
    D["Stage D - ISE Security Policies"]
    E["Stage E - Upgrade and Migration"]
    F["Final Enterprise Acceptance"]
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
flowchart TD
    A["Stage A - Infrastructure Foundation<br/>2 of 107 LABs accepted"]
    A --> P1["Phase 01 - Inventory and Recovery<br/>2 of 21 accepted - Current"]
    P1 --> P2["Phase 02 - Physical and Management Connectivity<br/>0 of 17 accepted"]
    P2 --> P3["Phase 03 - VLANs and Layer 2<br/>0 of 22 accepted"]
    P3 --> P4["Phase 04 - Layer 3 and Routing<br/>0 of 21 accepted"]
    P4 --> P5["Phase 05 - Nexus vPC and Resilience<br/>0 of 26 accepted"]
    P1 --> L1["A01-LAB-01 - Management Switch<br/>Accepted"]
    L1 --> L2["A01-LAB-02 - Management Workstation<br/>Accepted"]
    L2 --> L3["A01-LAB-03 - Nexus Core Switch<br/>Next - Read-only Discovery"]
```

[A01-LAB-01](../LABs/Stage-A/Phase-01/A01-LAB-01/README.md) | [A01-LAB-02](../LABs/Stage-A/Phase-01/A01-LAB-02/README.md)
