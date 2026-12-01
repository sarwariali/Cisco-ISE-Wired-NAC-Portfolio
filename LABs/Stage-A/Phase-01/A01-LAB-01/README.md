# A01-LAB-01 — Management Switch Inventory, Backup and Recovery

**Status: Accepted | Stage A / Phase 01**

I validated the management switch baseline, protected its native configuration, verified backup integrity, and reconstructed the configuration on a separate recovery switch. I confirmed restart persistence, ICMP and SSH connectivity, then isolated the recovery environment while preserving my original working management path.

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

The configuration example is a sanitized reconstruction using documentation-only values, not a native running configuration. No private archive or raw device transcript is provided. Troubleshooting procedures distinguish observed history from example diagnostic cases.

| Technical material | Link |
|---|---|
| Configuration example | [IOS-style management switch](configurations/management-switch-example.cfg) |
| Verification | [Commands and actual acceptance summary](verification/README.md) |
| Troubleshooting | [Symptoms, checks and recovery decisions](troubleshooting/README.md) |
| Recovery | [Backup, reconstruction and rollback](recovery/README.md) |
| Technical LAB runbook | [View or Download PDF](documentation/A01-LAB-01--Runbook.pdf) |
| Editable diagram | [Mermaid topology](diagrams/management-recovery.md) |

Next LAB: [A01-LAB-02 — Management workstation inventory](../A01-LAB-02/README.md) (planned, not accepted).

