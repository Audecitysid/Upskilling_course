# Part D: Production Agent Pipelines (Chapters 14–20)

> **How Part D works.** You now know the agentic building blocks. Part D teaches how real teams assemble them into **reliable production systems**, using patterns from three real agents. Their algorithms are described in anonymized **Algorithm Notes (ALG)**, and their design stories in **Case Notes (CN)**. Both live in [additional_notes_and_case_studies](../additional_notes_and_case_studies/README.md).
> - Many labs **use an ALG note as the specification**: you implement the algorithm on your own framework (Lab 12) in your own domain.
> - The CN notes appear in each chapter's 📝 Review, as discussion.
> - Labs are **track-based**: choose Python, JSON/schema, SQL or Java as your verifier track where relevant. No lab needs test-automation or Java skills.
>
> Times (⏱) appear only on workshops and quizzes.

---

## Chapter 14: Async Jobs, Task Lifecycle and Durable Execution

**Why this chapter matters.** In Lab 3, background work ran in a thread inside the web process. If the process restarts, that work disappears. With two server replicas, a status request might reach the wrong one. Production agents run for minutes, and they must survive restarts, scale across workers, and report honest status.

**By the end you can:**
- explain the failure modes of in-process background threads;
- move work onto a **durable queue** (Celery or RQ) with the database as the single source of truth;
- model task states, including **degraded**, and parent/child task lineage;
- implement crash recovery: heartbeats, orphan sweeps and idempotent restarts;
- explain **durable execution** (Temporal, Azure Durable Functions, LangGraph checkpoints) and when it's worth it.

**Builds on:** Chapter 3 (task API) and Chapter 12 (framework).

### Topics

#### 14.1 Why in-process threads fail in production
A background thread lives and dies with its web process:
- a deployment or crash kills running tasks, and they stay "running" forever;
- multiple replicas each keep a private in-memory state;
- there's no back-pressure (100 uploads start 100 threads), no retries and no cancellation.
- 📂 Preview: [CN07, Three agents, three persistence strategies](../additional_notes_and_case_studies/CN07_three_persistence_strategies.md)

#### 14.2 Job queues
- A **producer** (your API) puts a job message on a **broker** (Redis or RabbitMQ).
- **Workers** in separate processes take jobs, run them and update the database.
- Retries, time limits and concurrency are configured, not hand-coded.
- 📘 Video: Code Goat, *FastAPI Background Jobs from Base to Production with Celery, Redis & Docker* (second half): https://www.youtube.com/watch?v=V9z13NUJDhs
- 📘 Video: *Background Tasks with FastAPI and Celery + Redis* (FastAPI Beyond CRUD, Part 20; includes Flower monitoring): https://www.youtube.com/watch?v=eAHAKowv6hk
- 📘 Celery, *First Steps with Celery*: https://docs.celeryq.dev/en/stable/getting-started/first-steps-with-celery.html
- 📘 RQ (simpler alternative): https://python-rq.org/

#### 14.3 Status model and the database as the source of truth
States: `pending → running → completed | failed | degraded`, with timestamps, progress, the current stage, an error and a `quality` field. Only the database answers status requests. In-memory copies are caches at best.

#### 14.4 Parent and child tasks
An orchestrator may start sub-tasks (e.g., a "generate test cases" child). Store `parent_task_id`. Define how a child failure affects the parent's status, and show the lineage in the status API.

#### 14.5 Crash recovery
Recovery has three parts:
- Workers write a **heartbeat** (`last_seen_at`).
- A **sweeper** marks tasks with stale heartbeats as `failed` ("worker lost") or re-queues them.
- Stages are **idempotent**: if a stage's artifact already exists and is valid, a restarted task skips that stage.

#### 14.6 Durable execution
Engines such as Temporal, Azure Durable Functions or LangGraph with a checkpointer record each step. After a crash, a workflow **resumes where it stopped**. They pay off for long, multi-step, expensive workflows.
- 📘 Temporal docs (concepts: workflows, activities, durable execution): https://docs.temporal.io/
- 📘 Azure Durable Functions overview: https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-overview
- 📘 LangGraph, *Persistence*: https://langchain-ai.github.io/langgraph/concepts/persistence/

#### 14.7 Designing under constraints
Sometimes you can't create the "right" table or service, because of quotas or approvals. A workaround such as reusing a table with a marker prefix can ship. But document it and plan the migration.
- 📂 [CN07](../additional_notes_and_case_studies/CN07_three_persistence_strategies.md) ("The borrowed table workaround")

### 🛠 Workshop
- **TestDriven.io, *Asynchronous Tasks with FastAPI and Celery*** (follow along with Docker Compose): https://testdriven.io/blog/fastapi-and-celery/. ⏱ ≈ 2.5 h
- **Temporal, *Temporal 101 with Python*** (free): https://learn.temporal.io/courses/. ⏱ ≈ 2 h. Optional, but recommended if your capstone has long workflows.

### 🧪 Lab 14: "Survive the Restart"

**Scenario.** Your mini-forge pipelines currently run in web-process threads. Make them production-grade.

**Tasks**
1. Move pipeline execution to **Celery or RQ workers**, with Redis in Docker Compose. The API only enqueues.
2. Make the database the only status source. Add `quality`, `heartbeat_at`, `parent_task_id` and `attempt`.
3. Write a heartbeat from the runtime's stage events. Add a **sweeper** (a periodic job) that marks tasks as `failed` with the reason `worker_lost` when the heartbeat is older than 2 minutes.
4. Make stages idempotent: on a re-run, skip any stage whose artifact exists and validates.
5. Add `POST /tasks/{id}/retry`. It re-queues a failed task and resumes from the first incomplete stage.
6. **Chaos test:** kill the worker container during stage 3. Show:
   - the sweeper marking the task;
   - the retry resuming from stage 3;
   - the final output matching a clean run.

**Expected deliverables**
```
durable_forge/
├─ docker-compose.yml   (api, worker, redis, db)
├─ app/... worker/... sweeper.py
├─ CHAOS_TEST.md        # chaos commands, timestamps, log excerpts + a comparison table: in-process vs durable (restart-safe? multi-worker? cancel? retry?)
└─ tests/
```

**Acceptance criteria**
- [ ] The API process holds no task state in memory.
- [ ] Killing a worker never leaves a task "running" for more than about 3 minutes.
- [ ] A retried task resumes from the first incomplete stage (shown by the stage timings).
- [ ] With two workers, a task is executed by exactly one of them.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Status reads come only from the database.`
- `L2. Stage skipping is based on validated artifacts, not on a flag that could be stale.`
- `L3. Sweeper logic is a pure function of (now, heartbeat_at, status) and is unit-tested.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Exercism | Circular Buffer: https://exercism.org/tracks/python/exercises/circular-buffer | Bounded queues and overflow rules |
| Exercism | Bank Account: https://exercism.org/tracks/python/exercises/bank-account | Consistent state under concurrency, open/closed status |
| Real Python | *Python Concurrency* quiz: https://realpython.com/quizzes/python-concurrency/ | Choosing threads, processes or async |
| Real Python | *Python Threading* quiz: https://realpython.com/quizzes/python-threading/ | Thread lifecycle |

