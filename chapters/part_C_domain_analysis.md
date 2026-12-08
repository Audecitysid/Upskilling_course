# Part C: Domain Analysis (Chapters 13 and 13b)

> **Why this part exists.** The course is domain-agnostic: your capstone can be in any field. Agentic systems succeed or fail mostly because of **properties of their domain**, not model cleverness. Chapter 13 teaches you to analyse any domain before choosing an architecture. Chapter 13b is a short, read-only briefing on the domain of our case study (test automation), so you can follow Part D. It requires no test-automation skills.

---

## Chapter 13: Analysing Your Target Domain

**Why this chapter matters.** Teams often choose "an agent" first and discover the problems later: the outputs can't be checked, the inputs are unreliable, or the actions are dangerous. A one-page analysis done first prevents this. It tells you how much autonomy is safe, where deterministic code should do the work, and what "good" means for your system.

**By the end you can:**
- complete a **Domain Analysis Canvas** for any domain;
- identify the strongest available **verifier** and **ground truth** for a task;
- produce a **determinism map** showing which steps should be code, which an LLM call, and which (if any) need autonomy;
- classify the risk of actions and choose an execution policy;
- design a status vocabulary for your domain's outcomes.

**Builds on:** Chapters 5 (task decomposition), 7 (external feedback) and 10 (gates).

### Topics

#### 13.1 Inputs: what arrives and how much to trust it
List every input type (PDF, spreadsheet, HTML, email, tickets, images, API responses). For each one, note:
- its structure: structured, semi-structured or free text;
- where it comes from: who writes it, and whether it could be hostile;
- its typical defects: missing fields, inconsistent naming, scanned pages.

Untrusted inputs need validation and injection defences (Chapter 21).

#### 13.2 The output contract
Define what a *valid* output is. Outputs with a grammar or schema are far easier to automate safely:
- code;
- SQL;
- JSON or YAML;
- Gherkin;
- Terraform;
- a form.

Free prose is the hardest, because validity is subjective.

#### 13.3 Verifiers: how can a machine check the output?
List every deterministic checker available:
- compilers and type checkers;
- parsers and linters;
- schema validators;
- test suites;
- `terraform validate`;
- database `EXPLAIN` or a dry run;
- business-rule engines.

**The stronger and cheaper the verifier, the more autonomy you can safely allow**, because a generate → verify → repair loop has something real to reflect on. Chapter 7's SQL lab is an example.
- 📘 Paper: *AlphaCodium: From Prompt Engineering to Flow Engineering* (how a test-based verifier shapes the whole design): https://arxiv.org/abs/2401.08500

#### 13.4 Ground truth and signal preservation
"Valid" isn't the same as "faithful". Identify the source the output must stay true to: the original document, the spreadsheet rows or the database. Decide how you'll measure what was **preserved**, **repaired**, **dropped** or **invented**.
- 📂 [ALG09, Signal-preservation audit and metric](../additional_notes_and_case_studies/ALG09_signal_preservation_metric.md)
- 📂 [CN09, It compiled, but it was useless](../additional_notes_and_case_studies/CN09_it_compiled_but_useless.md): what happens when you measure only validity.

