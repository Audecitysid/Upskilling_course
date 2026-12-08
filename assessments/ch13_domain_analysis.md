# Chapter 13 Assessment: Analysing Your Target Domain

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Which row of the Domain Analysis Canvas answers the question "how can a machine check the output?"

- A) Ground truth
- B) Verifiers
- C) Output contract
- D) Determinism map

### Q2.
In the text-to-SQL workshop (BIRD benchmark), what is the strongest verifier available?

- A) An LLM judge that rates how plausible each query looks
- B) A human analyst reviewing every generated query
- C) String similarity between the generated SQL and the reference SQL
- D) Executing the query against the database and comparing its result with the expected result

### Q3.
Why does the strength of the available verifier limit how much autonomy you can safely allow?

- A) A generate → verify → repair loop needs a real, cheap signal to reflect on; without it, errors go undetected
- B) A stronger verifier makes the underlying model more intelligent
- C) A strong verifier reduces token costs to zero
- D) Autonomy is limited only by model size, not by verifiers

### Q4.
A pipeline produces output that is perfectly valid against its schema, but most of the information from the source document has been lost. Which canvas row, if filled in properly, would have exposed this?

- A) Output contract
- B) Verifiers
- C) Ground truth (and how preservation is measured)
- D) Vocabulary

### Q5.
An agent can "archive a ticket". Archived tickets can be restored by any user within 30 days. How should this action be classified?

- A) Read-only
- B) Reversible write
- C) Irreversible or destructive
- D) Unknown

### Q6.
The team cannot determine what an external API call actually changes. According to the chapter, how should that action be treated?

- A) Like an irreversible or destructive action
- B) Like a read-only action
- C) Like a reversible write
- D) It can be left unclassified until it causes a problem

### Q7.
A team wants an agent that "cleans up unused cloud resources". Which execution policy best matches the chapter's guidance while still delivering value?

- A) Execute deletions autonomously and keep detailed logs
- B) Execute deletions with automatic retries on failure
- C) Run a dry run, then auto-execute if the dry run succeeds
- D) Generate a report and deletion plan, require human approval per batch, and keep any resource of unknown type

### Q8.
Which output contract is the hardest to automate safely?

- A) JSON validated against a JSON Schema
- B) SQL queries for an analytics database
- C) Free-form marketing prose
- D) Terraform configuration

### Q9.
In a determinism map, a step must convert ISO-8601 date strings such as `2024-03-05` into date objects. Where does this step belong?

- A) Code
- B) A single LLM call
- C) An autonomous agent
- D) A human reviewer

### Q10.
According to Topic 13.5, when is autonomy (an agent choosing its own next step) justified?

- A) Whenever an LLM is involved in the step
- B) Only where the next step cannot be known in advance
- C) Whenever the input is free text
- D) Whenever the step is expensive

### Q11.
Your system ingests customer emails forwarded from a public support inbox. What is the most important note to write in the **Inputs** row?

- A) Emails are structured data, so no validation is needed
- B) Emails come from customers, so they can be trusted
- C) Typical defects are irrelevant because an LLM will read them
- D) They are untrusted and possibly hostile free text, so they need validation and injection defences

### Q12.
What does the chapter recommend as success criteria, written before building?

- A) A single 1–10 overall quality score rated by the team
- B) "The outputs look good to the team"
- C) Three to five binary checks plus a small labelled example set
- D) A list of models to try

### Q13.
Why define precise outcome names such as `RESOLVED / INFERRED / DEFAULTED / UNRESOLVED_SAFE / UNRESOLVED_BLOCKING`?

- A) They reduce the number of tokens sent to the LLM
- B) Code, reviewers, reports, tests and alerts can all share one vocabulary
- C) Python enums require at least five members
- D) They make failures less visible to users

### Q14.
What does this function return for `classify("GET", "/orders/purge-cache")`?

```python
DESTRUCTIVE = {"delete", "purge", "reset"}

def classify(method: str, path: str) -> str:
    if method == "DELETE":
        return "destructive"
    if method in {"GET", "HEAD", "OPTIONS"}:
        return "destructive" if any(k in path for k in DESTRUCTIVE) else "read_only"
    if method in {"POST", "PUT", "PATCH"}:
        return "non_destructive_write"
    return "unknown"
```

