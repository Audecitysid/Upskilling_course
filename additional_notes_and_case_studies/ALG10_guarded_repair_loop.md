# ALG10: Guarded Compile-and-Repair Loop

**Systems:** ApiForge "compile gate" and ScriptSupervisor "compile/fix"
**Teaches:** bounded LLM repair with deterministic guards
**Chapters:** 7, 17

## Problem
Generated code sometimes doesn't compile. An LLM can often fix it, but unbounded repair loops:
- burn money;
- "fix" errors by deleting code;
- edit build files and make things worse;
- oscillate forever.

## Parameters (as used in production)
| Parameter | ApiForge | ScriptSupervisor |
|---|---|---|
| Max repair rounds | 2 | 3 |
| Per-compile timeout | 300 s | 600 s |
| Total wall-clock cap | 900 s | deadline-based |
| Compile status polling | every 15 s; backoff up to 60 s on transient errors; stop after 6 consecutive transient errors | — |
| Frozen paths | build file (`pom.xml`), test resources folder | the base-framework folder prefix |

## Algorithm

```
result = compile(project)                       # remote build server, see CN05
if result.transport_error and not result.errors: STOP (do not "repair" infra failures)

round = 0
while result.errors and round < MAX_ROUNDS and time_left():
    by_file = group(dedupe(result.errors, key=(file, line, message)))
    editable = {f: errs for f, errs in by_file if not frozen(f) and inside_project(f)}
    if not editable: STOP ("all remaining errors are in frozen files")

    snapshot = {f: read(f) for f in editable}
    for f, errs in editable:
        prompt = errs(f) + source(f) + AUTHORITY_BLOCK
                 # AUTHORITY_BLOCK = public classes/methods the generator produced
                 #                   + registered step patterns (what is allowed to exist)
        new_src = extract_code(LLM(prompt))      # fenced code or text starting with package/import
        if new_src: write(f, new_src)

    sync_to_build_server(editable)
    new_result = compile(project)
    if new_result.ok: result = new_result; break
    if len(new_result.errors) >= len(result.errors):      # no improvement
        restore(snapshot); sync; result = compile(project)  # compile restored state once
        STOP
    result = new_result; round += 1
```

## The guards and what each prevents
| Guard | Prevents |
|---|---|
| Max rounds | Runaway cost |
| Wall-clock cap / deadline | Tasks hanging for hours |
| Freeze list | The LLM "fixing" errors by editing dependencies or test data |
| Inside-project check | Writes outside the sandbox |
| Rollback if errors don't decrease | Oscillation and changes that make things worse |
| No repair on transport errors | Treating infrastructure failures as code bugs |
| Authority block | Hallucinated APIs (the LLM is told what exists) |

**Missing guard, worth adding as an exercise:** "no test deletion". Reject a repair that removes test methods or scenarios, which is the cheapest way to make errors disappear.

## Exercises
1. Implement the loop for your track's verifier (`mypy`, `pytest`, JSON Schema, `EXPLAIN`, Maven).
2. Add the "no test deletion" guard and show it catching a deliberately "cheating" mock LLM.
