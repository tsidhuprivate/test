# ECOL 429 Mind Map

Paste everything inside the code block below (from the first `---` to the end) into https://mermaid.live.

Colours: everything is black and white, except Example nodes, which are pink. Add a line `class NODEID example` to make a node pink.

Font sizes: add `:::rootfont` (root only), `:::xl`, `:::lg`, `:::md` or `:::sm` to the end of a node.

Labelled lines: `A -->|"label text"| B`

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
  %% Font sizes: add :::rootfont (root only), :::xl, :::lg, :::md or :::sm to the end of a node
  %% Example nodes (pink): add a line "class NODEID example"
  %% Labelled line example: A -->|"label text"| B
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