- A) `"destructive"`
- B) `"read_only"`
- C) `"non_destructive_write"`
- D) `"unknown"`

### Q15.
In the case-study safety classifier, an upstream hint says an operation is `read_only`, but its HTTP method is `DELETE`. What is the verdict?

- A) `read_only`, because explicit hints override heuristics
- B) `unknown`, because the signals conflict
- C) `destructive`, because a contradicting hint escalates and never downgrades
- D) `non_destructive_write`, as a compromise

### Q16.
CN06 explains why test automation was a good first domain. Which of these was **not** one of the reasons?

- A) A cheap, strong, deterministic verifier (the compiler)
- B) Explicit ground truth that made fidelity measurable
- C) Safety was solvable by policy: generate and verify, never execute
- D) The inputs were clean, well-structured and trustworthy

### Q17.
CN06 says the compiler verifier "is weaker than it looks". Why?

- A) It is too slow to run in a repair loop
- B) It checks syntax and types, not whether the tests check the right things
- C) It needs network access to run
- D) It gives different results on every run

### Q18.
Topic 13.4 asks you to decide how you will measure fidelity against ground truth. Which categories does it name?

- A) Preserved, repaired, dropped, invented
- B) Passed, failed
- C) High, medium, low
- D) Valid, invalid, unknown, skipped

### Q19.
Two teams use the same LLM. Team A (SQL) reaches 90% correctness with a three-step repair loop; Team B (marketing emails) "can't get consistent quality". Which addition would most directly make Team B's output checkable?

- A) Switching to a larger model
- B) Raising the sampling temperature for more variety
- C) Binary checks (brand terms, banned claims, length, required links) plus an LLM-judge rubric validated against human labels
- D) Allowing more repair retries with the same prompt

### Q20.
For **invoice extraction** (PDF invoices → ledger entries), what is the best **ground truth** entry?

- A) The LLM's self-reported confidence for each field
- B) The ledger's database schema
- C) Whether the extracted JSON parses
- D) The values printed on the original invoices, captured as a labelled example set the ledger entries must match

## Part 2: Coding Word Problems

### P1. Canvas Linter
**Difficulty:** Medium
Your team keeps Domain Analysis Canvases as small Python dictionaries in a repository. Reviewers keep sending them back for the same reasons: empty rows, vague phrases like "review it", no concrete verifier, and determinism maps that are too short. Build a linter that catches these problems before a human has to.

**Requirements**
1. Write `lint_canvas(canvas: dict) -> list[str]` that returns a list of issue strings (empty list = clean).
2. The eight required keys are `inputs`, `output_contract`, `verifiers`, `ground_truth`, `determinism_map`, `risk`, `vocabulary`, `success_criteria`. Report `missing:<key>` for any absent key and `empty:<key>` for any key whose value is empty or whitespace.
3. For every string-valued row, report `vague:<key>` if it contains (case-insensitive) any phrase from `VAGUE = ["review it", "looks good", "tbd", "use ai", "check manually"]`.
4. `verifiers` is a list of strings. It passes if at least one item contains a word from `CONCRETE = ["compiler", "parser", "schema", "linter", "test", "validate", "explain", "dry run", "rule"]`, **or** if it is exactly `["none"]` and `risk` mentions `generate-only` or `approval`. Otherwise report `weak_verifiers`.
5. `determinism_map` is a list of `(step_name, kind)` tuples with `kind` in `{"code", "llm", "autonomous"}`. Report `short_map` if there are fewer than 6 steps, and `bad_kind:<step_name>` for any unknown kind.
6. `success_criteria` is a list of strings. Report `criteria_count` unless it has 3–5 items, and `non_binary:<index>` for any criterion that does not start with a yes/no-style verb from `("is", "has", "does", "contains", "matches", "returns")`.

