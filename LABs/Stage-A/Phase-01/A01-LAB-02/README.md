# A01-LAB-02 — Management Workstation Inventory

**Status: Next / planned | Stage A / Phase 01**

```mermaid
flowchart TB
    PC["Management Workstation<br/>Inspect adapters, addressing, routes and DNS"]
    M["Existing Management Adapter"]
    W["Separate Workstation Uplink"]
    R["Recovery Test Adapter<br/>Disabled"]
    SW["Original Management Switch<br/>Accepted baseline"]
    PC --- M
    PC --- W
    PC -.- R
    M --- SW
```

My next technical task is a read-only inventory of the management workstation, its network adapters, addressing and route selection. The previously accepted management switch and working management adapter will be preserved. The temporary recovery adapter was disabled at the preceding LAB closure.

Planned discovery: `Get-NetAdapter`, `Get-NetIPConfiguration`, `Get-NetIPAddress`, `Get-NetRoute`, `Get-DnsClientServerAddress`. Review adapter mapping in PNETLab and compare the results with the accepted management baseline. No new configuration, route change, or test result is claimed here. Technical execution will resume after the consolidated private backup automation task.
