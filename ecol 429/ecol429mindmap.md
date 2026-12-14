```mermaid
---
config:
  theme: base
  flowchart:
    minNodeWidth: 0
    wrappingWidth: 400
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
  classDef lg font-size:24px,font-weight:bold
  classDef md font-size:18px,font-weight:bold
  classDef sm font-size:14px,font-weight:bold
  classDef xs font-size:11px,font-weight:bold
  classDef minor fill:#f5f5f5,stroke:#757575,color:#8a8a8a
  classDef desc font-size:11px,font-style:italic
  classDef equation color:#a67c00,font-weight:bold
  classDef caption font-size:11px,font-weight:normal,fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px
  classDef example fill:#ffe4ec,stroke:#000000,color:#000000,font-weight:normal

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
  GSCOND(["conditions"]):::desc
  SMALLN["N ↓"]:::sm
  ISO["Isolated"]:::sm
  EXTRATE["Extinction rate ↑"]:::sm
  GSEX(["ex."]):::desc
  class GSEX example
  AMOEBA["Social Amoebas"]:::sm
  class AMOEBA example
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
  NEST["Nest Association"]:::sm
  FIXMECH(["mechanisms"]):::desc
  EUSOC["Eusociality"]:::sm
  GBCAP@{ shape: text, label: "Gene-Level" }
  ARMCAP@{ shape: text, label: "Genome-Level" }
  class GBCAP,ARMCAP caption
  GBFUNC(["functions"]):::desc
  GBSIG["Signal"]:::xs
  GBREC["Recognize"]:::xs
  GBALT["Altruize"]:::xs
  GBEX(["ex."]):::desc
  class GBEX example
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
  GS --- GSCOND
  GSCOND --> SMALLN
  GSCOND --> ISO
  GSCOND --> EXTRATE
  GS --- GSEX
  GSEX --> AMOEBA
  KS --- KSEQ
  KSEQ --> HAM
  HAM --> HAMEQ
  ALT --- ALTTYPE
  ALTTYPE --> COND
  ALTTYPE --> FIX
  COND --- CONDMECH
  CONDMECH --> GB
  CONDMECH --> ARMPIT
  CONDMECH --> NEST
  FIX --- FIXMECH
  FIXMECH --> EUSOC
  GB ~~~ GBCAP
  ARMPIT ~~~ ARMCAP
  GBCAP --- GBFUNC
  GBFUNC --> GBSIG
  GBFUNC --> GBREC
  GBFUNC --> GBALT
  GBCAP --- GBEX
  GBEX --> FIREANT
```