**Example**
```python
canvas = {
  "inputs": "PDF invoices from suppliers; scanned pages; untrusted",
  "output_contract": "JSON ledger entry per invoice, schema v1",
  "verifiers": ["JSON schema validation", "sum of lines equals total rule"],
  "ground_truth": "TBD",
  "determinism_map": [("ocr", "code"), ("extract_fields", "llm")],
  "risk": "write to ledger: reversible; generate-only first",
  "vocabulary": "EXTRACTED / INFERRED / MISSING_BLOCKING",
  "success_criteria": ["has a non-empty supplier id", "total matches sum of lines", "is posted to the correct period"],
}
lint_canvas(canvas)
# ['vague:ground_truth', 'short_map', 'non_binary:1']
```

**Constraints / hints**
- Plain Python only; no third-party packages.
- Keep issue order deterministic: follow the order of the eight keys, then the rule order above.
- Write at least five unit tests, including one fully clean canvas.

### P2. Risk Register and Execution-Policy Lock
**Difficulty:** Medium
You are designing the "cloud clean-up" agent from Design problem 13.2. Before any code that touches real resources exists, you need a deterministic classifier and policy engine that decides what each proposed action is allowed to do. Unknown must be treated like destructive.

**Requirements**
1. Write `classify_action(action: dict) -> str` where `action` has `verb` (e.g., `"list"`, `"tag"`, `"stop"`, `"delete"`, `"snapshot"`), `resource_type` and an optional `hint`. Return one of `read_only`, `reversible_write`, `destructive`, `unknown`.
2. Rules: verbs in `{"list", "describe", "get"}` → `read_only`; `{"tag", "stop", "snapshot", "scale"}` → `reversible_write`; `{"delete", "terminate", "purge"}` → `destructive`; anything else → `unknown`.
3. If `resource_type` is not in a known set `{"vm", "disk", "bucket", "ip"}`, a non-read-only action becomes `unknown`.
4. A `hint` may only **escalate** the verdict (order: read_only < reversible_write < unknown < destructive), never downgrade it.
5. Write `decide_policy(verdict: str, generate_only: bool = True, approved: bool = False) -> str` returning `generate_only`, `allow_live`, `allow_dry_run` or `block_live`. With `generate_only=True`, always return `generate_only`. Otherwise: read_only → `allow_live`; reversible_write → `allow_dry_run`; destructive/unknown → `allow_live` only if `approved` else `block_live`.
6. Write `risk_register(actions) -> dict` that returns per-verdict counts and the list of actions needing approval.

**Example**
```python
classify_action({"verb": "describe", "resource_type": "vm"})                     # 'read_only'
classify_action({"verb": "stop", "resource_type": "gpu_cluster"})               # 'unknown'
classify_action({"verb": "tag", "resource_type": "disk", "hint": "read_only"})  # 'reversible_write'
decide_policy("destructive", generate_only=False)                               # 'block_live'
```

**Constraints / hints**
- No LLM. Verbs and types are compared case-insensitively.
- Represent the escalation order as a list or dict of ranks; take the `max`.
- Test the "hint tries to downgrade" case explicitly.

## Part 3: Book-Inspired Exercises

### E1. One Word, Three Meanings
**Inspired by:** Eric Evans, *Domain-Driven Design*, Chapter 2 "Communication and the Use of Language"
In an invoice-extraction team, the word "processed" is used by the product owner to mean "posted to the ledger", by the engineers to mean "the pipeline ran", and by finance to mean "approved for payment". Write a short glossary (five to seven terms) that replaces "processed" with precise outcome names your code, reports and alerts can share. For each term, give a one-line definition and one example of a status-API field or alert that would use it.

### E2. Should This Even Use ML?
**Inspired by:** Chip Huyen, *Designing Machine Learning Systems*, Chapter 1 "Overview of Machine Learning Systems" (when to use ML)
Take three candidate tasks: (a) validating that an IBAN has the right checksum, (b) routing support emails to one of 12 teams, (c) converting a spreadsheet's dates to ISO format. For each, decide whether it needs an LLM, a classic rule, or both, and justify using the determinism-map question "can rules, lookups or templates do it?" Name the verifier you would use for each.

