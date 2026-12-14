# ECOL 429 Mind Map: Context

- Mind map: `ecol429mindmap.md`, a Mermaid `flowchart TD` (switched from `mindmap`)
- Made for mermaid.live: paste the code block from the first `---` to the end
- Config `flowchart.minNodeWidth: 0` so boxes fit their text (Mermaid otherwise widens every node to 120px)
- Font size classes, added to the end of a node (e.g. `X["Text"]:::lg`):
  - `:::title` 44px bold (root only)
  - `:::xl` x-large, 32px bold
  - `:::lg` large, 24px
  - `:::md` medium, 18px
  - `:::sm` small, 14px
  - `:::xs` x-small, 11px
- Colours: simple green theme (light green `#e8f5e9` fill, green `#2e7d32` borders/lines, dark green `#1b5e20` text); Example nodes pink (`#ffc0cb`) via `class NODEID example`
- Non-Important Concepts: placed on the map but not explored further; same style but grey (`#f5f5f5` fill, `#757575` border, `#8a8a8a` lighter grey text) via `class NODEID minor`
- Descriptor nodes: replace line labels; a small node between two nodes saying how they relate (e.g. "type"), rounded pill shape, 11px italic (same as x-small), via `X(["text"]):::desc`; it can branch to several nodes
- Lines: plain `A --> B`, no line labels
- Root: Behavioural Ecology, rectangle, `BE["..."]:::title`
- Main topics (`:::xl`): Cooperation (`COOP`), Life History (`LH`), Parasitism (`PARA`)
- Cooperation → "type" descriptor (`COOPTYPE`) → Altruism (`ALT`, `:::lg`), Mutualism (`MUT`, `:::lg`, non-important)
- To do: subtopics and course content, to be provided
