# ECOL 429 Mind Map: Context

- Mind map: `ecol429mindmap.md`, a Mermaid `flowchart TD` (switched from `mindmap` so lines can have labels)
- Made for mermaid.live: paste the code block from the first `---` to the end
- Font size classes, added to the end of a node (e.g. `X["Text"]:::lg`):
  - `:::rootfont` 44px bold (root only; `root` is reserved by Mermaid)
  - `:::xl` 32px bold
  - `:::lg` 24px
  - `:::md` 18px
  - `:::sm` 13px
- Colours: simple green theme (light green `#e8f5e9` fill, green `#2e7d32` borders/lines, dark green `#1b5e20` text); Example nodes pink (`#ffc0cb`) via `class NODEID example`
- Non-Important Concepts: placed on the map but not explored further; same style but grey (`#f5f5f5` fill, `#757575` border, `#424242` text) via `class NODEID minor`
- Labelled line: `A -->|"label text"| B`
- One label for several branches: `A ---|"label"| J`, `J@{ shape: sm-circ }`, then `J --> B`, `J --> C`
- Root: Behavioural Ecology, `BE((...)):::rootfont`
- Main topics (`:::lg`): Cooperation (`COOP`), Life History (`LH`), Parasitism (`PARA`)
- Cooperation types (`:::md`; one line labelled "type" to a small junction dot `COOPTYPE@{ shape: sm-circ }`, which splits): Altruism (`ALT`), Mutualism (`MUT`, non-important)
- To do: subtopics and course content, to be provided
