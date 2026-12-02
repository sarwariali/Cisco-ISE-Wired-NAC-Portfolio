# Cisco ISE Enterprise Engineering Portfolio

**Enterprise Wired NAC | Network Security | Identity Management | Multi-Vendor Infrastructure | Disaster Recovery**

![Status](https://img.shields.io/badge/Project-In_Progress-blue)
![Platform](https://img.shields.io/badge/Platform-PNETLab-orange)
![Cisco ISE](https://img.shields.io/badge/Cisco_ISE-3.4_to_3.5-blue)
![Stages](https://img.shields.io/badge/Stages-5-green)
![Phases](https://img.shields.io/badge/Phases-22-purple)
![Planned LABs](https://img.shields.io/badge/Planned_LABs-387-blue)

## About My Project

I am designing and building a multi-vendor enterprise network security environment using Cisco Identity Services Engine (ISE) 3.4, with a planned upgrade and migration to Cisco ISE 3.5.

My objective is to develop practical engineering expertise in enterprise networking, identity-based access control, certificate-based authentication, network segmentation, infrastructure resilience, troubleshooting, and disaster recovery.

This portfolio showcases selected examples of my personal engineering work, hands-on implementations, technical designs, and verified project milestones.

## Quick Navigation

| Completed engineering LAB | Read online | View or download runbook |
|---|---|---|
| A01-LAB-01 - Management switch inventory, backup and recovery | [Configurations, verification and troubleshooting](LABs/Stage-A/Phase-01/A01-LAB-01/README.md) | [PDF](LABs/Stage-A/Phase-01/A01-LAB-01/documentation/A01-LAB-01--Runbook.pdf) |
| A01-LAB-02 - Management workstation inventory and backup | [Technical procedures and acceptance](LABs/Stage-A/Phase-01/A01-LAB-02/README.md) | Detailed runbook retained privately |

[Architecture and Mermaid diagrams](architecture/README.md) | [Engineering roadmap](#my-engineering-roadmap) | [Current stage and LAB progress](#current-stage-and-lab-progress)

## My Original PNETLab LAB Topology

This is my original virtual LAB environment, including enterprise switching, identity services, multi-vendor firewalls, WAN and branch connectivity. The screenshot records virtual wiring and device state, not end-to-end acceptance. Wireless equipment shown is outside the current wired NAC scope. Management uplink addresses are concealed.

[![My Original PNETLab LAB Topology](architecture/PNETLab-Enterprise-LAB.png)](architecture/PNETLab-Enterprise-LAB.png)

[View full-resolution LAB topology](architecture/PNETLab-Enterprise-LAB.png)

## Project Overview

| Engineering Metric | Scope |
|---|---|
| Engineering Stages | 5 |
| Technical Phases | 22 |
| Planned LABs | 387 |
| Environment | PNETLab |
| Architecture | Multi-Vendor Enterprise |
| Security Focus | Enterprise Wired NAC |
| Migration | Cisco ISE 3.4 to 3.5 |
| Project Status | In Progress |
| Accepted LABs | 2 of 387 (0.52%) |

## My Engineering Roadmap

| Stage | Engineering Focus | Phases | Planned LABs |
|---|---|---|---:|
| A | Enterprise Infrastructure Foundation | 01-05 | 107 |
| B | Windows Server, Active Directory, PKI and Cisco ISE | 06-10 | 70 |
| C | Multi-Vendor Firewalls, WAN and VPN | 11-16 | 86 |
| D | Cisco ISE Wired NAC and Security Policy | 17-20 | 84 |
| E | Cisco ISE Upgrade, Migration and Recovery | 21-22 | 40 |
| **Total** | | **22** | **387** |

## Technologies and Engineering Domains

### Enterprise LAB Networking

- Cisco Nexus and Catalyst
- VLANs, STP, LACP and vPC
- Enterprise routing and segmentation
- Infrastructure redundancy and resilience

### Identity and Network Access Control

- Cisco ISE 3.4 and 3.5
- Windows Server and Active Directory
- Enterprise PKI and Group Policy
- IEEE 802.1X, EAP-TLS, TEAP and MAB
- RADIUS, TACACS+ and Change of Authorization
- Dynamic VLANs and downloadable ACLs

### Multi-Vendor Network Security

- Cisco FTD
- Palo Alto Networks
- FortiGate
- Site-to-site IPsec VPN
- Remote-access VPN and Cisco Secure Client

### Advanced Security Integration

- Endpoint profiling
- Posture assessment
- Cisco TrustSec, SGTs and SGACLs
- pxGrid and API integrations

### Network Operations and Recovery

- Network automation
- Git-based configuration management
- Technical troubleshooting
- Configuration backup and integrity verification
- Rollback and disaster recovery
- Enterprise upgrade and migration

These technologies represent my planned project scope. Advanced features are subject to platform support, licensing, and available LAB resources.

## My Engineering LAB Methodology

1. Requirements analysis and technical design.
2. Infrastructure discovery and baseline assessment.
3. Configuration and controlled implementation.
4. Technical verification and traffic analysis.
5. Troubleshooting and root-cause investigation.
6. Failure testing and recovery validation.
7. Configuration backup and rollback planning.
8. Technical documentation and formal acceptance.

## Latest Verified Milestone

### A01-LAB-01 - Management Switch Inventory, Backup and Recovery

**Status: Completed and Accepted**


My first accepted LAB covered:

- Management infrastructure discovery.
- Protected native configuration backup.
- SHA-256 backup integrity verification.
- Independent configuration reconstruction.
- Configuration persistence and restart verification.
- Management connectivity validation.
- Preservation of the original working infrastructure.
- Controlled recovery environment isolation.

### A01-LAB-02 - Management Workstation Inventory and Configuration Backup

**Status: Completed and Accepted**

- Read-only Windows, network adapter and routing inventory.
- Management connectivity and forwarding baseline verification.
- Encrypted configuration archive and independent remote SHA-256 verification.
- Independent backup retention confirmed; detailed Word and PDF runbooks completed privately.
- Existing management paths preserved without network changes.

[Technical milestone and acceptance boundaries](LABs/Stage-A/Phase-01/A01-LAB-02/README.md)

### Next LAB

A01-LAB-03 - Nexus core-switch inventory and protected configuration backup (not started).

## Project Security

This public portfolio contains selected, sanitized descriptions and examples of my engineering work.

Actual credentials, sensitive configurations, private infrastructure records, recovery archives, and operational backups are maintained separately and are not published here.

I distinguish planned technologies from completed and verified implementations.

## Professional Development

Through this project, I am strengthening my practical capabilities in enterprise network engineering, network security, identity management, network automation, infrastructure troubleshooting, and operational resilience.

This is my ongoing personal engineering project, focused on hands-on implementation, enterprise architecture, technical troubleshooting, security integration, configuration management, and disaster recovery. I continuously develop, test, validate, and document my work in accordance with industry best practices and vendor technical standards.

## My Enterprise Architecture LAB

The following logical diagram follows the original PNETLab device layout and visible wired connections. Planned vPC and VPN relationships are not represented as operationally accepted. Exact forwarding paths and policies remain subject to individual LAB validation.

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

[Detailed architecture and management diagrams](architecture/README.md)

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

## Current Stage and LAB Progress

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

Stage A: **2/107 accepted (1.87%)**. Phase 01: **2/21 accepted (9.52%)**. Project: **2/387 accepted (0.52%)**.

| LAB | Status | Technical content |
|---|---|---|
| A01-LAB-01 | Accepted | [Configuration examples, troubleshooting, recovery, verification and LAB runbook](LABs/Stage-A/Phase-01/A01-LAB-01/README.md) |
| A01-LAB-02 | Accepted | [Management workstation inventory, backup verification and LAB runbook](LABs/Stage-A/Phase-01/A01-LAB-02/README.md) |
| A01-LAB-03 | Next / planned | Nexus core-switch inventory and protected backup |

### Completed LAB recovery topology

```mermaid
%%{init: {"htmlLabels":false,"flowchart":{"htmlLabels":false,"nodeSpacing":42,"rankSpacing":45,"padding":20,"wrappingWidth":220}}}%%
flowchart TB
    PC["Management Workstation"]
    subgraph BASE["Original Management<br/>Infrastructure"]
        O["Original Management<br/>Switch<br/>Working baseline<br/>retained"]
    end
    subgraph TEST["Isolated Recovery<br/>Environment"]
        R["Independent Recovery<br/>Switch<br/>Tested, stopped and<br/>disconnected"]
    end
    V["Protected<br/>Configuration Archive<br/>Integrity verified"]
    PC ---|"Original management path"| O
    PC -.-|"Temporary test path - disconnected"| R
    O -->|"Capture"| V
    V -->|"Reconstruction"| R
```

### Accepted management workstation topology

```mermaid
%%{init: {"htmlLabels":false,"flowchart":{"htmlLabels":false,"nodeSpacing":42,"rankSpacing":45,"padding":20,"wrappingWidth":220}}}%%
flowchart TB
    PC["Management Workstation<br/>Audited adapters,<br/>addressing and routes"]
    M["Existing Management<br/>Adapter"]
    W["Separate Workstation<br/>Uplink"]
    R["Recovery Test Adapter<br/>Isolated"]
    SW["Original Management<br/>Switch<br/>Accepted baseline"]
    PC --- M
    PC --- W
    PC -.- R
    M --- SW
```

Configuration examples use sanitized documentation values. Actual recovery archives, credentials and operational configurations are excluded.
