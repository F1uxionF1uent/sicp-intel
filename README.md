# sicp-intel

English-first, mobile-first static web intelligence hub for *Structure and Interpretation of Computer Programs (2nd Ed.)* — built with `book-distiller` from [`F1uxionF1uent/sicp-book-vault`](https://github.com/F1uxionF1uent/sicp-book-vault) (`data/sicp_book.db`).

**Live GitHub Pages:** https://f1uxionf1uent.github.io/sicp-intel/

## Exact Full-Book Coverage & Provenance

- **Total sections in `data/sicp_book.db`:** 139 (10 frontmatter + 129 body sections across Chapters 1–5)
- **Distilled:** **129 / 129 body sections (100.0%)** — **100% of SICP Chapters 1–5**
  - **Ch 1:** 22 / 22 sections · 57 nodes · 67 edges · 44 memories
  - **Ch 2:** 24 / 24 sections · 24 nodes · 32 edges · 10 memories
  - **Ch 3:** 25 / 25 sections · 25 nodes · 28 edges · 8 memories
  - **Ch 4:** 30 / 30 sections · 30 nodes · 35 edges · 6 memories
  - **Ch 5:** 28 / 28 sections · 28 nodes · 33 edges · 8 memories
- **Concept graph:** **164 nodes** (27 DB-committed + 137 LLM-distilled) and **195 edges** (181 `EXTRACTED`, 14 `INFERRED`, **28 cross-chapter edges**)
- **Verbatim provenance:** **164 / 164 `verbatim_quote` strings** programmatically verified against real `blocks` rows in read-only `data/sicp_book.db`
- **4-lens study tour cards:** 129 (Read, Guided, Practice, Review)
- **Atomic recall cards:** 76 across 10 categories
- **Graph integrity:** 0 duplicate IDs, 0 broken edge endpoints, 0 `REQUIRES` cycles

## LLM-vs-Code Boundary

- **Code only:** read-only SQLite inspection (`mode=ro`, `PRAGMA query_only=ON`), deterministic graph metrics (`fan_in`/`fan_out`, cross-chapter detection, cycle check), quote verification, HTML escaping, and static HTML/CSS/SVG rendering.
- **LLM semantic extraction:** every concept summary, prerequisite rationale, mental-model shift, cognitive gate, guided step, practice ladder, review card, and atomic memory. Zero regex/heuristic concept extraction.

## Folder Layout

```
sicp-intel/
├── .nojekyll
├── index.html                         # Mobile-first narrative hub (zero <table>)
├── arch-map/
│   ├── index.html                     # Bounded SVG macro architecture map (Ch 1–5)
│   └── sicp.architecture.json
├── study-tour/
│   ├── index.html                     # 129-section 4-lens study tour
│   └── tour.json
├── concept-graph/
│   ├── index.html                     # Interactive clickable concept graph (164 nodes, 195 edges)
│   └── graph.json
├── hotspots/
│   ├── index.html                     # Prerequisite hubs (fan_in) & pitfalls
│   └── hotspots.json
└── memories/
    ├── index.html                     # 76 searchable atomic recall cards
    └── memories.json
```

## Run Locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.
