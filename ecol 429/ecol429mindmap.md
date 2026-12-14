# ECOL 429 Mind Map

Copy everything inside the code block below (from `---` down to the last line) and paste it into https://mermaid.live.

Font sizes: put `:::root` (root only), `:::xl`, `:::lg`, `:::md` or `:::sm` on its own line directly below a node, indented the same as that node.

```mermaid
---
config:
  themeCSS: |
    .root text, .root span, .root p { font-size: 44px !important; font-weight: bold; }
    .xl text, .xl span, .xl p { font-size: 32px !important; font-weight: bold; }
    .lg text, .lg span, .lg p { font-size: 24px !important; }
    .md text, .md span, .md p { font-size: 18px !important; }
    .sm text, .sm span, .sm p { font-size: 13px !important; }
---
mindmap
  %% Font sizes: :::root (root only), :::xl, :::lg, :::md or :::sm on the line right below a node
  root((Behavioural Ecology))
  :::root
    Cooperation
    :::lg
    Life History
    :::lg
    Parasitism
    :::lg
```
