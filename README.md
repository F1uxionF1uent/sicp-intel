# sicp-intel

English-first, mobile-first static web intelligence hub for *Structure and Interpretation of Computer Programs (2nd Ed.)* — built as the pilot deployment of `book-distiller` on [`F1uxionF1uent/sicp-book-vault`](https://github.com/F1uxionF1uent/sicp-book-vault) (`data/sicp_book.db`).

**Live GitHub Pages:** https://f1uxionf1uent.github.io/sicp-intel/

## Exact Coverage & Provenance

- **Total sections in `data/sicp_book.db`:** 139 (10 frontmatter + 129 body sections across Chapters 1–5)
- **Distilled in v1:** **22 / 129 body sections (17.1%)** — **100% of Chapter 1 (22/22 sections)**
  - **10** previously committed sections from `data/sicp_book.db` (`ch1/sec1`, `1.1`–`1.1.8`)
  - **12** newly LLM-distilled sections (`1.2`–`1.2.6`, `1.3`–`1.3.4`)
- **Remaining pending body sections:** 107 (Chapters 2–5, honestly marked `pending` in `arch-map/`)
- **Concept graph:** **57 nodes** (27 DB-committed + 30 LLM-distilled) and **67 edges** (61 `EXTRACTED`, 6 `INFERRED`)
- **Verbatim provenance:** **57 / 57 `verbatim_quote` strings** programmatically verified against real `blocks` rows in read-only `data/sicp_book.db`
- **4-lens study tour cards:** 22 (Read, Guided, Practice, Review)
- **Atomic recall cards:** 44

## LLM-vs-Code Boundary

- **Code only:** read-only SQLite inspection (`mode=ro`, `PRAGMA query_only=ON`), deterministic graph metrics (`fan_in`/`fan_out`), quote verification, HTML escaping, and static HTML/CSS rendering.
- **LLM semantic extraction:** every summary, prerequisite rationale, mental-model shift, cognitive gate, guided step, practice ladder, review card, and atomic memory. Zero regex/heuristic concept extraction.

## Folder Layout

```
sicp-intel/
├── .nojekyll
├── index.html                         # Mobile-first narrative hub (zero <table>)
├── arch-map/
│   ├── index.html                     # Bounded SVG macro architecture map
│   └── sicp.architecture.json
├── study-tour/
│   ├── index.html                     # 22-section 4-lens study tour
│   └── tour.json
├── concept-graph/
│   ├── index.html                     # Interactive clickable concept graph
│   └── graph.json
├── hotspots/
│   ├── index.html                     # Prerequisite hubs (fan_in) & pitfalls
│   └── hotspots.json
└── memories/
    ├── index.html                     # Searchable atomic recall cards
    └── memories.json
```

## Run Locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.
