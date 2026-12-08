# Chapter 12 Assessment: Milestone — Build Your Own Base Agentic Framework

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Which stage contract matches the mini-forge design?

- A) A stage has a `name` and a `run(ctx)` method that returns a result object with `ok`, `data`, `warnings` and `duration_s`.
- B) A stage is any function that prints its output to the console.
- C) A stage raises an exception to signal a warning.
- D) A stage writes directly to the final ZIP and returns nothing.

### Q2.
In the never-fail runtime, what happens when a stage raises an exception?

- A) The whole run stops and the task is marked failed.
- B) The runtime retries the stage until it succeeds.
- C) The error is recorded, a fallback value is used, the stage outcome is marked not-ok with a warning, and the run continues.
- D) The exception is ignored and nothing is recorded.

### Q3.
A stage's entry function is already decorated with a `best_effort` shield. Why does ALG15's orchestrator **still** wrap it in `shielded_call`?

- A) To run the stage twice and compare results.
- B) Defense in depth: if a stage forgets or misuses its decorator, one exception still cannot stop the pipeline.
- C) Because decorators do not work on functions that return dictionaries.
- D) To make the stage run in a separate process.

### Q4.
A run finishes and the user downloads a valid ZIP, but the parser found 0 items while the input had 7 rows. Which report is honest?

- A) `delivered = true`, `quality = ok`.
- B) `delivered = false`, `quality = ok`.
- C) `delivered = false`, `quality = failed`, and no ZIP is offered.
- D) `delivered = true`, `quality = degraded`, with a reason such as "0 items found while the input had 7 rows".

### Q5.
Which rule best turns the CN09 lesson into a quality gate?

- A) If the project compiles, `quality = ok`.
- B) If any warning exists, `delivered = false`.
- C) If `items_found == 0` while `input_rows > 0`, set `quality = degraded` and give the user a specific message.
- D) If the run took longer than 5 minutes, `quality = failed`.

### Q6.
A UI's progress callback raises an exception when the runtime emits a `start` event. What should happen?

- A) The runtime swallows (and logs) the callback's exception; the pipeline continues.
- B) The pipeline stops, because the user can no longer see progress.
- C) The stage is skipped.
- D) The runtime retries the callback until it succeeds.

### Q7.
Why does each artifact envelope carry a `schema_version`?

- A) So artifacts sort alphabetically on disk.
- B) So the LLM knows which prompt produced the artifact.
- C) So artifacts can be compressed.
- D) So `load` can detect a payload written in a different format and fail clearly instead of misreading it.

### Q8.
What is the standard way to make an artifact write atomic?

- A) Write directly to the final path and call `flush()`.
- B) Write to a temporary file in the same directory, then rename (replace) it onto the final path.
- C) Write the file twice and compare the copies.
- D) Wrap the write in `try/except` and ignore errors.

### Q9.
Read this code. What failure does it allow?

```python
def save(path, envelope):
    with open(path, "w") as f:
        f.write(json.dumps(envelope))
```

- A) It cannot write Unicode characters.
- B) It writes the envelope without a `task_id`.
- C) A crash or kill during the write can leave a truncated file at the final path, which a later `load` or replay will read as corrupt.
- D) It always overwrites the schema version with 1.

### Q10.
The LLM gateway creates its provider client **lazily**. What is the main benefit?

- A) The first call is always faster.
- B) It hides API keys from logs.
- C) It allows calling several providers in one request.
- D) Importing the framework never fails because of missing configuration; `llm_available()` can return false and the pipeline can run in deterministic mode.

### Q11.
Why does the gateway support `MODEL_PROVIDER=none`?

- A) So tests and offline runs are deterministic and make no network calls, while the pipeline still completes (degraded where LLM stages are skipped).
- B) So the gateway picks the cheapest provider automatically.
- C) So LLM calls are queued until a provider becomes available.
- D) So the model runs locally on the CPU.

### Q12.
The gateway's structured-output call gets invalid JSON. What does the CN02 pattern do next?

- A) Retry the same prompt up to 10 times.
- B) Make exactly one repair call that includes the bad reply and the error; if that also fails, return a deterministic fallback.
- C) Raise immediately so the stage fails.
- D) Accept the text as-is and let the next stage parse it.

### Q13.
A deterministic regex anchor says the HTTP method is `GET`, but the LLM's JSON says `"FETCH"`. What should the sanitiser do?

- A) Use `"FETCH"`, because the LLM saw more context.
- B) Drop the whole record.
- C) Ask the LLM again until it agrees.
- D) Keep the trusted deterministic value `GET` and record the disagreement as a warning.

