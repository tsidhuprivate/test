# ECOL 429 Mind Map

Paste everything inside the code block below into https://mermaid.live.

Font sizes: add `:::rootfont` (root only), `:::xl`, `:::lg`, `:::md` or `:::sm` to the end of a node.

Labelled lines: `A -->|"label text"| B`

```mermaid
flowchart TD
  %% Font sizes: add :::rootfont (root only), :::xl, :::lg, :::md or :::sm to the end of a node
  %% Labelled line example: A -->|"label text"| B
  classDef rootfont font-size:44px,font-weight:bold
  classDef xl font-size:32px,font-weight:bold
  classDef lg font-size:24px
  classDef md font-size:18px
  classDef sm font-size:13px

  BE(("Behavioural Ecology")):::rootfont
  COOP["Cooperation"]:::lg
  LH["Life History"]:::lg
  PARA["Parasitism"]:::lg

  BE --> COOP
  BE --> LH
  BE --> PARA
```
