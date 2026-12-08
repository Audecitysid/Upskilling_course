# Chapter 20 Assessment: Reference Architecture 3 — Never-Fail Document-to-Artifact Pipeline

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
CN13 describes three "lanes" of truth. Which option names them correctly and says where they are joined and audited?

- A) Normalized data, raw verbatim evidence and the contract; joined at grounding (stage 04) and audited against each other by the ground-truth validator (08c)
- B) Input, output and logs; joined at packaging
- C) LLM output, deterministic output and human review; joined at the verifier gate
- D) Planning, generation and verification; joined at the code writer

### Q2.
In the ALG01 anchor scanner, why is the anchor's method and path trusted over the LLM's enrichment?

- A) The LLM reads the whole PDF, so its view is less precise
- B) Regular expressions are always correct on PDFs
- C) Identity comes from cheap, auditable deterministic scans; the LLM only enriches from a small window, and any disagreement is recorded as a warning
- D) LLM calls are too expensive to use for identity at all

### Q3.
When does ALG01's layer 3 (a standalone `[VERB]`, then a look-ahead of up to 2,000 characters for a path) run?

- A) On every document, after layers 1 and 2
- B) Only when layers 1 and 2 found nothing
- C) Only when the LLM is unavailable
- D) Only for scanned PDFs, after OCR

### Q4.
Which candidate passes ALG01's `credible_path` check?

- A) `/v1/spec.yaml`
- B) `/users`
- C) `application/json`
- D) `/v1/orders/{id}`

### Q5.
The scanner finds `GET /v1/orders/{id}` from a section heading (layer 1) and `GET /v1/orders` inline (layer 2). After ALG01's merge and prefix rules, which anchors remain?

- A) Both anchors
- B) Only `GET /v1/orders/{id}`
- C) Only `GET /v1/orders`
- D) One merged anchor with a hit count of 2

### Q6.
The LLM is unavailable when the scanner processes the anchor `DELETE /v1/users/{id}`. What operation does ALG01 emit?

- A) Method and path from the anchor, empty details, safety `destructive`, confidence 0.3
- B) None; the anchor is skipped until the LLM is available
- C) Method and path from the anchor, safety `unknown`, confidence 0.5
- D) An operation with LLM-guessed details from the cache, confidence 0.9

### Q7.
LLM enrichment returns valid JSON, and sanitizing it raises 2 warnings. What confidence does ALG01 assign?

- A) 0.3
- B) 0.5
- C) 0.9
- D) 0.7

### Q8.
In ALG03 grounding, the top candidate scores 0.82 and the second scores 0.76. What is the verdict?

- A) `MATCHED`, because the top score is at least 0.75
- B) `UNRESOLVED`
- C) `AMBIGUOUS`, which is then sent to the LLM tie-breaker
- D) `MATCHED_WITH_REPAIR`

### Q9.
CN09: a run finished with `success = true` and compiled cleanly, but found 0 API operations, quarantined 7 of 7 cases and reported a 0% preservation rate. Which change would have made this visible to the user right away?

- A) A stricter compile gate
- B) More repair rounds in the verifier gate
- C) A quality gate: `operations == 0 and rows > 0` sets `quality_verdict = degraded`, with a specific message shown in the status API
- D) Raising an exception in stage 01, so that the whole pipeline fails

### Q10.
A spreadsheet body cell contains `{'name': 'A',}`, and the matched operation has an example body. Which `source` does the ALG04 payload ladder record?

- A) `case`
- B) `repaired`
- C) `llm_repaired`
- D) `operation_example`

### Q11.
Which ordering of stages matches the Chapter 20 stage map?

- A) ground → resolve payloads and assertions → resolve slots → classify safety → author
- B) author → ground → resolve slots → classify safety → render templates
- C) render templates → author → static verify → ground-truth audit → package
- D) static verify → verifier gate → render templates → assemble → package

### Q12.
A header value resolved for a generated test contains a backtick. Which ALG05 slot status does it get?

- A) `RESOLVED`, because the tester typed it
- B) `UNRESOLVED_SAFE`, because headers are optional
- C) `DEFAULTED`, with the backtick removed
- D) `UNRESOLVED_BLOCKING`, and the case is routed to quarantine

