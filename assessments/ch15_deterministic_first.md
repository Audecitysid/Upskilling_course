# Chapter 15 Assessment: Deterministic-First, LLM-Second Design

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Why do production pipelines solve as much as possible deterministically before calling an LLM?

- A) LLMs cannot read free text reliably at all
- B) Rules are always more accurate than LLMs
- C) Regulations forbid LLMs from producing structured data
- D) Rule-produced values are free, instant, repeatable and testable, and keeping LLM roles small limits the blast radius of a failure

### Q2.
In the tiered column mapper (ALG02), when is the Tier 2 LLM row extractor triggered?

- A) For every sheet, to double-check Tier 1
- B) Only when Tier 1 does not cover the required canonical fields for a sheet
- C) Whenever any fuzzy score is below 1.0
- D) Whenever a sheet has more than 100 rows

### Q3.
ALG02 maps a header by alias first, then by fuzzy ratio with a threshold of 0.82. The header "API Url" normalises to `apiurl`, which is not an alias; its best fuzzy ratio against any alias is 0.79. What happens to this column in Tier 1?

- A) It is left unmapped
- B) It is mapped with score 0.79
- C) It is sent to the LLM, one call per cell
- D) It is mapped with score 1.0

### Q4.
Using ALG03's verdict rules (accept threshold 0.75, ambiguity margin 0.10, high-confidence bypass at 0.90), the top candidate scores 0.82 and the second 0.77. What is the verdict?

- A) MATCHED
- B) UNRESOLVED
- C) AMBIGUOUS
- D) MATCHED_WITH_REPAIR

### Q5.
Same rules as Q4. The top candidate scores 0.93 and the second 0.90. What is the verdict?

- A) AMBIGUOUS
- B) UNRESOLVED
- C) MATCHED_WITH_REPAIR
- D) MATCHED

### Q6.
Same rules. The top candidate's total score is 0.60 because the spreadsheet's HTTP method conflicts with the operation's method, but its **path-only** score is 0.95. The second candidate's path score is 0.70. What is the verdict?

- A) UNRESOLVED
- B) MATCHED_WITH_REPAIR
- C) AMBIGUOUS
- D) MATCHED

### Q7.
The LLM tie-breaker is given three candidates (indexes 0–2) and replies `{"chosen_index": 7}`. What should happen?

- A) The answer is rejected and the deterministic verdict stands
- B) The index is clamped to 2 and accepted
- C) The call is retried until a valid index is returned, with no limit
- D) `7 % 3 = 1` is used as the chosen index

### Q8.
Why does the tie-breaker return an integer index instead of a free-text operation name?

- A) Integers use fewer tokens, which is the only reason
- B) LLMs cannot output operation names
- C) It restricts the model to choosing among valid options, and the answer is trivial to validate
- D) JSON cannot represent strings reliably

### Q9.
An invoice parser extracts supplier, date and total with regexes. When "payment terms" is missing, an LLM reads the invoice and supplies only that field; parser values always win on merge. Which LLM role is this?

- A) Tie-breaker
- B) Gap-filler (enricher)
- C) Polisher
- D) Repairer

### Q10.
After deterministic scenario construction, an LLM is sent only scenario ids and their generic titles ("Test case 4") and returns better names. Which LLM role is this?

- A) Gap-filler
- B) Tie-breaker
- C) Repairer
- D) Polisher

### Q11.
What does `merge(det, llm)` return?

```python
def merge(det: dict, llm: dict) -> dict:
    out = dict(llm)
    out.update({k: v for k, v in det.items() if v is not None})
    return out

det = {"method": "GET", "path": "/a", "desc": None}
llm = {"method": "POST", "desc": "Fetch A"}
```

- A) `{"method": "GET", "desc": "Fetch A", "path": "/a"}`
- B) `{"method": "POST", "desc": "Fetch A", "path": "/a"}`
- C) `{"method": "GET", "path": "/a", "desc": None}`
- D) It raises a `KeyError`

