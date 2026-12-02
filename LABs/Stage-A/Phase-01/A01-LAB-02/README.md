# A01-LAB-02 — Management Workstation Inventory and Configuration Backup

**Status: Completed and Accepted | Stage A / Phase 01**

## Technical LAB Runbook

Detailed runbook retained privately. The document includes read-only PowerShell discovery, route selection, configuration capture, archive testing, integrity verification, troubleshooting and scoped recovery procedures.

### Original PNETLab LAB Detail

![Management workstation and management switch](../../../../architecture/PNETLab-Management-LAB.png)

The screenshot detail identifies the original management path. The adjacent Nexus device is context for the next LAB; its inventory is not claimed accepted here.

## Engineering objectives

I audited the virtual Windows management workstation, its adapter mapping, route selection, security-service baseline and administrative tools without changing the working network. This LAB builds on the accepted management-switch baseline from A01-LAB-01.

## Sanitized functional diagram

```mermaid
%%{init: {"htmlLabels":false,"flowchart":{"htmlLabels":false,"nodeSpacing":42,"rankSpacing":45,"padding":20,"wrappingWidth":220}}}%%
flowchart TB
    PC["Virtual management<br/>workstation"] --- M["Dedicated management<br/>adapter"]
    PC --- W["Separate<br/>remote-administration<br/>path"]
    M --- SW["Accepted management<br/>switch"]
    PC --> A["Encrypted<br/>configuration archive"]
    A --> H["Authorized off-VM<br/>transfer"]
    H --> V["Protected versioned<br/>backup storage"]
```

## Implementation and verification

| Area | Result |
|---|---|
| Windows and virtual hardware inventory | Collected |
| Adapter and address mapping | Verified against existing evidence |
| Connected and persistent routes | Audited; existing routing preserved |
| Administrative connectivity | TCP SSH reachability verified; prior authenticated SSH and ICMP evidence reused |
| IP forwarding | Disabled on inspected interfaces |
| Firewall profiles | Enabled; individual rules not audited |
| Configuration capture | 13 inventory and configuration files plus integrity manifest |
| Encrypted archive | Local password-based archive test passed |
| Remote integrity | Independently retrieved ciphertext matched local SHA-256 and checksum sidecar |
| Independent backup and password custody | confirmed |
| Documentation | Detailed Word and PDF engineering runbooks completed and delivered privately |

## Technical lessons

- Read-only PowerShell discovery establishes adapter identity, address assignment, interface metrics, connected routes and persistent routes before configuration changes.
- A checksum manifest must exclude itself; generate hashes from a fixed payload list.
- Archive creation and checksum generation alone do not establish recoverability. Test decryption and archive integrity before accepting a backup.
- An isolated administrative environment can use authorized encrypted file transfer to an external upload workstation without enabling guest Internet access.
- Keep recovery credentials separate from versioned backup storage. Never publish operational configurations or archives.

## Acceptance boundaries

No live Windows restoration or independent extracted-file hash comparison was performed. Off-VM backup retention was confirmed; its hash was not independently tested. Platform lifecycle, time synchronization, DNS, network bridging and effective firewall policy remain deferred review items. This is an educational configuration inventory and backup milestone, not a production security certification or complete system image.

Next: A01-LAB-03 — Nexus core-switch inventory and protected configuration backup. The next LAB has not started.
