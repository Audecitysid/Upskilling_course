# Chapter 23 Assessment: Observability, Deployment and Operations

> Quiz ⏱ 20 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
One task took 14 minutes instead of the usual 2. You need to see how that single task moved through the API, the queue, the worker's stages and its three LLM calls, with the time spent in each. Which signal is built for this?

- A) A metric of the p95 task duration
- B) A log search for the word "slow"
- C) A daily cost report
- D) A trace of that task

### Q2.
Which list contains the four golden signals from the *Site Reliability Engineering* book's chapter on monitoring distributed systems?

- A) CPU, memory, disk, network
- B) Latency, traffic, errors, saturation
- C) Logs, metrics, traces, events
- D) Availability, durability, consistency, cost

### Q3.
In CN09, a task finished with status *completed*, the compile gate passed, and every technical dashboard was green, yet the output tested nothing. Which signal would have revealed the problem?

- A) A quality metric such as the preservation rate or the degraded-run rate, with an alert on it
- B) The HTTP 5xx rate of the API
- C) Worker CPU utilisation
- D) The compile-gate failure rate

### Q4.
Lab 23 asks for a specific trace structure. Which one is it?

- A) One trace per LLM call, with no link between calls of the same task
- B) One trace per stage, linked by the user's email address
- C) One trace per task, one span per stage, and a child span for each LLM call carrying the model and token attributes
- D) One trace per worker process, covering every task it handled that day

### Q5.
What do the OpenTelemetry semantic conventions for generative AI provide?

- A) A proprietary trace format used only by one LLM observability vendor
- B) A Python logging library that replaces `logging`
- C) Standard attribute names for model calls (such as the model name and token usage), so any compatible backend can interpret your spans
- D) A standard set of quality metrics, such as faithfulness and relevance, computed automatically

### Q6.
Which logging practice lets you jump from an error log line straight to the trace and the stage where it happened?

- A) Emit JSON log lines that carry `task_id`, `stage` and `trace_id`
- B) Put the full prompt in every log line
- C) Use one log file per task, named after the user
- D) Log at DEBUG level in production so nothing is missed

### Q7.
Where should redaction of API keys and email addresses happen?

- A) In the dashboard queries, so analysts never see the raw values
- B) Nowhere; access controls on the log backend are enough
- C) In a nightly job that rewrites stored logs
- D) Inside the process, in the logging pipeline, before records are written or shipped

### Q8.
```python
import logging, re

EMAIL = re.compile(r"[\w.+-]+@[\w-]+\.[\w.-]+")

class RedactFilter(logging.Filter):
    def filter(self, record):
        record.msg = EMAIL.sub("[EMAIL]", str(record.msg))
        return True

log = logging.getLogger("app")
log.addFilter(RedactFilter())
log.warning("login failed for %s", "ana@example.com")
```
Why does the email still appear in the output?

- A) The regular expression doesn't match addresses with a dot in the domain
- B) The email is in `record.args`, which is merged into the message after the filter runs; the filter must redact the formatted message (or the args)
- C) Filters on loggers never run for `warning` calls
- D) `re.sub` cannot be used inside a logging filter

### Q9.
Which of these should **page** the on-call engineer right now?

- A) The LLM provider has been failing 90% of calls for 10 minutes and the queue is growing
- B) One user's upload failed validation because the file was corrupt
- C) Disk usage is at 70% and growing about 1% a week
- D) Average cost per task rose 8% this week

### Q10.
Average cost per task has risen 15% week over week. Users are not affected and the monthly budget is not yet at risk. Which response fits the chapter's page/ticket/dashboard split?

- A) Page the on-call engineer immediately
- B) Ignore it, since cost is not a reliability signal
- C) Automatically shut down the worker until someone investigates
- D) Open a ticket for the next working day and keep the trend on the dashboard

### Q11.
Why should you page a human only for things that need action now?

- A) Pages are expensive to send
- B) Pages for non-actionable signals cause alert fatigue, and on-call engineers learn to ignore pages, including the important ones
- C) Monitoring tools limit how many alerts you can define
- D) Dashboards are always more accurate than alerts