### Q12.
A spreadsheet cell contains `{'name': 'Bob', 'age': 3,}`. Following ALG04's payload ladder, which `source` will the resolved body most likely record?

- A) `case`
- B) `llm_repaired`
- C) `repaired`
- D) `operation_example`

### Q13.
In ALG04's ladder, under what condition is the LLM repair rung tried?

- A) Always, immediately after deterministic repair is attempted
- B) Only if deterministic repair failed and the raw text looks JSON-shaped (starts with `{` or `[`, contains `:`)
- C) Only when the body cell is empty
- D) Only for GET requests

### Q14.
Why does every resolved value carry a `source` or `tier` field (provenance)?

- A) It compresses the artifact
- B) It speeds up JSON parsing
- C) JSON Schema requires it
- D) Reviewers can see which values are real and which were inferred or invented, and teams can measure tier usage and cost

### Q15.
A test case has no expected-status value, so the documented fallback `200` is used. What is that slot's resolution status (ALG05)?

- A) `DEFAULTED`
- B) `INFERRED`
- C) `RESOLVED`
- D) `UNRESOLVED_SAFE`

### Q16.
A resolved endpoint value contains a newline character that would break the generated code. What is its status?

- A) `RESOLVED`
- B) `DEFAULTED`
- C) `UNRESOLVED_BLOCKING`
- D) `UNRESOLVED_SAFE`

### Q17.
The coverage validator finds a case with a blocking slot inside a normal feature file instead of the quarantine file. Which issue does it report?

- A) `BLOCKING_UNROUTED`
- B) `LEAKED_BLOCKING`
- C) `MISSING_RESOLUTION`
- D) `CONTENT_QUALITY`

### Q18.
The LLM provider is down for an hour. What should a deterministic-first pipeline do?

- A) Fail every task immediately with an error
- B) Hold all tasks in the queue until the LLM returns
- C) Switch automatically to a larger model from another provider
- D) Run end-to-end with deterministic fallbacks, producing lower-coverage output and an honest report

### Q19.
According to CN08, how does ApiForge produce the generated test code (stage 08)?

- A) From templates; the LLM touches code only to repair compile errors later
- B) The LLM writes all the code in one call
- C) The LLM writes the code and templates check it
- D) It copies code from previous runs

### Q20.
Lab 15 asks you to build an "LLM-only" baseline on 30 rows. What is the main purpose of that baseline?

- A) To measure model latency only
- B) To tune the sampling temperature
- C) To report LLM calls avoided and compare cost and quality per tier against your tiered pipeline
- D) To replace the tiered pipeline if it is more accurate on any row

## Part 2: Coding Word Problems

### P1. Order Email Extractor with a Resolution Taxonomy
**Difficulty:** Hard
A wholesaler receives orders by email and must turn each one into an ERP entry. Most fields can be extracted with rules; only a few need language judgement. Build the extractor so that it is deterministic first, calls a (fake) LLM only for gaps, and routes blocking cases to quarantine.

