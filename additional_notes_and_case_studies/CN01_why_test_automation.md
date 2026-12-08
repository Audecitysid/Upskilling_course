# CN01: Why Our Team Built Agents for Test Automation

**Chapter:** 1 · **Type:** Problem statement

## Context
A large enterprise QA organization kept thousands of manual test cases in spreadsheets: for web UIs and for internal REST APIs. Automating each one by hand meant:
- writing page objects for every screen;
- writing BDD feature files;
- writing step definitions;
- for APIs, reading long PDF API documents to find the right endpoints, bodies and expected responses.

## The pain
- **Slow:** automating one module could take weeks of engineering time.
- **Inconsistent:** each engineer used different locator strategies, naming styles and project layouts.
- **Fragile inputs:** spreadsheets had free-form text, broken JSON and missing columns; API docs were PDFs, not OpenAPI files.

## What was built (three cooperating agents)
| Agent | Input | Output |
|---|---|---|
| **PageGen** | Page HTML or recorded user journeys (HTML + screenshots) | Page-object classes and a canonical journey graph |
| **ScriptSupervisor** | Spreadsheet test cases + page objects | A compilable BDD test project (features, step definitions, page objects) |
| **ApiForge** | PDF API doc + spreadsheet test cases | A compilable API test project, plus a reviewer report |

All three run as asynchronous tasks behind an HTTP API (upload → status → download). They stream progress events to a UI.

## What made it succeed (the course's thesis)
1. **The domain had a strong verifier:** the compiler. See [CN06](./CN06_good_first_domain.md).
2. **Deterministic-first design:** LLMs fill gaps; they don't run the show. See [CN08](./CN08_where_the_llm_is_called.md).
3. **Intermediate artifacts everywhere:** every stage writes inspectable JSON. See [CN13](./CN13_eighteen_stages_one_rule.md).
4. **Guarded repair loops** instead of hoping the first generation is right. See [CN10](./CN10_freeze_lists_and_rollbacks.md).
5. **Generate-only safety:** nothing is ever executed against real systems. See [ALG06](./ALG06_safety_classification_policy.md).

## What it did not do well (also part of the course)
- Durability of background tasks ([CN07](./CN07_three_persistence_strategies.md)).
- Honesty about degraded runs ([CN09](./CN09_it_compiled_but_useless.md)).
- Secrets hygiene ([CN14](./CN14_secrets_in_source_tree.md)).
- An automated test suite ([CN15](./CN15_cross_stage_inconsistencies.md)).

> **For the course team:** add approved, aggregated impact numbers here (e.g., time saved per module) if they can be published.

## Discussion
- Which of the five success factors would carry over to *your* domain?