### Q12.
Lab 23 requires an alert that catches a CN09-style run within an hour. Which design fits best?

- A) Alert when the API's 5xx rate exceeds 1%
- B) Alert when any compile gate fails
- C) Alert when the degraded-run rate (or the share of runs with a low preservation rate) over the last 60 minutes crosses a threshold, with a minimum number of runs to avoid single-run noise
- D) Email a daily report of all runs at midnight

### Q13.
What is the difference between a health (liveness) endpoint and a readiness endpoint?

- A) Health says the process is alive and responsive; readiness says it can serve traffic now (configuration loaded, required dependencies reachable). An orchestrator restarts on failed liveness and stops routing traffic on failed readiness
- B) They are two names for the same check
- C) Health checks the LLM provider's quality; readiness checks CPU
- D) Readiness is checked only once at deploy time, while health is never checked automatically

### Q14.
A Dockerfile for the worker contains `ENV LLM_API_KEY=sk-live-...`. What is the problem?

- A) Environment variables are not visible to Python inside containers
- B) The secret is baked into the image, so anyone who can pull the image can read it, and rotating it needs a rebuild; inject it at runtime from the environment or a secret store
- C) The key should be in a `RUN echo` line instead, which is not recorded in the image
- D) There is no problem as long as the image is pushed to a private registry

### Q15.
Your pipeline uses a large model for every call, including simple classifications. Which cost strategy matches the chapter?

- A) Remove the classification step entirely
- B) Use the cheapest model for every call
- C) Double the token budget so tasks stop hitting it
- D) Route easy steps to a cheaper model and keep the strong model for hard steps, measuring each tier's quality with your evals

### Q16.
Which LLM response cache is correct?

- A) Keyed by `task_id` only, so each task reuses its first answer
- B) Keyed by the user's question text only, ignoring the model and the prompt version
- C) Keyed by a hash of the full prompt, the model, the parameters and the prompt version, used for deterministic calls such as temperature-0 classification
- D) One shared cache across all customers, keyed by the document's file name

### Q17.
How should a worker system detect stuck tasks?

- A) Wait for users to complain
- B) Running tasks update a heartbeat; a sweeper finds tasks whose heartbeat is older than a threshold, requeues or fails them, and records a metric
- C) Restart all workers every hour
- D) Mark every task that takes longer than the median duration as failed

### Q18.
A task reaches its per-task token budget halfway through its stages. What is the best behaviour?

- A) Stop further LLM calls for that task, finish with the deterministic fallbacks, mark the run `degraded` with a clear reason, and count it in a metric
- B) Keep calling the LLM; the budget is just a guideline
- C) Crash the worker so the task is retried from the start
- D) Raise the budget automatically for that task

### Q19.
What does an LLM observability tool such as Langfuse, Phoenix or LangSmith add beyond a generic tracing backend?

- A) It removes the need for evals
- B) It guarantees that no PII is ever stored
- C) It works only with one model provider
- D) It lets you browse traces with full prompts and responses, compare runs, attach eval scores and track token cost

### Q20.
CN14 found the app entry point logging at DEBUG level in production. What is the main risk, and the fix?

- A) DEBUG logs are slower to write; fix by switching to `print`
- B) DEBUG level disables tracing; fix by turning off logging
- C) Prompts and PII end up in the logs; set the log level per environment through configuration and redact sensitive fields
- D) No risk; more logs are always better in production

## Part 2: Coding Word Problems

### P1. The Log Scrubber
**Difficulty:** Medium
Lab 23 has an acceptance test that greps the captured logs for API keys and email addresses. Your logs are JSON, and some log calls pass whole dictionaries such as request headers or LLM call parameters. Build a redaction layer that removes secrets and PII *before* a record leaves the process.