**Requirements**
1. Write `extract_order(email: str, catalogue: list[str], llm=None) -> dict`. Output fields: `customer_id`, `items` (list of `{"code", "qty"}`), `delivery_date` (ISO string), `instructions`. Each field also gets an entry in `provenance` (`"rule"`, `"fuzzy"`, `"llm"`, `"default"` or `None`) and a status from `RESOLVED`, `INFERRED`, `DEFAULTED`, `UNRESOLVED_SAFE`, `UNRESOLVED_BLOCKING`.
2. `customer_id`: regex `CUST-\d{5}` anywhere in the email → `RESOLVED`/`rule`. If missing and `llm` is provided, call `llm("customer_id", email)`; accept only if it matches the same regex → `INFERRED`/`llm`. Otherwise `UNRESOLVED_BLOCKING`.
3. `items`: lines like `3 x AB-1200` or `AB-1200 qty 3`. Exact catalogue codes → `RESOLVED`. Unknown codes are matched with `difflib.SequenceMatcher` ratio ≥ 0.85 to a catalogue code → `INFERRED`/`fuzzy`. No items at all → `UNRESOLVED_BLOCKING`.
4. `delivery_date`: parse `YYYY-MM-DD` or `DD/MM/YYYY` with rules → `RESOLVED`. If absent → `DEFAULTED` to `"ASAP"`. Phrases like "next Friday" may use the LLM; accept only a valid ISO date → `INFERRED`.
5. `instructions`: the text after a line `Notes:` is passed through **verbatim** (never rewritten) → `RESOLVED`; if absent → `UNRESOLVED_SAFE`.
6. Add `blocking: bool` and `reasons: list[str]`. Write `process(emails, ...) -> (orders, quarantine)` that routes blocking orders to `quarantine` and returns call counts per provenance.

**Example**
```python
catalogue = ["AB-1200", "AB-1300", "ZX-9"]
email = """Hi, please send
3 x AB-1200
AB1300 qty 2
Deliver by 2026-02-14.
Notes: ring the bell twice
Thanks, Dana (CUST-04211)"""
extract_order(email, catalogue)
# customer_id 'CUST-04211' RESOLVED/rule
# items [{'code': 'AB-1200', 'qty': 3} RESOLVED, {'code': 'AB-1300', 'qty': 2} INFERRED/fuzzy]
# delivery_date '2026-02-14' RESOLVED; instructions 'ring the bell twice' RESOLVED; blocking False
```

**Constraints / hints**
- The fake LLM is a function `llm(field, text) -> str | None`; write one that returns garbage to test validation.
- Count LLM calls: a fully rule-resolvable email must make **zero**.
- Keep thresholds and regexes as named constants.

### P2. Enrich, but Never Override
**Difficulty:** Medium
Your API-document parser extracts each operation's method and path with regexes (trusted), and asks an LLM to fill in the summary, parameters and auth. In a bad run, the LLM "corrected" a path and broke every downstream match. Build a merge function that makes this impossible.

**Requirements**
1. Write `enrich(det: dict, llm_reply: str | None, protected: set[str]) -> dict`. `det` is the deterministic record; `llm_reply` is raw text that should be JSON.
2. Parse `llm_reply` with `json.loads`. If parsing fails, strip a surrounding Markdown code fence and try once more. If it still fails (or `llm_reply` is `None`), return the deterministic record with `confidence = 0.3` and a warning `"llm_unavailable_or_invalid"`.
3. For each key in the LLM output:
   - if the key is in `protected` and the deterministic value is present and differs, keep the deterministic value and add the warning `"llm_disagrees:<key>"`;
   - if the deterministic value is missing (`None`, `""`, `[]`), take the LLM value and record `provenance[key] = "llm"`;
   - otherwise keep the deterministic value.
4. Coerce types: `parameters` must be a list (wrap a single dict, drop other types), `requires_auth` must be a bool (`"true"`/`"yes"`/`1` → `True`). Invalid types add a warning.
5. Every key from `det` gets `provenance[key] = "rule"` if it was present.
6. Set `confidence = max(0.5, 0.9 - 0.1 * len(warnings))` when the LLM reply was usable.

**Example**
```python
det = {"method": "GET", "path": "/v1/orders/{id}", "summary": None, "parameters": []}
reply = '```json\n{"method": "GET", "path": "/v1/order/{id}", "summary": "Fetch one order", "parameters": {"name": "id"}}\n```'
enrich(det, reply, protected={"method", "path"})
# path stays '/v1/orders/{id}', warning 'llm_disagrees:path'
# summary 'Fetch one order' (provenance llm), parameters [{'name': 'id'}] (provenance llm)
# confidence 0.8
```