**Design problem 14.1: what the user sees.**
- **Scenario:** a 12-minute pipeline is at minute 7 when the server is redeployed. Consider three designs:
  - (A) a thread plus in-memory status;
  - (B) a thread plus database status;
  - (C) a queue worker plus database status, heartbeat and sweeper.
- **Your task:** for each design, describe exactly what the user's status poll returns at minute 8, at minute 15 and at minute 60.
- **A good answer:**
  - (A) returns a 404, or a stale state that was lost;
  - (B) says "running" forever;
  - (C) says "running", then `failed: worker_lost` after the sweep, and can then be retried and resumed.

### 📝 Review
- [ ] I can list four failure modes of in-process background work.
- [ ] I can explain heartbeat plus sweeper plus idempotent stages.
- [ ] I know when durable execution is worth adopting.
- 📂 **Discussion:** [CN07, Three agents, three persistence strategies](../additional_notes_and_case_studies/CN07_three_persistence_strategies.md). Which design would you choose for each agent, and why?

### ✅ Quiz
- Course assessment, Chapter 14: [quiz, coding problems and book exercises](../assessments/ch14_async_durable_jobs.md), with answers at the end of the file. ⏱ 20 min

---

## Chapter 15: Deterministic-First, LLM-Second Design

**Why this chapter matters.** This is the single biggest reason the case-study agents worked. Code is fast, cheap, repeatable and testable. LLMs are slow, costly and variable. Production pipelines **solve as much as possible deterministically** and call the LLM only for narrow, well-defined roles, each with a fallback.

**By the end you can:**
- design **tiered extraction**: deterministic tier 1, then an LLM tier 2 only when tier 1 misses;
- use the LLM in four narrow roles: **gap-filler, tie-breaker, polisher and repairer**;
- make the LLM choose between valid options instead of producing open-ended answers;
- record **provenance** (which tier or rule produced each value) and **confidence**;
- design a resolution taxonomy and a **quarantine** route for blocking cases;
- measure LLM calls avoided, and the cost and quality per tier.

**Builds on:** Chapters 4, 7 and 13.

### Topics

#### 15.1 Why deterministic first
Every value a rule can produce is free, instant and identical on every run. When you reach for an LLM, keep its role small, so that a failure has a small blast radius and a clear fallback.
- 📘 Google, *Rules of Machine Learning*, Rules #1–#4: https://developers.google.com/machine-learning/guides/rules-of-ml
- 📘 *12-Factor Agents*, "Small, Focused Agents" and "Own your control flow": https://github.com/humanlayer/12-factor-agents

#### 15.2 Tiered extraction
- Tier 1: aliases, regexes and fuzzy matching, with thresholds.
- Tier 2: the LLM, triggered *only* when tier 1 fails to cover the required fields.

Always keep the raw input next to the normalized output.
- 📂 [ALG02, Tiered spreadsheet header detection and column mapping](../additional_notes_and_case_studies/ALG02_tiered_column_mapper.md)
- 📘 RapidFuzz (fast fuzzy matching): https://github.com/rapidfuzz/RapidFuzz

#### 15.3 The LLM as tie-breaker
Score candidates deterministically, with thresholds for *matched*, *ambiguous* and *unresolved*. Ask the LLM **only** about ambiguous cases, as a multiple-choice question, and validate that its answer is one of the options.
- 📂 [ALG03, Contract grounding: scoring, verdicts and the LLM tie-breaker](../additional_notes_and_case_studies/ALG03_contract_grounding_scoring.md)

#### 15.4 The LLM as gap-filler and enricher
Parse deterministically first. Let the LLM fill only the missing fields, and **deterministic values win on merge**. Values the code already trusts can never be overridden. A disagreement becomes a warning.
- 📂 [ALG01, Layered anchor scanner](../additional_notes_and_case_studies/ALG01_layered_pdf_anchor_scanner.md) (section "Per-operation enrichment")

#### 15.5 The LLM as repairer, with a precedence ladder
Order the sources of a value from most to least trusted. Try deterministic repair before LLM repair, and record which rung was used.
- 📂 [ALG04, Payload precedence ladder and deterministic JSON repair](../additional_notes_and_case_studies/ALG04_payload_precedence_ladder.md)

#### 15.6 The LLM as polisher, and templates over generation
Let the LLM improve *cosmetic* text (titles, descriptions) and never logic. When the structure of an output is known, **render it from templates**.
- 📂 [ALG07, Clustering similar cases into parameterized scenarios](../additional_notes_and_case_studies/ALG07_scenario_outline_clustering.md) (section "Optional LLM polish")
- 📘 Jinja templates: https://jinja.palletsprojects.com/

#### 15.7 Resolution taxonomies and quarantine
Give every value a status (`RESOLVED`, `INFERRED`, `DEFAULTED`, `UNRESOLVED_SAFE` or `UNRESOLVED_BLOCKING`) and a reason. Route blocking cases to a **quarantine** output that stays visible but can't break the main output.
- 📂 [ALG05, Slot resolution taxonomy and the quarantine route](../additional_notes_and_case_studies/ALG05_slot_resolution_taxonomy.md)

#### 15.8 Graceful degradation
With the LLM unavailable, the whole pipeline must still run and produce a lower-coverage result plus an honest report.
- 📂 [CN02, Making LLM JSON trustworthy](../additional_notes_and_case_studies/CN02_trustworthy_llm_json.md) ("Lazy LLM initialization")

