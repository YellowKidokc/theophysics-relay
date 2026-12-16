# Series Home System

One wrapper file per series; every page reads it. Built Dec 16, 2026 (MDA is the finished example).

```
<code>-series.js (wrapper) ──► Series Home page
                         ──► every article page via series-nav.js (sidebar, ← Series Home, Prev/Next)
                         ──► global libraries: Video · Images · Audio & Podcast · Glossary · Axioms
```

| File | Role |
|---|---|
| `mda-series.js` | MDA wrapper — identity, colors, credentials, videos, audio, 34 parts in 4 groups, libraries, axiom/term/media slots |
| `series-nav.js` | Generic article navigation from any wrapper |
| `MDA Series Home.html` | The approved series home |
| `Demo Article - MDA-02.html` | series-nav.js working on an article |
| `KIMI_HANDOFF.md` | Next build steps (data-driven renderer, schema, Page Builder hookup, aggregator, GTQ test) |
| `drafts/` | Earlier versions, reference only |

## Use on an article page
```html
<body data-part="MDA-02"> … 
<script src="mda-series.js"></script>
<script src="series-nav.js"></script>
```

## How generic it is today
- Generic: wrapper format, series-nav.js, color system, video/audio strips, every-page list, series map.
- Still MDA-specific: the home page body sections. Moving them into the wrapper + one renderer is step 1 in KIMI_HANDOFF.md.