**Constraints / hints**
- No real LLM; pass strings directly.
- The function must never raise on bad LLM output.
- Test that a protected key with an identical LLM value produces no warning.

### P3. The Payload Precedence Ladder
**Difficulty:** Hard
Testers type request bodies into spreadsheet cells, and many are broken JSON. Build ALG04's ladder: deterministic repair first, the (fake) LLM only for JSON-shaped leftovers, then fallbacks from the API contract, each with recorded provenance.

**Requirements**
1. Write `repair_json(text: str) -> object | None` that tries, in order: strip a BOM and code fences; remove `//` line comments and `/* */` block comments outside strings; replace smart quotes (`“ ” ‘ ’`) with straight quotes; convert single-quoted strings to double quotes when the text contains no double quotes; remove trailing commas before `}` or `]`; then `json.loads`. Return `None` on failure.
2. Write `resolve_payload(cell: str | None, method: str, example: dict | None, schema_fields: list[str] | None, llm=None) -> dict` returning `{"body", "source", "confidence"}` using the first rung that succeeds:
   1. `cell` parses with `json.loads` → `case` (1.0)
   2. `repair_json(cell)` → `repaired` (0.9)
   3. `cell` looks JSON-shaped (stripped text starts with `{` or `[` and contains `:`) and `llm` is given; the LLM's reply must itself parse → `llm_repaired` (0.6)
   4. `example` is not `None` → `operation_example` (0.5)
   5. `schema_fields` → `{field: None, ...}` → `synthesized` (0.3)
   6. method in `GET`, `HEAD`, `DELETE` → `None` body, `empty_by_method` (1.0)
   7. otherwise → `None`, `none` (0.0) with a warning
3. Write `ladder_report(results) -> dict` that counts results per `source`.

**Example**
```python
repair_json("{'a': 1, 'b': [1, 2,],}")          # {'a': 1, 'b': [1, 2]}
resolve_payload("{name: Bob", "POST", None, ["name"], llm=lambda t: '{"name": "Bob"}')
# {'body': {'name': 'Bob'}, 'source': 'llm_repaired', 'confidence': 0.6}
resolve_payload("", "GET", None, None)
# {'body': None, 'source': 'empty_by_method', 'confidence': 1.0}
```

**Constraints / hints**
- Plain Python, `json` and `re`. Comment removal must not touch `//` inside a string such as `"http://x"`; a small character-by-character scanner that tracks "inside string" state is the safest approach.
- Write a property-style test: for several valid objects `j`, `repair_json(json.dumps(j)) == j`.
- The LLM must never be called when rung 1 or 2 succeeds; assert it with a call counter.

## Part 3: Book-Inspired Exercises

### E1. Blocking Before Scoring
**Inspired by:** Peter Christen, *Data Matching*, Chapter 4 "Indexing"
Your Lab 15 requests (200) must be matched against a 1,000-item catalogue. Calculate the number of pairs scored without blocking. Propose two blocking keys (for example, normalised brand, and any shared model-number token) and estimate the reduction if each brand block holds on average 50 catalogue items. Then describe one true match that each key would miss, and how combining the keys reduces that risk.

### E2. Three Zones, Not Two
**Inspired by:** Peter Christen, *Data Matching*, Chapter 6 "Classification"
Classic record linkage classifies pairs as matches, non-matches, or "possible matches" sent for clerical review. Map these three zones onto ALG03's verdicts and the LLM tie-breaker. Then choose an accept threshold and margin for a domain where a wrong match is ten times more costly than an unresolved case, and justify your choice in terms of the number of cases sent to the tie-breaker and to quarantine.