### Q14.
Which fields belong in the gateway's per-call telemetry record?

- A) The full API key and the user's password.
- B) Only the final answer text.
- C) The task label, token counts and latency (plus model and outcome).
- D) Nothing; telemetry belongs in each stage, not the gateway.

### Q15.
What does `replay_from(task_id, stage)` do in mini-forge?

- A) It loads the saved artifacts of the stages before `stage` and re-runs `stage` and every stage after it.
- B) It re-runs the whole pipeline from the first stage.
- C) It re-runs only `stage` and stops.
- D) It deletes the task's artifacts.

### Q16.
A reviewer runs `grep` and finds `OpenAI(` constructed inside a stage module. Why does this violate the framework's design?

- A) Provider clients are slower when constructed inside stages.
- B) The call bypasses the gateway, so it escapes telemetry, the offline mode and the shared structured-output handling.
- C) Python does not allow constructing clients inside functions.
- D) It does not violate anything as long as the stage has tests.

### Q17.
ApiForge built the ZIP, but the blob upload failed. Which packaging decision applies (ALG15)?

- A) `skipped_missing_root`
- B) `packaged_empty`
- C) `packaged_local_only`, and the local ZIP is still downloadable.
- D) `packaged`

### Q18.
Where should the reason for a degraded run be visible?

- A) Only in a Markdown file inside the ZIP.
- B) Only in the server logs.
- C) Nowhere; users only need the ZIP.
- D) In the status API response (and the report), not only inside the ZIP.

### Q19.
The configured artifact root directory cannot be created. What does ALG15's artifact store do?

- A) Falls back to a temporary directory, so the run never fails on I/O.
- B) Stops the run with a fatal error.
- C) Skips writing artifacts silently and continues.
- D) Writes artifacts into the LLM prompt instead.

### Q20.
Where does LangGraph fit inside mini-forge?

- A) It replaces the runtime, artifact store and gateway entirely.
- B) Inside a stage, where that stage needs routing or loops, while the outer pipeline stays a plain staged runtime.
- C) Nowhere; graphs and staged pipelines cannot be combined.
- D) Only in the test suite.

## Part 2: Coding Word Problems

### P1. The Honest Run Report
**Difficulty:** Easy
Your pipeline always delivers something. Product now wants the run report to say whether that something is any good. Write the function that turns stage outcomes and a few metrics into an honest verdict.

**Requirements**
1. Input: `outcomes` = list of `{"stage", "ok": bool, "warnings": list[str]}`, `metrics` = dict such as `{"input_rows": 7, "items_found": 0, "preservation_rate": 0.0}`, and `artifact_written: bool`.
2. `delivered` is true if and only if `artifact_written` is true.
3. `quality` is `"failed"` if nothing was delivered; otherwise `"degraded"` if any stage is not ok, or if any **quality rule** fires; otherwise `"ok"`.
4. Quality rules (each produces a human-readable reason): `items_found == 0 and input_rows > 0`; `preservation_rate < 0.5`. Missing metrics do not fire rules, but are listed in `unknown_metrics`.
5. Return `{"delivered", "quality", "reasons": [...], "failed_stages": [...], "unknown_metrics": [...], "user_message": str}`. The user message must name the first reason in plain language.
6. A degraded run can never return `quality = "ok"`; write a test that tries every combination of stage failure and rule firing.

**Example**
```python
report(outcomes=[{"stage": "parse", "ok": True, "warnings": ["no anchors"]}, ...],
       metrics={"input_rows": 7, "items_found": 0, "preservation_rate": 0.0}, artifact_written=True)
# {"delivered": True, "quality": "degraded",
#  "reasons": ["0 items found while the input had 7 rows", "preservation rate 0% < 50%"],
#  "user_message": "Your project was generated, but it is degraded: 0 items found while the input had 7 rows. ...", ...}
```

**Constraints / hints**
- Keep the rules in a list of `(name, predicate, message_fn)` tuples so new rules are one line each.
- Pure function; no I/O.

### P2. A Gateway That Never Lies About JSON
**Difficulty:** Medium
Every stage in your framework asks the LLM for JSON, and every stage had its own fragile parsing code. Centralise it in the gateway.