**Requirements**
1. Write `redact(value)` that returns a **new** redacted copy of `value`, which may be a `dict`, `list`, `tuple`, `str` or any other scalar. Never mutate the input.
2. In dictionaries, replace the value of any key whose lowercased name contains one of `password`, `secret`, `token`, `api_key`, `apikey` or `authorization` with `"[REDACTED]"`, whatever the value's type.
3. In strings, replace email addresses with `"[EMAIL]"`, `Bearer <token>` with `"Bearer [REDACTED]"`, and strings that look like provider keys (a prefix such as `sk-` followed by 16 or more letters, digits, `_` or `-`) with `"[KEY]"`.
4. Recurse into nested containers up to a depth of 10. Beyond that, replace the value with `"[TRUNCATED]"`, so a cyclic or hostile structure can't hang the logger.
5. Write `class RedactingFilter(logging.Filter)` that formats the message first (`record.getMessage()`), redacts it, stores the result in `record.msg` and sets `record.args = None`. It must also redact any extra fields listed in a constructor argument `extra_fields` (for example `["llm_params", "headers"]`).
6. Write a pytest test that logs a message containing an email address, a bearer token and a `headers` dict through a real logger with your filter and a `StringIO` handler, and asserts that none of the secrets appear in the output.

**Example**
```text
redact({"user": "ana@example.com", "headers": {"Authorization": "Bearer abc.def"},
        "note": "key sk-AAAAAAAAAAAAAAAAAAAA used"})
-> {"user": "[EMAIL]", "headers": {"Authorization": "[REDACTED]"},
    "note": "key [KEY] used"}

log.info("retry for %s", "bob@corp.example")   -> message logged as "retry for [EMAIL]"
```

**Constraints / hints**
- Use only the standard library (`re` and `logging`). Building new containers as you recurse avoids mutating the input without needing `copy`.
- Compile the regular expressions once at module level.
- Redaction is a safety net, not a licence to log prompts. Decide what you log first.

### P2. The Quality Alert Evaluator
**Difficulty:** Hard
CN09's run was "completed" and useless. You will build the evaluator behind three alerts: two on quality and one on cost. It replays a stream of finished-task events and decides when alerts fire and when they resolve, so you can run the CN09 drill offline.

**Requirements**
1. Input: a list of events sorted by `ts` (seconds), each `{"ts": int, "task_id": str, "verdict": "ok" | "degraded" | "failed_quality", "preservation_rate": float | None, "cost_usd": float}`.
2. Write `evaluate(events, rules, *, window_s=3600, check_every_s=300) -> list[dict]`. Starting at the first event's `ts`, evaluate all rules every `check_every_s` seconds up to and including the last event's `ts`, using only events with `check_ts - window_s < ts <= check_ts`.
3. Support these rule types, each with `name`, `threshold`, `min_runs` and `severity` (`"page"` or `"ticket"`):
   - `degraded_rate`: the share of runs whose verdict is not `"ok"` is **greater than** the threshold;
   - `preservation_mean`: the mean of the non-`None` preservation rates is **less than** the threshold;
   - `cost_mean`: the mean `cost_usd` is **greater than** the threshold.
4. A rule is evaluated only if the window has at least `min_runs` relevant runs; otherwise its state doesn't change.
5. Emit `{"ts", "rule", "state": "firing", "value", "severity"}` when a rule's condition becomes true, and `{"ts", "rule", "state": "resolved", "value"}` when a firing rule's condition becomes false. Do not re-emit while the state is unchanged.
6. Round `value` to 3 decimals.

**Example**
```text
rules = [{"name": "degraded_rate", "type": "degraded_rate", "threshold": 0.3, "min_runs": 5, "severity": "page"}]
events: 10 ok runs at t=0, 200, ..., 1800, then 6 degraded runs at t=1900, 2000, ..., 2400
evaluate(events, rules)
-> [{"ts": 2400, "rule": "degraded_rate", "state": "firing", "value": 0.375, "severity": "page"}]
```

**Constraints / hints**
- Keep the evaluator a pure function of its inputs (no `time.time()`), so the drill is reproducible.
- A `deque` lets you slide the window efficiently, but a simple filter per check is fine for a first version.
- Think about what `min_runs` protects you from at 3 a.m., when only one task runs per hour.