### Q13.
The slot coverage validator finds a case with a blocking slot inside `orders.feature` instead of the quarantine file. Which issue does it raise?

- A) `LEAKED_BLOCKING`
- B) `BLOCKING_UNROUTED`
- C) `UNTRACKED_SCENARIO`
- D) `CONTENT_QUALITY`

### Q14.
`GET /v1/cache/purge` arrives with no safety hint. What does the ALG06 classifier return?

- A) `read_only`, because GET is a read method
- B) `non_destructive_write`
- C) `destructive`, because a destructive keyword appears in the path
- D) `unknown`

### Q15.
The API document hints that an operation is `read_only`, but its method is `DELETE`. What does ALG06 return?

- A) `read_only`, because the document is the authority
- B) `unknown`
- C) `non_destructive_write`
- D) `destructive`; a contradicting hint escalates and never downgrades

### Q16.
Three scenarios share one ALG07 fingerprint. Their bodies are `{"qty": 1, "sku": "A"}`, `{"qty": 2, "sku": "B"}` and `{"qty": 3, "sku": "C", "note": {"gift": true}}`. Under the ALG07 eligibility rules as written, what is emitted?

- A) One Scenario Outline with three Examples rows
- B) No outline; all three stay as individual scenarios
- C) An outline for the first two, and the third as an individual scenario
- D) Whatever the LLM polish step decides

### Q17.
What is the ALG07 LLM polish step allowed to change?

- A) The Given, When and Then steps, to make them read naturally
- B) The safety tags on scenarios
- C) Which scenarios are merged into outlines
- D) The feature description, and new names only for the scenario IDs it was sent, when titles are generic

### Q18.
Ten cases are audited: 5 PRESERVED, 2 REPAIRED, 1 DROPPED and 2 QUARANTINED. What is the `signal_preservation_rate`?

- A) 0.700
- B) 0.500
- C) 0.875
- D) 0.800

### Q19.
The ZIP was built, but the blob upload stopped after 5 consecutive per-file failures. What is the ALG15 packaging decision?

- A) `packaged`
- B) `packaged_local_only`
- C) `packaged_empty`
- D) `skipped_missing_root`

### Q20.
A customer now provides an OpenAPI file. Why does section 20.8 recommend comparing your pipeline against a deterministic generator such as Schemathesis?

- A) Schemathesis uses a stronger LLM, so it sets the quality ceiling
- B) The OpenAPI Specification requires tests to be generated by Schemathesis
- C) When a machine-readable spec exists, a no-LLM generator is a strong, cheap baseline, and your pipeline must justify its cost and variance by beating it
- D) Schemathesis can parse PDF documentation, so it replaces stage 01

## Part 2: Coding Word Problems

### P1. The Layered Anchor Scanner
**Difficulty:** Medium

The API documentation arrives as plain text extracted from a PDF, one string per page. Find the operations deterministically, before any LLM sees the document. Write `scan(pages: list[str]) -> dict`.

**Requirements**
1. **Layer 1:** a numbered heading line containing a `[VERB]` tag (for example, `3.2 Create order [POST]`). Take the first credible path inside that section (up to the next numbered heading). Source: `section`.
2. **Layer 2:** every inline `VERB /path` match. Source: `inline`.
3. **Layer 3:** only if layers 1 and 2 found nothing. For each standalone `[VERB]`, look ahead up to 2,000 characters for the nearest credible path. Source: `bracket`.
4. `credible_path(p)`: after normalizing the leading `/`, it has at least 2 segments; no file-like suffix (`.pdf .json .png .zip .yaml .yml`); the first segment isn't a MIME type (`application`, `text`, `image`); and it has no `#` fragment.
5. Merge anchors with the same `(method, path)`: count the hits, collect the page numbers, and keep the best source (`section > inline > bracket`).
6. Drop an anchor whose path is a strict prefix of a higher-priority anchor's path with the same method.
7. Return `{"anchors": [...sorted by (path, method)...], "by_source": {source: count}, "warnings": [...]}`. If there are 0 anchors and the document has text, add a warning that says extraction probably failed.

