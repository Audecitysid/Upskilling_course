# Part F: Capstone (Chapter 24)

## Chapter 24: Major Project — Your Own Production Agentic System

**Why this chapter matters.** This is where you prove you can do it alone. You'll design, build, harden and demonstrate an agentic system in **a domain of your choice**, following the principles of this course:
- domain analysis;
- the least autonomy that works;
- deterministic first;
- artifacts;
- guarded loops;
- honest reporting;
- security, tests, evals and observability.

**Builds on:** everything. You start from your Chapter 13 capstone canvas and your Part D and E project.

### Required elements
0. **Domain.** Any domain, justified by your **Domain Analysis Canvas** (Ch 13), with a named verifier and ground truth.
1. **Architecture.** At least two patterns from Chapters 5–10, each with a one-paragraph justification and the alternative you rejected.
2. **Deterministic first.** An LLM-call map, generated from telemetry, that gives the role and fallback of every call.
3. **Staged pipeline.** Versioned artifacts, replay, and separate `delivered` and `quality` fields.
4. **Durable task API.** Queue workers, a heartbeat and sweeper, and retry with resume.
5. **A guarded verification or repair loop**, with every guard tested adversarially.
6. **Security.** A threat model, no hard-coded secrets, upload hardening, server-side token validation and an injection test set.
7. **Testing and evals.** Unit, contract and snapshot tests; a labelled eval set with binary criteria; CI with an eval gate.
8. **Observability.** Traces with GenAI attributes, a dashboard and at least one quality alert.
9. **Honest reporting.** A reviewer report and a decision taxonomy.
10. **Deliverables.** The repository, `ARCHITECTURE.md`, a demo video of at most 10 minutes, and a **post-mortem of one degraded run**.

---

### Capstone topics

Pick **one** project from the catalogue, or propose your own (see "Proposing your own topic" below). Every catalogue project has public data, a real verifier and a measurable ground truth, so all ten required elements are achievable.

Difficulty: ★ = a good fit after the course; ★★ = stretch; ★★★ = ambitious.

| # | Project | What it does | Public inputs | Verifier | Ground truth / eval | Diff. |
|---|---|---|---|---|---|---|
| T1 | **Spec-to-API-Test Forge** | API documentation (PDF or HTML) plus a spreadsheet of manual cases → an executable API test suite | Restful-Booker docs; Automation Exercise APIs; any OpenAPI spec from APIs.guru, printed to PDF | pytest plus a schema check; a dry run against the public sandbox, only for read-only cases | Expected status codes and fields in the sources; preservation rate | ★★ |
| T2 | **Text-to-SQL Analyst** | Business questions → verified SQL plus a short answer with the evidence | BIRD Mini-Dev databases and questions | SQLite `EXPLAIN` plus execution, with a SELECT-only guard | Gold SQL results (execution accuracy) | ★ |
| T3 | **Invoice-to-Ledger** | Invoice PDFs or images → validated ledger entries, matched to a vendor master | Invoices (Donut) dataset, plus a vendor sheet you derive from it | Arithmetic and schema checks (net + VAT = gross; required fields) | `gt_parse` JSON in the dataset | ★★ |
| T4 | **Product Catalogue Matcher** | Supplier feeds with messy headers → matched catalogue entries, with a quarantine | Abt-Buy and Amazon-Google benchmarks (Leipzig) | Schema check plus deterministic match rules | The perfect-mapping files (precision and recall) | ★ |
| T5 | **Web-Page-to-Page-Object Generator** | Practice web pages → page classes plus an index, with locator-stability scoring | Sauce Demo, The Internet, Automation Exercise | A parser (`ast` or tree-sitter), plus a Playwright smoke check of the locators on the live page | Every locator resolves on the page; element coverage per page | ★★ |
| T6 | **Library-Grounded Code Assistant** | Feature requests → new functions and tests for an existing open-source library, grounded in an AST index | TinyDB (or another small pure-Python library) | `mypy` plus `pytest` | Hidden tests you write first; invented-API count | ★★ |
| T7 | **Support Ticket Triage and Draft Desk** | Tickets → queue, priority and type, plus a draft reply and an escalation report | Customer Support Tickets (Hugging Face) | Schema and enum checks; banned-claim rules on drafts | Dataset labels; binary rubric on drafts, with the LLM judge validated against your own labels | ★ |
| T8 | **Cited Research Brief Generator** | A topic → a one-page brief with citations from a fixed corpus | RAG Mini Wikipedia passages | Every citation exists and supports its sentence (deterministic ID check plus a judge) | QA pairs in the dataset; citation precision | ★ |
| T9 | **Config-as-Code Generator** | Plain-language requirements → a CI or config file that validates against a published schema | JSON Schema Store, e.g. GitHub workflow or other CI schemas | JSON Schema validation, plus a custom rules file | Hand-labelled requirement → expected keys (30+ items) | ★★ |
| T10 | **Data-Cleaning Copilot** | A messy CSV → a cleaned dataset plus a change log and a quarantine of unfixable rows | Dirty Cafe Sales (Kaggle) | Pydantic row validation plus arithmetic (quantity × price = total) | Recomputable totals; the share of rows fixed vs quarantined | ★ |
| T11 | **Bring-Your-Own Domain** | Your proposal | Must be public or synthetic, never company data | Must exist and be automatic | Must be measurable | ★–★★★ |