### P3. The Cost Ledger and Model Picker
**Difficulty:** Medium
Finance wants a cost per task, and operations wants tasks to stop spending before they blow the budget. Build a small ledger that records every LLM call, enforces a per-task budget and picks the cheapest suitable model tier.

**Requirements**
1. Write `CostLedger(prices, budget_usd)`. `prices` maps a model name to `(usd_per_1k_input, usd_per_1k_output)`. Unknown models raise `ValueError`.
2. `ledger.estimate(model, in_tokens, out_tokens) -> Decimal` returns the cost of one call. Use `Decimal` (or integer micro-dollars), not floats.
3. `ledger.record(task_id, model, in_tokens, out_tokens, cached=False)` adds the call to the task. Cached calls cost 0 but are counted as cache hits.
4. `ledger.can_afford(task_id, model, in_tokens, out_tokens) -> bool` is checked **before** a call: the spend so far plus the estimate must not exceed `budget_usd`.
5. `ledger.choose_model(task_id, difficulty, tiers, in_tokens, out_tokens) -> str | None`. `tiers` is ordered cheapest first. `"easy"` picks the cheapest affordable tier; `"hard"` picks the strongest affordable tier. If nothing is affordable, return `None`, and the caller uses its deterministic fallback and marks the run degraded.
6. `ledger.summary(task_id)` returns `{"cost_usd": str, "calls": int, "cache_hits": int, "cache_hit_rate": float, "tokens_by_model": {model: {"in": int, "out": int}}}`.

**Example**
```text
prices = {"small": ("0.0002", "0.0008"), "large": ("0.003", "0.015")}
ledger = CostLedger(prices, budget_usd="0.05")
ledger.estimate("large", 2000, 500)                          -> Decimal("0.0135")
ledger.record("t1", "large", 2000, 500)
ledger.record("t1", "large", 2000, 500)
ledger.record("t1", "large", 2000, 500)                      # spent 0.0405
ledger.choose_model("t1", "hard", ["small", "large"], 2000, 500) -> "small"
ledger.summary("t1")["cost_usd"]                             -> "0.0405"
```

**Constraints / hints**
- `Decimal("0.003") * 2000 / 1000` is exact; the float version is not.
- Prices are configuration. Load them from the environment or a file, and never hardcode them in the logic.
- Export `summary()` values as metrics, but do **not** use `task_id` as a metric label; that creates one time series per task. Put it in traces and logs instead.

## Part 3: Book-Inspired Exercises

### E1. Golden Signals for an LLM Pipeline
**Inspired by:** Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.), *Site Reliability Engineering*, Chapter 6 "Monitoring Distributed Systems"
Translate each of the four golden signals into concrete measurements for your Part D project, both for the API and for the worker; for example, "saturation" for the worker might be queue depth or the oldest queued task's age. Then add a fifth column, *quality*, with the metric that would have caught CN09. For each signal, write whether it is a **symptom** (what users feel) or a **cause** (why it happens), and decide which ones deserve alerts.

### E2. An On-Call Shift for Your Agent
**Inspired by:** Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.), *Site Reliability Engineering*, Chapter 11 "Being On-Call"
Write the `RUNBOOK.md` entries for your three Lab 23 alerts. Each entry needs: what the alert means, the first three things to check (with the exact dashboard panel or trace query), how to mitigate within 15 minutes (for example, switching to a fallback model or pausing intake), and who to escalate to. Then estimate how many pages a week your thresholds would have produced over the last month of runs, and adjust any alert that would page more than about twice a week without needing action.

### E3. One Wide Event per LLM Call
**Inspired by:** Charity Majors, Liz Fong-Jones and George Miranda, *Observability Engineering*, Chapter 5 "Structured Events Are the Building Blocks of Observability"
Design the single structured event (or span) your pipeline emits for each LLM call. List 15–20 fields, such as `task_id`, `stage`, `llm_role`, `model`, `prompt_version`, input and output tokens, latency, `retry_number`, `parse_ok`, `fallback_used`, cost estimate and cache hit. Mark which fields are high-cardinality, and explain why they are fine on events and traces but harmful as metric labels. Finally, write three questions you could answer from these events that you couldn't answer from aggregated metrics alone.