**Example**
```
pages = ["2.1 List orders [GET]\nReturns orders. GET /v1/orders/{id}\n",
         "See GET /v1/orders/{id} again. Download /files/spec.pdf\n"]
scan(pages) → anchors: [{"method": "GET", "path": "/v1/orders/{id}", "source": "section",
                         "hits": 3, "pages": [1, 2]}]   # 1 section match + 2 inline matches
              by_source: {"section": 1}               # counted after merging, by kept source
```

**Constraints / hints**
- Use `re` only. A verb pattern: `\b(GET|POST|PUT|PATCH|DELETE)\b`.
- Strip trailing punctuation from paths (`.`, `,`, `)`).
- Decide whether `/V1/Orders` and `/v1/orders` are the same anchor, and document the choice.

### P2. The Grounding Scorer
**Difficulty:** Hard

Each spreadsheet case names an endpoint loosely. Match each case to one operation, or say clearly why you couldn't. Implement a simplified ALG03: `ground(case, operations) -> dict`.

**Requirements**
1. Split paths into lowercase segments. Path score tiers when both paths have the **same length**: every segment pair is equal → 1.00; pairs are equal or placeholder-compatible (`{id}` against anything) → 0.90; additionally allowing near-miss pairs (both at least 4 characters, edit distance ≤ 1) → 0.85.
2. For different lengths: if the shorter path's segments equal the last segments of the longer one → 0.75; otherwise use the trailing-overlap ratio (matching segments counted from the end, divided by the longer length) × 0.60.
3. Also score with the leading infrastructure segments (`api`, `ext`, `int`) removed from **both** paths, subtract 0.05, and keep the better of the strict and stripped path scores.
4. Method adjustment: equal methods +0.15 (cap 1.0); conflicting methods −0.40 (floor 0); a missing case method gives no adjustment.
5. Rank by `(total, path_score)`. Verdict: `top ≥ 0.75` → `AMBIGUOUS` if `top < 0.90` and `top − second < 0.10`, else `MATCHED`. Otherwise, if `top.path ≥ 0.85` → `UNRESOLVED` if the path margin is under 0.10, else `MATCHED_WITH_REPAIR`. Otherwise → `UNRESOLVED`.
6. Return the verdict, the chosen operation (if any) and the top 3 candidates with their scores, for auditing.

**Example**
```
ops = [("GET", "/v1/orders/{id}"), ("DELETE", "/v1/orders/{id}"), ("POST", "/v1/payments")]
ground(("GET", "/v1/orders/123"), ops)      → MATCHED GET /v1/orders/{id}   (0.90 + 0.15 = 1.00)
ground(("POST", "/api/v1/payments"), ops)   → MATCHED POST /v1/payments     (stripped 0.95 + 0.15 → 1.00)
ground((None, "/v1/order/{id}"), ops)       → top path 0.85 (near-miss order/orders); total 0.85 for both
                                              GET and DELETE, margin 0 → AMBIGUOUS
```

**Constraints / hints**
- Write the edit distance yourself (Levenshtein, about 15 lines) or use a tested helper.
- With a second candidate missing, treat its score as 0.
- Unit-test every tier boundary: exactly 0.75, exactly 0.90, and a margin of exactly 0.10.

### P3. The Honest Packager
**Difficulty:** Medium

Your pipeline never fails, and that is exactly why it must never lie. Given the run's facts, compute the preservation metric, the quality verdict, the packaging decision and the reviewer report. Write `finalize(run) -> dict`.

**Requirements**
1. `run` contains: `cases` (each with `grounding_verdict`, `was_repaired`, `signal_warnings` and `verbatim_json_body`; `resolved_body` may be `None`), `operations_found`, `spreadsheet_rows`, `project_root_exists`, `includable_files`, `zip_built`, `upload_ok`, `compile_ok`, `compile_errors`, `auth_slots_to_fill` and `stage_outcomes` (a list of `{"stage", "ok", "warnings"}`).
2. Per-case verdict (ALG09): not `MATCHED` → `QUARANTINED`; a verbatim JSON body with `resolved_body` of `None`, or any signal warnings → `DROPPED`; `was_repaired` → `REPAIRED`; otherwise `PRESERVED`.
3. `rate = (PRESERVED + REPAIRED) / total`, to 3 decimals, and 0.0 when there are no cases.
4. `quality_verdict`: `failed_quality` when the compile failed **and** the rate is 0; `degraded` when `operations_found == 0 and spreadsheet_rows > 0`, or when `rate < 0.5`, or when any stage is not ok; otherwise `ok`. Record **every** reason.
5. Packaging decision (ALG15): no root → `skipped_missing_root`; root but no includable files → `packaged_empty`; ZIP built but the upload failed → `packaged_local_only`; otherwise `packaged`.
6. Render `warnings.md` in this order: compile status; preservation rate and the quarantined and dropped case IDs; blocking slots and action items; auth slots to fill; per-stage warnings.