**Requirements**
1. `Gateway(provider)` where `provider` is a callable `(prompt) -> (text, tokens)`, or `None` for offline mode. `available()` returns whether a provider exists.
2. `gateway.json_call(task, prompt, expected_type, fallback, trusted=None, enums=None, strict=False) -> (data, meta)`.
3. Parse: strip Markdown code fences and any prose around the outermost JSON object or array, then `json.loads`.
4. If parsing fails or the type is not `expected_type`, make **exactly one** repair call containing the bad reply and the error. If that also fails, return `fallback`.
5. Sanitise dicts: drop keys not in `enums` or `trusted` when `strict=True`; for each key in `enums`, replace a value not in the allowed set with the `trusted` value if given, else drop the key, and add a warning; for each key in `trusted`, the trusted value always wins, and a disagreement becomes a warning.
6. `meta = {"task", "calls", "tokens", "latency_s", "source": "llm" | "repair" | "fallback" | "offline", "warnings": [...]}`; append it to `gateway.telemetry`.
7. In offline mode, return `fallback` with `source = "offline"` and make no calls.

**Example**
```python
fake = scripted(["Sure! ```json\n{\"method\": \"FETCH\", \"path\": \"/users\"}\n```"])
gw = Gateway(fake)
gw.json_call("enrich", p, dict, fallback={}, trusted={"method": "GET"}, enums={"method": {"GET", "POST"}})
# -> ({"method": "GET", "path": "/users"},
#     {"source": "llm", "calls": 1, "warnings": ["method 'FETCH' not allowed; using trusted 'GET'"], ...})
```

**Constraints / hints**
- Use a scripted fake provider that returns a queue of replies; tests assert the number of calls.
- Measure latency with `time.perf_counter()`; tests should not depend on its value.
- A provider exception counts like a parse failure for the repair rule, but must never escape `json_call`.

### P3. Replay Only What Changed
**Difficulty:** Hard
`replay_from(task_id, stage)` re-runs a stage and everything after it. Your users want something smarter: re-run only the stages whose inputs actually changed, like a build tool.

**Requirements**
1. A pipeline is an ordered list of stages; each stage declares `name`, `inputs` (names of earlier stages it reads), a `version` string, and `run(inputs: dict) -> dict`.
2. After each run, store per stage: `{"input_hash", "output", "output_hash"}`, where `input_hash` = hash of the stage's `version` plus the `output_hash` of every declared input (or the raw task input for the first stage).
3. `incremental_run(stages, task_input, store) -> {"ran": [...], "reused": [...]}`: a stage re-runs if it has no stored record, its `input_hash` changed, or its stored output is missing or fails to load; otherwise its stored output is reused.
4. If a stage re-runs and produces the **same** `output_hash` as before, downstream stages that depend only on unchanged outputs are reused (early cut-off).
5. `force=set(stage_names)` forces those stages to re-run; downstream re-runs follow from the hashes.
6. Hashes must be stable across processes: hash canonical JSON (sorted keys, no whitespace) with SHA-256.

**Example**
```
stages: load -> validate -> normalise -> report   (each reads the previous stage)
second run with normalise.version bumped "1" -> "2":
  load, validate reused; normalise re-runs
  if normalise's output changed:   ran ["normalise", "report"], reused ["load", "validate"]
  if normalise's output identical: ran ["normalise"],           reused ["load", "validate", "report"]
