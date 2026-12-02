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

**Status: Completed and Accepted — December 1, 2026**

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

The following diagram represents my intended enterprise architecture. It includes the initial management infrastructure and planned enterprise network, identity and security services.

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

[Detailed architecture and management diagrams](architecture/README.md)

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

## Current Stage and LAB Progress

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

Stage A: **2/107 accepted (1.87%)**. Phase 01: **2/21 accepted (9.52%)**. Project: **2/387 accepted (0.52%)**. Updated December 1, 2026.

| LAB | Status | Technical content |
|---|---|---|
| A01-LAB-01 | Accepted | [Configuration examples, troubleshooting, recovery, verification and LAB runbook](LABs/Stage-A/Phase-01/A01-LAB-01/README.md) |
| A01-LAB-02 | Accepted | [Management workstation inventory, backup verification and engineering lessons](LABs/Stage-A/Phase-01/A01-LAB-02/README.md) |
| A01-LAB-03 | Next / planned | Nexus core-switch inventory and protected backup |

### Completed LAB recovery topology

```mermaid
flowchart TB
    PC["Management Workstation"]
    subgraph BASE["Original Management Infrastructure"]
        O["Original Management Switch<br/>Working baseline retained"]
    end
    subgraph TEST["Isolated Recovery Environment"]
        R["Independent Recovery Switch<br/>Tested, stopped and disconnected"]
    end
    V["Protected Configuration Archive<br/>Integrity verified"]
    PC ---|"Original management path"| O
    PC -.-|"Temporary test path - disconnected"| R
    O -->|"Capture"| V
    V -->|"Reconstruction"| R
```

### Accepted management workstation topology

```mermaid
flowchart TB
    PC["Management Workstation<br/>Audited adapters, addressing, routes and DNS"]
    M["Existing Management Adapter"]
    W["Separate Workstation Uplink"]
    R["Recovery Test Adapter<br/>Isolated"]
    SW["Original Management Switch<br/>Accepted baseline"]
    PC --- M
    PC --- W
    PC -.- R
    M --- SW
```

Configuration examples use sanitized documentation values. Actual recovery archives, credentials and operational configurations are excluded.


## My Original PNETLab LAB Topology

This is my original PNETLab enterprise LAB environment, including management infrastructure, enterprise switching, identity services, multi-vendor firewalls, WAN and branch connectivity. Wireless components shown are outside the current wired NAC implementation scope.

![My Original PNETLab LAB Topology](architecture/PNETLab-Enterprise-LAB.png)

[View full-resolution LAB topology](architecture/PNETLab-Enterprise-LAB.png)