### 🛠 Workshop
- **Course notebook "Column Mapper in Three Tiers"** *(coming soon — see [notebooks/README.md](../notebooks/README.md))*: using the Abt-Buy CSVs with the columns renamed and title rows added (see [datasets guide](../guides/datasets.md#abt-buy-lab-15)), map messy headers to a canonical schema. Use aliases first, then RapidFuzz, then an LLM fallback, and log which tier resolved each column. ⏱ ≈ 1.5 h
- **Read and annotate [ALG03](../additional_notes_and_case_studies/ALG03_contract_grounding_scoring.md).** Hand-score five example matches on paper before coding. ⏱ ≈ 45 min

### 🧪 Lab 15: "Tiered Extractor and Matcher" (spec: ALG02 + ALG03 + ALG05)

**Scenario.** A retailer receives 200 product listings from a supplier (the "requests") and must match each one to its own catalogue (the "operations"). The supplier's spreadsheet has inconsistent headers and junk rows, and the product names differ ("Sony Bravia 40in LCD" vs "SONY KDL-40V5100 40 BRAVIA LCD HDTV").

**You start with:** the public **Abt-Buy** entity-resolution benchmark. Use 200 Abt rows (with messy headers) as the requests and the full Buy table as the catalogue. The benchmark's perfect-mapping file gives you the labels. See [datasets guide](../guides/datasets.md#abt-buy-lab-15).

**Tasks**
1. **Header mapping (ALG02).**
   - Detect the header row, then map columns by alias first and fuzzy matching (≥ 0.82) second.
   - Use the LLM tier only when required fields are missing.
   - Keep a verbatim copy of every cell.
2. **Matching (ALG03, adapted to products).**
   - Score each request against the catalogue candidates using deterministic features: model-number exact match, token overlap, fuzzy name ratio and price proximity.
   - Block candidates first (e.g., by brand or shared tokens) so you don't score all pairs.
   - Apply an accept threshold and an ambiguity margin. Start from 0.75 and 0.10, then tune them on the first 50 rows.
   - Use the LLM tie-breaker **only** for ambiguous cases, and validate its answer.
3. **Resolution (ALG05).**
   - Assign a status per required field (name, price, manufacturer).
   - Write blocking rows to `quarantine.jsonl` with their reasons.
4. **Measure.**
   - Precision and recall against the perfect mapping.
   - LLM calls per tier.
   - Calls avoided compared with an "LLM-only" baseline that you also write: it sends every pair to the model, so run it on 30 rows only.
   - A confusion table of verdicts.

**Expected deliverables**
```
tiered/
├─ tiered/{header_mapper.py, matcher.py, tiebreaker.py, resolver.py}
├─ out/{mapped.jsonl, matches.jsonl, quarantine.jsonl, verbatim.jsonl}
├─ eval.py  REPORT.md   # accuracy, calls per tier, confusion table, cost comparison
└─ tests/
```

**Acceptance criteria**
- [ ] The tie-breaker is called **only** for `ambiguous` verdicts, and a test asserts it.
- [ ] An invalid tie-breaker answer (an out-of-range index) leaves the deterministic verdict in place.
- [ ] Every output value has a `source`/`tier` and a `status`.
- [ ] `REPORT.md` shows the LLM calls per row for your pipeline and for the LLM-only baseline, and compares precision and recall on the same 30 rows.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Thresholds are named constants, not magic numbers in code.`
- `L2. Deterministic values cannot be overwritten by LLM output.`
- `L3. Quarantined rows carry a machine-readable reason.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Exercism | Acronym: https://exercism.org/tracks/python/exercises/acronym | Normalising text before matching |
| Exercism | Word Count: https://exercism.org/tracks/python/exercises/word-count | Tokenisation rules |
| Codewars | Help the bookseller!: https://www.codewars.com/kata/54dc6f5a224c26032800005c | Grouping records by key (record-linkage basics) |
| HackerRank | Find a string: https://www.hackerrank.com/challenges/find-a-string/problem | Substring matching |
| Self-built | Implement Levenshtein distance from scratch, then compare it with `rapidfuzz.distance.Levenshtein` on 20 pairs | The maths behind fuzzy thresholds |
| Exercism | Pretty Leaflet: https://exercism.org/tracks/python/exercises/pretty-leaflet | Template-style rendering |

**Design problem 15.1: where should the LLM go?**
- **Scenario:** a pipeline converts customer orders (emails) into ERP entries. Each email needs:
  - customer id (usually in the signature);
  - product codes (sometimes misspelled);
  - quantities;
  - a delivery date ("next Friday");
  - special instructions (free text).
- **Your task:** for each field, choose deterministic, LLM gap-filler, LLM tie-breaker or LLM polisher. Specify the fallback and the status taxonomy.
- **A good answer:**
  - customer id and quantities are regex extractions with a gap-filler;
  - product codes use fuzzy matching against the catalogue plus a tie-breaker;
  - the date is a deterministic parser with a gap-filler for unusual phrasing;
  - instructions are passed through verbatim;
  - a missing customer id is `UNRESOLVED_BLOCKING` and goes to quarantine.

### 📝 Review
- [ ] I can name the four narrow LLM roles, with an example and a risk for each.
- [ ] I can design a precedence ladder with provenance.
- [ ] I can explain why the tie-breaker returns an index instead of free text.
- 📂 **Discussion:** [CN08, Where the LLM is (and isn't) called](../additional_notes_and_case_studies/CN08_where_the_llm_is_called.md). Produce the same table for your Lab 15 pipeline.

### ✅ Quiz
- Course assessment, Chapter 15: [quiz, coding problems and book exercises](../assessments/ch15_deterministic_first.md), with answers at the end of the file. A typical question: "which LLM role is this?" ⏱ 20 min

---

## Chapter 16: Staged Pipelines and Intermediate Artifacts

**Why this chapter matters.** The case-study pipelines have up to 18 stages. They are debuggable because every stage writes **versioned intermediate files**. Those files let you replay a run, compare two runs, audit fidelity and hand data between agents. This chapter also confronts the danger of "never fail": a run can *deliver* while being *useless*.

**By the end you can:**
- design artifact envelopes with schema versions, and use artifacts to replay, diff and bisect runs;
- use artifacts as **contracts between stages and agents**;
- keep **three lanes of truth** (normalized data, raw evidence, reference contract) and audit them against each other;
- implement a never-fail runtime **plus** quality gates and honest reporting;
- compute a **signal-preservation** metric.

**Builds on:** Chapter 12 (mini-forge), Chapter 15.

### Topics

#### 16.1 Pipelines as a sequence of contracts
Each stage declares its inputs and outputs, and downstream stages depend only on the declared artifacts. Changing a stage is safe as long as its contract holds.
- 📂 [CN13, Eighteen stages, one rule](../additional_notes_and_case_studies/CN13_eighteen_stages_one_rule.md) ("Stage map with artifacts")

#### 16.2 Envelopes and schema evolution
Every artifact records the stage, artifact name, schema version, task id, timestamp and payload. Readers check the version. When a schema changes, bump the version and keep readers tolerant of extra fields.
- 📘 Martin Fowler, *Tolerant Reader*: https://martinfowler.com/bliki/TolerantReader.html
- 📘 JSON Schema, *Getting started step by step*: https://json-schema.org/learn/getting-started-step-by-step

#### 16.3 Artifacts for debugging
With saved artifacts you can:
- **replay** from stage N after a fix;
- **diff** two runs to find where they diverged;
- **bisect** a regression across pipeline versions.

#### 16.4 Verbatim capture and the three lanes
Normalization loses information. Keep a lossless copy of the raw input (verbatim) and the reference contract alongside the normalized data, so later stages can recover what was lost and auditors can compare.

#### 16.5 Never-fail, but always honest
A never-fail runtime always delivers something. Pair it with:
- a **quality verdict**;
- **gates**, e.g. "0 items extracted from N input rows → degraded";
- a reviewer-facing **warnings report**.

The status API must show quality, not just completion.
- 📂 [ALG15, Never-fail pipeline runtime](../additional_notes_and_case_studies/ALG15_never_fail_pipeline_runtime.md) (sections 6–7: packaging decisions and the reviewer report)
- 📘 Google SRE Book, *Addressing Cascading Failures* (graceful degradation): https://sre.google/sre-book/addressing-cascading-failures/

#### 16.6 Measuring fidelity
Classify every record as preserved, repaired, dropped or quarantined against the ground truth, and report the preservation rate.
- 📂 [ALG09, Signal-preservation audit and metric](../additional_notes_and_case_studies/ALG09_signal_preservation_metric.md). Note its "caveat" section: the real metric had a bug.

#### 16.7 Retention
Intermediate files grow quickly. Define retention: delete them after N days, keep the reports longer, and sweep stale directories.

### 🛠 Workshop
- **JSON Schema tutorial** (link above), then validate your mini-forge artifacts with `jsonschema`: https://python-jsonschema.readthedocs.io/. ⏱ ≈ 1.5 h
- **Course notebook "Replay from Stage N"** *(coming soon — see [notebooks/README.md](../notebooks/README.md))*: load the artifacts from a failed run, patch one stage, re-run downstream only, and diff the outputs. ⏱ ≈ 1 h

### 🧪 Lab 16: "Honest Pipeline" (spec: ALG15 sections 4–7 + ALG09)

**Scenario.** Upgrade mini-forge so that no degraded run can look like a success.

**Tasks**
1. Add JSON Schemas for every artifact. Validate on write and on read.
2. Add `diff_runs(task_a, task_b)`. It reports, per stage, whether the artifacts are identical, changed or missing.
3. Add a verbatim lane to Example A (the CSV cleaner): store every raw cell.
4. Implement the **preservation audit**: per record, `preserved`, `repaired`, `dropped` or `quarantined`, plus the overall rate. Fix the caveat from ALG09: `repaired` must mean "the value differs from the original".
5. Add **quality gates**:
   - zero records out while there were records in → `degraded`;
   - preservation rate below 0.5 → `degraded`.

   Expose `quality` and the reasons in the status API.
6. Generate `warnings.md` for reviewers: quality verdict, preservation rate, quarantined items, per-stage warnings and artifact pointers.
7. **Reproduce CN09:** feed an input that makes stage 1 extract nothing. Show that the run is delivered but marked `degraded`, with a clear reason.

**Expected deliverables**
```
mini_forge/ (updated)
├─ schemas/*.json
├─ mini_forge/{audit.py, gates.py, report.py, diff.py}
├─ examples/csv_cleaner/ (with verbatim lane)
└─ CN09_REPRODUCTION.md
```

**Acceptance criteria**
- [ ] A wrong-schema artifact fails loudly on read.
- [ ] The CN09 reproduction shows `delivered = true`, `quality = degraded` and a human-readable reason in the status API.
- [ ] The preservation audit has unit tests, including "same value → preserved, not repaired".
- [ ] `warnings.md` lists the quality verdict first.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Quality gates are data-driven rules, each with a reason string.`
- `L2. Metric definitions match their documentation (tested).`
- `L3. The status API exposes quality and reasons, not only the zip.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Exercism | Tree Building: https://exercism.org/tracks/python/exercises/tree-building | Validating structure from flat records and failing loudly on bad input |
| Exercism | Dot DSL: https://exercism.org/tracks/python/exercises/dot-dsl | Representing and validating structured descriptions |
| Advent of Code | 2022 Day 13 "Distress Signal": https://adventofcode.com/2022/day/13 | Parsing and comparing nested structures (diffing artifacts) |
| Real Python | *Working With JSON Data* quiz: https://realpython.com/quizzes/python-json/ | JSON details |

**Design problem 16.1: post-mortem.**
- **Scenario:** read [CN09](../additional_notes_and_case_studies/CN09_it_compiled_but_useless.md).
- **Your task:**
  1. Identify the root-cause stage and explain why the run still reported success.
  2. Write the exact status-API JSON the user *should* have received.
  3. Propose two gates and one alert that would have caught it within an hour.
- **A good answer:**
  - the root cause is the document parser (0 operations found);
  - `success = true` only meant "delivered";
  - a gate on `operations == 0 and rows > 0`, plus a preservation-rate gate;
  - an alert on the degraded-run rate.

### 📝 Review
- [ ] I can list five uses of intermediate artifacts.
- [ ] I can explain "never fail" vs "always tell the truth".
- [ ] My pipeline reports `delivered` and `quality` separately.
- 📂 **Discussion:** [CN15, Cross-stage inconsistencies](../additional_notes_and_case_studies/CN15_cross_stage_inconsistencies.md), rows 1–3. Which contract test would you write first?

### ✅ Quiz
- Course assessment, Chapter 16: [quiz, coding problems and book exercises](../assessments/ch16_staged_pipelines_artifacts.md), with answers at the end of the file. ⏱ 20 min

---

## Chapter 17: Generation and Verification Loops

**Why this chapter matters.** Agents that generate code, configuration or queries are only useful if the output **passes a real verifier**. This chapter turns the reflection pattern (Chapter 7) into production engineering:
- static checks before the expensive verifier;
- remote verification as a tool;
- an LLM repair loop with **guards** that make it safe.

**By the end you can:**
- choose between templates, constrained generation and free generation;
- write fast **static checks** (cross-reference and binding checks, import audits, literal validation);
- parse generated code with an AST so that downstream tools can consume it;
- implement a **guarded repair loop** (ALG10) and explain the failure each guard prevents;
- separate infrastructure failures from code failures.

**Builds on:** Chapters 7, 11 (verifier MCP), 15 and 16.

### Topics

#### 17.1 How much to generate
- **Templates** for known structure.
- **Constrained generation** (schema, allowed APIs) for semi-known structure.
- **Free generation** only where unavoidable, and always followed by verification.

#### 17.2 Static checks first
Cheap checks pinpoint the exact broken line in milliseconds:
- does every reference resolve to exactly one definition?
- are the imports valid?
- are there empty or placeholder literals?
- 📂 [ALG08, Static step-binding verifier](../additional_notes_and_case_studies/ALG08_step_binding_verifier.md): the "reference A resolves to exactly one definition in B" pattern.

#### 17.3 Parsing generated code
Use `ast` (Python) or tree-sitter (any language) to check that generated code is well-formed and to extract its structure for indexes. If a file fails to parse, report it loudly. Don't silently skip it.
- 📘 Python `ast` module: https://docs.python.org/3/library/ast.html
- 📘 tree-sitter: https://tree-sitter.github.io/tree-sitter/

#### 17.4 Remote verification
Run compilers or tests in an isolated build service, called through a tool (MCP): upload → submit → poll with backoff → parse diagnostics. If there's a transport error and no diagnostics, stop. Never "repair" an infrastructure failure.
- 📂 [CN05, Compiling through a remote build server](../additional_notes_and_case_studies/CN05_compiling_through_mcp.md)

#### 17.5 The guarded repair loop
The guards:
- max rounds;
- a wall-clock cap;
- a **freeze list** (files the LLM may never edit);
- an inside-project path check;
- **snapshot and rollback** when the error count doesn't strictly decrease;
- an **authority block** in the prompt listing what really exists;
- **no test deletion**.
- 📂 [ALG10, Guarded compile-and-repair loop](../additional_notes_and_case_studies/ALG10_guarded_repair_loop.md). **This is the lab specification.**
- 📂 [CN10, Freeze lists and rollbacks](../additional_notes_and_case_studies/CN10_freeze_lists_and_rollbacks.md)

#### 17.6 How coding agents do it
Coding agents such as SWE-agent, Claude Code and OpenHands use the same edit → run → observe → repair loops, with designed "agent–computer interfaces".
- 📘 Video: Stanford Online, *How Coding Agents Work: SWE-agent & Claude Code* (CS329Z, John Yang): https://www.youtube.com/watch?v=kx6314HoVPI
- 📘 SWE-agent: https://github.com/SWE-agent/SWE-agent
- 📘 Aider, *Linting and testing* (automatic fix after edits): https://aider.chat/docs/usage/lint-test.html
- 📘 Paper: *AlphaCodium: Flow Engineering*: https://arxiv.org/abs/2401.08500
- 📘 Playlist: AI Engineer World's Fair 2025, *SWE Agents* track: https://www.youtube.com/playlist?list=PLcfpQ4tk2k0UwfWS-f6KDInzHc3um4naZ

#### 17.7 Error classification to route fixes
When different components own different errors, classify each error first: which component should be fixed? Use an LLM with a strict contract **and** a deterministic fallback.
- 📂 [ALG13, Supervisor router and error classification](../additional_notes_and_case_studies/ALG13_supervisor_router.md) (section "Error classification")

### 🛠 Workshop
- **Course notebook "Repair Loop with Guards"** *(coming soon — see [notebooks/README.md](../notebooks/README.md))*: generate a Python module from a spec, run `mypy` and `pytest`, then repair. Add the guards one at a time and watch each failure mode disappear. ⏱ ≈ 2 h
- **Stanford CS329Z lecture** (above), with notes on the agent–computer interface. ⏱ ≈ 1.5 h

### 🧪 Lab 17: "Guarded Repair Loop" (spec: ALG10 + ALG08)

**Scenario.** Your pipeline generates artifacts that sometimes fail verification. Build the repair stage, and prove it can't cheat.

**Choose a track** (public data for each is in the [datasets guide](../guides/datasets.md)):
- (a) Python: `mypy` plus `pytest`, on generated helper functions for TinyDB (from Lab 11);
- (b) a JSON configuration: a real-world JSON Schema from **SchemaStore** (e.g., a CI workflow schema), plus a custom rules file;
- (c) SQL: SQLite `EXPLAIN` plus expected results, on your Lab 7 BIRD database;
- (d) Java: Maven `test-compile`.

**Tasks**
1. Use your Lab 11 verifier MCP server (or a local call) to verify. Parse the diagnostics into `{file, line, message}` and de-duplicate them.
2. Implement the loop with **all** the ALG10 guards. The parameters live in config: max rounds 3, wall-clock 600 s, and a freeze list.
3. Add the authority block: a list of the allowed functions or columns, taken from your index (Lab 11).
4. Implement the **no-deletion guard**: reject a repair that reduces the number of tests, rules or queries.
5. Implement a **cross-reference checker** (ALG08 pattern) that runs *before* the verifier.
6. **Adversarial test:** write a fake "cheating" LLM that tries each failure in CN10 in turn:
   - edits a frozen file;
   - writes outside the project;
   - oscillates between two errors;
   - deletes a test;
   - invents an API.

   Show that each attempt is blocked.
7. Save a per-round artifact: the diff, the error count before and after, and the guard decisions.

**Expected deliverables**
```
repair_loop/
├─ repair/{loop.py, guards.py, diagnostics.py, xref_check.py, config.yaml}
├─ tests/test_guards_adversarial.py   # one test per cheating strategy
└─ runs/<id>/round_N.json
```

**Acceptance criteria**
- [ ] All five cheating strategies are blocked, and each has a dedicated test.
- [ ] When errors don't decrease, the loop rolls back to the snapshot and stops.
- [ ] Infrastructure failures never trigger an LLM call.
- [ ] The cross-reference checker catches at least one broken reference before the verifier runs.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Every guard is enforced in code, not only stated in the prompt.`
- `L2. Rollback restores exact file bytes from the snapshot.`
- `L3. Round artifacts allow a reviewer to reconstruct what happened.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Exercism | SGF Parsing: https://exercism.org/tracks/python/exercises/sgf-parsing | Writing a parser for structured text |
| Codewars | Evaluate mathematical expression (stretch goal): https://www.codewars.com/kata/52a78825cdfc2cfc87000005 | A full parser and evaluator |
| HackerRank | Validating and Parsing Email Addresses: https://www.hackerrank.com/challenges/validating-named-email-addresses/problem | Strict validation |
| Exercism | Markdown: https://exercism.org/tracks/python/exercises/markdown | Refactoring safely under tests (what a repair loop should do) |
| GitHub | Gilded Rose Refactoring Kata: https://github.com/emilybache/GildedRose-Refactoring-Kata | Changing code without breaking behaviour |

**Design problem 17.1: the oscillating fixer.**
- **Scenario:** the repair log shows:
  - round 1 fixes an import and adds a type error;
  - round 2 fixes the type error and removes the import;
  - round 3 is identical to round 1.
- **Your task:** name the guard that stops this, write the exact rule as pseudocode, and suggest one prompt change that reduces it.
- **A good answer:**
  - the guard is "the error count must strictly decrease, otherwise roll back and stop", or detecting a repeated state hash;
  - the prompt change is to send all the errors for a file at once, plus the authority block.

### 📝 Review
- [ ] I can list the ALG10 guards and the failure each one prevents.
- [ ] I can explain why static checks run before the verifier.
- [ ] I know why infrastructure errors must not be "repaired".
- 📂 **Discussion:** [CN10, Freeze lists and rollbacks](../additional_notes_and_case_studies/CN10_freeze_lists_and_rollbacks.md). Which guard was still missing in the real system?

### ✅ Quiz
- Course assessment, Chapter 17: [quiz, coding problems and book exercises](../assessments/ch17_generation_verification_loops.md), with answers at the end of the file. ⏱ 20 min

---

## Chapter 18: Reference Architecture 1 — Evidence-to-Code Generator

*Pattern: messy evidence (web pages, screenshots, recordings) → code that follows strict conventions, e.g. page objects, UI components or API clients.*

**Why this chapter matters.** Many valuable agents turn **observations** into **code**. This chapter shows how one real generator handled very large inputs, multimodal evidence and strict naming and locator rules, and still produced code that other agents could parse.

**By the end you can:**
- normalize evidence into a **canonical graph** (pages, elements, transitions) while keeping the original sources;
- chunk large HTML **by structure** and merge per-chunk outputs deterministically;
- skip expensive planning when it isn't needed (conditional planning);
- use **vision as a second opinion**: gated by confidence, capped and reversible;
- run side tasks in background threads and drain them safely.

**Builds on:** Chapters 4 (chunking, images), 15, 16 and 17.

### Topics

#### 18.1 Problem shape and evidence bundles
A recorder captures each page's HTML plus a screenshot plus a journey log. Detect the bundle type and build a seed graph from the most reliable source available. Fall back to a simpler path when the inputs are incomplete.
- 📂 [ALG12, Three-pass journey graph correction](../additional_notes_and_case_studies/ALG12_three_pass_graph_correction.md)

#### 18.2 Capturing evidence
Learn how HTML and screenshots are captured programmatically.
- 📘 Playwright for Python, *Getting started* and *Screenshots*: https://playwright.dev/python/docs/intro
- 📘 Beautiful Soup docs: https://www.crummy.com/software/BeautifulSoup/bs4/doc/

#### 18.3 Structure-aware chunking and merging
Split pages at forms, sections and dialogs, never mid-element. Build a per-chunk **manifest** of interactive elements. Merge per-chunk classes with deterministic rules: locator priority, de-duplication, and rewriting references to dropped names.
- 📂 [ALG11, DOM-aware chunking, conditional planning and chunk merging](../additional_notes_and_case_studies/ALG11_dom_aware_chunking_and_merge.md)

#### 18.4 Generation constraints
The prompt sets the rules:
- a stable-locator priority;
- banned patterns;
- naming conventions;
- "every manifest element must get a field, an action and a check".

Deterministic post-processing then enforces the same rules.

#### 18.5 Vision as correction, not generation
Use screenshots to rename pages or add missing elements, only above a confidence floor and capped per page. Exact selectors still come from the HTML.
- 📂 [CN11, Vision as a second opinion](../additional_notes_and_case_studies/CN11_vision_as_second_opinion.md)
- 📘 Open-source comparison: *screenshot-to-code* (vision-led generation): https://github.com/abi/screenshot-to-code
- 📘 Open-source comparison: *browser-use* (LLM plus DOM understanding): https://github.com/browser-use/browser-use
- 📘 Microsoft *AI Agents for Beginners*, Lesson 15 (computer-use and browser agents): https://github.com/microsoft/ai-agents-for-beginners

#### 18.6 Side work and publishing
Metadata generation runs in registered background threads. Before the task completes, they are **drained with a timeout**. Outputs can be published to a Git branch after validating its name.
- 📂 [CN14](../additional_notes_and_case_studies/CN14_secrets_in_source_tree.md) ("What was done well": branch-name validation)

### 🛠 Workshop
- **Playwright Python tutorial**: capture HTML and full-page screenshots of the public practice site **Sauce Demo** (https://www.saucedemo.com/): the login, inventory and cart pages. ⏱ ≈ 1.5 h
- **Course notebook "HTML → Canonical Element Graph"** *(coming soon — see [notebooks/README.md](../notebooks/README.md))*: clean, chunk and harvest stable selectors deterministically. ⏱ ≈ 1.5 h

### 🧪 Lab 18: "Mini Evidence-to-Code" (spec: ALG11 + ALG12)

**Scenario.** Build a generator that turns three web pages into one "page class" per page, in Python or any language. Each class has a field for every interactive element (with its locator), an action method and a check method. Use the public practice sites from the [datasets guide](../guides/datasets.md#practice-websites-lab-18):
- **Sauce Demo:** login → inventory → cart. Its `data-test` attributes are stable locators.
- **The Internet:** for example, the "Challenging DOM" page, as a brittle-locator test case.

**Tasks**
1. Capture the evidence with Playwright: HTML, a screenshot, and a small journey JSON of clicks between pages.
2. Build `canonical_graph.json` from the evidence, using deterministic correction plus an HTML selector harvest (ALG12 passes 1 and 3).
3. **Optional pass 2:** vision correction with a 0.70 confidence floor and at most 8 additions per page. Mock the model in tests.
4. Chunk any page over a size threshold by structure (ALG11), with a conditional planner above a second threshold.
5. Generate the classes with the LLM, then apply deterministic post-processing: naming, de-duplication, locator validation.
6. Add a **locator-stability score** (id > test-id > name > CSS > XPath). Verification fails if any element scores below your threshold.
7. Parse the generated code with `ast` (or tree-sitter) and emit `index.json` (classes, methods, locators) for Chapter 19.

**Expected deliverables**
```
evidence2code/
├─ capture/   graph/   chunking/   generate/   postprocess/   index/
├─ out/{canonical_graph.json, classes/, index.json}
└─ tests/  (incl. a vision mock returning confidence 0.65 → element NOT added)
```

**Acceptance criteria**
- [ ] Every locator in the output exists in the captured HTML; a test checks this.
- [ ] Elements below the vision confidence floor are never added.
- [ ] Merged classes have no duplicate field names.
- [ ] `index.json` parses all generated classes; parse failures are reported, not skipped.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Selectors come only from HTML, never from the vision model.`
- `L2. Chunk boundaries never split an element.`
- `L3. The merge rule is deterministic and documented.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| HackerRank | Detect HTML Tags, Attributes and Attribute Values: https://www.hackerrank.com/challenges/detect-html-tags-attributes-and-attribute-values/problem | Extracting element attributes |
| HackerRank | Tag Content Extractor: https://www.hackerrank.com/challenges/tag-content-extractor/problem | Pulling content out of markup |
| Exercism | Connect: https://exercism.org/tracks/python/exercises/connect | Graph search over a grid (page graph traversal) |
| Codewars | Battleship field validator: https://www.codewars.com/kata/52bb6539a4cf1b12d90005b7 | Rule-based validation of structured input |

**Design problem 18.1: screenshots for generation?**
- **Scenario:** a product manager asks, "Why not just send screenshots to the vision model and generate the classes from them? It would handle canvas-based UIs too."
- **Your task:** argue the cost, accuracy and risk for (a) HTML-led generation with vision correction and (b) vision-led generation. Recommend one policy for normal pages and one for canvas-rendered UIs.
- **A good answer:**
  - vision can't see real selectors, costs more per page and adds variance;
  - use HTML-led generation by default;
  - use vision-led generation only where no usable DOM exists, with extra verification.

### 📝 Review
- [ ] I can explain why vision is limited to correction here.
- [ ] I can chunk HTML by structure and merge the outputs deterministically.
- 📂 **Discussion:** [CN11, Vision as a second opinion](../additional_notes_and_case_studies/CN11_vision_as_second_opinion.md) and [CN03](../additional_notes_and_case_studies/CN03_react_defined_pipeline_shipped.md). Why did this generator not use an agent loop?

### ✅ Quiz
- Course assessment, Chapter 18: [quiz, coding problems and book exercises](../assessments/ch18_evidence_to_code.md), with answers at the end of the file. ⏱ 20 min

---

## Chapter 19: Reference Architecture 2 — Supervisor Orchestrator with Grounding Indexes

*Pattern: requirements (a spreadsheet) plus an existing codebase → new code that must bind correctly to existing APIs.*

**Why this chapter matters.** The hardest generation tasks must **fit into something that already exists**. The winning pattern grounds every LLM step in a **deterministic index of what exists**. A supervisor routes between a modern pipeline and a fallback path, and validators turn each LLM output into a checked contract.

**By the end you can:**
- build a supervisor graph that routes between a modern pipeline and a legacy fallback, with guards;
- sanitize existing code and build an **AST index** as a contract between agents;
- plan against the index, validate the plan and retry **only the mismatches**;
- fill real gaps with an evidence-backed augmenter;
- generate glue code per owner with binding and import audits;
- report degraded success honestly.

**Builds on:** Chapters 9, 11, 15, 16, 17 and 18 (your `index.json`).

### Topics

#### 19.1 The supervisor
A LangGraph router with typed state:
- it chooses the modern pipeline by default;
- it falls back to a legacy repair loop when needed;
- it packages the output when done or when the guards trip.
- 📂 [ALG13, Supervisor router and error classification](../additional_notes_and_case_studies/ALG13_supervisor_router.md)
- 📘 Repo: LangChain *open_deep_research* (supervisor plus sub-agents reference): https://github.com/langchain-ai/open_deep_research

#### 19.2 The index as a contract
Sanitize existing classes so they parse reliably, then build an index of their classes, methods, signatures and locators. Later stages, and even other agents, consume **only** the index.
- 📂 [ALG14, Index-grounded planning, augmentation and binding audits](../additional_notes_and_case_studies/ALG14_index_grounded_planning.md)

#### 19.3 Validated planning with targeted retries
The planner maps each requirement step to an indexed method. A validator checks each mapping, mismatches get a corrective prompt, and anything still unresolved is marked `MISSING_METHOD`. **Retry only what is missing**, not the whole batch.

#### 19.4 Evidence-backed augmentation
For `MISSING_METHOD`, check for evidence that the capability exists (a graph, HTML or metadata). Then add **one** method with a constrained rewrite, parse-check it and refresh the index. Without evidence, mark the step as skipped. Never invent.

#### 19.5 Owner-scoped writing and audits
Group the plan by owning class. The writer sees only that owner's method surface. Audits then check, before compilation:
- every call targets a real method;
- every step is bound;
- the imports are correct.

Unknown owners go to an orphan report instead of being silently assigned.

#### 19.6 Coverage-driven authoring
When converting requirement rows into specifications, track the expected IDs. Retry only the missing IDs, and report `authored` or `authored_with_gaps`.

#### 19.7 Pitfalls from the real system
- A file that fails to parse leaves a silent hole in the index.
- Late-injected code can skip verification.

Both appear in [CN15](../additional_notes_and_case_studies/CN15_cross_stage_inconsistencies.md) (rows 5 and 7).

### 🛠 Workshop
- **LangGraph Supervisor quickstart**: https://github.com/langchain-ai/langgraph-supervisor-py. ⏱ ≈ 1 h
- **LangChain Academy, *Project: Ambient Agents with LangGraph*** (a full multi-step agent with evaluation): https://academy.langchain.com/. ⏱ ≈ 4 h

### 🧪 Lab 19: "Mini Supervisor" (spec: ALG13 + ALG14)

**Scenario.** Given a small existing library and a spreadsheet of 10 feature requests, generate new functions and tests that use **only** the library's real APIs.

**Choose your starting point:**
- the public **TinyDB** library, cloned in Lab 11, plus 10 feature requests you write from the template ("As a user I want to … so that …", with acceptance examples). See the [datasets guide](../guides/datasets.md#tinydb-labs-11-and-19). Or:
- your own Lab 18 `index.json`, where the "library" is the generated page classes.

**Tasks**
1. **Sanitize and index:** de-duplicate, remove unused imports, then build `api_index.json` with `ast`. Report any file that fails to parse.
2. **Author:** turn the spreadsheet rows into structured specs, retrying only missing row IDs. Report the coverage.
3. **Plan:** for each spec step, the LLM proposes `{target, args}` from the index only. The validator rejects unknown targets, sends a corrective retry, and marks `MISSING_METHOD`.
4. **Augment:** for `MISSING_METHOD` with evidence, add one method, parse-check it and refresh the index. The evidence is a page of the library's documentation (for TinyDB, https://tinydb.readthedocs.io/) or your Lab 18 canonical graph. Without evidence, skip it.
5. **Write:** generate code per owner module. Then run the binding audit (every call exists) and the import audit.
6. **Verify and repair:** use your Lab 17 loop.
7. **Supervise:** a LangGraph router chooses the modern pipeline (steps 1–6), or a legacy path of "generate all at once → repair". It has a 20-iteration global cap and packages the output with a `quality` verdict.
8. Compare the modern and legacy paths on invented-API count, verifier pass rate and LLM calls.

**Expected deliverables**
```
mini_supervisor/
├─ supervisor/{graph.py, router.py}
├─ pipeline/{sanitize.py, index.py, author.py, plan.py, augment.py, write.py, audits.py}
├─ out/<task_id>/...   (all artifacts)
├─ COMPARISON.md
└─ tests/
```

**Acceptance criteria**
- [ ] The planner never sees raw source, only the index (verified by a test that inspects the prompt).
- [ ] Every generated call resolves in the index, or the binding audit reports it.
- [ ] The augmenter never adds a method without evidence.
- [ ] `COMPARISON.md` shows that the modern path invents fewer APIs than the legacy path.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Retries target only the failed items.`
- `L2. Orphan steps are reported, never silently assigned.`
- `L3. Parse failures in sanitize/index are surfaced in the final report.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Advent of Code | 2020 Day 7 "Handy Haversacks": https://adventofcode.com/2020/day/7 | Resolving references through a graph |
| Exercism | Tree Building: https://exercism.org/tracks/python/exercises/tree-building | Building and validating an index from flat records |
| HackerRank | Journey to the Moon: https://www.hackerrank.com/challenges/journey-to-the-moon/problem | Grouping by owner (connected components) |
| Exercism | Grep: https://exercism.org/tracks/python/exercises/grep | Searching an index |

**Design problem 19.1: the phantom method.**
- **Scenario:** generated glue code calls `inventory.reserve_stock()`, but the library only has `inventory.hold_items()`.
- **Your task:** identify which stages should **prevent**, **detect** and **repair** this, and what each would log.
- **A good answer:**
  - prevent: the planner validator against the index;
  - detect: the binding audit before compilation;
  - repair: a corrective retry with the authority block, or the augmenter only if there is evidence;
  - every log line names the step, the requested target and the nearest indexed candidates.

### 📝 Review
- [ ] I can explain why the index, not the raw source, is the contract.
- [ ] I can implement validator-driven, targeted retries.
- 📂 **Discussion:** [CN12, Why we stopped letting the LLM read raw source](../additional_notes_and_case_studies/CN12_stop_reading_raw_source.md). How would you version the index contract between two teams?

### ✅ Quiz
- Course assessment, Chapter 19: [quiz, coding problems and book exercises](../assessments/ch19_supervisor_grounding.md), with answers at the end of the file. ⏱ 20 min

---

## Chapter 20: Reference Architecture 3 — Never-Fail Document-to-Artifact Pipeline

*Pattern: two messy human documents (a PDF specification plus a spreadsheet) → a verified, packaged deliverable, through many small, auditable stages.*

**Why this chapter matters.** This chapter integrates everything in Part D into the largest real pipeline of the case study, 18 stages. Your **Part D integration project** is a smaller version of it in your own domain, and it becomes the seed of your capstone.

**By the end you can:**
- design a many-stage pipeline with three lanes of truth (normalized, verbatim, contract), joined by grounding and audited at the end;
- parse PDFs with anchors plus targeted LLM enrichment;
- apply grounding, slot resolution, safety classification, clustering, templating, static verification, ground-truth audit, a verifier gate and packaging;
- read and write a reviewer report that tells the truth about quality.

**Builds on:** Chapters 14–19.

### Topics

#### 20.1 The stage map
The stages, in order:
1. normalize;
2. parse the document;
3. read the spreadsheet;
4. verbatim capture;
5. schema map;
6. extract;
7. **ground**;
8. resolve payloads and assertions;
9. resolve slots;
10. classify safety;
11. author;
12. validate coverage;
13. render templates;
14. static verify;
15. ground-truth audit;
16. assemble;
17. verifier gate;
18. package.
- 📂 [CN13, Eighteen stages, one rule](../additional_notes_and_case_studies/CN13_eighteen_stages_one_rule.md)

#### 20.2 Parsing documents for LLM pipelines
Extract layout-aware text from the PDF, find **anchors** deterministically, then enrich each anchor with a small LLM window. Plan for scanned PDFs (OCR) and for extraction failures.
- 📂 [ALG01, Layered anchor scanner](../additional_notes_and_case_studies/ALG01_layered_pdf_anchor_scanner.md)
- 📘 Docling (document parsing for LLM pipelines): https://github.com/docling-project/docling
- 📘 Video: Venelin Valkov, *Build an AI Document (PDF, DOC, XML) Processing Pipeline | Docling, OCR, Chunking*: https://www.youtube.com/watch?v=B5XD-qpL0FU
- 📘 pdfplumber (layout-aware extraction): https://github.com/jsvine/pdfplumber

#### 20.3 Grounding, payloads and slots
Match records to the contract, resolve values with a precedence ladder, and give every slot a status, quarantining blocking cases.
- 📂 [ALG03](../additional_notes_and_case_studies/ALG03_contract_grounding_scoring.md), [ALG04](../additional_notes_and_case_studies/ALG04_payload_precedence_ladder.md), [ALG05](../additional_notes_and_case_studies/ALG05_slot_resolution_taxonomy.md)

#### 20.4 Safety as a stage
Classify every action conservatively, and lock the execution policy to *generate-only* by default.
- 📂 [ALG06](../additional_notes_and_case_studies/ALG06_safety_classification_policy.md)

#### 20.5 Authoring, clustering and templating
Group similar cases into parameterized outputs only under strict eligibility rules. The LLM may polish names only. Code and configuration are rendered from templates.
- 📂 [ALG07](../additional_notes_and_case_studies/ALG07_scenario_outline_clustering.md)

#### 20.6 Verification and audit
Run the static binding check, then the ground-truth audit (preservation rate), then the verifier gate with a guarded repair loop.
- 📂 [ALG08](../additional_notes_and_case_studies/ALG08_step_binding_verifier.md), [ALG09](../additional_notes_and_case_studies/ALG09_signal_preservation_metric.md), [ALG10](../additional_notes_and_case_studies/ALG10_guarded_repair_loop.md)

#### 20.7 Packaging and the reviewer report
Use a decision taxonomy (packaged, local only, empty, skipped) and a `warnings.md` ordered for a reviewer.
- 📂 [ALG15](../additional_notes_and_case_studies/ALG15_never_fail_pipeline_runtime.md) (sections 6–7)

#### 20.8 A deterministic baseline to compare against
When a machine-readable spec exists, deterministic generators (no LLM) are a strong baseline. Compare your pipeline against one.
- 📘 Schemathesis (API tests generated from OpenAPI): https://schemathesis.readthedocs.io/
- 📘 OpenAPI Specification: https://spec.openapis.org/oas/latest.html

### 🛠 Workshop
- **Docling quickstart**: print the public **Restful-Booker** API documentation (https://restful-booker.herokuapp.com/apidoc/) to PDF, convert it to structured Markdown and JSON with Docling, then write an anchor scanner over the result. ⏱ ≈ 2 h
- **Course notebook "Grounding with Scores"** *(coming soon — see [notebooks/README.md](../notebooks/README.md))*: transcribe the 14 practice APIs from https://automationexercise.com/api_list into a spreadsheet with deliberately loose endpoint names. Match them to the endpoints your scanner found, using deterministic scores, and send only the ambiguous ones to the LLM. ⏱ ≈ 1.5 h

### 🧪 Lab 20: **Part D Integration Project, "Mini Forge"** (8–12 stages, your domain)

**Scenario.** On your framework, build a never-fail pipeline that turns **two messy documents** in your chosen domain into a **verified deliverable**. Ready-made public tracks (details in the [datasets guide](../guides/datasets.md#lab-20-tracks-choose-one)):
- **API tests:** the Restful-Booker docs as a PDF, plus a spreadsheet of the Automation Exercise practice APIs → an API test suite;
- **Invoices:** the public invoice-images dataset (with ground-truth JSON), plus a vendor spreadsheet → validated ledger entries;
- **Text-to-SQL:** the BIRD column-description files as a PDF, plus a spreadsheet of questions → a verified SQL set;
- **Your own domain:** any public pair of documents that satisfies your Ch 13 canvas.

**Required stages and properties**

| Area | Requirement |
|---|---|
| Ingestion | Anchor-based document parsing (ALG01 pattern) with LLM enrichment and a fallback |
| Lanes | A verbatim capture lane |
| Extraction | Tiered extraction (ALG02) |
| Grounding | Grounding with LLM tie-breaks (ALG03) |
| Resolution | A slot taxonomy plus a quarantine output (ALG05) |
| Safety | Safety classification plus a policy lock (ALG06) |
| Generation | Template rendering |
| Checks | A static check (ALG08 pattern), a ground-truth audit (ALG09) and a guarded repair loop (ALG10) |
| Packaging | A warnings report plus a decision taxonomy (ALG15) |
| Runtime | Durable execution from Chapter 14 |

**Extension task:** add an alternative ingestion stage (e.g., a structured-spec ingester that replaces the PDF parser). Prove that every later stage runs unchanged because the artifact contract holds.

**Expected deliverables**
```
mini_forge_project/
├─ pipeline/ (one module per stage)
├─ schemas/ (one per artifact)
├─ data/{inputs/, labels/}
├─ out/<task_id>/{artifacts..., warnings.md, deliverable.zip}
├─ LIFE_OF_A_RECORD.md   # one record traced through every stage
├─ ARCHITECTURE.md       # stage map + three lanes diagram + LLM-call map
└─ tests/
```

**Acceptance criteria**
- [ ] The pipeline delivers on every input, including a corrupted PDF, and the `quality` verdict is correct each time.
- [ ] The LLM-call map in `ARCHITECTURE.md` is **generated from telemetry**, not written by hand.
- [ ] The alternative ingestion stage passes the same downstream tests.
- [ ] `LIFE_OF_A_RECORD.md` shows the record's form after every stage.
- [ ] The preservation rate and the quarantine count are reported and tested.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Each stage depends only on declared artifacts.`
- `L2. Every LLM role is documented with its fallback.`
- `L3. Degraded inputs produce degraded verdicts with reasons.`
- `L4. The alternative ingestion stage required no downstream code changes.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Advent of Code | 2024 Day 5 "Print Queue": https://adventofcode.com/2024/day/5 | Stage-ordering constraints |
| Codewars | Help the bookseller!: https://www.codewars.com/kata/54dc6f5a224c26032800005c | Grouping and aggregating records |
| HackerRank | Validating and Parsing Email Addresses: https://www.hackerrank.com/challenges/validating-named-email-addresses/problem | Strict field validation |
| Exercism | Phone Number: https://exercism.org/tracks/python/exercises/phone-number | Normalizing messy fields |

**Design problem 20.1: a new input format.**
- **Scenario:** a new customer sends machine-readable specs instead of PDFs.
- **Your task:** list exactly which stages change and which artifacts must stay identical. Describe how you'd prove nothing downstream broke.
- **A good answer:**
  - only the ingestion stage changes;
  - its output artifact (schema and version) stays the same;
  - proof is that the downstream contract tests and the golden-output tests pass unchanged.

### 📝 Review
- [ ] I can draw the three lanes and where they join.
- [ ] My pipeline's report would have caught CN09.
- 📂 **Discussion:** [CN13](../additional_notes_and_case_studies/CN13_eighteen_stages_one_rule.md). Which stages of the real pipeline does your domain not need, and why?

### ✅ Quiz
- Course assessment, Chapter 20: [quiz, coding problems and book exercises](../assessments/ch20_never_fail_pipeline.md), with answers at the end of the file (stage map, taxonomies, policies). ⏱ 25 min
