# Class Mind Map: Context and Template

A reusable guide for building a course mind map in Mermaid. Every class uses the same format, node types and styling; only the content changes.

## Files and setup

- Mind maps live under `mindmaps/`, one folder per class, e.g. `mindmaps/engl 393/`; course readings as plain text live in `texts/`. Each class folder holds:
  - `<class>mindmap.md`: the Mermaid code block (e.g. `engl393mindmap.md`)
  - `<class>mindmapcontext.md` (optional): a short list of that class's nodes, IDs and structure, written in the "Class content" format below
- The map is a Mermaid `flowchart TD` (not the `mindmap` diagram type)
- Made for mermaid.live: paste the code block from the first `---` to the end
- Config `flowchart.minNodeWidth: 0` so boxes fit their text (Mermaid otherwise widens every node to 120px); `wrappingWidth: 400` so bold labels stay on one line

## Node types

| Type | Purpose | Syntax |
|---|---|---|
| Root | The class or course subject; one per map | `ROOT["Subject"]:::title` |
| Main topic | Top-level units of the course | `T1["Topic"]:::subtitle` |
| Concept | Any idea, term, theory or subtopic | `X["Concept"]:::xl` (or `lg`, `md`, `sm`, `xs`) |
| Descriptor | Says how a parent relates to its children (replaces line labels) | `D(["type"]):::desc` |
| Example | A concrete example, case, text or author illustrating a concept | `X["Example"]:::md` plus `class X example` |
| Non-important concept | Shown on the map but not explored further | `X["Concept"]:::lg` plus `class X minor` |
| Equation | A formula shown inside the node that names it | `X["Name<br><span class='eq'>equation</span>"]:::sm` |
| Caption | A short note inside a concept's box | `X["Name<br><span class='cap'>caption</span>"]:::sm` |
| Loop | A cycle (life cycle, process, feedback loop) | `A --> B`, `B --> C`, `C --> A` |

### Font size classes

Add to the end of a node, e.g. `X["Text"]:::lg`. Sizes usually step down one level per depth.

- `:::title` 48px bold (root only)
- `:::subtitle` 36px bold (main topics)
- `:::xl` x-large, 28px bold
- `:::lg` large, 22px bold
- `:::md` medium, 18px bold
- `:::sm` small, 14px bold
- `:::xs` x-small, 11px bold

## Rules

- **Root**: rectangle, `:::title`
- **Main topics**: `:::subtitle`, connected from the root with arrows (`ROOT --> T1`)
- **Descriptors**: a small node between two nodes saying how they relate (e.g. "type", "types", "theories", "mechanisms", "conditions", "requirements", "functions", "topics", "trade-offs", "equation", "graph"); rounded pill shape, 11px italic, via `X(["text"]):::desc`; text always lowercase; one descriptor can branch to several nodes
- **Lines**: no line labels; concept → descriptor is a plain line `A --- D` (no arrowhead); descriptor → concept has an arrow `D --> B`; a node can link straight to a child with an arrow when no descriptor is needed (e.g. root → main topics)
- **Examples**: light pink (`#ffe4ec`) via `class NODEID example`; the descriptor leading to an example is always `ex.`, also pink (`class EXDESC example`), placed rightmost under its concept (declare its node and edges last); example text is not bold; anything hanging off an example (sub-types, loops) is pink too
- **Non-important concepts**: same style but grey (`#f5f5f5` fill, `#757575` border, `#8a8a8a` text) via `class NODEID minor`
- **Equations**: second line below the name, same size and weight as the name, gold text (`#a67c00`, `.eq` rule in themeCSS); write `>` as `#gt;` and `<` as `#lt;`
- **Captions**: second line below the name, 11px, not bold (`.cap` rule in themeCSS); descriptors still connect from the concept as usual
- **Bold**: all concept text is bold (built into the size classes); caption and descriptor text is not
- **Order**: left-to-right order of siblings follows the order their nodes and edges are declared
- **Loops**: chain nodes with arrows, no descriptors, and close with an arrow back to the start
- **Arrows in node text** (plain text, not emoji): ↓ = small/low/decrease, ↑ = large/high/increase, ↔ = two-way/between (e.g. `N ↓`)
- **Node IDs**: short, uppercase, unique (e.g. `GT`, `COOPTYPE`, `RECEX`); name descriptors after their parent plus the relation (`ALTTHEORY`, `SPITEEX`)

## Colour theme

The default is a simple green theme: light green `#e8f5e9` fill, green `#2e7d32` borders and lines, dark green `#1b5e20` text. To give a class its own colour, change `primaryColor`, `primaryBorderColor`, `lineColor` and `primaryTextColor` in the config; keep the example (pink), minor (grey) and equation (gold) colours so node types read the same across classes.

## Template

Copy this into `<class>mindmap.md`, replace the placeholder nodes and edges, and keep the config and `classDef` lines as they are.

````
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

  ROOT["Course Subject"]:::title
  T1["Main Topic 1"]:::subtitle
  T2["Main Topic 2"]:::subtitle

  T1TYPE(["types"]):::desc
  C1["Concept A"]:::xl
  C2["Concept B<br><span class='cap'>short caption</span>"]:::xl
  C3["Concept C"]:::xl
  class C3 minor
  C1EQ(["equation"]):::desc
  EQ["Named Formula<br><span class='eq'>a + b #gt; c</span>"]:::lg
  C1EX(["ex."]):::desc
  EX1["Example"]:::lg
  class C1EX,EX1 example

  T2TOP(["topics"]):::desc
  L1["Stage 1"]:::xl
  L2["Stage 2"]:::xl
  L3["Stage 3"]:::xl

  ROOT --> T1
  ROOT --> T2

  T1 --- T1TYPE
  T1TYPE --> C1
  T1TYPE --> C2
  T1TYPE --> C3
  C1 --- C1EQ
  C1EQ --> EQ
  C1 --- C1EX
  C1EX --> EX1

  T2 --- T2TOP
  T2TOP --> L1
  L1 --> L2
  L2 --> L3
  L3 --> L1
```
````

## Class content (per-class context format)

Record each class's structure as bullets so the map can be rebuilt or extended later, one bullet per parent:

- Root: `<Subject>` (`ROOT`)
- Main topics (`:::subtitle`): `<Topic>` (`ID`), ...
- `<Parent>` → "`<descriptor>`" (`DESCID`) → `<Child>` (`ID`), `<Child>` (`ID`), all `:::size`
- `<Concept>` → "ex." (`EXDESCID`) → `<Example>` (`ID`, pink, `:::size`)
- Non-important: `<Concept>` (`ID`)
- To do: subtopics and course content still to be added
