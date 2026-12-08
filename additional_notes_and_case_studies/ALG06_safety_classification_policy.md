# ALG06: Safety Classification and the Execution-Policy Lock

**System:** ApiForge, stage "safety classifier" plus its policy engine
**Teaches:** limiting agency with deterministic, conservative rules
**Chapters:** 10, 13, 21

## Problem
Generated API tests could, if executed, DELETE production data. The system must know which tests are dangerous, and by default it must never run any of them.

## Verdict rules (deterministic, no LLM)

```
hint = normalize(case.safety_hint)          # may come from the API doc parser
if hint is unknown:
    if method == DELETE                         → destructive
    elif method in {GET, HEAD, OPTIONS}:
        destructive keyword in PATH ? destructive : read_only
    elif method in {POST, PUT, PATCH}:
        destructive keyword in path/title/description ? destructive : non_destructive_write
    else                                        → unknown
if hint == read_only and method == DELETE       → destructive   # never trust a contradicting hint
```

Destructive keywords include words like *delete, remove, purge, terminate, cancel, reset*. The course team should provide an example list, tuned for each domain.

## Policy engine

```
GLOBAL generate_only = True     # hard-locked default

if generate_only:
    policy = generate_only
    requires_override = verdict in {destructive, unknown}   # if anyone ever switches to live
else:
    read_only              → allow_live
    non_destructive_write  → allow_dry_run
    destructive / unknown  → block_live + requires_override
```

The outputs are a per-case policy plus a summary, saved as artifacts, and they are visible as tags in the generated scenarios.

## Lessons
- **Unknown is treated like destructive.** Conservative defaults are the point.
- A contradicting hint escalates; it never downgrades.
- "Generate-only" makes the whole system safe to run on untrusted inputs. The verifier (a compiler) checks the output without touching real systems.

## Exercises
1. Write the classifier and test it with 20 tricky cases (e.g., `GET /orders/purge-cache`).
2. Add a human-approval gate: a destructive case can run live only with an approval token stored outside the code.
