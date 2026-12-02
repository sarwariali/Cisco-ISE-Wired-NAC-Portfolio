# Management Switch Recovery Topology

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