### E3. Success Criteria as Objectives
**Inspired by:** Betsy Beyer et al. (eds.), *Site Reliability Engineering* (Google), Chapter 4 "Service Level Objectives"
Translate your capstone's three binary success criteria into indicator/objective pairs. For each criterion, define the indicator (what you count), the objective (the target over your labelled example set, e.g., "≥ 9 of 10 examples"), and what happens when the objective is missed (block release, warn, or ignore). Explain why a binary criterion is easier to turn into an indicator than a 1–10 score.

### E4. Faults Versus Failures in Your Domain
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 1 "Reliable, Scalable, and Maintainable Applications"
For the infrastructure-as-code canvas (requirements → Terraform), list three *faults* (something going wrong inside a component, e.g., the LLM inventing a resource argument) and the *failure* each could cause for the user if nothing catches it. For each, name the canvas row (verifier, ground truth or risk) that provides the defence.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | B | The Verifiers row lists deterministic checkers such as compilers, parsers, schema validators and test suites. |
| 2 | D | Execution plus comparison with expected results is an executable, deterministic check; the others are subjective or measure surface form. |
| 3 | A | Autonomy is safe only when a repair loop has a real signal; strong, cheap verifiers provide it (Topic 13.3). |
| 4 | C | "Valid" is not "faithful"; the ground-truth row defines what must be preserved and how to measure it (Topic 13.4, CN09). |
| 5 | B | The change can be undone within a defined window, so it is a reversible write. |
| 6 | A | The chapter says to treat "unknown" like "destructive". |
| 7 | D | Deletions are irreversible, so generate-only planning, per-batch approval and keeping unknown types is the recommended policy (Design problem 13.2). |
| 8 | C | Free prose has no grammar or schema, so validity is subjective (Topic 13.2). |
| 9 | A | A standard library parser handles a fixed format perfectly; no language judgement is needed. |
| 10 | B | Use autonomy only where the next step can't be known in advance (Topic 13.5). |
| 11 | D | Inputs from a public inbox could be hostile; untrusted inputs need validation and injection defences (Topic 13.1). |
| 12 | C | Topic 13.8 asks for three to five binary criteria and a small labelled set, which later become evals. |
| 13 | B | Shared, precise names make reports, tests and alerts straightforward (Topic 13.7). |
| 14 | A | GET is read-only unless the path contains a destructive keyword; "purge" is in the path. |
| 15 | C | ALG06: a contradicting hint escalates to destructive and never downgrades. |
| 16 | D | CN06 says the inputs were messy (spreadsheets, PDFs) and ground truth itself was messy free text. |
| 17 | B | Compilation proves syntax and types, not meaning; a project can compile and be useless (CN09). |
| 18 | A | Topic 13.4 names preserved, repaired, dropped and invented. |
| 19 | C | Team B lacks a verifier; binary checks plus a validated judge rubric create one (Design problem 13.1). |
| 20 | D | Ground truth is the source the output must stay faithful to: the invoice values themselves, labelled for measurement. |

### P1 solution
```pseudocode
KEYS = [inputs, output_contract, verifiers, ground_truth, determinism_map, risk, vocabulary, success_criteria]

function lint_canvas(canvas):
    issues = []
    for key in KEYS:
        if key not in canvas: issues.append("missing:" + key); continue
        value = canvas[key]
        if value is empty (None, "", whitespace-only string, empty list):
            issues.append("empty:" + key); continue
        if value is a string and any(phrase in lower(value) for phrase in VAGUE):
            issues.append("vague:" + key)
        if key == verifiers:
            concrete = any(word in lower(item) for item in value for word in CONCRETE)
            explicit_none = value == ["none"] and ("generate-only" in lower(canvas.risk) or "approval" in lower(canvas.risk))
            if not (concrete or explicit_none): issues.append("weak_verifiers")
        if key == determinism_map:
            if len(value) < 6: issues.append("short_map")
            for (name, kind) in value:
                if kind not in {code, llm, autonomous}: issues.append("bad_kind:" + name)
        if key == success_criteria:
            if not 3 <= len(value) <= 5: issues.append("criteria_count")
            for i, c in enumerate(value):
                if first word of lower(c) not in BINARY_VERBS: issues.append("non_binary:" + i)
    return issues
```
**Edge cases:** `risk` missing while `verifiers == ["none"]` (treat as empty string); criteria with leading whitespace; a determinism map with exactly 6 steps (passes). **Common mistakes:** running the vague check on lists by `str(list)`; treating `["none"]` as automatically acceptable without checking the risk row; non-deterministic issue order from iterating a set.

