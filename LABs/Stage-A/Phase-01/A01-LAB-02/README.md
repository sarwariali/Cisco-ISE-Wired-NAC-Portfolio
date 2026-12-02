# A01-LAB-02 — Management Workstation Inventory and Configuration Backup

**Status: Completed and Accepted | December 1, 2026 | Stage A / Phase 01**

## Engineering objectives

I audited the virtual Windows management workstation, its adapter mapping, route selection, security-service baseline and administrative tools without changing the working network. This laboratory builds on the accepted management-switch baseline from A01-LAB-01.

## Sanitized functional diagram

```mermaid
flowchart TB
    PC["Virtual management workstation"] --- M["Dedicated management adapter"]
    PC --- W["Separate remote-administration path"]
    M --- SW["Accepted management switch"]
    PC --> A["Encrypted configuration archive"]
    A --> H["Authorized off-VM transfer"]
    H --> V["Protected versioned backup storage"]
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
| Independent backup and password custody | Owner confirmed |
| Documentation | Detailed Word and PDF engineering runbooks completed and delivered privately |

## Technical lessons

- Read-only PowerShell discovery establishes adapter identity, address assignment, interface metrics, connected routes and persistent routes before configuration changes.
- A checksum manifest must exclude itself; generate hashes from a fixed payload list.
- Archive creation and checksum generation alone do not establish recoverability. Test decryption and archive integrity before accepting a backup.
- An isolated administrative environment can use authorized encrypted file transfer to an external upload workstation without enabling guest Internet access.
- Keep recovery credentials separate from versioned backup storage. Never publish operational configurations or archives.

## Acceptance boundaries

No live Windows restoration or independent extracted-file hash comparison was performed. Off-VM backup retention was owner-confirmed; its hash was not independently tested. Platform lifecycle, time synchronization, DNS, network bridging and effective firewall policy remain deferred review items. This is an educational configuration inventory and backup milestone, not a production security certification or complete system image.

Next: A01-LAB-03 — Nexus core-switch inventory and protected configuration backup. The next laboratory has not started.