**Proposing your own topic (T11).** Submit the M1 proposal with:
- a completed canvas;
- the data source and its licence;
- the named verifier;
- 30 or more labelled examples.

A proposal is accepted only if it passes the **feasibility checklist** below.

**Feasibility checklist (applies to every topic)**
- [ ] The inputs are public or synthetic, and you have the right to use them.
- [ ] At least one **deterministic verifier** runs automatically.
- [ ] Ground truth exists, or you can label 30 or more items in under 3 hours.
- [ ] Every action is read-only, or a generate-only or dry-run policy is possible.
- [ ] At least one step genuinely needs an LLM. If none does, it's not an agentic project.
- [ ] It runs end to end on a laptop with free or low-cost model access.

---

### Milestones
| # | Milestone | What you produce | How you check it |
|---|---|---|---|
| M1 | Proposal | Canvas, problem statement, 3–5 binary success criteria, 30+ labelled examples | Self-assessment with rubric lines C1–C6 below, plus a peer review (template below) |
| M2 | Architecture review | Stage map, artifact schemas, LLM-role table, threat-model sketch | Peer review using the Ch 10 decision matrix |
| M3 | MVP pipeline | End-to-end run on sample data, artifacts on disk, first eval numbers | Demo recording and eval report |
| M4 | Hardening | Security, tests and evals, observability complete | All Part E acceptance criteria met |
| M5 | Demo and defence | Video, post-mortem, Q&A | Final rubric |

### Self-assessment
Use the [Self-Assessment Guide](../guides/self_assessment_guide.md) at every milestone. Capstone rubric lines for the LLM reviewer:
- `C1. Every LLM call has a documented role and a deterministic fallback.`
- `C2. A degraded input produces delivered=true, quality=degraded with a reason.`
- `C3. Every repair/verify loop has max rounds, time cap, freeze list and rollback, each tested.`
- `C4. No secret has a default value; the service fails closed.`
- `C5. Eval criteria are binary, derived from error analysis, and gated in CI.`
- `C6. One trace shows a whole task including LLM calls and tokens.`

---

### Final rubric

Each area is scored **Exceeds (4) / Meets (3) / Approaching (2) / Below (1)**. The weighted score is Σ(weight × score) / 4.
- **Pass:** at least 70%, **and** no area scored Below in Security, or in Testing and CI.
- **Distinction:** at least 90%.

#### 1. Architecture and rationale (20%)
| Level | Descriptor |
|---|---|
| **Exceeds** | Uses the least autonomy that works, and shows it by comparing against a simpler design with numbers. Every pattern has a rejected alternative with a reason. The diagram matches the code exactly. Stage contracts are explicit and versioned. |
| **Meets** | Two or more justified patterns. The diagram matches the code. Stage inputs and outputs are documented. |
| **Approaching** | Patterns are used but weakly justified, or the diagram has drifted from the code. |
| **Below** | Autonomy is added without reason (e.g., an agent where a chain suffices). No diagram, or it is wrong. |

#### 2. Correctness and eval results (20%)
| Level | Descriptor |
|---|---|
| **Exceeds** | 50+ labelled items. Binary criteria came from documented error analysis. Results are shown per version, with at least one improvement explained by error analysis. The LLM judge (if used) is validated at ≥ 85% agreement. |
| **Meets** | 30+ labelled items, 3–5 binary criteria and a reproducible eval script. Honest numbers, including failures. |
| **Approaching** | Fewer than 30 items, vague or 1–10-scale criteria, or results that can't be reproduced. |
| **Below** | No eval, or numbers typed by hand. |

