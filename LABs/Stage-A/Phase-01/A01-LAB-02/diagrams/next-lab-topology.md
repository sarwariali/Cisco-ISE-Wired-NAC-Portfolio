# Management Workstation Inventory Topology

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