### E4. A Quality SLO with an Error Budget
**Inspired by:** Charity Majors, Liz Fong-Jones and George Miranda, *Observability Engineering*, Chapter 12 "Using Service-Level Objectives for Reliability"
Define a service-level objective for *useful* output, not just *completed* output, for example: "over 28 days, 95% of tasks finish with `quality_verdict == ok`". Compute the error budget in tasks for your expected volume. Describe a fast-burn alert (page) and a slow-burn alert (ticket) on that budget, and decide what the team stops doing when the budget is exhausted (for example, freezing prompt changes until the eval set passes again).

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | D | Traces show the path and timing of a single request across services and stages. Metrics aggregate across tasks, and log searches lack the causal structure. |
| 2 | B | The SRE book's four golden signals are latency, traffic, errors and saturation. Option C lists telemetry types, not signals. |
| 3 | A | CN09's technical signals were green; only quality metrics (0% preservation, all cases quarantined) showed the failure, and they lived only in a report. Action item 5 adds alerts on them. |
| 4 | C | Lab 23 asks for one trace per task, a span per stage and a child span per LLM call with the GenAI attributes. Using emails as identifiers would also leak PII. |
| 5 | C | The GenAI semantic conventions standardise attribute names for model operations, so traces are vendor-neutral. They don't compute quality metrics. |
| 6 | A | Shared correlation IDs in structured logs connect a log line to its task, stage and trace. DEBUG level and full prompts add risk, not correlation. |
| 7 | D | Lab 23 rubric L3: redact before logs leave the process. Anything later means the secret has already been written or transmitted somewhere. |
| 8 | B | With `%`-style logging, the template is in `record.msg` and the values are in `record.args`; they are combined later by `getMessage()`. Redact the formatted message and clear `args`. |
| 9 | A | A provider outage with a growing backlog has user impact now and needs action. The other signals are individual failures or slow trends: dashboard or ticket. |
| 10 | D | A rising cost trend without immediate impact is ticket material, as in Design problem 23.1. Paging for it creates alert fatigue, and auto-shutdown causes an outage. |
| 11 | B | Non-actionable pages erode trust in paging, a central point of the SRE book's monitoring and on-call guidance. |
| 12 | C | A windowed quality-rate alert with a minimum sample catches CN09-style runs within the hour, without paging on one odd run. 5xx and compile failures were both clean in CN09. |
| 13 | A | Liveness answers "should this process be restarted?" and readiness answers "should it receive traffic now?". Mixing them up causes restart loops or traffic to unready instances. |
| 14 | B | Image layers and metadata are readable by anyone with the image, so the key leaks wherever the image goes; topic 23.7 says to keep secrets out of images. A private registry only narrows the audience. |
| 15 | D | Topic 23.6 recommends tiered models, cheap ones for easy steps. Evals confirm that the cheaper tier is good enough for each step. |
| 16 | C | A cache key must include everything that changes the answer, otherwise it serves stale or wrong results. Sharing across customers can disclose one customer's data to another. |
| 17 | B | Heartbeats plus a sweeper detect stuck work reliably, and the metric makes it visible. Median-based rules fail healthy long tasks. |
| 18 | A | Budgets cap unbounded consumption; the never-fail pipeline still delivers, but honestly marked as degraded. Silently exceeding the budget defeats its purpose. |
| 19 | D | Topic 23.3: these tools show prompts and responses per trace, compare runs, attach eval scores and track cost. They don't replace evals or guarantee PII safety. |
| 20 | C | CN14 row 8: DEBUG shipped to production leaks prompts and PII; set levels per environment and redact. |

