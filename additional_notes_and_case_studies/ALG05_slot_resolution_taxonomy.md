# ALG05: Slot Resolution Taxonomy and the Quarantine Route

**System:** ApiForge, stage "slot resolver" plus the "slot coverage validator"
**Teaches:** explicit status vocabularies; quarantining instead of guessing
**Chapters:** 13, 15, 20

## Problem
Every generated test needs concrete values ("slots"): endpoint, method, expected status, headers, auth. Some come from the spreadsheet, some from the API contract, and some must be defaulted. Some are simply missing. Generated code must never silently guess a blocking value.

## The taxonomy

| Status | Meaning | Example rule |
|---|---|---|
| **RESOLVED** | Explicit, usable value from the source spreadsheet | Expected status `201` typed by the tester (an integer from 100 to 599) |
| **INFERRED** | Confirmed or derived from the contract | Endpoint and method confirmed by an exact contract match; expected status declared by the matched operation |
| **DEFAULTED** | A deterministic, documented fallback | Missing status → `200`; body present with blank Content-Type → `application/json`; `Authorization` → a runtime placeholder owned by the auth config |
| **UNRESOLVED_SAFE** | Missing but non-essential | An optional header with no value → omit it |
| **UNRESOLVED_BLOCKING** | Missing essential value, or unsafe content | No endpoint or method; a value containing a newline, CR, triple quote or backtick (it would break the generated code) |

## Algorithm

```
for each case:
    op = contract operation if case.verdict == MATCHED and method/path equal exactly
    for each slot in [endpoint, method, expected_status, headers..., auth]:
        status, value, reason = rules(slot, case, op)
        record row(case_id, slot, status, value, reason)
    if any slot is UNRESOLVED_BLOCKING:
        blocking_case_ids.add(case.id)

downstream: the author stage routes blocking cases to "_unresolved.feature" (quarantine)
```

## Coverage validator (runs after authoring, no LLM)

| Issue | Rule |
|---|---|
| `BLOCKING_UNROUTED` | A blocking case was not routed anywhere |
| `LEAKED_BLOCKING` | A blocking case was routed somewhere other than the quarantine file |
| `MISSING_RESOLUTION` | A case has no resolution rows |
| `UNTRACKED_SCENARIO` | A generated scenario has no resolution rows |
| `CONTENT_QUALITY` | A resolved or inferred string contains unsafe characters |

The verdict is clean if and only if there are no issues.

## Lessons
- A shared vocabulary makes the reviewer report ([CN09](./CN09_it_compiled_but_useless.md)) easy to write and easy to read.
- Quarantine keeps unusable cases *visible* without letting them break the build.
- Validators that check *the routing itself* catch bugs in your own pipeline, not just bad input.

## Exercises
1. Design a 5-status taxonomy for your own capstone domain.
2. Implement the coverage validator for your pipeline and deliberately "leak" one blocking case to see it caught.