**Example**
```
run: 7 cases, all grounding_verdict UNRESOLVED; operations_found 0; spreadsheet_rows 7;
     compile_ok True; project_root_exists True; includable_files 12; all stage_outcomes ok;
     zip_built True; upload_ok True
finalize(run) → rate 0.0; quality_verdict "degraded";
                reasons ["no_operations_found_with_rows", "preservation_below_0.5"];
                decision "packaged"; warnings.md starts with "## Compile status: passed"
```

**Constraints / hints**
- `success` stays `true`; the verdict sits next to it, and never replaces it.
- Write the report *before* building the ZIP, so that the ZIP contains it.
- Test the CN09 shape exactly, and also a clean run, to make sure no false alarm fires.

## Part 3: Book-Inspired Exercises

### E1. Stages as Batch Jobs over Immutable Inputs
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 10 "Batch Processing"

Batch systems treat inputs as immutable and outputs as derived data that can be thrown away and recomputed. Apply this view to your 18-stage (or 8–12 stage) pipeline. (a) Which artifacts are true inputs, and which are derived? (b) A bug is found in the slot resolver (stage 05b). Describe how to re-run only the affected stages for 200 past tasks, and what must be true of the envelopes (schema version, task ID) for that to be safe. (c) How does this design help with "human fault tolerance", meaning recovery from a deployed bug?

### E2. A Scanner for Operation Anchors
**Inspired by:** Robert Nystrom, *Crafting Interpreters*, chapter 4 "Scanning"

Instead of separate regexes per layer, design a small scanner that turns page text into tokens: `HEADING_NUMBER`, `VERB`, `BRACKET_VERB` (such as `[POST]`), `PATH`, `URL`, `NEWLINE` and `WORD`. Each token carries its page and offset. Explain (a) how the scanner decides between `PATH` and `URL` when it sees `https://api.example.com/v1/x` (think about the longest match); (b) how layers 1–3 become simple patterns over the token stream; and (c) why keeping the offsets makes the LLM enrichment window and the warnings better.

### E3. Fail Fast Inside a Never-Fail Pipeline
**Inspired by:** Michael T. Nygard, *Release It!* (2nd ed.), chapter "Stability Patterns" (Fail Fast)

"Fail fast" and "never fail" sound like opposites. Reconcile them for the document-to-artifact pipeline. List three conditions that should be checked **at the start** of a run, and say what happens for each: reject the request, or continue with a degraded verdict. Examples: an unreadable upload, a PDF with no text layer, a missing build-server credential. Explain which failures should stop the run before any LLM spend, and which should let it deliver an honest degraded result.

### E4. Guardrails as a Pipeline Stage
**Inspired by:** Antonio Gulli, *Agentic Design Patterns*, the chapter "Guardrails/Safety Patterns"