### P1 solution
```pseudocode
SENSITIVE_KEYS = ("password", "secret", "token", "api_key", "apikey", "authorization")
EMAIL  = re.compile(r"[\w.+-]+@[\w-]+(\.[\w-]+)+")
BEARER = re.compile(r"(?i)\bBearer\s+[A-Za-z0-9._~+/=-]+")
KEY    = re.compile(r"\bsk-[A-Za-z0-9_-]{16,}")

function redact_str(s):
    s = BEARER.sub("Bearer [REDACTED]", s)
    s = KEY.sub("[KEY]", s)
    return EMAIL.sub("[EMAIL]", s)

function redact(value, depth=0):
    if depth > 10:                return "[TRUNCATED]"
    if value is dict:
        return {k: ("[REDACTED]" if any(w in str(k).lower() for w in SENSITIVE_KEYS)
                    else redact(v, depth + 1)) for k, v in value.items()}
    if value is list:             return [redact(v, depth + 1) for v in value]
    if value is tuple:            return tuple(redact(v, depth + 1) for v in value)
    if value is str:              return redact_str(value)
    return value                  # ints, floats, None, bools unchanged

class RedactingFilter(logging.Filter):
    init(extra_fields=()): self.extra_fields = extra_fields
    filter(record):
        record.msg = redact_str(record.getMessage()); record.args = None
        for f in self.extra_fields:
            if hasattr(record, f): setattr(record, f, redact(getattr(record, f)))
        if record.exc_info: record.exc_text = redact_str(format_exception(record.exc_info)); record.exc_info = None
        return True
```
**Edge cases:** keys that are not strings; bytes values (decode or replace them); exception tracebacks containing secrets (handled above); a dictionary that contains itself (the depth cap stops it); attach the filter to the **handler** so it also covers records from child loggers, because filters on a logger don't apply to records propagated from its children. **Common mistakes:** redacting `record.msg` without the args (Q8); mutating the caller's dictionary; matching only the exact key `"token"`, which misses `"x-api-token"`; redacting the bearer token after the email regex has already garbled it; testing `redact()` but never the real logging path.

### P2 solution
```pseudocode
function metric(rule, window):
    if rule.type == "degraded_rate":
        runs = window
        return None if len(runs) < rule.min_runs else count(e.verdict != "ok") / len(runs), ">"
    if rule.type == "preservation_mean":
        vals = [e.preservation_rate for e in window if e.preservation_rate is not None]
        return None if len(vals) < rule.min_runs else mean(vals), "<"
    if rule.type == "cost_mean":
        return None if len(window) < rule.min_runs else mean(e.cost_usd for e in window), ">"

function evaluate(events, rules, window_s=3600, check_every_s=300):
    if not events: return []
    firing = {r.name: False for r in rules}; out = []
    start, end = events[0].ts, events[-1].ts
    checks = list(range(start, end + 1, check_every_s))
    if checks[-1] != end: checks.append(end)                    # always evaluate at the last event
    for t in checks:
        window = [e for e in events if t - window_s < e.ts <= t]
        for r in rules:
            value, op = metric(r, window)
            if value is None: continue                          # not enough data: state unchanged
            cond = value > r.threshold if op == ">" else value < r.threshold
            if cond and not firing[r.name]:
                firing[r.name] = True
                out.append({ts: t, rule: r.name, state: "firing", value: round(value, 3), severity: r.severity})
            elif not cond and firing[r.name]:
                firing[r.name] = False
                out.append({ts: t, rule: r.name, state: "resolved", value: round(value, 3)})
    return out
```
Checking the example: at t = 2100 the window holds 10 ok and 3 degraded runs (0.231); at t = 2400 it holds 10 ok and 6 degraded runs (6/16 = 0.375 > 0.3), so the alert fires at 2400.

**Edge cases:** an empty stream; a window with only `None` preservation rates; the exact boundary `ts == check_ts - window_s` (excluded); a rule that fires and resolves in the same replay; check times that don't land on the last event's timestamp (handled by appending it). **Common mistakes:** firing on every check while the condition holds, so the pager rings every 5 minutes; no `min_runs`, so one degraded run at night is a 100% rate; counting `None` preservation as 0; using wall-clock time, which makes the drill non-reproducible; mixing up `>` and `<` between rule types.

