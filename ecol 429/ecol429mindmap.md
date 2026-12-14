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
  classDef title font-size:48px,font-weight:bold
  classDef subtitle font-size:36px,font-weight:bold
  classDef xl font-size:28px,font-weight:bold
  classDef lg font-size:22px,font-weight:bold
  classDef md font-size:18px,font-weight:bold
  classDef sm font-size:14px,font-weight:bold
  classDef xs font-size:11px,font-weight:bold
  classDef minor fill:#f5f5f5,stroke:#757575,color:#8a8a8a
  classDef desc font-size:11px,font-style:italic
  classDef example fill:#ffe4ec,stroke:#000000,color:#000000,font-weight:normal

  BE["Behavioural Ecology"]:::title
  GT["Game Theory"]:::subtitle
  COOP["Cooperation"]:::xl
  COMP["Competition"]:::xl
  COMPTYPE(["type"]):::desc
  SELF["Selfishness"]:::lg
  SPITE["Spite"]:::lg
  SPITEEX(["ex."]):::desc
  class SPITEEX example
  CAPUCHIN["Capuchin Monkeys"]:::md
  class CAPUCHIN example
  LH["Life History"]:::subtitle
  PARA["Parasitism"]:::subtitle
  PARASITES["Parasites"]:::xl
  HOSTS["Hosts"]:::xl
  SEXDIFF(["sex differences"]):::desc
  SDHORM["Hormonal"]:::lg
  SDBEHAV["Behavioral"]:::lg
  SDENERGY["Energetic Trade-offs"]:::lg
  SDSEXSEL["Sexual Selection"]:::lg
  SDECO["Ecological"]:::lg

  LHTRADE(["trade-offs"]):::desc
  REPROD["Reproduction"]:::xl
  GROWTH["Growth"]:::xl
  MATUR["Maturation"]:::xl
  DISP["Dispersal"]:::xl
  LONGEV["Longevity"]:::xl
  LONGTOP(["topics"]):::desc
  MENO["Menopause"]:::lg
  SENES["Senescence"]:::lg
  MENOTHEORY(["theories"]):::desc
  GRANDMA["Grandmother Effect"]:::md
  SENTHEORY(["theories"]):::desc
  METAB["Metabolic Rate"]:::md
  OXID["Oxidative Damage"]:::md
  MUTACC["Mutation Accumulation"]:::md
  ANTAG["Antagonistic Pleiotropy"]:::md
  DISPSOMA["Disposable Soma"]:::md
  ANTAGEX(["ex."]):::desc
  HUNT["Huntington's Disease"]:::sm
  PROSTATE["Prostate Cancer"]:::sm
  SOMAEX(["ex."]):::desc
  SOMADEER["Red Deer"]:::sm
  class ANTAGEX,HUNT,PROSTATE,SOMAEX,SOMADEER example
  LONGEX(["ex."]):::desc
  class LONGEX example
  FRUITFLY["Fruit Flies"]:::lg
  class FRUITFLY example
  REPRODTYPE(["types"]):::desc
  LACK["Lack's Clutch Size"]:::lg
  FREQ["Frequency"]:::lg
  FREQTYPE(["types"]):::desc
  SEMEL["Semelparity"]:::md
  ITERO["Iteroparity"]:::md
  MATURTYPE(["types"]):::desc
  PRIMI["Primiparity"]:::lg
  PRIMIGRAPH(["graph"]):::desc
  SURV["Survivorship Curve"]:::md
  PRIMIEX(["ex."]):::desc
  class PRIMIEX example
  REDDEER["Red Deer"]:::md
  class REDDEER example

  PARATRANS(["transmission"]):::desc
  DIRECT["Direct"]:::lg
  INDIRECT["Indirect"]:::lg
  VECTOR["Vector-mediated"]:::lg
  DIRTYPE(["type"]):::desc
  DIRACT["Active"]:::md
  DIRPAS["Passive"]:::md
  INDTYPE(["type"]):::desc
  INDACT["Active"]:::md
  INDPAS["Passive"]:::md
  DIRACTEX(["ex."]):::desc
  HOOK["Hookworm"]:::sm
  DIRPASEX(["ex."]):::desc
  GIARDIA["Giardia"]:::sm
  INDACTEX(["ex."]):::desc
  TREMA["Trematode"]:::sm
  TREMATYPE(["types"]):::desc
  LANCET["Lancet Liver Fluke"]:::xs
  GIANTFLUKE["Giant Liver Fluke"]:::xs
  LLFSNAIL["Snail"]:::xs
  LLFANT["Ant"]:::xs
  LLFCATTLE["Cattle"]:::xs
  class LLFSNAIL,LLFANT,LLFCATTLE example
  class TREMATYPE,LANCET,GIANTFLUKE example
  INDPASEX(["ex."]):::desc
  LUNG["Lungworm"]:::sm
  VECEX(["ex."]):::desc
  MALARIA["Malaria"]:::md
  class DIRACTEX,HOOK,DIRPASEX,GIARDIA,INDACTEX,TREMA,INDPASEX,LUNG,VECEX,MALARIA example
  PARASIZE(["size"]):::desc
  MICRO["Micro"]:::lg
  MACRO["Macro"]:::lg
  PARAINV(["invasiveness"]):::desc
  ECTO["Ectoparasites"]:::lg
  MESO["Mesoparasites"]:::lg
  ENDO["Endoparasites"]:::lg
  ENDOTYPE(["types"]):::desc
  EXTRA["Extracellular"]:::md
  INTRA["Intracellular"]:::md
  PARADEF(["defence"]):::desc
  AVOID["Parasite Avoidance"]:::lg
  CAMO["Camouflage"]:::lg
  DIET["Dietary Preference"]:::lg
  MATE["Mate Choice"]:::lg
  PZAVOID["Parasitized Avoidance"]:::lg
  SELFTREAT["Self-Treatment"]:::lg
  AVOIDEX(["ex."]):::desc
  HIPPO["Hippo"]:::md
  CAMOEX(["ex."]):::desc
  ZEBRA["Zebra"]:::md
  PZAVOIDEX(["ex."]):::desc
  MANDRILL["Mandrills"]:::md
  SELFTREATEX(["ex."]):::desc
  BUMBLE["Bumblebees"]:::md
  CAPUCHIN2["Capuchins"]:::md
  class AVOIDEX,HIPPO,PZAVOIDEX,MANDRILL,CAMOEX,ZEBRA,SELFTREATEX,BUMBLE,CAPUCHIN2 example

  COOPTYPE(["type"]):::desc
  ALT["Altruism"]:::lg
  MUT["Mutualism"]:::lg
  class MUT minor

  ALTTHEORY(["theories"]):::desc
  GS["Group Selection"]:::md
  KS["Kin Selection"]:::md
  RECIP["Reciprocity"]:::md
  ENFORCE["Enforcement"]:::md
  RECEX(["ex."]):::desc
  class RECEX example
  VAMP["Vampire Blood Sharing"]:::sm
  class VAMP example
  GSCOND(["conditions"]):::desc
  SMALLN["N ↓"]:::sm
  ISO["Isolated"]:::sm
  EXTRATE["Extinction rate ↑"]:::sm
  GSEX(["ex."]):::desc
  class GSEX example
  AMOEBA["Social Amoebas"]:::sm
  class AMOEBA example
  KSEQ(["equation"]):::desc
  HAM["Hamilton's Rule<br><span class='eq'>rB − C #gt; 0</span>"]:::sm
  ALTTYPE(["types"]):::desc
  COND["Conditional"]:::md
  FIX["Fixed"]:::md
  CONDMECH(["mechanisms"]):::desc
  GB["Green Beard Effect<br><span class='cap'>Gene-Level</span>"]:::sm
  ARMPIT["Armpit Effect<br><span class='cap'>Genome-Level</span>"]:::sm
  NEST["Nest Association"]:::sm
  FIXMECH(["mechanisms"]):::desc
  EUSOC["Eusociality"]:::sm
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
  PARA --> PARASITES
  PARA --> HOSTS

  LH --- LHTRADE
  LHTRADE --> REPROD
  LHTRADE --> GROWTH
  LHTRADE --> MATUR
  LHTRADE --> DISP
  LHTRADE --> LONGEV
  LONGEV --- LONGTOP
  LONGTOP --> MENO
  LONGTOP --> SENES
  MENO --- MENOTHEORY
  MENOTHEORY --> GRANDMA
  SENES --- SENTHEORY
  SENTHEORY --> METAB
  SENTHEORY --> OXID
  SENTHEORY --> MUTACC
  SENTHEORY --> ANTAG
  SENTHEORY --> DISPSOMA
  ANTAG --- ANTAGEX
  ANTAGEX --> HUNT
  ANTAGEX --> PROSTATE
  DISPSOMA --- SOMAEX
  SOMAEX --> SOMADEER
  LONGEV --- LONGEX
  LONGEX --> FRUITFLY
  REPROD --- REPRODTYPE
  REPRODTYPE --> LACK
  REPRODTYPE --> FREQ
  FREQ --- FREQTYPE
  FREQTYPE --> SEMEL
  FREQTYPE --> ITERO
  MATUR --- MATURTYPE
  MATURTYPE --> PRIMI
  PRIMI --- PRIMIGRAPH
  PRIMIGRAPH --> SURV
  PRIMI --- PRIMIEX
  PRIMIEX --> REDDEER

  PARASITES --- PARATRANS
  PARATRANS --> DIRECT
  PARATRANS --> INDIRECT
  PARATRANS --> VECTOR
  DIRECT --- DIRTYPE
  DIRTYPE --> DIRACT
  DIRTYPE --> DIRPAS
  INDIRECT --- INDTYPE
  INDTYPE --> INDACT
  INDTYPE --> INDPAS
  DIRACT --- DIRACTEX
  DIRACTEX --> HOOK
  DIRPAS --- DIRPASEX
  DIRPASEX --> GIARDIA
  INDACT --- INDACTEX
  INDACTEX --> TREMA
  TREMA --- TREMATYPE
  TREMATYPE --> LANCET
  TREMATYPE --> GIANTFLUKE
  LANCET --> LLFSNAIL
  LLFSNAIL --> LLFANT
  LLFANT --> LLFCATTLE
  LLFCATTLE --> LANCET
  INDPAS --- INDPASEX
  INDPASEX --> LUNG
  VECTOR --- VECEX
  VECEX --> MALARIA
  PARASITES --- PARASIZE
  PARASIZE --> MICRO
  PARASIZE --> MACRO
  PARASITES --- PARAINV
  PARAINV --> ECTO
  PARAINV --> MESO
  PARAINV --> ENDO
  ENDO --- ENDOTYPE
  ENDOTYPE --> EXTRA
  ENDOTYPE --> INTRA
  HOSTS --- PARADEF
  HOSTS --- SEXDIFF
  SEXDIFF --> SDHORM
  SEXDIFF --> SDBEHAV
  SEXDIFF --> SDENERGY
  SEXDIFF --> SDSEXSEL
  SEXDIFF --> SDECO
  PARADEF --> AVOID
  PARADEF --> CAMO
  PARADEF --> DIET
  PARADEF --> MATE
  PARADEF --> PZAVOID
  PARADEF --> SELFTREAT
  AVOID --- AVOIDEX
  AVOIDEX --> HIPPO
  CAMO --- CAMOEX
  CAMOEX --> ZEBRA
  PZAVOID --- PZAVOIDEX
  PZAVOIDEX --> MANDRILL
  SELFTREAT --- SELFTREATEX
  SELFTREATEX --> BUMBLE
  SELFTREATEX --> CAPUCHIN2

  GT --> COOP
  GT --> COMP
  COMP --- COMPTYPE
  COMPTYPE --> SELF
  COMPTYPE --> SPITE
  SPITE --- SPITEEX
  SPITEEX --> CAPUCHIN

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
