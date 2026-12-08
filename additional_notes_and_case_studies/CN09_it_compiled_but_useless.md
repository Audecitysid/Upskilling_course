# CN09: It Compiled, but It Was Useless (Post-Mortem)

**Chapters:** 12, 16, 23 · **Type:** Blameless post-mortem (anonymized; the counts match the real run's shape)

## Summary
A user uploaded a PDF API document and a spreadsheet of 7 API test cases. The task finished with **status: completed** and a downloadable ZIP. The reviewer report showed:

| Metric | Value |
|---|---|
| Compile gate | ✅ passed |
| API operations found in the document | **0** |
| Test cases quarantined | **7 / 7** |
| Signal preservation rate | **0%** |
| Scenarios in normal feature files | 0 (all in the quarantine feature) |

The user received a project that compiled perfectly and tested nothing.

## Timeline (stage view)
1. **Stage 01 (doc parser):** text extraction produced no usable anchors. Possible causes include a scanned or image-based PDF, an unusual heading layout, or extraction failure. Result: `operations = []`. The stage logged warnings but did not fail (never-fail contract).
2. **Stage 04 (grounding):** with no operations to match, every case → **UNRESOLVED**.
3. **Stage 05b (slots):** endpoint and method were not contract-confirmed. Some cases had blocking slots.
4. **Stage 07 (author):** cases were routed to the **quarantine feature**.
5. **Stage 08 (code writer):** templates rendered a valid, nearly empty project.
6. **Stage 10 (compile gate):** the project compiled. ✅
7. **Stage 11 (packaging):** decision = `packaged`. Task status = completed.

## Root causes
1. **Upstream failure with no quality gate:** `anchors == 0` while `rows > 0` is almost always an extraction problem, yet nothing stopped the run or flagged it loudly.
2. **The never-fail contract had no matching quality verdict:** `success=true` meant *delivered*, not *useful*.
3. **Validity was mistaken for value:** the compiler checks syntax, not fidelity. Fidelity *was* measured (0%), but only inside a Markdown report.

## What went right
- The reviewer report (`warnings.md`) told the truth. Everything needed for diagnosis was there.
- Intermediate artifacts made the root cause easy to find: the stage-01 artifacts showed zero operations.

## Action items (what the course teaches)
| # | Action | Chapter |
|---|---|---|
| 1 | Add a `quality_verdict` (ok / degraded / failed_quality) next to `success` | 16 |
| 2 | Gate: `operations == 0 and rows > 0` → `degraded` with a specific error message to the user | 16 |
| 3 | Gate: `preservation_rate < 0.5` → `degraded`; show it in the status API, not just in the ZIP | 16 |
| 4 | Fallback for scanned PDFs: OCR or a layout-aware parser | 20 |
| 5 | Alerts on the degraded-run rate and the preservation rate | 23 |
| 6 | An eval set that includes "bad PDF" inputs | 22 |

## Discussion
- Is "never fail" still the right contract? What does "always tell the truth" add?
- Write the exact message the user *should* have seen.
