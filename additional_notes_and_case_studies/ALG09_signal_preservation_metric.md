# ALG09: Signal-Preservation Audit and Metric

**System:** ApiForge, stage "ground-truth validator"
**Teaches:** measuring fidelity to the source, not just validity of the output
**Chapters:** 13, 16, 22, 23

## Problem
A pipeline can produce valid, compiling output that has lost most of what the tester wrote. We need a metric that compares the *final resolved cases* against the *original evidence* (the verbatim cells, [ALG02](./ALG02_tiered_column_mapper.md)).

## Per-case verdict (no LLM)

```
for each case:
    drops = []
    if verbatim row has a JSON-shaped candidate body and resolved body is None:
        drops.append("body:verbatim_json_body_not_used")
    drops += case.signal_warnings      # every upstream warning about lost signal

    if case.grounding_verdict != MATCHED:     verdict = QUARANTINED
    elif drops:                               verdict = DROPPED
    elif case.was_repaired:                   verdict = REPAIRED
    else:                                     verdict = PRESERVED
```

## Metric

```
signal_preservation_rate = (PRESERVED + REPAIRED) / total_cases   (3 decimals)
                         = 0.0 if total_cases == 0
```

## How to use it
- Put the rate at the top of the reviewer report ([CN09](./CN09_it_compiled_but_useless.md)).
- **Alert** on it ([Ch 23](../chapters/part_E_hardening.md)). For example, mark the run `degraded` when the rate is below 0.5, and page someone when the 24-hour average is below 0.7.
- Track it as an **eval metric** in CI ([Ch 22](../chapters/part_E_hardening.md)).

## Caveat found in the real implementation
"Repaired" was computed as "the original endpoint or method is present". That is a truthiness check, not a real comparison between the original and the canonical values, so it over-counts repairs. See [CN15](./CN15_cross_stage_inconsistencies.md). The lesson: **test your metrics, too.**

## Exercises
1. Implement the audit for your Part D project.
2. Fix the caveat: compute `was_repaired` as `original != canonical`, and add a unit test.