### P3 solution
```pseudocode
class CostLedger:
    init(prices, budget_usd):
        self.prices = {m: (Decimal(i), Decimal(o)) for m, (i, o) in prices.items()}
        self.budget = Decimal(budget_usd); self.tasks = defaultdict(TaskStats)

    estimate(model, tin, tout):
        if model not in prices: raise ValueError(f"unknown model {model}")
        pin, pout = prices[model]
        return pin * tin / 1000 + pout * tout / 1000

    record(task_id, model, tin, tout, cached=False):
        cost = Decimal(0) if cached else estimate(model, tin, tout)   # also validates the model
        s = tasks[task_id]; s.cost += cost; s.calls += 1; s.cache_hits += cached
        s.tokens[model].in += tin; s.tokens[model].out += tout

    can_afford(task_id, model, tin, tout):
        return tasks[task_id].cost + estimate(model, tin, tout) <= budget

    choose_model(task_id, difficulty, tiers, tin, tout):
        order = tiers if difficulty == "easy" else reversed(tiers)
        for m in order:
            if can_afford(task_id, m, tin, tout): return m
        return None

    summary(task_id):
        s = tasks[task_id]
        return {cost_usd: f"{s.cost.normalize():f}", calls: s.calls, cache_hits: s.cache_hits,
                cache_hit_rate: round(s.cache_hits / s.calls, 3) if s.calls else 0.0,
                tokens_by_model: s.tokens}
```
Checking the example: one large call costs 0.003 × 2 + 0.015 × 0.5 = 0.0135. After three calls the task has spent 0.0405, and a fourth large call would reach 0.054 > 0.05, so `"hard"` falls back to `"small"` (0.0004 + 0.0004 = 0.0008).

**Edge cases:** an unknown difficulty value (treat it as `"hard"`, or reject it); zero tokens; a budget of 0; the summary of a task that has no calls; `str(Decimal(...).normalize())` producing exponent notation for round numbers such as `1E+1` (format with `:f`, as above). **Common mistakes:** checking the budget after the call instead of before; using floats, so totals drift; using `task_id` as a metric label; hardcoding prices; counting cached calls as paid.

### E1 solution
Example mapping. **Latency:** API p95 response time, plus worker task duration and stage durations. **Traffic:** tasks submitted per minute, plus LLM calls per minute. **Errors:** API 5xx, LLM call failures, tasks that failed outright. **Saturation:** queue depth, oldest-queued-task age, worker concurrency in use, the provider's rate-limit headroom. **Quality:** degraded-run rate and preservation rate. Symptoms: task duration, API errors, degraded-run rate. Causes: provider errors, queue depth. Alert mainly on symptoms (including quality) and keep causes on the dashboard for diagnosis.

### E2 solution
A good runbook entry reads, for example: "**Degraded-run rate > 30% for 60 min (page).** Meaning: users are receiving low-value output. Check: (1) the quality panel split by input type, (2) traces of the 3 most recent degraded tasks, looking at stage 01's operation count, (3) recent deploys or prompt changes. Mitigate: roll back the last prompt or model change, or enable the OCR fallback; post a status message. Escalate: the pipeline owner." The weekly page estimate comes from replaying last month's events through the P2 evaluator. Thresholds that page often without needing action move to ticket severity, or get a longer window.

### E3 solution
High-cardinality fields: `task_id`, `trace_id`, `prompt_version` (sometimes), the hashed `user_id` and `input_doc_hash`. On events and traces they enable slicing ("show every failed parse for prompt v7 on scanned PDFs"). As metric labels, each unique value creates a new time series, which explodes storage and cost. Example questions that need events: "Which prompt version causes most fallbacks on spreadsheets with more than 200 rows?", "Are retries concentrated on one model and one stage?", "What did the three most expensive tasks yesterday have in common?"

### E4 solution
Example: 2,000 tasks in 28 days with a 95% SLO gives an error budget of 100 non-ok tasks. A fast burn, such as using 5% of the budget (5 tasks) within an hour, pages. A slow burn, such as being on track to use the whole budget in about 10 days, opens a ticket. The policy when the budget is exhausted: freeze prompt and model changes, and spend engineering time on the top failure category from error analysis until the eval set and the live rate recover. The key point is that the SLO is on *quality_verdict*, which CN09's "completed" status would have failed.