```

**Constraints / hints**
- Use an in-memory dict for `store` first; a file-backed store can reuse your atomic writer.
- Do not use Python's built-in `hash()`, which is randomised per process for strings.
- Write a test where a stage's output is byte-identical after a version bump and prove the downstream stage is reused.

## Part 3: Book-Inspired Exercises

### E1. The Artifact Store as a Repository
**Inspired by:** Harry Percival and Bob Gregory, *Architecture Patterns with Python*, Chapter 2 "Repository Pattern"
Define an abstract `ArtifactStore` interface with `save` and `load`, a file-backed implementation and an in-memory fake. List the stage tests that become simpler with the fake, and one test that must still use the real file-backed store, explaining why.

### E2. Evolving an Envelope Schema
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 4 "Encoding and Evolution"
The `rows` artifact moves from v1 (`{"rows": [...]}`) to v2 (`{"rows": [...], "source_sheet": str}`). Old saved runs must remain replayable. Decide whether `load` should reject v1, upgrade it, or accept both; write the upgrade function's rules; and describe what happens when an *old* version of the code reads a v2 artifact.

### E3. Never Fail, But Fail Fast Where It Counts
**Inspired by:** Michael T. Nygard, *Release It!* (2nd ed.), Chapter 5 "Stability Patterns" (Fail Fast)
The never-fail runtime keeps going after stage errors. List four conditions that should still stop a run *before* it starts (for example, the artifact store cannot be written even to the fallback directory, or an auth token is missing for a required verifier). For each, say why continuing would waste resources or mislead the user, and what the status API returns.

### E4. The Gateway Grows Up
**Inspired by:** Chip Huyen, *AI Engineering*, Chapter 10 "AI Engineering Architecture and User Feedback" (model gateway and router)
Extend your LLM gateway design with a fallback provider, a per-task model choice (a cheap model for classification, a stronger one for generation) and a response cache. For each addition, state what goes into the telemetry record and one way it could make results harder to reproduce.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | A | The mini-forge stage contract is `name` plus `run(ctx) -> StageResult(ok, data, warnings, duration_s)`. |
| 2 | C | The shield records the error, uses a fallback and lets the run continue (ALG15). |
| 3 | B | The orchestrator shields every stage as defense in depth, regardless of decorators. |
| 4 | D | Delivery and quality are separate: the ZIP was delivered, but the result is degraded and must say why. |
| 5 | C | Zero items found from a non-empty input is CN09's key quality gate. |
| 6 | A | Callback exceptions are swallowed so the UI can never break the pipeline. |
| 7 | D | The schema version lets `load` reject or upgrade mismatched payloads clearly. |
| 8 | B | Temp file in the same directory plus rename is atomic on the same filesystem. |
| 9 | C | Writing in place can leave a truncated file if the process dies mid-write. |
| 10 | D | Lazy creation lets the framework load without configuration and run deterministically. |
| 11 | A | Offline mode gives deterministic, network-free tests and runs that still complete. |
| 12 | B | CN02 uses exactly one repair call, then a deterministic fallback. |
| 13 | D | The trusted deterministic value wins; disagreement becomes a warning (CN02). |
| 14 | C | Each call records task label, tokens and latency, plus model and outcome. |
| 15 | A | Replay loads upstream artifacts and re-runs the given stage and everything downstream. |
| 16 | B | Direct provider calls bypass the gateway's telemetry, offline mode and output handling. |
| 17 | C | A built ZIP with a failed upload is `packaged_local_only`; the local ZIP stays downloadable. |
| 18 | D | The degraded reason must reach users through the status API, not only inside the ZIP (CN09). |
| 19 | A | ALG15 falls back to a temp directory so artifact I/O never fails the run. |
| 20 | B | Hybrids are normal: a graph inside a stage where routing or loops are needed. |

### P1 solution
```pseudocode
RULES = [
  ("empty_parse", m -> has(m, input_rows, items_found) and m.items_found == 0 and m.input_rows > 0,
                  m -> "0 items found while the input had " + m.input_rows + " rows"),
  ("low_preservation", m -> has(m, preservation_rate) and m.preservation_rate < 0.5,
                  m -> "preservation rate " + pct(m.preservation_rate) + " < 50%"),
]
REQUIRED = {input_rows, items_found, preservation_rate}

function report(outcomes, metrics, artifact_written):
    delivered = artifact_written
    failed_stages = [o.stage for o in outcomes if not o.ok]
    reasons = ["stage '" + s + "' failed" for s in failed_stages]
    reasons += [msg(metrics) for (_, pred, msg) in RULES if pred(metrics)]
    unknown = sorted(REQUIRED - keys(metrics))
    if not delivered: quality = "failed"
    elif reasons: quality = "degraded"
    else: quality = "ok"
    user_message = quality == "ok" ? "Your project is ready."
                 : quality == "failed" ? "No output was produced: " + (reasons[0] or "artifact not written")
                 : "Your project was generated, but it is degraded: " + reasons[0] + "."
    return {delivered, quality, reasons, failed_stages, unknown_metrics: unknown, user_message}
```
**Edge cases:** no outcomes at all; metrics present but `None`; a run not delivered *and* with no reasons. **Common mistakes:** letting warnings alone downgrade quality (warnings are informational unless a rule says otherwise); deriving `delivered` from stage success; writing a message that says "success" when quality is degraded.

### P2 solution
```pseudocode
function parse(text, expected_type):
    t = strip_code_fences(text)
    t = substring from first "{" or "[" to the matching last "}" or "]"
    try: d = json.loads(t) except: return None, "invalid JSON"
    if not isinstance(d, expected_type): return None, "expected " + expected_type
    return d, None

