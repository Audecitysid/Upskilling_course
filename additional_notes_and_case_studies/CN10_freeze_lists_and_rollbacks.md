# CN10: Freeze Lists and Rollbacks

**Chapters:** 7, 17 · **Type:** Design story (the full algorithm is in [ALG10](./ALG10_guarded_repair_loop.md))

## The naive first version
"Compile; if there are errors, send the errors and the files to the LLM; repeat." Typical failure modes of this naive design:
- **Editing the build file** (adding or removing dependencies) to silence an import error, which breaks everything else.
- **Editing test-data or resource files** to make types line up.
- **Ping-pong:** the fix for error A creates error B, and the fix for B recreates A.
- **Runaway time:** each compile takes minutes, so five rounds take half an hour.
- **Invented APIs:** the LLM "fixes" a call by inventing a method that doesn't exist anywhere.

## The guards that were added, one per failure
| Failure | Guard |
|---|---|
| Build file / resources edited | **Freeze list:** `pom.xml`, the test-resources folder, and the base-framework folder can never be edited. If all errors are in frozen files, stop |
| Ping-pong, or changes that make things worse | **Snapshot + rollback:** if the error count doesn't strictly decrease, restore the snapshot, compile once more, and stop |
| Runaway cost or time | **Max rounds** (2–3) and a **wall-clock cap** (e.g. 900 s total) |
| Invented APIs | **Authority block** in the prompt: the generator's public classes and methods and the registered step patterns. "Only these exist." |
| Infrastructure errors repaired as code bugs | **Transport errors with no diagnostics → stop**, no LLM |
| Writes outside the project | **Inside-project path check** |

## The guard that was still missing
**"No test deletion."** Nothing stopped a repair from removing a failing scenario or method. A compile-count metric rewards that "fix". Suggested guard: compare the number of scenarios and test methods before and after the repair, and reject any decrease.

## Lessons
- Every guard is a **deterministic** rule around a non-deterministic component.
- Measure "better" by a metric that can't be gamed, or add guards against gaming it.

## Exercise
The Ch 17 lab, plus an adversarial mock LLM that tries all six failures above.
