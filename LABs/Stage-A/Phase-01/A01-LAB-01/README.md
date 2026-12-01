# A01-LAB-01 — Management Switch Inventory, Backup and Recovery

**Status: Accepted | Stage A / Phase 01**

I validated the management switch baseline, protected its native configuration, verified backup integrity, and reconstructed the configuration on a separate recovery switch. I confirmed restart persistence, ICMP and SSH connectivity, then isolated the recovery environment while preserving my original working management path.

![Management switch recovery case study](diagrams/management-recovery.png)

The public configuration is a sanitized reconstruction using documentation-only values, not a native running configuration. No private archive or raw device transcript is provided. Troubleshooting procedures distinguish observed history from example diagnostic cases.

| Technical material | Link |
|---|---|
| Configuration example | [IOS-style management switch](configurations/management-switch-example.cfg) |
| Verification | [Commands and actual acceptance summary](verification/README.md) |
| Troubleshooting | [Symptoms, checks and recovery decisions](troubleshooting/README.md) |
| Recovery | [Backup, reconstruction and rollback](recovery/README.md) |
| Detailed Word runbook | [DOCX](documentation/A01-LAB-01--Runbook.docx) |
| Detailed PDF runbook | [PDF](documentation/A01-LAB-01--Runbook.pdf) |
| Editable diagram | [Graphviz source](diagrams/management-recovery.dot) |

Next LAB: [A01-LAB-02 — Management workstation inventory](../A01-LAB-02/README.md) (planned, not accepted).
