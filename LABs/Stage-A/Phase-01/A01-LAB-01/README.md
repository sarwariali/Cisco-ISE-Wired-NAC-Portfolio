# A01-LAB-01 — Management Switch Inventory, Backup and Recovery

**Status: Accepted | Stage A / Phase 01**

I validated the management switch baseline, protected its native configuration, verified backup integrity, and reconstructed the configuration on a separate recovery switch. I confirmed restart persistence, ICMP and SSH connectivity, then isolated the recovery environment while preserving my original working management path.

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

The configuration example is a sanitized reconstruction using documentation-only values, not a native running configuration. No private archive or raw device transcript is provided. Troubleshooting procedures distinguish observed history from example diagnostic cases.

| Technical material | Link |
|---|---|
| Configuration example | [IOS-style management switch](configurations/management-switch-example.cfg) |
| Verification | [Commands and actual acceptance summary](verification/README.md) |
| Troubleshooting | [Symptoms, checks and recovery decisions](troubleshooting/README.md) |
| Recovery | [Backup, reconstruction and rollback](recovery/README.md) |
| Technical LAB runbook (at LAB-01 closure) | [View or Download PDF](documentation/A01-LAB-01--Runbook.pdf) |
| Editable diagram | [Mermaid topology](diagrams/management-recovery.md) |

Next LAB: [A01-LAB-02 — Management workstation inventory](../A01-LAB-02/README.md) (completed and accepted). Next planned LAB: A01-LAB-03 - Nexus CORE-01 inventory.