### P2 solution
```pseudocode
RANK = {read_only: 0, reversible_write: 1, unknown: 2, destructive: 3}

function classify_action(action):
    verb = lower(action.verb); rtype = lower(action.resource_type)
    if verb in {list, describe, get}: verdict = read_only
    elif verb in {tag, stop, snapshot, scale}: verdict = reversible_write
    elif verb in {delete, terminate, purge}: verdict = destructive
    else: verdict = unknown
    if rtype not in KNOWN_TYPES and verdict != read_only:
        verdict = max_by_rank(verdict, unknown)        # destructive stays destructive
    if action.hint in RANK:
        verdict = max_by_rank(verdict, action.hint)    # escalate only
    return verdict

function decide_policy(verdict, generate_only=True, approved=False):
    if generate_only: return generate_only
    if verdict == read_only: return allow_live
    if verdict == reversible_write: return allow_dry_run
    return allow_live if approved else block_live

function risk_register(actions):
    counts = zero for each verdict; needs_approval = []
    for a in actions:
        v = classify_action(a); counts[v] += 1
        if v in {destructive, unknown}: needs_approval.append(a)
    return {counts, needs_approval}
```
**Edge cases:** `delete` on an unknown resource type must stay `destructive`, not drop to `unknown`; an unrecognised hint string is ignored; uppercase verbs. **Common mistakes:** letting a `read_only` hint overwrite a stronger verdict; returning `allow_live` for `unknown` because it is "not known to be destructive"; forgetting the global `generate_only` lock.

### E1 solution
A good glossary separates pipeline, quality and business states, for example: `RUN_COMPLETED` (pipeline finished, regardless of quality), `EXTRACTED` (all required fields found deterministically), `INFERRED` (some fields filled by the LLM and confirmed by a rule), `NEEDS_REVIEW` (blocking fields missing; routed to quarantine), `POSTED` (written to the ledger), `APPROVED_FOR_PAYMENT` (finance sign-off). Each term maps to a field such as `status`, `quality` or `posting_state`, and alerts can then say "NEEDS_REVIEW rate > 20% in 1 h" instead of the ambiguous "processing failed".

### E2 solution
(a) IBAN checksum: a pure rule (the mod-97 check); no LLM; the verifier is the checksum itself. (c) Date conversion: a deterministic parser with a list of accepted formats; the verifier is a round-trip parse; an LLM gap-filler only for odd phrasing, if at all. (b) Email routing: genuine language judgement, so an LLM (or classifier) is justified, constrained to choosing one of 12 labels; the verifier is a labelled example set plus a check that the output is one of the allowed labels. The pattern: use rules wherever the answer is well defined, and use an LLM only where the input is messy language.

### E3 solution
Example: criterion "has a non-empty supplier id" → indicator: share of examples whose output has a non-empty, valid supplier id → objective: 10/10 → missed: block release. Criterion "total matches sum of lines" → objective ≥ 9/10 → missed: block. Criterion "is posted to the correct period" → objective ≥ 9/10 → missed: warn and investigate. A binary check gives a countable event (pass/fail per example), so the indicator is a simple ratio; a 1–10 score needs a threshold and calibration before it can become an objective, and different raters disagree.

### E4 solution
Faults → failures → defence: (1) the LLM invents a resource argument → `terraform plan` fails or, worse, an unexpected resource is created → verifier row (`terraform validate`/`plan`). (2) The requirement text is misread, e.g., the wrong region → infrastructure deploys in the wrong place → ground-truth row (labelled requirement/expected-plan pairs). (3) The generated plan includes a destroy action → data loss → risk row (generate-only by default, human approval for any plan containing destroys). The point is that each fault needs a named defence before it becomes a user-visible failure.