ALG06 makes safety a deterministic stage with a hard-locked `generate_only` policy. Design the equivalent guardrail stage for **your** Lab 20 domain (API tests, invoices or text-to-SQL). Give: (a) the verdict categories, with "unknown" treated like the most dangerous one; (b) three deterministic rules, including one about a contradicting hint; (c) the policy table for a future "live" mode, with the human-approval requirement; and (d) one input that a naive keyword list would misclassify, and how you'd catch it.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | A | CN13: normalized data (02 to 03), raw evidence (02b) and the contract (01) are joined at grounding (04) and audited against each other by the ground-truth validator (08c). |
| 2 | C | ALG01 keeps identity deterministic and auditable; the LLM only adds detail from a small window and can't override the method or path. |
| 3 | B | Layer 3 is a fallback that runs only if the section and inline layers found no anchors. |
| 4 | D | `/v1/orders/{id}` has enough segments and no rejected pattern; the others have a file suffix, only one segment, or a MIME-type first segment. |
| 5 | B | The inline `/v1/orders` path is a strict prefix of the higher-priority section anchor's path with the same method, so it is dropped. |
| 6 | A | The deterministic fallback keeps the anchor identity, derives safety from the method (DELETE means destructive) and sets confidence to 0.3. |
| 7 | D | The confidence is max(0.5, 0.9 − 0.1 × 2) = 0.7. |
| 8 | C | 0.82 is at least 0.75 but below 0.90, and the margin of 0.06 is under 0.10, so the case is AMBIGUOUS and goes to the tie-breaker. |
| 9 | C | CN09's action items add a quality verdict and a gate for zero operations with non-zero rows, shown in the status API rather than only inside the ZIP. |
| 10 | B | Single quotes and a trailing comma are fixed by the deterministic repair rung, which comes before the LLM and the operation example. |
| 11 | A | The stage map runs ground (7), payloads and assertions (8), slots (9), safety (10) and author (11); verification and packaging come later. |
| 12 | D | Values containing a backtick, newline, CR or triple quote would break the generated code, so ALG05 marks them blocking. |
| 13 | A | A blocking case routed anywhere other than the quarantine file is `LEAKED_BLOCKING`. |
| 14 | C | For GET, HEAD and OPTIONS, ALG06 checks the path for destructive keywords; "purge" makes the case destructive. |
| 15 | D | ALG06 never trusts a read-only hint on a DELETE; contradictions escalate to destructive. |
| 16 | B | A group becomes an outline only if every body is a flat dict with identical key sets; the nested `note` breaks both conditions, so all three stay individual. |
| 17 | D | The polish only renames generic titles for the IDs it was sent and may add a description; steps, tags and clustering stay deterministic. |
| 18 | A | (5 + 2) / 10 = 0.700. Quarantined cases count in the denominator. |
| 19 | B | ALG15: ZIP built but the upload skipped or failed means `packaged_local_only`; the local ZIP is still downloadable. |
| 20 | C | Section 20.8: deterministic generators from a machine-readable spec are a strong baseline to compare against. |

### P1 solution
```pseudocode
VERB = r"\b(GET|POST|PUT|PATCH|DELETE)\b"
HEADING = r"^\s*\d+(\.\d+)*\s+.*\[(GET|POST|PUT|PATCH|DELETE)\]"
INLINE = VERB + r"\s+(/[^\s]+)"
PATHLIKE = r"/[A-Za-z0-9_{}\-./]+"
RANK = {section: 3, inline: 2, bracket: 1}

function credible(p):
    p = "/" + p.lstrip("/").rstrip(".,)")
    segs = [s for s in p.split("/") if s]
    return len(segs) >= 2 and not p.endswith(FILE_SUFFIXES) and segs[0] not in MIME and "#" not in p

function scan(pages):
    found = []
    for pno, text in enumerate(pages, 1):
        for section in split_by_numbered_headings(text):
            m = HEADING.match(section.first_line)
            if m: p = first credible PATHLIKE in section; if p: found.add(m.verb, p, "section", pno)
        for m in INLINE.finditer(text): if credible(m.path): found.add(m.verb, norm(m.path), "inline", pno)
    if not found:
        for pno, text in pages: for m in finditer(r"\[" + VERB + r"\]", text):
            p = first credible PATHLIKE in text[m.end(): m.end()+2000]; if p: found.add(verb, p, "bracket", pno)
    merged = {}
    for a in found:
        k = (a.method, a.path); e = merged.setdefault(k, {..., hits: 0, pages: set(), source: a.source})
        e.hits += 1; e.pages.add(a.page)
        if RANK[a.source] > RANK[e.source]: e.source = a.source
    keep = [a for a in merged.values()
            if not any(b.method == a.method and RANK[b.source] > RANK[a.source]
                       and b.path.startswith(a.path + "/") for b in merged.values())]
    warnings = ["0 anchors found: text extraction probably failed"] if not keep and any(t.strip() for t in pages) else []
    return {anchors: sorted(keep, key=(path, method)), by_source: count(source), warnings}
```
**Edge cases:** the same path under a heading and inline on the same page (one anchor, hits 2); the heading section continuing onto the next page; paths in full URLs (strip scheme and host, or leave them to the base-URL side scan); trailing punctuation. **Common mistakes:** running layer 3 every time, which creates noisy duplicates; a prefix check with a bare `startswith` (`/v1/order` is not a segment prefix of `/v1/orders`); forgetting that layers 1 and 2 can both match the same text, so `hits` counts layer matches, not distinct mentions (document this, or de-duplicate by page and offset if you need true mention counts).