### E3. A Special Case for "Unresolved"
**Inspired by:** Martin Fowler, *Patterns of Enterprise Application Architecture*, Chapter 18 "Base Patterns" (Special Case)
Many pipelines represent a missing value as `None`, and downstream code crashes or silently renders `"None"`. Design a small set of special-case value objects for `DEFAULTED`, `UNRESOLVED_SAFE` and `UNRESOLVED_BLOCKING` that carry a reason and know how to render themselves in generated output (e.g., omit, use a placeholder, or refuse). Explain how this makes the "blocking values never reach generated code" rule easier to enforce than `None` checks scattered across stages.

### E4. A Circuit Breaker Around the LLM Tier
**Inspired by:** Michael T. Nygard, *Release It!* (2nd ed.), Chapter 5 "Stability Patterns" (Circuit Breaker)
Your pipeline calls the LLM in four narrow roles. Design one circuit breaker shared by these roles: the failure condition that opens it, the cool-down period, and what each role does while it is open (gap-filler, tie-breaker, polisher, repairer). Explain how this turns "graceful degradation" from a per-call `try/except` into a system-level behaviour, and what the run report should say when the breaker was open.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | D | Topic 15.1: rule values are free, instant and identical every run; narrow LLM roles keep failures small and recoverable. |
| 2 | B | ALG02's Tier 2 trigger is that Tier 1 does not cover the required canonical fields. |
| 3 | A | 0.79 is below the 0.82 fuzzy threshold and the header is not an alias, so it is unmapped in Tier 1. |
| 4 | C | 0.82 ≥ 0.75 but below 0.90, and the margin 0.05 is below 0.10, so the verdict is AMBIGUOUS. |
| 5 | D | A top score of at least 0.90 bypasses the margin check, so the verdict is MATCHED. |
| 6 | B | The total is below 0.75, but the path score ≥ 0.85 with a path margin of 0.25 ≥ 0.10, so the contract's method and path are adopted. |
| 7 | A | Only −1 or a valid index is accepted; otherwise the deterministic verdict stands (ALG03). |
| 8 | C | A multiple-choice answer limits hallucination to valid options and is easy to check. |
| 9 | B | Filling only missing fields, with deterministic values winning on merge, is the gap-filler/enricher role (Topic 15.4). |
| 10 | D | Improving cosmetic text such as titles, never logic, is the polisher role (Topic 15.6, ALG07). |
| 11 | A | Deterministic non-`None` values overwrite the LLM's; `desc` is `None` in `det`, so the LLM's value is kept. |
| 12 | C | Single quotes and trailing commas are fixed by deterministic repair, so the LLM rung is not reached. |
| 13 | B | The LLM rung runs only after deterministic repair fails and only if the text looks JSON-shaped. |
| 14 | D | Provenance makes invented values visible for review and lets you measure which tier did the work (ALG04, Lab 15). |
| 15 | A | A documented deterministic fallback is `DEFAULTED` (ALG05). |
| 16 | C | Unsafe content such as a newline would break generated code, so it is `UNRESOLVED_BLOCKING`. |
| 17 | B | `LEAKED_BLOCKING` means a blocking case was routed somewhere other than the quarantine file. |
| 18 | D | Topic 15.8: with the LLM unavailable, the pipeline still runs and produces lower-coverage output with an honest report. |
| 19 | A | CN08: stage 08 renders code from templates; the LLM only repairs compile errors at stage 10. |
| 20 | C | The baseline turns "LLMs are expensive" into measured numbers: calls avoided, cost and quality per tier. |

