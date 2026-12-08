# ALG15: Never-Fail Pipeline Runtime — Shields, Envelopes, Timers and Packaging Decisions

**System:** ApiForge, the runtime shared by all 18 stages
**Teaches:** the core of a reusable pipeline framework (the Ch 12 milestone)
**Chapters:** 2, 12, 16

## 1. Error shields
```
@best_effort(default)          # on a stage's entry function
    try: return fn(...)
    except Exception as e: log(e); return default

shielded_call(fn, default) -> (result, error)
    try: return fn(), None
    except Exception as e: log(e); return default, e
```
The orchestrator wraps **every** stage in `shielded_call`, even if the stage is already decorated (defense in depth). An exception sets `StageOutcome.ok = false` and adds a warning, and **the pipeline continues**. `PipelineResult.success` is initialized to `true` (the never-fail contract).

## 2. Stage events
For each stage the orchestrator emits:
- `start`, with the index, total and label;
- then `end` or `error`, with the outcome status and timing.

Exceptions raised by the event callback itself are swallowed, so the UI can never break the pipeline.

## 3. Timing
`with stage_timer(task_id, stage):` records durations. A run summary lists the seconds per stage and the total.

## 4. Artifact envelopes
```
path: <intermediates_root>/<task_id>/<stage_id>/<artifact_name>.json
envelope: { artifact, stage, schema_version, task_id, written_at, payload }
schema versions: central registry (artifact_name → version, all v1 at launch)
if root not creatable → fall back to a temp directory (never fail on I/O)
```

## 5. The shared context
`ctx["stage_outputs"][stage_id] = summary`. Each stage reads earlier summaries, or reloads the saved artifact when it needs the full data.

## 6. Packaging decision taxonomy
```
no project root                         → skipped_missing_root
root exists but no includable files     → packaged_empty
zip built but blob upload skipped/failed→ packaged_local_only (local zip still downloadable)
zip built and upload succeeded          → packaged
prune: *.bak, *.bak.repair_*, CI/agent folders, build/cache dirs (target, build,
       node_modules, __pycache__, .idea, .vscode), local settings files
upload: per-file; stop after 5 consecutive failures
```

## 7. Reviewer report (`warnings.md`), written *before* zipping
Sections:
- auth slots needing values;
- slot summary and action items, plus coverage-validator issues;
- signal-preservation totals, rate, and the dropped and quarantined cases;
- final compile status and error count;
- per-stage OK and warning counts;
- pointers to the artifacts.

## The tension to teach
"Never fail" plus "success = true" is great for availability, but on its own it hides quality problems ([CN09](./CN09_it_compiled_but_useless.md)). Pair it with:
- a **quality verdict** (e.g., `degraded`);
- **honest reporting**;
- **alerts on quality metrics**.

## Exercises
Re-create this runtime in the Ch 12 framework, then add a `quality_verdict` to `PipelineResult`.
