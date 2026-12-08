# Chapter 16 Assessment: Staged Pipelines and Intermediate Artifacts

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
In a pipeline designed as "a sequence of contracts", when is it safe to change the implementation of one stage?

- A) When the same engineer wrote the downstream stages
- B) When the LLM model version is unchanged
- C) When the stage's declared output contract still holds
- D) When the stage writes no artifacts

### Q2.
Which set of fields does the case-study artifact envelope (ALG15) record?

- A) `artifact`, `stage`, `schema_version`, `task_id`, `written_at`, `payload`
- B) Only `payload`
- C) `file_size`, `checksum`, `payload`
- D) `prompt`, `model`, `temperature`, `payload`

### Q3.
A writer at schema v2 adds a new optional field `confidence` to an artifact. A reader written for v1 reads it. Following the *Tolerant Reader* guidance, what should the v1 reader do?

- A) Crash, because the artifact has an unexpected field
- B) Reject the artifact and mark the stage failed
- C) Ask the writer to remove the field
- D) Ignore the unknown field and read only the fields it needs

### Q4.
When should an artifact's schema version be bumped?

- A) On every pipeline run
- B) When the artifact's shape or the meaning of its fields changes
- C) Never; versions are fixed at launch
- D) Whenever the task id changes

### Q5.
Lab 16 says "a wrong-schema artifact fails loudly on read". What should a reader do when it finds an artifact whose `schema_version` it does not support?

- A) Raise a clear error naming the artifact, the found version and the supported versions
- B) Silently fill in defaults for missing fields
- C) Skip the artifact and continue as if it were empty
- D) Guess the most likely version and parse it anyway

### Q6.
What does "replay from stage N" mean?

- A) Re-run the whole pipeline from the raw input, including all LLM calls
- B) Delete all artifacts and start again
- C) Load the saved artifacts produced before stage N, then re-run stage N and everything downstream
- D) Re-run only stage N and stop

### Q7.
You diff two runs on the same input. Stages 01–03 have identical artifacts; stage 04's artifact differs. Where should you look first?

- A) Stage 01, because all bugs start at the first stage
- B) Every stage equally
- C) The packaging stage
- D) Stage 04 and its inputs that are not captured in artifacts (code, configuration, LLM responses)

### Q8.
A quality regression appeared somewhere between pipeline versions v10 and v18. You have saved inputs and can replay any version. What is the most efficient approach?

- A) Read all the code changes from v10 to v18
- B) Bisect: replay the same input on the middle version, compare artifacts, and halve the range each time (about three replays for eight versions)
- C) Revert to v10 permanently
- D) Increase the retry count on every stage

### Q9.
What are the "three lanes of truth" in the case-study pipeline (CN13)?

- A) Normalized data, raw evidence (verbatim) and the reference contract
- B) Development, test and production
- C) Input, output and logs
- D) LLM output, code output and human review

### Q10.
Why keep a verbatim lane alongside normalized data?

- A) It makes the pipeline run faster
- B) The packaging stage requires it
- C) Normalization is lossy; the raw copy lets later stages recover dropped data and lets auditors measure fidelity
- D) It stores the prompts sent to the LLM

### Q11.
In the never-fail runtime (ALG15), a stage raises an exception inside `shielded_call`. What happens?

- A) The pipeline stops and the task is marked failed
- B) The stage's outcome is marked not ok, a warning is added, and the pipeline continues
- C) The exception is re-raised to the API caller
- D) The stage is retried until it succeeds

### Q12.
In the CN09 post-mortem, the task finished with `success = true` and a compiling project that tested nothing. What did `success = true` actually mean?

- A) The output was useful
- B) The generated tests passed
- C) The preservation rate was 100%
- D) Only that something was delivered

### Q13.
A run reads 7 input rows and produces 0 output records. Under Lab 16's quality gates, what should the run report?

- A) `quality = ok`, because the pipeline completed
- B) An unhandled exception and no deliverable
- C) Delivered, with `quality = degraded` and a reason such as "0 records extracted from 7 input rows"
- D) An automatic retry until records appear

### Q14.
A preservation audit of 10 cases finds 5 preserved, 2 repaired, 1 dropped and 2 quarantined. Using ALG09's formula, what is the signal-preservation rate?

- A) 0.700
- B) 0.500
- C) 0.800
- D) 0.200

### Q15.
What was the bug described in ALG09's "caveat" section?