### P2 solution
```pseudocode
function segs(p): return [s.lower() for s in p.split("/") if s]
function ph(s): return s.startswith("{") and s.endswith("}")

function path_score(a, b):
    if len(a) == len(b):
        tier = 1.0
        for x, y in zip(a, b):
            if x == y: continue
            elif ph(x) or ph(y): tier = min(tier, 0.90)
            elif len(x) >= 4 and len(y) >= 4 and lev(x, y) <= 1: tier = min(tier, 0.85)
            else: tier = None; break
        if tier is not None: return tier
    short, long = sorted([a, b], key=len)
    if short and len(short) < len(long) and long[-len(short):] == short: return 0.75
    k = count matching segments from the end (stop at first mismatch)
    return 0.60 * k / max(len(a), len(b), 1)

function best_path(case_p, op_p):
    strict = path_score(segs(case_p), segs(op_p))
    s1 = strip_leading_infra(segs(case_p)); s2 = strip_leading_infra(segs(op_p))
    stripped = path_score(s1, s2) - 0.05 if (s1, s2) != (segs(case_p), segs(op_p)) else 0
    return max(strict, stripped)

function ground(case, ops):
    cands = []
    for op in ops:
        p = best_path(case.path, op.path); t = p
        if case.method: t = min(1.0, p + 0.15) if case.method == op.method else max(0.0, p - 0.40)
        cands.append({op, total: t, path: p})
    cands.sort(key = (-total, -path))
    top = cands[0]; second = cands[1] if len(cands) > 1 else {total: 0, path: 0}
    if top.total >= 0.75:
        verdict = AMBIGUOUS if top.total < 0.90 and top.total - second.total < 0.10 else MATCHED
    elif top.path >= 0.85:
        verdict = UNRESOLVED if top.path - second.path < 0.10 else MATCHED_WITH_REPAIR
    else: verdict = UNRESOLVED
    return {verdict, chosen: top.op if verdict in (MATCHED, MATCHED_WITH_REPAIR) else None, top3: cands[:3]}
```
**Edge cases:** an empty operation list (UNRESOLVED, no candidates); floating-point boundaries such as 0.9 − 0.8 (round to 2 decimals before comparing); both paths reduced to nothing after stripping; a case without a method that ties GET and DELETE (AMBIGUOUS, which is correct). **Common mistakes:** applying the −0.05 even when nothing was stripped; letting the method bonus push a weak path over the threshold without noticing (that is intended, but test it); choosing an operation for AMBIGUOUS without the tie-breaker.

### P3 solution
```pseudocode
function case_verdict(c):
    if c.grounding_verdict != "MATCHED": return QUARANTINED
    drops = list(c.signal_warnings)
    if c.verbatim_json_body and c.resolved_body is None: drops.append("body:verbatim_json_body_not_used")
    if drops: return DROPPED
    return REPAIRED if c.was_repaired else PRESERVED

function finalize(run):
    v = {c.id: case_verdict(c) for c in run.cases}
    n = len(v); good = count(PRESERVED) + count(REPAIRED)
    rate = round(good / n, 3) if n else 0.0
    reasons = []
    if not run.compile_ok and rate == 0: quality = "failed_quality"; reasons.add("compile_failed_and_no_signal")
    else:
        if run.operations_found == 0 and run.spreadsheet_rows > 0: reasons.add("no_operations_found_with_rows")
        if rate < 0.5: reasons.add("preservation_below_0.5")
        if any(not s.ok for s in run.stage_outcomes): reasons.add("stage_errors")
        quality = "degraded" if reasons else "ok"
    if not run.project_root_exists: decision = "skipped_missing_root"
    elif run.includable_files == 0: decision = "packaged_empty"
    elif run.zip_built and not run.upload_ok: decision = "packaged_local_only"
    else: decision = "packaged"
    md = render sections in order: compile status (+ error count), rate + quarantined/dropped ids,
         blocking slots/action items, auth slots, per-stage ok/warning counts
    return {success: True, quality_verdict: quality, reasons, rate, case_verdicts: v, decision, warnings_md: md}
```
**Edge cases:** zero cases with zero operations (the rate is 0.0, but is that `degraded`? Document it); a compile failure with a good rate (`degraded` through the stage errors, not `failed_quality`); `zip_built` false while the root exists with files (treat it as an error and record a reason). **Common mistakes:** dividing by the number of non-quarantined cases; setting `success = false` instead of adding a verdict; recording only the first degraded reason; writing `warnings.md` after zipping, so it's missing from the deliverable.

