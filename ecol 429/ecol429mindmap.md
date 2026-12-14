```mermaid
---
config:
  theme: base
  flowchart:
    minNodeWidth: 0
  themeCSS: |
    .caption foreignObject { overflow: visible; }
    .caption .nodeLabel { position: relative; top: -18px; }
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
  classDef desc font-size:11px,font-style:italic
  classDef equation color:#a67c00,font-weight:bold
  classDef caption fill:none,stroke:none,font-size:14px,color:#f0f0f0
  classDef example fill:#ffe4ec,stroke:#000000,color:#000000

  BE["Behavioural Ecology"]:::title
  COOP["Cooperation"]:::xl
  LH["Life History"]:::xl
  PARA["Parasitism"]:::xl

  COOPTYPE(["type"]):::desc
  ALT["Altruism"]:::lg
  MUT["Mutualism"]:::lg
  class MUT minor

  ALTTHEORY(["theories"]):::desc
  GS["Group Selection"]:::md
  KS["Kin Selection"]:::md
  GSEX(["ex."]):::desc
  AMOEBA["Social Amoebas"]:::sm
  class AMOEBA example
  GSCOND(["conditions"]):::desc
  SMALLN["N ↓"]:::sm
  ISO["Isolated"]:::sm
  EXTRATE["Extinction rate ↑"]:::sm
  KSEQ(["equation"]):::desc
  HAM["Hamilton's Rule"]:::sm
  HAMEQ["rB − C #gt; 0"]:::sm
  class HAMEQ equation
  ALTTYPE(["types"]):::desc
  COND["Conditional"]:::md
  FIX["Fixed"]:::md
  CONDMECH(["mechanisms"]):::desc
  GB["Green Beard Effect"]:::sm
  ARMPIT["Armpit Effect"]:::sm
  GBCAP@{ shape: text, label: "Gene-Level" }
  ARMCAP@{ shape: text, label: "Genome-Level" }
  class GBCAP,ARMCAP caption
  GBFUNC(["functions"]):::desc
  GBSIG["Signal"]:::xs
  GBREC["Recognize"]:::xs
  GBALT["Altruize"]:::xs
  GBEX(["ex."]):::desc
  FIREANT["Fire Ants"]:::xs
  class FIREANT example

  BE --> COOP
  BE --> LH
  BE --> PARA

  COOP --- COOPTYPE
  COOPTYPE --> ALT
  COOPTYPE --> MUT

  ALT --- ALTTHEORY
  ALTTHEORY --> GS
  ALTTHEORY --> KS
  GS --- GSEX
  GSEX --> AMOEBA
  GS --- GSCOND
  GSCOND --> SMALLN
  GSCOND --> ISO
  GSCOND --> EXTRATE
  KS --- KSEQ
  KSEQ --> HAM
  HAM --> HAMEQ
  ALT --- ALTTYPE
  ALTTYPE --> COND
  ALTTYPE --> FIX
  COND --- CONDMECH
  CONDMECH --> GB
  CONDMECH --> ARMPIT
  GB ~~~ GBCAP
  ARMPIT ~~~ ARMCAP
  GBCAP --- GBFUNC
  GBFUNC --> GBSIG
  GBFUNC --> GBREC
  GBFUNC --> GBALT
  GBCAP --- GBEX
  GBEX --> FIREANT
```
