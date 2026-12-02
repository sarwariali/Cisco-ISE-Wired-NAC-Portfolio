# Management Workstation Inventory Topology

```mermaid
%%{init: {"htmlLabels":false,"flowchart":{"htmlLabels":false,"nodeSpacing":42,"rankSpacing":45,"padding":20,"wrappingWidth":220}}}%%
flowchart TB
    PC["Management Workstation<br/>Inspect adapters,<br/>addressing, routes and<br/>DNS"]
    M["Existing Management<br/>Adapter"]
    W["Separate Workstation<br/>Uplink"]
    R["Recovery Test Adapter<br/>Disabled"]
    SW["Original Management<br/>Switch<br/>Accepted baseline"]
    PC --- M
    PC --- W
    PC -.- R
    M --- SW
```
