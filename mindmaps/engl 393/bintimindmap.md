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

  ROOT["Binti: The Complete Trilogy"]:::title
  B1["Binti<br><span class='cap'>2015</span>"]:::subtitle
  B2["Binti: Home<br><span class='cap'>2017</span>"]:::subtitle
  B3["Binti: The Night Masquerade<br><span class='cap'>2018</span>"]:::subtitle

  ROOT --> B1
  B1 --> B2
  B2 --> B3
```
