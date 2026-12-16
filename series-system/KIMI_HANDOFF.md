# Handoff for Kimi — Series Home + Wrapper System

Kimi — you're part of the team on this one. "I don't know" is always welcome and better than guessing. If something here looks wrong to you, say so.

## The goal
Every series on faiththruphysics.com gets the same home page, built from **one wrapper file per series**. The wrapper is the only place a series' content lives. Pages read it; global pages are built from all the wrappers together. Nothing is hand-copied between pages.

```
<code>-series.js (wrapper) ──► Series Home page
                         ──► every article page (sidebar, ← Series Home, Prev/Next)
                         ──► global: Video Library · Images · Audio & Podcast · Glossary · Axioms
```

## What's in this packet (MDA is the finished example)
| File | What it is |
|---|---|
| `MDA Series Home.html` | The approved series home. David signed off on the look. |
| `mda-series.js` | The MDA wrapper: identity, colors, credentials, videos, audio, all 34 parts in 4 groups, libraries, empty `axioms` / `terms` / `media` slots. |
| `series-nav.js` | Drop-in for article pages: sidebar from the wrapper, "← Series Home", current part highlighted, Prev/Next. |
| `Demo Article - MDA-02.html` | Shows series-nav.js working. |

Keep all files in one folder; they reference each other by relative path.

## What the approved home page has (top to bottom) — keep this order
1. Thin title strip + four credential pills (Lean 4 blue, Z3 gold, Zenodo green, Isomorphisms purple — fixed colors, not series color).
2. **Video (2/3 width) + Audio (1/3)** side by side, each with a route button and a strip: "N videos / N audios in this series", click a tile to play it.
3. "Series at a glance" — six visual cards, Graphs/Numbers toggle.
4. "Every page in this series" — scrollable, filterable list.
5. Sections with a **visual band between each** (collapse order, phase curve, generations, nine-domain network, control group, method).
6. "Map of the series" — mind-map placeholder (the real knowledge graph goes here later).
7. Kill tests.
8. "The libraries and the proof": **Video Library full row** → Glossary · Images · Audio & Podcast → **Proof Explorer** card containing Master Equation · Axioms · Isomorphisms · Lean 4.
9. Shared footer (Start Here · Proof Explorer · Libraries · Scripture & Study, then 15 + 15 = 100).
Color switch bottom-right; every color runs off `--accent`, `--accent-2`, `--accent-3`, `--accent-hi`.

## Your job
1. **Make the home page fully data-driven.** Right now title, colors, credentials, videos, audio, every-page list and map read the wrapper. The rest (article cards, stories, decades, domains, glance cards, visual bands, kill tests) is still written into the HTML. Move all of it into the wrapper as section data, and have one shared renderer (`series-home.js`) draw the page. Goal: a new series = a new wrapper file, zero HTML edits.
2. **Schema.** Write `SERIES_WRAPPER_SCHEMA.md`: every field, required vs optional, with `schema_version`. Keep required fields few (code, title, colors, groups/parts). Each part gets `code`, `title`, `href`, optional `axioms: []`, `terms: []`.
3. **Page Builder hookup.** In `Page Builder.html` (David has it), the sidebar links are all `href="#"`. Make its export add `<script src="<code>-series.js">`, `<script src="series-nav.js">` and `data-part="<CODE>"` on `<body>`.
4. **Aggregator.** A small script (its own `.bat` + `.py`, works from any folder) that reads every `*-series.js` and writes `videos-index.js`, `images-index.js`, `audio-index.js`, `glossary-index.js`, `axioms-index.js` for the global libraries. Glossary entries must use **series codes** (`series: ["MDA"]`), not free text like `"source": "God as Root"`.
5. **Second series as the test.** Build `gtq-series.js` (Genesis to Quantum) from the GTQ pages and confirm the same renderer gives a correct GTQ home with no HTML changes.

## Rules (David's standing ones)
- Dark theme everywhere — black/dark background, never white.
- Every part of every template gets an `id` / `data-component` so a script can swap pieces.
- **No made-up numbers.** Use only figures the series states. Two visuals are hand-drawn shapes and are labeled "illustrative" (era bars, phase curve) — keep the label until real χ values are supplied.
- Never move or rename David's original files; order lives in labels and views.
- Scripts portable: run from any location after a GitHub download.
- David needs a GUI, not command-line steps, for anything he runs himself.

## Known open items (flag, don't guess)
- Lean theorem count disagrees: footer says 267, main home page says 287.
- MDA article count disagrees: "14 articles" vs 10 shown vs 61 graded papers.
- Which domain the Amish don't win on is not stated (placeholder on Constitution).
- Audio MP3 links are empty. Decades parts have no codes.
- The library pages (`/videos/`, `/images/`, `/audio/`, `/axioms/`, `/proof-explorer/`) don't exist yet.

## Open floor
Anything you want to say about this system — what's missing, what you'd structure differently, what will break at 60 series?