#### 13.5 The determinism map
For every step, ask whether rules, lookups or templates can do it. Use an LLM only where judgement over messy language is truly needed. Use autonomy only where the next step can't be known in advance.
- 📘 Google, *Rules of Machine Learning*. Rule #1 is "Don't be afraid to launch a product without machine learning": https://developers.google.com/machine-learning/guides/rules-of-ml
- 📂 [CN08, Where the LLM is (and isn't) called](../additional_notes_and_case_studies/CN08_where_the_llm_is_called.md)

#### 13.6 Risk and side effects
Classify each action:
- **read-only**;
- **reversible write**;
- **irreversible or destructive**;
- **unknown**.

Choose a policy: *generate-only* (produce artifacts, never execute), *dry-run*, or *execute with approval*. Treat "unknown" like "destructive".
- 📂 [ALG06, Safety classification and the execution-policy lock](../additional_notes_and_case_studies/ALG06_safety_classification_policy.md)

#### 13.7 Domain vocabulary and outcome taxonomies
Give outcomes precise names that both code and reviewers share, e.g. `RESOLVED / INFERRED / DEFAULTED / UNRESOLVED_SAFE / UNRESOLVED_BLOCKING`. Good taxonomies make reports, tests and alerts straightforward.
- 📂 [ALG05, Slot resolution taxonomy and the quarantine route](../additional_notes_and_case_studies/ALG05_slot_resolution_taxonomy.md)
- 📘 Eric Evans, *Domain-Driven Design Reference* (free PDF; see "Ubiquitous Language"): https://www.domainlanguage.com/ddd/reference/

#### 13.8 Defining "good" before building
Write down three to five **binary** success criteria and a small labelled example set for your domain now. These become your evals in Chapter 22.
- 📘 Hamel Husain, *Your AI Product Needs Evals*: https://hamel.dev/blog/posts/evals/

### The Domain Analysis Canvas (template)

| Question | Your answer |
|---|---|
| **Inputs**: types, structure, trust level, typical defects | |
| **Output contract**: format, grammar or schema, what "valid" means | |
| **Verifiers**: deterministic checks available, their cost and their blind spots | |
| **Ground truth**: what the output must stay faithful to; how you'll measure it | |
| **Determinism map**: steps marked code / LLM / autonomous | |
| **Risk**: actions and their class; execution policy | |
| **Vocabulary**: outcome statuses and decision names | |
| **Success criteria**: 3–5 binary checks plus the size of the example set | |

### 🛠 Workshop
- **Course notebook: [The Domain Analysis Canvas for Text-to-SQL](../notebooks/01_text_to_sql_canvas_walkthrough.ipynb)**, using the public **BIRD** benchmark you met in Lab 7. Profile the data, write the read-only guard and verifier, then fill the canvas and compare yours with the model answer.
  - Verifier: the database engine plus expected results.
  - Ground truth: labelled questions.
  - Risk: read-only, enforced by a SELECT-only guard.

  ⏱ ≈ 1 h
- **Worked example: [CN06, Why test automation was a good first domain](../additional_notes_and_case_studies/CN06_good_first_domain.md).** Read it and annotate each row with *why* it made the system feasible. ⏱ ≈ 30 min

### 🧪 Lab 13: "Three Canvases"

**Scenario.** Before committing to a capstone, you'll analyse three candidate domains and pick the most feasible one.

**Tasks**
1. Complete the canvas for **invoice extraction** (PDF invoices → ledger entries).
2. Complete the canvas for **infrastructure-as-code generation** (requirements → Terraform).
3. Complete the canvas for **your own intended capstone domain**.
4. For each canvas, give a **feasibility rating** (high, medium or low) with a three-sentence justification that refers to the verifier, the ground truth and the risk.
5. For your own domain, collect or write **10 labelled examples** and three binary success criteria.

**Expected deliverables**
```
domain_analysis/
├─ canvas_invoices.md
├─ canvas_iac.md
├─ canvas_capstone.md
├─ capstone_examples/ (10 files or one JSONL)
└─ SELF_REVIEW.md
```

**Acceptance criteria**
- [ ] Every canvas row is filled in for all three domains.
- [ ] Each canvas names at least one deterministic verifier, or explicitly states that none exists and what that implies.
- [ ] The capstone canvas includes a determinism map with at least six steps.
- [ ] There are 10 labelled examples and three binary success criteria for the capstone domain.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). This lab is documents, not code, so paste your canvases instead of code. Lab-specific rubric lines:
- `L1. Verifiers listed are concrete tools or checks, not vague phrases like "review it".`
- `L2. Ground truth is specific and measurable.`
- `L3. The determinism map uses an LLM only where messy language judgement is needed.`
- `L4. Risk classification covers every action that changes external state.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Exercism | Bob: https://exercism.org/tracks/python/exercises/bob | Writing rules before reaching for an LLM |
| Exercism | Phone Number: https://exercism.org/tracks/python/exercises/phone-number | Turning a messy input into a strict output contract |
| SQLBolt | Any lesson: https://sqlbolt.com/ | Experiencing a strong verifier (instant pass or fail) |

**Design problem 13.1: same model, different domains.**
- **Scenario:** two teams use the same LLM. Team A generates SQL for analysts. Team B writes marketing emails. Team A reaches 90% correctness with a three-step repair loop, while Team B "can't get consistent quality".
- **Your task:** using the canvas, explain the difference in terms of verifiers and ground truth. Propose two things Team B could add to make its output checkable.
- **A good answer:**
  - SQL has an executable verifier and expected results; prose has neither;
  - Team B could add binary checks (brand terms, banned claims, length, required links) and an LLM-judge rubric validated against human labels.

**Design problem 13.2: the dangerous domain.**
- **Scenario:** a team wants an agent that "cleans up unused cloud resources".
- **Your task:** fill in the risk row of the canvas and propose an execution policy that still delivers value.
- **A good answer:**
  - deletions are irreversible;
  - generate a report plus a deletion plan (generate-only);
  - require human approval per batch;
  - use dry-run tooling;
  - treat any unknown resource type as "keep".

### 📝 Review
- [ ] I can fill in all eight canvas rows for an unfamiliar domain in 30 minutes.
- [ ] I can explain why verifier strength limits safe autonomy.
- [ ] I have a capstone candidate with examples and success criteria.

### ✅ Quiz
- Course assessment, Chapter 13: [quiz, coding problems and book exercises](../assessments/ch13_domain_analysis.md), with answers at the end of the file. A typical question gives a domain and asks for its strongest verifier and its risk class. ⏱ 20 min

---

## Chapter 13b: Reference-Domain Briefing — AI for Test Automation (Read-Only)

**Why this chapter matters.** Part D studies three real agents from the test-automation domain. You only need enough vocabulary to follow them, so there's no coding here.

**By the end you can:**
- read a BDD feature file and explain what step definitions are;
- explain what a page object is and why stable locators matter;
- explain why "it compiles" is a verifier for generated test code, and what it doesn't prove.

### Topics

#### 13b.1 The problem
QA teams keep manual test cases in spreadsheets: steps, data and expected results. Automating them means writing code that drives a UI or calls an API and checks the results.

#### 13b.2 BDD and Gherkin
Tests are written as plain-language *scenarios* (`Given / When / Then`) in `.feature` files. A *Scenario Outline* plus an *Examples* table runs one scenario with many data rows.
- 📘 Cucumber, *Gherkin Reference* (skim the keywords): https://cucumber.io/docs/gherkin/reference/

#### 13b.3 Step definitions
Each Gherkin step is matched, usually by a regular expression, to a code function, the *step definition*. Every step must match exactly one definition.
- 📂 [ALG08, Static step-binding verifier](../additional_notes_and_case_studies/ALG08_step_binding_verifier.md)

#### 13b.4 Page objects and locators
A *page object* is a class per web page. It holds **locators** (how to find each element: id, name, CSS, XPath) and **actions** (`clickLogin()`). Stable locators (ids, test ids) survive UI changes; brittle ones (long XPaths) break.
- 📘 Martin Fowler, *PageObject*: https://martinfowler.com/bliki/PageObject.html
- 📘 Selenium docs, *Page Object Models*: https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/

#### 13b.5 API tests
An API test sends a request (method, path, headers, body) and asserts on the response (status code, fields, headers).
- 📘 OpenAPI Specification (what a machine-readable API description looks like): https://spec.openapis.org/oas/latest.html

#### 13b.6 Build tools as verifiers
Generated tests are assembled into a project and **compiled**. Compilation proves that the syntax, types and references are valid. It doesn't prove the tests check the right things.
- 📘 Martin Fowler, *The Practical Test Pyramid*: https://martinfowler.com/articles/practical-test-pyramid.html

### 🛠 Workshop
- **Read real examples:**
  - the 26 public UI test cases at https://automationexercise.com/test_cases (the kind of "manual test cases" the agents start from);
  - the Gherkin examples in the Cucumber reference;
  - the page-object example in the Selenium docs.

  Annotate one test case: which parts become Gherkin steps, which become page-object methods, and which become assertions? ⏱ ≈ 1 h

### 🧪 Lab 13b
- Fill in the Domain Analysis Canvas for "AI-generated test automation". Then compare it with [CN06](../additional_notes_and_case_studies/CN06_good_first_domain.md) and note any differences in your `SELF_REVIEW.md`.

### ✅ Quiz
- Course assessment, Chapter 13b: [quiz, coding problems and book exercises](../assessments/ch13b_test_automation_briefing.md), with answers at the end of the file: 10 reading-comprehension questions on the public examples from the workshop. ⏱ 15 min

> **Optional and never assessed:** if you want hands-on depth in test automation, see the free courses at Test Automation University: https://testautomationu.applitools.com/