- A) A division by zero when there were no cases
- B) "Repaired" was counted whenever the original endpoint or method was present, not when it differed from the canonical value
- C) Dropped cases were counted twice
- D) Quarantined cases were left out of the total

### Q16.
Using ALG09's verdict logic below, what verdict does a case receive if `grounding_verdict == "MATCHED_WITH_REPAIR"`, `drops` is empty and `was_repaired` is `True`?

```python
if case.grounding_verdict != "MATCHED":
    verdict = "QUARANTINED"
elif drops:
    verdict = "DROPPED"
elif case.was_repaired:
    verdict = "REPAIRED"
else:
    verdict = "PRESERVED"
```

- A) `PRESERVED`
- B) `REPAIRED`
- C) `DROPPED`
- D) `QUARANTINED`

### Q17.
What should the status API expose after a run, according to Topic 16.5 and Lab 16?

- A) Delivery and quality separately, with human-readable reasons for the quality verdict
- B) Only a link to the ZIP
- C) Only a `success` boolean
- D) The full stack trace of every caught exception

### Q18.
Which retention policy matches Topic 16.7?

- A) Keep every intermediate artifact forever
- B) Delete all artifacts as soon as the run finishes
- C) Delete intermediates after N days, keep reports longer, and sweep stale directories
- D) Keep artifacts only in memory

### Q19.
CN15 row 1: contract grounding emits `MATCHED_WITH_REPAIR`, but the slot resolver treats only exact `MATCHED` as contract-confirmed. Which test would have caught this?

- A) A unit test for the path-tokenising regex
- B) A cross-stage contract test asserting that every verdict value emitted by stage 04 has defined handling in stage 05b
- C) A load test with 1,000 concurrent tasks
- D) A UI test of the download button

### Q20.
Lab 16 asks for a reviewer-facing `warnings.md`. What should it list first?

- A) Per-stage timings
- B) Pointers to every artifact
- C) Auth slots that need values
- D) The quality verdict

## Part 2: Coding Word Problems

### P1. A Versioned Artifact Store
**Difficulty:** Medium
Your mini-forge stages pass data through JSON files, but last week a stage silently read an old-format artifact and produced garbage. Build an artifact store that wraps every payload in an envelope, validates it on write and on read, and fails loudly on unsupported versions while tolerating extra fields.

