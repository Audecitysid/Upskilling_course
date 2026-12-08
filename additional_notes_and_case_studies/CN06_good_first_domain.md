# CN06: Why Test Automation Was a Good First Domain

**Chapter:** 13 · **Type:** A worked Domain Analysis Canvas

| Canvas question | Answer for AI-generated test automation |
|---|---|
| **Inputs** | Spreadsheets of manual test cases (semi-structured, messy); page HTML and recorded journeys; PDF API documents (unstructured) |
| **Output contract** | Strict formats: BDD feature files (a grammar), Java classes (a compiler), a Maven layout (a convention), JSON mocks (a schema) |
| **Verifiers** | Compiler (`test-compile`); static step-binding check ([ALG08](./ALG08_step_binding_verifier.md)); AST parse for indexing ([ALG14](./ALG14_index_grounded_planning.md)); locator literal validation |
| **Ground truth** | The original spreadsheet rows (verbatim capture) and the API document ([ALG09](./ALG09_signal_preservation_metric.md)) |
| **Determinism map** | Deterministic: parsing, matching, templating, project layout, packaging. LLM: messy-text enrichment, tie-breaks, code for page objects and glue, repair |
| **Risk** | Executing generated API tests could change real data → **generate-only** policy ([ALG06](./ALG06_safety_classification_policy.md)) |
| **Vocabulary** | Slot statuses ([ALG05](./ALG05_slot_resolution_taxonomy.md)); grounding verdicts ([ALG03](./ALG03_contract_grounding_scoring.md)); safety verdicts; packaging decisions ([ALG15](./ALG15_never_fail_pipeline_runtime.md)) |

## Why it worked
1. **A cheap, strong, deterministic verifier** made guarded repair loops possible.
2. **Explicit ground truth** made it possible to *measure* fidelity, not just validity.
3. **Mostly known procedures** favored pipelines over autonomous agents.
4. **Safety was solvable by policy:** generate and verify, never execute.

## Where the domain fought back
- **The verifier is weaker than it looks.** The compiler checks syntax and types, not meaning. A project can compile and still be useless ([CN09](./CN09_it_compiled_but_useless.md)).
- **Ground truth was messy.** The "truth" was itself free-text spreadsheet cells.

## Exercise
Fill in the same canvas for your capstone domain. Which row is weakest? That is where your design effort must go.