### P1 solution
```pseudocode
CUST_RE = "CUST-\d{5}"; ITEM_RES = ["(\d+)\s*x\s*([A-Z0-9-]+)", "([A-Z0-9-]+)\s+qty\s+(\d+)"]
FUZZY_MIN = 0.85

function extract_order(email, catalogue, llm=None):
    out = {fields: {}, provenance: {}, status: {}, reasons: [], llm_calls: 0}
    m = search(CUST_RE, email)
    if m: set(customer_id, m, rule, RESOLVED)
    elif llm: out.llm_calls += 1; v = llm("customer_id", email)
         if v and fullmatch(CUST_RE, v): set(customer_id, v, llm, INFERRED)
         else: set(customer_id, None, None, UNRESOLVED_BLOCKING); reasons.append("no customer id")
    else: set(customer_id, None, None, UNRESOLVED_BLOCKING); reasons.append("no customer id")

    items = []
    for line in lines(email):
        for pattern in ITEM_RES: parse (code, qty) if matched
        if code in catalogue: items.append({code, qty, RESOLVED, rule})
        else: best, r = max over catalogue of SequenceMatcher(code, c).ratio()
              if r >= FUZZY_MIN: items.append({best, qty, INFERRED, fuzzy})
              else: reasons.append("unknown code " + code)
    items status = UNRESOLVED_BLOCKING if items empty else per-item statuses

    date = parse ISO or DD/MM/YYYY with rules → RESOLVED
    if no date and phrase like "next <weekday>" and llm: call llm; accept only valid ISO → INFERRED
    if still none: DEFAULTED "ASAP"

    instructions = text after "Notes:" verbatim → RESOLVED, else UNRESOLVED_SAFE
    out.blocking = any status == UNRESOLVED_BLOCKING
    return out

function process(emails, catalogue, llm):
    orders, quarantine, counts = [], [], Counter()
    for e in emails: o = extract_order(e, catalogue, llm); count provenance values
        (quarantine if o.blocking else orders).append(o)
    return orders, quarantine, counts
```
**Edge cases:** an email with both a customer id in the body and in the signature (take the first, or flag disagreement); a quantity of 0; two catalogue codes with equal fuzzy ratios (treat as ambiguous, not resolved); "Notes:" with an empty remainder. **Common mistakes:** calling the LLM for every email; letting the LLM rewrite instructions; accepting an LLM value without validating it against the regex; dropping unknown item codes silently instead of recording a reason.

### P2 solution
```pseudocode
function parse_reply(text):
    if text is None: return None
    try json.loads(text)
    except: strip leading ```json / ``` and trailing ``` ; try json.loads; except return None

function enrich(det, llm_reply, protected):
    out = copy(det); warnings = []; provenance = {k: "rule" for k, v in det if not missing(v)}
    data = parse_reply(llm_reply)
    if not isinstance(data, dict):
        return {**out, provenance, warnings: ["llm_unavailable_or_invalid"], confidence: 0.3}
    for key, value in data:
        value, ok = coerce(key, value)        # parameters → list; requires_auth → bool
        if not ok: warnings.append("bad_type:" + key); continue
        if key in protected and not missing(det.get(key)) and det[key] != value:
            warnings.append("llm_disagrees:" + key)
        elif missing(det.get(key)):
            out[key] = value; provenance[key] = "llm"
    confidence = max(0.5, 0.9 - 0.1 * len(warnings))
    return {**out, provenance, warnings, confidence}
```
**Edge cases:** the LLM returns a JSON list instead of an object; a protected key missing from `det` (the LLM may fill it, but consider a warning); `parameters` as a JSON string; `requires_auth: "no"`. **Common mistakes:** `det.update(llm)` or `{**det, **llm}` (the LLM wins); treating `[]` or `""` as present; raising on invalid JSON; counting a "same value" agreement as a disagreement.

### P3 solution
```pseudocode
function strip_comments(text):
    out = ""; in_str = False; quote = None; i = 0
    while i < len(text):
        c = text[i]
        if in_str: out += c; if c == "\\": out += text[i+1]; i += 1
                    elif c == quote: in_str = False
        elif c in "\"'": in_str = True; quote = c; out += c
        elif text[i:i+2] == "//": skip to end of line
        elif text[i:i+2] == "/*": skip to after "*/"
        else: out += c
        i += 1
    return out

