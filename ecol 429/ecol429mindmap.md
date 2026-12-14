```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#ffffff"
    primaryTextColor: "#000000"
    primaryBorderColor: "#000000"
    lineColor: "#000000"
    edgeLabelBackground: "#ffffff"
    background: "#ffffff"
---
flowchart TD
  classDef rootfont font-size:44px,font-weight:bold
  classDef xl font-size:32px,font-weight:bold
  classDef lg font-size:24px
  classDef md font-size:18px
  classDef sm font-size:13px
  classDef example fill:#ffc0cb,stroke:#000000,color:#000000

  BE(("Behavioural Ecology")):::rootfont
  COOP["Cooperation"]:::lg
  LH["Life History"]:::lg
  PARA["Parasitism"]:::lg

  BE --> COOP
  BE --> LH
  BE --> PARA
```
