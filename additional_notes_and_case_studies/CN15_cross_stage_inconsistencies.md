# CN15: Cross-Stage Inconsistencies We Found While Writing This Course

**Chapters:** 16, 22 · **Type:** Code-review findings, a case for automated tests

While extracting the algorithms for these notes, the course team compared each stage's actual code with its documentation and with neighboring stages. None of these issues was caught by tests, because the system had no automated test suite.

| # | Finding | Kind | Why it matters | The test that would have caught it |
|---|---|---|---|---|
| 1 | **Contract grounding** labels some cases `MATCHED_WITH_REPAIR` and adopts the canonical path, but the **slot resolver** treats only exact `MATCHED` as contract-confirmed | Contract drift between stages | Repaired cases lose their INFERRED status for endpoint/method; quality numbers come out lower than reality | A cross-stage contract test: every verdict value from stage 04 has a defined handling in 05b |
| 2 | The **preservation metric** marks a case "repaired" whenever the original endpoint or method is *present*, not when it *differs* from the canonical one | Metric bug | Over-reports repairs and under-reports exact preservation | A unit test with an identical original and canonical value → expect PRESERVED |
| 3 | **The input normalizer stage is a scaffold**: it writes a manifest saying "not implemented" | Missing feature, hidden by never-fail | No upload validation or hashing at stage 00; a reader of the stage list assumes it exists | A test asserting `implemented == true`, or a lint for stub stages |
| 4 | Older docs describe **overlapping token chunking (10–20%)**; the live path uses **DOM-aware chunking without overlap** | Docs vs code drift | Engineers reason about the wrong behavior | Doc tests, or generating the docs from code constants |
| 5 | In the modern supervisor pipeline, **utility-bound code is injected after the compile stage**, so it ships **unverified** | Ordering gap | Possible compile errors in delivered projects despite a "compiled" status | An integration test: the final ZIP compiles |
| 6 | An internal architecture note lists LLM usage per stage differently from the code | Docs vs code drift | Wrong cost and risk assumptions | Generate the LLM call map from telemetry ([CN08](./CN08_where_the_llm_is_called.md)) |
| 7 | An uncommitted change in the app entry point registered one agent's routes under a **malformed URL prefix** (trailing spaces, missing segment) | Configuration bug | Endpoints unreachable at their documented paths | A route-table smoke test in CI |

## Lessons
1. **Never-fail pipelines need tests even more**, because failures don't announce themselves.
2. **Contract tests between stages** (and between agents) catch the most expensive bugs.
3. **Test your metrics.** A wrong metric quietly misleads every later decision.
4. **Generate documentation from code** wherever you can.

## Exercise
Ch 22 lab: write one test per row of this table for your own Part D project, plus one cross-stage contract test of your own design.