### E1 solution
(a) True inputs are the uploaded PDF and spreadsheet, plus the configuration and model versions. Everything else (operations, cases, verbatim capture, grounding, payloads, slots, safety, features, code, reports) is derived and can be recomputed. (b) Fix the resolver and bump its version. For each of the 200 tasks, load the stored stage-04 and stage-05 envelopes (check that `task_id` and `schema_version` match what the new 05b expects), then re-run 05b and every downstream stage (06 to 11) into a **new** output location or run ID; never overwrite the original artifacts. This is safe only if the envelopes carry the schema version and task ID, and if the stages are deterministic given their inputs; record the model versions where LLM calls are involved. (c) Because the inputs and earlier artifacts are immutable, a bad deployment only corrupts derived data, which can be recomputed. You can also diff the old and new outputs to see exactly which tasks the bug affected.

### E2 solution
(a) At `h` the scanner tries the longest token first: `https://` followed by host and path characters forms a `URL` token, so the path inside it never becomes a separate `PATH` token. A `PATH` starts only at a `/` that is not inside a URL (maximal munch). The base-URL scan then consumes the `URL` tokens. (b) Layer 1: `HEADING_NUMBER … BRACKET_VERB … NEWLINE`, then the first `PATH` before the next `HEADING_NUMBER`. Layer 2: `VERB PATH` adjacent, with only whitespace between them. Layer 3: `BRACKET_VERB` followed by the first `PATH` within 2,000 characters by offset. (c) The offsets give each anchor an exact location, so the enrichment window can be centered on it (± 1 page, capped at 4,000 characters), warnings can cite page and offset, and reviewers can jump straight to the evidence. Merging duplicates also becomes cheap and precise.

### E3 solution
Fail fast on conditions that make *any* useful work impossible or unsafe, and check them before spending on LLM calls: (1) an unreadable or oversized upload, a bad ZIP or the wrong file type → reject the request with a clear 4xx error; there is nothing to deliver. (2) A missing build-server credential or other required configuration → refuse to start (fail closed); running on would produce an unverified deliverable that pretends to be checked. Degrade on conditions where an honest partial result has value: (3) a PDF with no text layer → continue, with OCR if it's available; otherwise produce zero operations, which sets `quality_verdict = degraded` with the exact reason, and the quarantined cases stay visible. The rule: fail fast when the precondition is a property of the request or the environment that the pipeline can't work around; never-fail (with an honest verdict) when the problem is a property of the content.

### E4 solution
Example for text-to-SQL. (a) Verdicts: `read_only` (SELECT), `write` (INSERT or UPDATE), `destructive` (DELETE, DROP, TRUNCATE, ALTER) and `unknown`, which is treated like `destructive`. (b) Rules: any statement that isn't a single SELECT → at least `write`; a DDL keyword, or DELETE without WHERE → `destructive`; a hint of "read-only" on a statement that contains DML → `destructive` (contradictions escalate). Otherwise, unparseable → `unknown`. (c) Policy: the default is a hard-locked `generate_only`. In a future live mode: `read_only` → run against a read replica; `write` → dry run inside a rolled-back transaction; `destructive` or `unknown` → blocked, unless an approval token stored outside the code is present. (d) Misclassification: `SELECT * FROM users; DROP TABLE users` looks read-only to a keyword check on the first word. Catch it by parsing (count the statements with a SQL parser) and by classifying every statement, taking the most dangerous verdict.
