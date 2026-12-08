# ALG02: Tiered Spreadsheet Header Detection and Column Mapping

**System:** ApiForge, stages "spreadsheet reader", "verbatim capture" and "schema mapper"
**Teaches:** tiered extraction; keeping the raw evidence next to the lossy normalization
**Chapter:** 15

## Problem
Testers' spreadsheets have:
- headers on row 3 (or row 7);
- merged title rows;
- inconsistent column names ("Endpoint", "API URL", "Resource Path");
- JSON bodies in unlabeled columns.

## Tier 1: deterministic

**Header-row detection.** This runs when the provisional header row looks weak. It checks the first ~15 rows:

```
score(row) = 0.7 × keyword_ratio(row) + 0.3 × density(row)
    keyword_ratio = share of cells that match any known alias keyword
    density       = share of non-empty cells
header_row = argmax score
```

**Column mapping**, for each header cell:

```
normalized = lower(strip(punctuation/whitespace))
if normalized in ALIASES[canonical_field] → score 1.0
elif fuzzy_ratio(normalized, alias) ≥ 0.82 for the best alias → map (score = ratio)
else → unmapped
```

**Row normalization:**
- Every row is mapped to canonical `*_hint` fields: id, title, endpoint, method, body, expected status…
- IDs are synthesized when missing.
- Endpoint, method and status hints are inferred from free text when their columns are absent.
- The original `raw_row` is always kept.

## Tier 2: LLM row extractor
**Trigger:** Tier 1 does not cover the *required* canonical fields for a sheet.

```
chunk rows only if the token budget requires it; repeat the header row in each chunk
LLM → rows in the Tier-1 shape → sanitize endpoint/method
on LLM unavailable / invalid JSON / no rows → warnings, keep the Tier-1 output (never crash)
```

## Parallel safety net: verbatim capture
Canonical mapping is **lossy**: unknown columns vanish. A separate deterministic stage stores **every non-empty cell**, keyed by column index and header, and flags JSON-shaped cells as body candidates. Later stages use it to recover data that the mapping dropped, and to audit fidelity ([ALG09](./ALG09_signal_preservation_metric.md)).

## Advisory schema mapper
- **One LLM call per workbook** classifies each column's semantic role (endpoint, body, expected result…).
- If the LLM is unavailable or its output is unusable, regex header heuristics are used instead:
  - confidence 0.55 for a classified role;
  - confidence 0.30 for "ignore".
- The roles are *advisory*: downstream stages may use them but must not depend on them.

## Lessons
- Report *which tier resolved what*. This turns "the LLM is expensive" into a number you can measure.
- Keep the raw input (verbatim) alongside the normalized data. You will need it for debugging and audits.

## Exercises
1. Implement Tier 1 with RapidFuzz and measure its coverage on the course's 200-row messy dataset.
2. Tune the 0.82 threshold. Plot false matches against missed columns.
3. Add Tier 2 and report LLM calls avoided compared with an LLM-only baseline.
