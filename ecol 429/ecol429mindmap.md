```mermaid
---
config:
  theme: base
  flowchart:
    minNodeWidth: 0
  themeVariables:
    primaryColor: "#e8f5e9"
    primaryTextColor: "#1b5e20"
    primaryBorderColor: "#2e7d32"
    lineColor: "#2e7d32"
    edgeLabelBackground: "#ffffff"
    background: "#ffffff"
---
flowchart TD
  classDef title font-size:44px,font-weight:bold
  classDef xl font-size:32px,font-weight:bold
  classDef lg font-size:24px
  classDef md font-size:18px
  classDef sm font-size:14px
  classDef xs font-size:11px
  classDef minor fill:#f5f5f5,stroke:#757575,color:#8a8a8a
  classDef desc font-size:14px,font-style:italic
  classDef example fill:#ffc0cb,stroke:#000000,color:#000000

  BE["Behavioural Ecology"]:::title
  COOP["Cooperation"]:::lg
  LH["Life History"]:::lg
  PARA["Parasitism"]:::lg

  COOPTYPE(["type"]):::desc
  ALT["Altruism"]:::md
  MUT["Mutualism"]:::md
  class MUT minor

  BE --> COOP
  BE --> LH
  BE --> PARA

  COOP --> COOPTYPE
  COOPTYPE --> ALT
  COOPTYPE --> MUT
```
