# CN13: Eighteen Stages, One Rule — Always Deliver, Always Tell the Truth

**Chapter:** 20 · **Type:** Architecture walkthrough of ApiForge

## The rule
> Every run produces a downloadable deliverable plus a report that honestly says how good it is.

## Stage map with artifacts

| # | Stage | Key artifacts | Notes |
|---|---|---|---|
| 00 | Input normalizer | inputs manifest | Scaffold only ([CN15](./CN15_cross_stage_inconsistencies.md)) |
| 01 | API doc parser | raw text, operations, environments, auth, LLM confidence | [ALG01](./ALG01_layered_pdf_anchor_scanner.md) |
| 02 | Spreadsheet reader | normalized cases, column mapping, LLM confidence | [ALG02](./ALG02_tiered_column_mapper.md) |
| 02b | Verbatim capture | every non-empty cell, JSON-shaped candidates | Lossless evidence |
| 02c | Schema mapper | column roles (advisory) | |
| 03 | Test-case extractor | structured inventory per row | Deterministic wins on merge |
| 04 | Contract grounding | verdict, candidates, reasons per case | [ALG03](./ALG03_contract_grounding_scoring.md) |
| 05 | Payload / assertions | payload index (with source), assertion index, warnings | [ALG04](./ALG04_payload_precedence_ladder.md) |
| 05b | Slot resolver | resolution index, blocking case IDs | [ALG05](./ALG05_slot_resolution_taxonomy.md) |
| 06 | Safety classifier | safety verdicts, execution policy | [ALG06](./ALG06_safety_classification_policy.md) |
| 07 | Feature author | feature plan, feature files index, coverage report | [ALG07](./ALG07_scenario_outline_clustering.md) |
| 07b | Slot coverage validator | slot coverage report | [ALG05](./ALG05_slot_resolution_taxonomy.md) |
| 08 | Code writer | writer plan, output index, validation report | Templates only |
| 08b | Step-binding verifier | binding map, verification report | [ALG08](./ALG08_step_binding_verifier.md) |
| 08c | Ground-truth validator | validation report, preservation rate | [ALG09](./ALG09_signal_preservation_metric.md) |
| 09 | Project assembly | assembly manifest (bytes + SHA-256 per file) | Checks for the essential files |
| 10 | Compile gate | compile result, repair log | [ALG10](./ALG10_guarded_repair_loop.md), [CN05](./CN05_compiling_through_mcp.md) |
| 11 | Packaging | `warnings.md`, packaging manifest, run summary, ZIP | [ALG15](./ALG15_never_fail_pipeline_runtime.md) |

## The shape of the design
- **Three "lanes" of truth** flow side by side:
  - *normalized* data (02 → 03);
  - *raw evidence* (02b);
  - *the contract* (01).

  Stage 04 joins them, and 08c audits them against each other.
- **Generation is boxed in by verification:** 07 → 07b, 08 → 08b, 08c, 10.
- **Safety is a stage, not an afterthought:** 06 tags every case and the policy lock travels with it.
- **Every stage is replaceable:** an `openapi_ingest` stage can replace 01 if it emits the same artifacts (the Ch 20 lab).

## Code generation by templates (stage 08)
The project is rendered from string templates:
- the build file;
- the test runner;
- hooks;
- shared step definitions;
- support classes: config, scenario context, value parser, API client, mock dispatcher, auth config, endpoint registry;
- one feature file and one mock JSON per operation.

Mock rules:
- The body comes from the resolved expected body; if there is none, a flat body is derived from the assertions.
- The status is the first valid `status_equals` in the range 100–599, else 200.
- Headers come from the header assertions.
- Auth values are **blank constants with reviewer TODOs**, resolved at runtime. Secrets are never generated.

## Reading the reviewer report
Order of attention:
1. compile status;
2. preservation rate and quarantined cases;
3. blocking slots and action items;
4. auth slots to fill in;
5. per-stage warnings.

## Exercise
Draw the three lanes for your own Part D project. Where do they join, and where are they audited?