function json_call(task, prompt, expected_type, fallback, trusted=None, enums=None, strict=False):
    meta = {task, calls: 0, tokens: 0, warnings: [], start: now()}
    if provider is None: return finish(fallback, "offline")
    reply = call_safely(prompt, meta)                     # returns None on a provider exception
    data, err = parse(reply, expected_type) if reply else (None, "provider error")
    if data is None:
        reply2 = call_safely(repair_prompt(reply, err), meta)
        data, err = parse(reply2, expected_type) if reply2 else (None, err)
        if data is None: return finish(fallback, "fallback")
        source = "repair"
    else: source = "llm"
    if data is dict: data = sanitize(data, trusted, enums, strict, meta.warnings)
    return finish(data, source)

function sanitize(d, trusted, enums, strict, warnings):
    for key, allowed in enums: if key in d and d[key] not in allowed:
        warnings.add(...); if key in trusted: d[key] = trusted[key] else: delete d[key]
    for key, value in trusted: if key in d and d[key] != value: warnings.add(disagreement); d[key] = value
    if strict: drop keys not in enums ∪ trusted
    return d

function finish(data, source): meta.source = source; meta.latency_s = now() - meta.start;
                               telemetry.append(meta); return data, meta
```
**Edge cases:** valid JSON of the wrong type (a list when a dict is expected); the provider raising on the repair call; a trusted key absent from the reply (decide whether to insert it, and document it). **Common mistakes:** looping repairs more than once; mutating the caller's `fallback` object (return a copy); recording telemetry only on success, which hides the calls that cost the most.

### P3 solution
```pseudocode
function h(obj): return sha256(json.dumps(obj, sort_keys=True, separators=(",", ":")))

function incremental_run(stages, task_input, store, force=set()):
    outputs, out_hash = {}, {}
    ran, reused = [], []
    for s in stages:
        upstream = [out_hash[i] for i in s.inputs] if s.inputs else [h(task_input)]
        ih = h([s.version] + upstream)
        rec = store.get(s.name)
        can_reuse = rec and rec.input_hash == ih and s.name not in force and output_loads(rec)
        if can_reuse:
            outputs[s.name], out_hash[s.name] = rec.output, rec.output_hash
            reused.append(s.name)
        else:
            out = s.run({i: outputs[i] for i in s.inputs} if s.inputs else {"task": task_input})
            outputs[s.name], out_hash[s.name] = out, h(out)
            store[s.name] = {input_hash: ih, output: out, output_hash: out_hash[s.name]}
            ran.append(s.name)
    return {ran, reused}
```
**Edge cases:** a stage whose `run` raises (record nothing, so it re-runs next time, and report it through the never-fail runtime); non-JSON-serialisable outputs (fail clearly when hashing); a stage declaring an input that comes later in the list (reject at load time). **Common mistakes:** hashing the stage's *own* previous output into its input hash; using Python's `hash()`; forgetting the stage `version`, so code changes never trigger a re-run.

### E1 solution
`ArtifactStore` declares `save(task_id, stage, name, payload)` and `load(task_id, stage, name, expected_version)`. `FileArtifactStore` does atomic writes and envelopes; `InMemoryArtifactStore` keeps envelopes in a dict and applies the same version check. Stage tests, replay logic and runtime tests (crashing stage, degraded verdict) become faster and need no temp directories with the fake. The atomic-write behaviour (temp file plus rename, the fallback directory, a partially written file) must be tested against the real file store, because the fake cannot reproduce filesystem behaviour.

### E2 solution
Accept both on read and upgrade v1 to v2 in `load`. Rules: copy `rows` unchanged; set `source_sheet` to a documented default such as `"unknown"` and add a warning so reports show the gap. Always write the current version. Older code reading v2 should reject it with a clear "artifact version 2 is newer than supported (1)" error, unless the format was designed for forward compatibility (old readers ignore unknown fields); decide that rule explicitly and test it.

### E3 solution
Examples: (1) no writable artifact location at all: replay and reporting are impossible, so return a startup error; (2) a missing credential for a required external verifier: every verification would fail as infrastructure errors, so fail closed with "configuration error"; (3) unreadable or empty input file: there is nothing to process, so return a validation error naming the file; (4) an unknown pipeline or stage name in the request: reject with a 4xx-style error. In each case continuing would burn compute and then report a misleading degraded result instead of an actionable error.

### E4 solution
Fallback provider: telemetry records the primary failure, the provider actually used and the retry latency; it hurts reproducibility because the same input can be answered by different models. Per-task model choice: record the model and the routing rule version; changing the routing table changes outputs without code changes in stages. Cache: record cache hit/miss and the cache key; stale cached answers can survive a prompt or model change unless the key includes the model, prompt version and parameters.
