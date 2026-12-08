# CN08: Where the LLM Is (and Isn't) Called

**Chapters:** 5, 15 · **Type:** Stage-by-stage map of a real 18-stage pipeline (ApiForge)

| # | Stage | Pure code | LLM role | When the LLM is called |
|---|---|---|---|---|
| 00 | Input normalizer | ✔ (stub) | — | Never (it was still a scaffold; see [CN15](./CN15_cross_stage_inconsistencies.md)) |
| 01 | API doc parser | ✔ anchors | **Enricher** | Once per anchor (≤4K chars of context), plus one call for document metadata. One repair retry each ([ALG01](./ALG01_layered_pdf_anchor_scanner.md)) |
| 02 | Spreadsheet reader | ✔ tier 1 | **Gap-filler** | Only when tier 1 misses required fields ([ALG02](./ALG02_tiered_column_mapper.md)) |
| 02b | Verbatim capture | ✔ | — | Never |
| 02c | Schema mapper | ✔ fallback | **Advisor** | Once per workbook; output is advisory only |
| 03 | Test-case extractor | ✔ parsers | **Enricher** | Per row; deterministic values win on merge; one repair retry |
| 04 | Contract grounding | ✔ scoring | **Tie-breaker** | Only for AMBIGUOUS verdicts ([ALG03](./ALG03_contract_grounding_scoring.md)) |
| 05 | Payload / assertions | ✔ ladder | **Repairer** | Only if deterministic JSON repair fails *and* the text looks like JSON ([ALG04](./ALG04_payload_precedence_ladder.md)) |
| 05b | Slot resolver | ✔ | — | Never ([ALG05](./ALG05_slot_resolution_taxonomy.md)) |
| 06 | Safety classifier | ✔ | — | Never ([ALG06](./ALG06_safety_classification_policy.md)) |
| 07 | Feature author | ✔ | **Polisher** | Only if some titles are generic; names only, ≤12 scenarios ([ALG07](./ALG07_scenario_outline_clustering.md)) |
| 07b | Coverage validator | ✔ | — | Never |
| 08 | Code writer | ✔ templates | — | Never |
| 08b | Step-binding verifier | ✔ | — | Never ([ALG08](./ALG08_step_binding_verifier.md)) |
| 08c | Ground-truth validator | ✔ | — | Never ([ALG09](./ALG09_signal_preservation_metric.md)) |
| 09 | Project assembly | ✔ | — | Never |
| 10 | Compile gate | ✔ compile | **Repairer** | Only if compile errors exist in non-frozen files; ≤2 rounds ([ALG10](./ALG10_guarded_repair_loop.md)) |
| 11 | Packaging | ✔ | — | Never ([ALG15](./ALG15_never_fail_pipeline_runtime.md)) |

## Observations
- **10 of 18 stages never call an LLM.** The other 8 call it only under narrow conditions.
- Code generation (stage 08) uses **templates, not an LLM**. The LLM touches code only to *repair* compile errors.
- Every LLM role is narrow, and every one has a deterministic fallback, so the whole pipeline runs (with lower quality) without any LLM.

## A documentation lesson
An internal architecture note listed LLM usage differently from the code. **The code is the truth.** Keep a generated "LLM call map" (from telemetry task labels) instead of a hand-written one.

## Exercise
Produce this table for your Part D project, generated automatically from your LLM gateway's telemetry labels.
