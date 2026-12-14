```mermaid
---
config:
  theme: base
  flowchart:
    minNodeWidth: 0
    wrappingWidth: 400
  themeCSS: |
    .node .eq { color: #a67c00 !important; }
    .node .cap { font-size: 11px !important; font-weight: normal !important; }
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
  classDef example fill:#ffe4ec,stroke:#000000,color:#000000,font-weight:normal

  BE["Behavioural Ecology"]:::title
  GT["Game Theory"]:::xl
  COOP["Cooperation"]:::lg
  COMP["Competition"]:::lg
  COMPTYPE(["type"]):::desc
  SELF["Selfishness"]:::md
  SPITE["Spite"]:::md
  LH["Life History"]:::xl
  PARA["Parasitism"]:::xl

  COOPTYPE(["type"]):::desc
  ALT["Altruism"]:::md
  MUT["Mutualism"]:::md
  class MUT minor

  ALTTHEORY(["theories"]):::desc
  GS["Group Selection"]:::sm
  KS["Kin Selection"]:::sm
  RECIP["Reciprocity"]:::sm
  ENFORCE["Enforcement"]:::sm
  RECEX(["ex."]):::desc
  class RECEX example
  VAMP["Vampire Blood Sharing"]:::xs
  class VAMP example
  GSCOND(["conditions"]):::desc
  SMALLN["N ↓"]:::xs
  ISO["Isolated"]:::xs
  EXTRATE["Extinction rate ↑"]:::xs
  GSEX(["ex."]):::desc
  class GSEX example
  AMOEBA["Social Amoebas"]:::xs
  class AMOEBA example
  KSEQ(["equation"]):::desc
  HAM["Hamilton's Rule<br><span class='eq'>rB − C #gt; 0</span>"]:::xs
  ALTTYPE(["types"]):::desc
  COND["Conditional"]:::sm
  FIX["Fixed"]:::sm
  CONDMECH(["mechanisms"]):::desc
  GB["Green Beard Effect<br><span class='cap'>Gene-Level</span>"]:::xs
  ARMPIT["Armpit Effect<br><span class='cap'>Genome-Level</span>"]:::xs
  NEST["Nest Association"]:::xs
  FIXMECH(["mechanisms"]):::desc
  EUSOC["Eusociality"]:::xs
  EUREQ(["requirements"]):::desc
  BROOD["Cooperative Brood Care"]:::xs
  OVERLAP["Overlapping Generations"]:::xs
  REPRO["Reproductive ↔ Non-reproductive"]:::xs
  EUEX(["ex."]):::desc
  class EUEX example
  HYMEN["Hymenoptera"]:::xs
  TERM["Termites"]:::xs
  class HYMEN,TERM example
  GBFUNC(["functions"]):::desc
  GBSIG["Signal"]:::xs
  GBREC["Recognize"]:::xs
  GBALT["Altruize"]:::xs
  GBEX(["ex."]):::desc
  class GBEX example
  FIREANT["Fire Ants"]:::xs
  class FIREANT example

  BE --> GT
  BE --> LH
  BE --> PARA

  GT --> COOP
  GT --> COMP
  COMP --- COMPTYPE
  COMPTYPE --> SELF
  COMPTYPE --> SPITE

  COOP --- COOPTYPE
  COOPTYPE --> ALT
  COOPTYPE --> MUT

  ALT --- ALTTHEORY
  ALTTHEORY --> GS
  ALTTHEORY --> KS
  ALTTHEORY --> RECIP
  ALTTHEORY --> ENFORCE
  RECIP --- RECEX
  RECEX --> VAMP
  GS --- GSCOND
  GSCOND --> SMALLN
  GSCOND --> ISO
  GSCOND --> EXTRATE
  GS --- GSEX
  GSEX --> AMOEBA
  KS --- KSEQ
  KSEQ --> HAM
  ALT --- ALTTYPE
  ALTTYPE --> COND
  ALTTYPE --> FIX
  COND --- CONDMECH
  CONDMECH --> GB
  CONDMECH --> ARMPIT
  CONDMECH --> NEST
  FIX --- FIXMECH
  FIXMECH --> EUSOC
  EUSOC --- EUREQ
  EUREQ --> BROOD
  EUREQ --> OVERLAP
  EUREQ --> REPRO
  EUSOC --- EUEX
  EUEX --> HYMEN
  EUEX --> TERM
  GB --- GBFUNC
  GBFUNC --> GBSIG
  GBFUNC --> GBREC
  GBFUNC --> GBALT
  GB --- GBEX
  GBEX --> FIREANT
```
