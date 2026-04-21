# Daily Reflection Tree — v2.0
**DT CultureTech Fellowship Assignment Submission**

---

## Repo Structure

```
/tree/
  reflection-tree.json       ← Part A: Full 52-node tree (structured data)
  tree-diagram.md            ← Part A: Mermaid flowchart of all branches

/agent/
  index.html                 ← Part B: Interactive web agent (zero dependencies)

/transcripts/
  persona-1-victim.md        ← Part B: Rohan — external/entitlement/self path
  persona-2-victor.md        ← Part B: Priya — internal/contribution/altrocentric path

write-up.md                  ← Part A: Design rationale (psychology + trade-offs)
README.md                    ← This file
```

---

## Running the Agent

**Zero installation. Zero server. Zero API calls.**

```
open agent/index.html
```

Works in any modern browser. All logic is inline. No network requests at runtime.

---

## Reading the Tree Data

`tree/reflection-tree.json` — each node has:

| Field | Description |
|---|---|
| `id` | Unique node identifier |
| `type` | `start` `question` `decision` `reflection` `bridge` `summary` `end` |
| `text` | Displayed text. `{NODE_ID}` = interpolated from prior answer |
| `options` | Fixed choices (questions only) |
| `signal` | State signal accumulated: e.g. `axis1:internal` |
| `target` / `next` | Next node |
| `routes` | Decision routing: `{ match: [...options], target: node_id }` |

Decision nodes are **invisible to the employee** — they auto-advance based on prior answers. No LLM, no randomness. Same answers → same path, every time.

---

## Tree Statistics

| Metric | Count | Requirement |
|---|---|---|
| Total nodes | 52 | 25+ ✓ |
| Question nodes | 16 | 8+ ✓ |
| Decision nodes | 14 | 4+ ✓ |
| Reflection nodes | 12 | 4+ ✓ |
| Bridge nodes | 2 | 2+ ✓ |
| Summary node | 1 | 1+ ✓ |
| Axes covered | 3 (in sequence) | All 3 ✓ |
| Options per question | 4 | 3–5 ✓ |
| Unique summary paths | 8 | — |

---

## Psychological Grounding

| Axis | Spectrum | Source |
|---|---|---|
| I · Locus | Victim ↔ Victor | Rotter (1954), Dweck (2006) |
| II · Orientation | Entitlement ↔ Contribution | Campbell et al. (2004), Organ (1988) |
| III · Radius | Self ↔ Altrocentric | Maslow (1969), Batson (2011) |

---

## Key Design Decisions

1. **No moralising.** Every reflection validates the path taken before offering a reframe.
2. **No free text.** All options are fixed and meaningfully distinct — not just rephrasing of each other.
3. **Axis cross-contamination.** Later axes are aware of earlier signals, enabling contextual routing (e.g. A1 internal + A2 entitlement routes to a specific tension in A3).
4. **Session history.** Past sessions are saved in localStorage and accessible from the history panel.
5. **Markdown export.** Reflection summaries can be exported as `.md` files.
6. **Deterministic.** Same answers always produce the same conversation and reflection. No randomness, no LLM.

---

*Built for DT CultureTech BA/DS Fellowship · April 2026*