function repair_json(text):
    t = remove BOM; strip ``` fences
    t = replace smart quotes with straight quotes
    t = strip_comments(t)
    if '"' not in t: t = replace "'" with '"'
    t = regex_sub(",\s*([}\]])", "\1", t)
    try return json.loads(t) except return None

function resolve_payload(cell, method, example, schema_fields, llm=None):
    if cell: try return {json.loads(cell), case, 1.0}
    if cell and (b = repair_json(cell)) is not None: return {b, repaired, 0.9}
    s = strip(cell or "")
    if llm and s[:1] in "{[" and ":" in s:
        reply = llm(s); try return {json.loads(reply), llm_repaired, 0.6} except pass
    if example is not None: return {example, operation_example, 0.5}
    if schema_fields: return {{f: None for f in schema_fields}, synthesized, 0.3}
    if upper(method) in {GET, HEAD, DELETE}: return {None, empty_by_method, 1.0}
    return {None, none, 0.0, warning: "no payload source"}
```
**Edge cases:** a cell that is valid JSON but a bare string or number (decide whether it counts as a body); an apostrophe inside a single-quoted value (`'O'Brien'`) where blind quote replacement breaks; an LLM reply that itself is invalid. **Common mistakes:** removing `//` inside URLs; calling the LLM for text that doesn't look like JSON; treating `""` as rung 1 input (`json.loads("")` raises, so guard it); forgetting to record `source`.

### E1 solution
Without blocking: 200 × 1,000 = 200,000 pairs. With a brand key and about 50 items per brand block: about 200 × 50 = 10,000 pairs, a 95% reduction; a model-token key typically yields even smaller blocks. The brand key misses matches where the request has no brand or a variant spelling ("HP" vs "Hewlett-Packard"); the model-token key misses matches where the model number is absent or formatted differently ("KDL40V5100" vs "KDL-40V5100"). Taking the union of both blocks (a pair is scored if it shares either key) recovers most of these misses at a modest cost in extra pairs, and normalising tokens (removing hyphens, alias tables for brands) helps both.

### E2 solution
Match zone = MATCHED (score ≥ accept, and either ≥ 0.90 or margin ≥ 0.10); possible-match zone = AMBIGUOUS, which goes to the LLM tie-breaker (an automated "clerical reviewer") or to humans/quarantine if the tie-breaker declines; non-match zone = UNRESOLVED. When a wrong match costs ten times more than an unresolved case, raise the accept threshold (e.g., 0.80–0.85) and widen the margin (e.g., 0.15–0.20): more cases become AMBIGUOUS or UNRESOLVED, which increases tie-breaker calls and quarantine volume but reduces wrong matches. Tune it on labelled data by minimising expected cost = 10 × wrong matches + 1 × unresolved.

### E3 solution
Define small classes such as `Defaulted(value, reason)`, `UnresolvedSafe(reason)` and `UnresolvedBlocking(reason)`, each with a `render()` method: `Defaulted` renders its value plus a provenance comment, `UnresolvedSafe` renders nothing (the slot is omitted), and `UnresolvedBlocking.render()` raises or returns a sentinel that the code writer refuses to emit. Because the behaviour lives in the value, the code writer needs one rule ("call `render()`") instead of many scattered `if x is None` checks, and the coverage validator can simply search for any `UnresolvedBlocking` outside the quarantine route. It also prevents the silent `"None"` string from ever appearing in generated output.

### E4 solution
Open the breaker after, for example, 5 consecutive LLM failures or timeouts (or more than 50% failures in the last 20 calls); keep it open for 60 seconds, then allow one trial call (half-open). While open: the gap-filler leaves fields missing with a reason; the tie-breaker leaves the deterministic AMBIGUOUS verdict in place; the polisher keeps the deterministic names; the repairer skips to the next ladder rung (operation example, synthesized, etc.). This makes degradation consistent and fast (no task waits on timeouts for every call). The run report should state that the LLM tier was unavailable for N calls, list the affected fields and cases, and lower the quality verdict if coverage drops below a threshold.