**Requirements**
1. A registry `SCHEMAS = {artifact_name: {"version": int, "required": {field: type}}}` defines the current version and required payload fields for each artifact.
2. Write `write_artifact(root: Path, task_id, stage, name, payload) -> Path`. It validates `payload` against the registry (every required field present with the right type), wraps it in `{artifact, stage, schema_version, task_id, written_at, payload}`, and writes it to `root/task_id/stage/name.json`. Validation failure raises `SchemaError` and writes nothing.
3. Write `read_artifact(root, task_id, stage, name, accept_versions: set[int] | None = None) -> dict`. It raises `SchemaError` if the file is missing envelope keys, if `schema_version` is not in `accept_versions` (default: only the registry's current version), or if required payload fields are missing or mistyped. Extra payload fields are allowed (tolerant reader).
4. Error messages must name the artifact, the stage, the found version and the expected version(s).
5. Write `list_artifacts(root, task_id) -> list[tuple[stage, name, version]]`, sorted by stage then name.
6. Writes must be atomic: write to a temporary file in the same directory, then `os.replace`.

**Example**
```python
SCHEMAS = {"operations": {"version": 2, "required": {"items": list, "source": str}}}
write_artifact(root, "t1", "01_parse", "operations", {"items": [], "source": "pdf", "extra": 1})
read_artifact(root, "t1", "01_parse", "operations")["payload"]["source"]   # 'pdf'
# after manually editing the file's schema_version to 1:
read_artifact(root, "t1", "01_parse", "operations")
# SchemaError: operations (stage 01_parse): schema_version 1 not in accepted {2}
```

**Constraints / hints**
- Standard library only (`json`, `pathlib`, `os`, `datetime`). `bool` is a subclass of `int` in Python, so check types carefully if you have integer fields.
- Use `tmp_path` in pytest for the root directory.
- Test: valid write/read, extra field tolerated, missing field rejected on write, version mismatch rejected on read, `accept_versions={1, 2}` accepts both.

### P2. Diff Two Runs
**Difficulty:** Medium
Two runs on the same input produced different final results. Instead of reading logs, you want a tool that compares the runs' artifacts stage by stage and tells you where they first diverged.

**Requirements**
1. A run is a dict `{stage_id: {artifact_name: payload}}`. Stage ids sort in pipeline order (e.g., `"01_parse"`, `"02_map"`).
2. Write `diff_runs(run_a: dict, run_b: dict, ignore_keys: set[str] = {"written_at"}) -> dict` that returns, per stage, one of `identical`, `changed`, `missing_in_a`, `missing_in_b`, and, for `changed` stages, the list of artifact names that differ.
3. Compare payloads by a canonical form: `json.dumps(obj, sort_keys=True, separators=(",", ":"))` after recursively removing keys in `ignore_keys`. Lists are compared in order.
4. For each changed artifact, report up to 5 differing **paths** (e.g., `items[2].path`, `summary.count`) found by a recursive walk.
5. Return `first_divergence`: the earliest stage that is not `identical`, or `None`.
6. Write `format_diff(result) -> str` that prints one line per stage, with ✓ for identical and ✗ otherwise, followed by the differing paths.

**Example**
```python
a = {"01_parse": {"ops": {"items": [{"path": "/a"}, {"path": "/b"}]}},
     "02_map":   {"cases": {"count": 7}}}
b = {"01_parse": {"ops": {"items": [{"path": "/a"}, {"path": "/c"}]}},
     "02_map":   {"cases": {"count": 7}}}
diff_runs(a, b)
# {'stages': {'01_parse': {'status': 'changed', 'artifacts': {'ops': ['items[1].path']}},
#             '02_map':   {'status': 'identical'}},
#  'first_divergence': '01_parse'}
```

**Constraints / hints**
- Standard library only.
- Lists of different lengths: report the first missing index, e.g. `items[3]`.
- Note that a stage can be identical even though an upstream stage changed (for example, when the change did not affect what it reads). Don't assume divergence propagates.

### P3. Preservation Audit and Quality Gates
**Difficulty:** Hard
Reproduce the fix for CN09 and the ALG09 caveat in a small, testable module. Given the final cases and the verbatim evidence, classify every case, compute the signal-preservation rate, and decide the run's quality verdict with explicit reasons.

**Requirements**
1. Each case is a dict with `id`, `grounding_verdict`, `original` (`{"method", "path"}` from the spreadsheet), `canonical` (`{"method", "path"}` after grounding), `resolved_body` and `signal_warnings` (list). Verbatim evidence maps `id → {"json_body_candidate": bool}`.
2. Write `audit_case(case, verbatim) -> tuple[str, list[str]]` returning a verdict and drop reasons:
   - `QUARANTINED` if `grounding_verdict` is not in `{"MATCHED", "MATCHED_WITH_REPAIR"}`;
   - `DROPPED` if the verbatim row had a JSON body candidate but `resolved_body is None` (reason `body:verbatim_json_body_not_used`), or if `signal_warnings` is non-empty;
   - `REPAIRED` if `original != canonical` after normalising (uppercase method, strip trailing `/` from paths);
   - otherwise `PRESERVED`.
3. Write `audit(cases, verbatim) -> dict` with per-verdict counts, the rate `(PRESERVED + REPAIRED) / total` rounded to 3 decimals (0.0 when `total == 0`), and per-case rows.
4. Write `quality_gates(rows_in: int, audit_result: dict, compile_ok: bool) -> dict` returning `{"delivered": True, "quality": "ok" | "degraded" | "failed_quality", "reasons": [...]}`:
   - `rows_in > 0` and `total == 0` → `degraded`, reason `"0 cases produced from N input rows"`;
   - rate < 0.5 → `degraded`, reason including the rate;
   - `compile_ok` is false → `failed_quality`, reason `"output does not compile"` (this takes precedence);
   - otherwise `ok`. Every triggered rule adds its own reason.
5. Write `render_warnings_md(gates, audit_result) -> str` whose first line is `# Quality: <QUALITY>`, followed by the rate and a list of quarantined and dropped case ids.

**Example**
```python
case = {"id": "c1", "grounding_verdict": "MATCHED",
        "original": {"method": "get", "path": "/v1/orders/"}, "canonical": {"method": "GET", "path": "/v1/orders"},
        "resolved_body": None, "signal_warnings": []}
audit_case(case, {"c1": {"json_body_candidate": False}})   # ('PRESERVED', [])  — same after normalising
quality_gates(rows_in=7, audit_result={"total": 7, "rate": 0.0, "counts": {"QUARANTINED": 7}}, compile_ok=True)
# {'delivered': True, 'quality': 'degraded', 'reasons': ['preservation rate 0.000 < 0.5']}
```

**Constraints / hints**
- This problem deliberately departs from ALG09's verdict code in one way: `MATCHED_WITH_REPAIR` cases are audited rather than quarantined (see CN15 row 1). Document this choice in a docstring.
- Write the test "same value → PRESERVED, not REPAIRED" first.
- Keep thresholds (0.5) as named constants.

## Part 3: Book-Inspired Exercises

### E1. Evolving an Artifact Schema
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 4 "Encoding and Evolution"
Your `operations` artifact v1 has `{method, path, summary}`. For v2 you want to rename `summary` to `description`, add a required `confidence` field, and split `path` into `path_template` and `path_params`. For each change, say whether it is backward compatible (new readers can read old artifacts), forward compatible (old readers can read new artifacts), both or neither. Then propose a migration plan that lets you replay last month's saved v1 runs with the v2 pipeline.

### E2. Artifacts as Immutable Derived Data
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 10 "Batch Processing"
Batch systems treat inputs as immutable and outputs as derived data that can be thrown away and recomputed. Apply this idea to your pipeline: which artifacts are *source* (must never be overwritten), which are *derived* (safe to delete and regenerate), and which are *expensive derived* data (LLM responses you would rather cache)? Use your answer to design a retention policy and a "replay from stage N" rule that never overwrites a source artifact.

### E3. Degrade Honestly Under Load
**Inspired by:** Betsy Beyer et al. (eds.), *Site Reliability Engineering* (Google), Chapter 22 "Addressing Cascading Failures"
Graceful degradation keeps a service up by serving a cheaper, lower-quality answer. Your never-fail pipeline does the same when the LLM tier is down. Write the rules that decide when a degraded answer is still worth delivering, and when the run should be marked `failed_quality` instead. Specify what the user sees in the status API in each case, and one alert that would tell operators that degradation has become the norm rather than the exception.

### E4. Monitoring the Preservation Rate
**Inspired by:** Chip Huyen, *Designing Machine Learning Systems*, Chapter 8 "Data Distribution Shifts and Monitoring"
Your preservation rate averages 0.86 for months, then drops to 0.62 over one week. List three possible causes: one a change in the inputs (users started uploading scanned PDFs), one a change in your code, and one a metric bug like the ALG09 caveat. For each, say which saved artifacts or metrics would let you tell it apart from the others, and propose one alert threshold with a time window.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | C | Downstream stages depend only on declared artifacts, so a change is safe while the contract holds (Topic 16.1). |
| 2 | A | ALG15 section 4 lists the envelope fields: artifact, stage, schema_version, task_id, written_at and payload. |
| 3 | D | A tolerant reader ignores extra fields and reads only what it needs (Topic 16.2). |
| 4 | B | Bump the version when the schema changes, so readers can detect it (Topic 16.2). |
| 5 | A | Unsupported versions must fail loudly with an actionable message, not be guessed or silently defaulted. |
| 6 | C | Replay reuses earlier artifacts and re-runs from stage N onward after a fix (Topic 16.3). |
| 7 | D | The first divergent stage is where behaviour changed; since its artifact inputs are identical, the cause is the stage itself or uncaptured inputs. |
| 8 | B | Bisecting over versions with replayed inputs finds the regression in about log2(8) = 3 replays (Topic 16.3). |
| 9 | A | CN13: normalized data, raw evidence (verbatim) and the contract flow side by side. |
| 10 | C | Normalization loses information; verbatim capture allows recovery and audits (Topic 16.4). |
| 11 | B | The shield catches the exception, records a not-ok outcome and a warning, and the pipeline continues. |
| 12 | D | `success = true` only meant delivered, not useful (CN09 root cause 2). |
| 13 | C | Lab 16's gate: zero records out while there were records in → `degraded`, with a reason, while still delivering. |
| 14 | A | The rate counts preserved plus repaired over all cases: (5 + 2) / 10 = 0.700; dropped and quarantined cases count against it. |
| 15 | B | It was a truthiness check rather than a comparison, so it over-counted repairs. |
| 16 | D | As written, any verdict other than exact `MATCHED` becomes QUARANTINED; this is the cross-stage inconsistency described in CN15. |
| 17 | A | The status API must show quality and reasons, not just completion (Topic 16.5, rubric L3). |
| 18 | C | Topic 16.7: delete intermediates after N days, keep reports longer and sweep stale directories. |
| 19 | B | CN15 names a cross-stage contract test: every stage-04 verdict value must be handled by stage 05b. |
| 20 | D | Lab 16's acceptance criterion: `warnings.md` lists the quality verdict first. |

### P1 solution
```pseudocode
function validate_payload(name, payload):
    spec = SCHEMAS[name] or raise SchemaError("unknown artifact")
    for field, typ in spec.required:
        if field not in payload: raise SchemaError(name + " missing " + field)
        if not isinstance(payload[field], typ) or (typ is int and isinstance(payload[field], bool)):
            raise SchemaError(name + " field " + field + " has wrong type")

function write_artifact(root, task_id, stage, name, payload):
    validate_payload(name, payload)
    env = {artifact: name, stage, schema_version: SCHEMAS[name].version, task_id,
           written_at: utc_now_iso(), payload}
    dir = root / task_id / stage; mkdir(dir, parents)
    tmp = dir / (name + ".json.tmp"); write json(env) to tmp; os.replace(tmp, dir / (name + ".json"))
    return dir / (name + ".json")

function read_artifact(root, task_id, stage, name, accept_versions=None):
    env = json.load(root / task_id / stage / (name + ".json"))
    missing = ENVELOPE_KEYS - env.keys(); if missing: raise SchemaError(...)
    accepted = accept_versions or {SCHEMAS[name].version}
    if env.schema_version not in accepted:
        raise SchemaError(f"{name} (stage {stage}): schema_version {v} not in accepted {accepted}")
    validate_payload(name, env.payload)      # extra fields are ignored
    return env

function list_artifacts(root, task_id):
    for each file in (root / task_id).glob("*/*.json"): read envelope; collect (stage, name, version)
    return sorted(results)
```
**Edge cases:** a corrupted, half-written file (prevented by atomic replace; still catch `JSONDecodeError` and re-raise as `SchemaError`); an artifact name missing from the registry; `True` passed for an `int` field. **Common mistakes:** validating only on write; rejecting extra fields (breaks forward compatibility); writing directly to the final path; error messages without the version numbers.

### P2 solution
```pseudocode
function canon(obj, ignore):
    if dict: return {k: canon(v, ignore) for k, v in obj if k not in ignore}
    if list: return [canon(v, ignore) for v in obj]
    return obj

function diff_paths(a, b, prefix, out, limit=5):
    if len(out) >= limit: return
    if a and b are dicts:
        for k in sorted(a.keys() | b.keys()):
            p = prefix + "." + k if prefix else k
            if k not in a or k not in b: out.append(p)
            else: diff_paths(a[k], b[k], p, out)
    elif a and b are lists:
        for i in range(min(len(a), len(b))): diff_paths(a[i], b[i], prefix + "[" + i + "]", out)
        if len(a) != len(b): out.append(prefix + "[" + min(len(a), len(b)) + "]")
    elif a != b: out.append(prefix)

function diff_runs(run_a, run_b, ignore={"written_at"}):
    stages = {}
    for s in sorted(run_a.keys() | run_b.keys()):
        if s not in run_a: stages[s] = {status: missing_in_a}; continue
        if s not in run_b: stages[s] = {status: missing_in_b}; continue
        changed = {}
        for name in sorted(run_a[s].keys() | run_b[s].keys()):
            a = canon(run_a[s].get(name), ignore); b = canon(run_b[s].get(name), ignore)
            if dumps(a, sort_keys) != dumps(b, sort_keys):
                paths = []; diff_paths(a, b, "", paths); changed[name] = paths
        stages[s] = {status: "changed" if changed else "identical", artifacts: changed if any}
    first = first s in sorted order where stages[s].status != identical, else None
    return {stages, first_divergence: first}
```
**Edge cases:** an artifact present in one run only (report it as changed with path `""` or a clear marker); floats such as `0.1 + 0.2` (decide whether to round before comparison); identical stages after a divergent one. **Common mistakes:** comparing `json.dumps` without `sort_keys` (key-order noise); forgetting to drop `written_at`, which makes everything "changed"; sorting stage ids that don't have zero-padded prefixes.

### P3 solution
```pseudocode
OK_VERDICTS = {MATCHED, MATCHED_WITH_REPAIR}; MIN_RATE = 0.5

function norm(mp): return (upper(mp.method or ""), rstrip(mp.path or "", "/") or "/")

function audit_case(case, verbatim):
    if case.grounding_verdict not in OK_VERDICTS: return QUARANTINED, []
    drops = []
    if verbatim.get(case.id, {}).get(json_body_candidate) and case.resolved_body is None:
        drops.append("body:verbatim_json_body_not_used")
    drops += case.signal_warnings
    if drops: return DROPPED, drops
    if norm(case.original) != norm(case.canonical): return REPAIRED, []
    return PRESERVED, []

function audit(cases, verbatim):
    rows = [(c.id, *audit_case(c, verbatim)) for c in cases]
    counts = Counter(verdict for each row); total = len(cases)
    rate = round((counts.PRESERVED + counts.REPAIRED) / total, 3) if total else 0.0
    return {counts, total, rate, rows}

function quality_gates(rows_in, a, compile_ok):
    reasons = []; quality = ok
    if rows_in > 0 and a.total == 0: quality = degraded; reasons.append("0 cases produced from " + rows_in + " input rows")
    if a.rate < MIN_RATE and a.total > 0: quality = degraded; reasons.append(format("preservation rate {:.3f} < 0.5", a.rate))
    if not compile_ok: quality = failed_quality; reasons.append("output does not compile")
    return {delivered: True, quality, reasons}

function render_warnings_md(g, a):
    lines = ["# Quality: " + upper(g.quality)] + reasons
    lines += ["Preservation rate: " + a.rate, "Quarantined: " + ids, "Dropped: " + ids]
    return join(lines, "\n")
```
**Edge cases:** `total == 0` with `rows_in == 0` (an empty upload: decide whether that is ok or degraded, and document it); an original with no method (normalises to `""`, which differs from the canonical method, so it counts as REPAIRED, which is correct); both gates firing (two reasons). **Common mistakes:** reproducing the caveat with `if case.original.method:`; letting `rate < 0.5` fire when `total == 0` and duplicating the zero-cases reason; returning `delivered = False` for degraded runs; putting the quality verdict anywhere but the first line.

### E1 solution
Renaming `summary` → `description`: neither compatible on its own (old readers miss `summary`; new readers miss `description`), unless readers accept both names during a transition. Adding a required `confidence`: forward compatible (old readers ignore it) but not backward compatible (old artifacts lack it), unless new readers default it (e.g., `None` or 0.3, flagged). Splitting `path`: neither, unless v2 also keeps `path` for a transition period. Migration plan: bump to v2; write an upcaster `v1 → v2` (copy `summary` to `description`, set `confidence = None` with a provenance note, derive `path_template`/`path_params` from `path`); readers accept `{1, 2}` and upcast v1 on read; replays of old runs then run unchanged. Remove v1 support only after the retention window has expired.

### E2 solution
Source: raw uploads and verbatim capture (never overwritten; hashed). Expensive derived: LLM responses and anything depending on them (cache keyed by prompt hash and model version, so replay can reuse them for determinism). Cheap derived: normalized data, scores, rendered code and reports (safe to delete and regenerate). Retention: keep sources and final reports longest, LLM caches for the replay window (e.g., 30 days), cheap derived artifacts for a short time (e.g., 7 days). Replay rule: write replays into a new run directory (new run id, linked to the parent) and treat source artifacts as read-only, so a replay can never alter the evidence.

### E3 solution
Deliver degraded output when it is still useful and honest: e.g., deterministic coverage ≥ 50% of input rows, the output passes its verifier, and every missing piece is listed. Mark `failed_quality` when the result would mislead: e.g., the output does not pass its verifier, or the preservation rate is below a hard floor (zero usable items stays `degraded` with a specific reason, as in the CN09 gate). Status API: `{"delivered": true, "quality": "degraded", "reasons": ["LLM tier unavailable; 12/40 cases unresolved"]}` versus `{"delivered": true, "quality": "failed_quality", "reasons": ["output does not compile"]}`. Alert: the share of degraded runs over 1 hour exceeds, e.g., 20% (or three times the 7-day baseline), which signals that degradation has become the norm.

### E4 solution
Input shift (scanned PDFs): stage-01 artifacts show far fewer operations per document and more quarantined cases; the input-type mix changes. Code change: the drop aligns with a deployment; bisecting or replaying last month's inputs on the new version reproduces the lower rate. Metric bug: the underlying counts (quarantined, dropped) are stable but the computed rate changed after a metric code change; recomputing the rate from saved audit rows with a reference implementation disagrees. Alert: page when the 24-hour average rate falls below 0.7 (as in ALG09's example), and warn when the 7-day average falls more than 0.1 below its 30-day baseline.
