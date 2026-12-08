# ALG13: Supervisor Router and Error Classification

**System:** ScriptSupervisor
**Teaches:** a LangGraph router as a "dispatcher" over a modern path and a legacy path; LLM classification with fallbacks
**Chapters:** 9, 17, 19

## State (TypedDict, abridged)
- Task and user IDs; input and output paths.
- Completion flags: tests generated, bug fixer run, errors classified, POM fixed, step definitions fixed.
- Build status and error lists.
- `pom_fix_attempts`, `max_retries` (default 3), `router_iterations`.
- `use_v2_pipeline` (default true) and `v2_pipeline_done`.

## Graph
```
START → router
router → run_v2_pipeline → router → package_output → END          (modern path)
router → generate_tests → router → run_bug_fixer → router
       → classify_errors → router → analyze_pom → fix_pom → verify_fixes → router
       → fix_stepdefs → router → package_output → END            (legacy path)
```

## Router logic (pure function of state)

```
router_iterations += 1
if use_v2 and not v2_done:                  → run_v2_pipeline
if v2_done:                                 → package_output
if router_iterations > 20:                  → package_output     # global loop guard
if not tests_generated:                     → generate_tests
if not bug_fixer_done:                      → run_bug_fixer
if not classified:
    if classification_attempted:            → package_output     # don't loop on failure
    else:                                   → classify_errors
if build_succeeded or no fixable errors:    → package_output
if pom_errors and pom_fix_attempts < max_retries: → analyze_pom
if stepdef_errors and not stepdefs_fixed:   → fix_stepdefs       # one pass
else                                        → package_output
```

## Error classification (legacy path)
- **Question asked:** *where does the fix belong*, not where the error points.
  - `POM`: page-object methods or locators.
  - `STEP_DEF`: glue code, imports or step patterns.
  - If ambiguous but the error mentions a page method, choose POM.
- **Call:** one LLM call per error at temperature 0, with the file, line, message and up to 20 POM and step-definition filenames.
- **Contract:** `{classification, confidence, reasoning ≤ 240 chars}`.
- **Parsing:** strip fences, then `json.loads`. Anything other than `POM` is treated as `STEP_DEF`. A failed call or parse also defaults to `STEP_DEF`.
- **Node-level failure fallback:** a path heuristic. If "pom" appears in the path, or the file is under the POM output, it's POM; otherwise it's a step definition.

## Lessons
- **Routing lives in a pure function.** It is easy to unit-test (Ch 22).
- **There are two guards:** a per-loop retry counter and a global router iteration cap.
- **The classifier always has a deterministic default.** A broken LLM never blocks the graph.

## Exercises
1. Re-implement this router in LangGraph with fake nodes. Write tests for each branch and for the 20-iteration cap.
2. Replace the per-error LLM calls with one batched call. What changes in cost and in failure handling?