#### 3. Robustness (15%)
| Level | Descriptor |
|---|---|
| **Exceeds** | Every LLM role has a fallback. Offline mode works. Replay from any stage. Degraded runs are reported with reasons in the API. Adversarial tests cover every guard. |
| **Meets** | `delivered` and `quality` are separate. At least one guarded loop works. A degraded input produces a degraded verdict. |
| **Approaching** | Some failures are swallowed silently, or a degraded run can look like a success. |
| **Below** | Crashes on bad input, or reports success on useless output. |

#### 4. Security (15%)
| Level | Descriptor |
|---|---|
| **Exceeds** | The threat model maps to tested controls. Injection tests (10+) pass. Authorization happens in code. Secrets come from a vault or managed identity. CI runs secret and dependency scanning. |
| **Meets** | Threat model present. No secret defaults, and the service fails closed. Upload limits. Server-side token validation. 10 injection tests. |
| **Approaching** | Threat model present but controls are untested, or CORS or auth is partially open. |
| **Below** | Hard-coded secrets, no auth on endpoints, or the LLM makes authorization decisions. |

#### 5. Testing and CI (15%)
| Level | Descriptor |
|---|---|
| **Exceeds** | Unit, contract, snapshot, property and graph tests. No network in unit tests. Cost-aware CI tiers. The eval gate demonstrably blocked a bad change. |
| **Meets** | Unit and contract tests with fake LLMs. CI runs on every push. Eval gate on merge. |
| **Approaching** | Tests exist but call real LLMs, or there's no CI. |
| **Below** | No meaningful tests. |

#### 6. Observability (10%)
| Level | Descriptor |
|---|---|
| **Exceeds** | One trace per task with GenAI attributes. A dashboard of health, quality and cost. Alerts with runbooks, including a drill. Redaction is tested. |
| **Meets** | Traces cover stages and LLM calls. Structured logs with correlation IDs. At least one quality alert. |
| **Approaching** | Logs only, or no quality signal. |
| **Below** | No observability beyond print statements. |

#### 7. Presentation and post-mortem (5%)
| Level | Descriptor |
|---|---|
| **Exceeds** | A clear 10-minute demo that includes a degraded run. A blameless post-mortem with root cause, timeline and implemented actions. |
| **Meets** | A clear demo. A post-mortem with root cause and proposed actions. |
| **Approaching** | The demo skips failure cases, or the post-mortem is superficial. |
| **Below** | No demo or no post-mortem. |

---

### Peer review process

Because the course is self-paced, quality comes from **structured peer review** at M1, M2 and M5.

**Pairing.**
- Post your milestone in the course repository's **Discussions** (category "Capstone reviews"), using the title format `[M2] T4 Product Catalogue Matcher – <your handle>`.
- Review **two** other learners' posts for every review you request. Prefer projects on a *different* topic, which spreads ideas.
- If nobody picks up your post within 5 days, tag it `needs-reviewer`. The course maintainers assign one.

**Rules for reviewers.**
- Be specific and kind.
- Quote the file, section or line you're commenting on.
- Separate **blocking** issues from **suggestions**.
- Check claims by running the code where you can (`README` quick start).
- Don't rewrite the project; point to the problem and a principle from the course.

**Review comment template:** [templates/peer_review.md](../templates/peer_review.md)

**Author response.** Reply to each blocking issue with `fixed in <commit>` or `won't fix because …` before you post the next milestone.

### Inspiration (public)
- Hugging Face Agents Course, **Unit 4** final project (GAIA benchmark): https://huggingface.co/learn/agents-course
- Kaggle *5-Day AI Agents Intensive*, capstone examples: https://www.kaggle.com/learn-guide/5-day-agents
- LangChain Academy, *Project: Ambient Agents with LangGraph*: https://academy.langchain.com/
- Open-source systems worth studying:
  - SWE-agent: https://github.com/SWE-agent/SWE-agent
  - open_deep_research: https://github.com/langchain-ai/open_deep_research
  - screenshot-to-code: https://github.com/abi/screenshot-to-code
  - GPT Researcher: https://github.com/assafelovic/gpt-researcher
