# Chapter 5 Assessment: From LLMs to Agentic Systems — The Bridge

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
According to the chapter's map from "limits of a single LLM call" to "agentic techniques", which technique primarily addresses the model's **knowledge cut-off**?

- A) Tools
- B) Retrieval
- C) Memory and state
- D) Reflection

### Q2.
What is the "augmented LLM" that the chapter calls the basic building block of every agentic system?

- A) A model that has been fine-tuned with reinforcement learning from human feedback
- B) A model plus a prompt template and a tuned temperature
- C) Several models whose answers are combined by voting
- D) A model given retrieval, tools and memory

### Q3.
Which statement best captures the difference between a **workflow** and an **agent**?

- A) In a workflow your code decides the sequence of steps; in an agent the model decides the next step in a loop, based on what it observes
- B) A workflow makes one LLM call; an agent makes more than one
- C) A workflow never uses tools; an agent always does
- D) A workflow is written in plain Python; an agent must be built with a framework

### Q4.
Which workflow pattern does this code implement?

```python
def handle(email: str) -> str:
    label = llm(f"Classify this email as Incident or Other:\n{email}").strip()
    if label == "Incident":
        return incident_pipeline(email)
    return reply_pipeline(email)
```

- A) Parallelization (voting)
- B) Reflection
- C) Routing
- D) An autonomous agent

### Q5.
A team is about to build its first LLM feature. What does the chapter describe as professional practice?

- A) Start with a fully autonomous agent, then constrain it when it misbehaves
- B) Start with a multi-agent design so each role can be specialised later
- C) Start with a workflow, and add autonomy only where the next step can't be known in advance
- D) Pick a framework first, then design the steps around what it offers

### Q6.
In prompt chaining, what is a **gate**?

- A) A programmatic check between steps that stops bad output before it reaches the next step
- B) An LLM call that decides which prompt to run next
- C) A human approval screen shown at the end of the chain
- D) A rate limiter that protects the provider's API

### Q7.
You run the same classification prompt three times and take the majority label. Which form of parallelization is this?

- A) Sectioning
- B) Voting
- C) Prompt chaining
- D) Routing

### Q8.
Moving a system further along the autonomy spectrum (towards a full agent) usually increases which of the following?

- A) Only latency; cost stays the same
- B) Nothing, as long as the model is strong enough
- C) Only token cost; behaviour stays just as predictable
- D) Flexibility, but also cost, latency, unpredictability and risk

### Q9.
Finance wants invoice PDFs turned into ledger entries. The steps (extract fields → validate totals → map accounts → write entry) are known in advance. Which design fits best?

- A) A prompt chain with validation gates between the steps
- B) An autonomous agent that decides which step to run next
- C) Parallel voting over the whole invoice
- D) A team of collaborating agents, one per field

### Q10.
IT wants a bot that investigates why last night's deployment failed, using logs, metrics and git history. Why is this the strongest candidate for a real agent?

- A) Because it reads log files, and only agents can read files
- B) Because it is a high-value task, and high-value tasks deserve autonomy
- C) Because the next investigation step depends on what the previous step found
- D) Because it needs the largest available model

### Q11.
Which of these is an example of **sectioning**?

- A) Classifying the same email three times and taking the majority label
- B) Classifying an email, then sending it to a specialised prompt for that class
- C) Asking the model to critique and rewrite its own draft
- D) Reviewing a pull request for security, style and performance as three independent concurrent calls, then merging the findings

### Q12.
Which of these is **not** one of the four agentic design patterns named in the chapter?

- A) Reflection
- B) Routing
- C) Planning
- D) Multi-agent collaboration

### Q13.
Three classification calls run in threads and append their labels to `votes` **in the order the threads finish**.

```python
from collections import Counter
votes = ["Incident", "Problem", "Request"]   # order of completion
label = Counter(votes).most_common(1)[0][0]
```

What is the problem with this tie handling?

- A) `Counter` raises an exception when two counts are equal
- B) `most_common(1)` returns the least common element
- C) On a tie the winner depends on which thread finished first, so the result is not deterministic between runs
- D) `Counter` cannot count string values

### Q14.
Besides accuracy, what cost benefit does routing enable?

- A) Easy inputs can be sent to a cheaper model, and only hard ones to an expensive model
- B) It removes the need for an evaluation set
- C) It guarantees the final answer is correct
- D) It eliminates hallucination in the downstream prompt

### Q15.
In the chapter's map, verification and reflection are the techniques that address which limit?

- A) The model can't take actions
- B) The knowledge cut-off
- C) No memory between calls
- D) Hallucination

### Q16.
You are decomposing "turn a 40-row spreadsheet of manual test cases into automated tests". Which step is the best candidate for an LLM call?

- A) Reading the spreadsheet's columns into Python objects
- B) Interpreting messy free-text step descriptions into structured actions
- C) Compiling the generated test code
- D) Writing the generated files to disk

### Q17.
What does the ApiForge stage map (CN08) show about where the LLM is called?

- A) Every stage calls the LLM at least once
- B) The LLM writes the generated test code from scratch
- C) Most stages never call an LLM, and each LLM role is narrow with a deterministic fallback
- D) The LLM decides at runtime which stage to run next

### Q18.
Lab 5 requires proof that routing sends **only** Incident and Problem emails to the issue-report step. What is the most reliable way to prove it?

- A) A unit test that drives the pipeline with a fake LLM returning scripted labels and asserts which functions were called
- B) Running the real model at temperature 0 and checking a few outputs by eye
- C) Reading the routing code carefully during code review
- D) Adding log lines and searching the logs after a production run

### Q19.
A chatbot "forgets" the user's name between two API calls. What is the reason?

- A) The model's weights changed between the two calls
- B) The temperature was set too high
- C) The user's name is newer than the model's knowledge cut-off
- D) Each call is stateless; the application must store state and send the relevant history with each call

### Q20.
On your eval set, a single classification call scores 82% with 1 call per email. Majority-of-3 voting scores 84% with 3 calls per email. Which statement is supported by these numbers?

- A) Voting is strictly better and should always be used
- B) Voting triples the LLM calls for a 2-point gain; whether that is worth it is a cost-versus-quality decision for this use case
- C) Voting reduced latency because the calls run in parallel
- D) The single call is more accurate than voting

## Part 2: Coding Word Problems

### P1. Build a Gated Prompt Chain Runner
**Difficulty:** Medium
Your team keeps writing the same "call the LLM, check the output, retry, fall back" code for every chain. You'll write one small, reusable runner. A chain is a list of steps; each step builds a prompt from the previous output, calls the LLM, and passes the result through a **gate** (a plain Python check). Use a fake LLM: a function that returns scripted replies from a list, so no API key is needed.

**Requirements**
1. Define a `Step` with: `name`, `make_prompt(prev: str) -> str`, `gate(output: str) -> bool`, `retries: int` (default 1) and `fallback: str | None`.
2. Implement `run_chain(steps, first_input, llm) -> ChainResult`. For each step, call `llm(prompt)`; if the gate rejects the output, retry up to `retries` times.
3. If all attempts fail, use `fallback` if it is set; otherwise stop the chain and return `status="gate_failed"` with the failing step's name.
4. Record a trace entry per attempt: step name, attempt number, output, and whether the gate passed or the fallback was used.
5. Return `ChainResult(status, final_output, trace, llm_calls)`.

**Example**
```
fake replies: ["Incdent", "Incident", "Server down since 9am"]
steps: classify (gate: output in {Incident, Request, Problem, Change}, fallback "Request")
       summarise (gate: 0 < len(output) <= 200, no fallback)
run_chain(steps, "Our server is down!", fake_llm)
→ status="ok", final_output="Server down since 9am", llm_calls=3
  trace: classify#1 rejected, classify#2 passed, summarise#1 passed
```

**Constraints / hints**
- The runner must not know anything about emails; everything specific lives in the `Step` objects.
- Strip whitespace before gating, but store the raw output in the trace.
- Write at least four tests with the fake LLM: pass first time, pass on retry, fallback used, and hard failure.

### P2. Build a Cost-Aware Router
**Difficulty:** Easy
A help desk gets questions that range from "What are your opening hours?" to multi-paragraph billing disputes. Sending everything to the large model is expensive. Build a router that classifies each question cheaply and sends it to the right handler, and that reports what the routing saved.

**Requirements**
1. First try a **rule-based** classifier: keyword rules map a question to `faq`, `billing` or `technical`. If exactly one category matches, use it without calling an LLM.
2. If zero or several categories match, call a fake `small_llm(question)` that returns a label. If the label isn't one of the three, route to `technical` (the safe default).
3. Route `faq` to a `small` handler, and `billing` and `technical` to a `large` handler. Handlers are fake functions that return a string.
4. Use a price table, e.g. `{"small": 1, "large": 10}` cost units per call, and the classifier call costs 1 unit.
5. `route_all(questions)` returns per-question results (label, how it was decided: `rule`, `llm` or `default`, handler used) and a summary comparing total cost against "everything goes to large".

**Example**
```
questions = ["What are your opening hours?",
             "I was charged twice and the app crashes"]
→ q1: label=faq, decided_by=rule, handler=small, cost=1
  q2: rules match billing AND technical → small_llm → "billing"
      label=billing, decided_by=llm, handler=large, cost=1+10=11
summary: routed_cost=12, all_large_cost=20, saving=40%
```

**Constraints / hints**
- Keep the rules as data (a dict of category → keywords), not as a chain of `if` statements.
- Match keywords case-insensitively on word boundaries so "bill" doesn't match "billion".
- Test the default path with a fake LLM that returns nonsense.

### P3. Build a Parallel Sectioning Reviewer
**Difficulty:** Medium
A documentation team wants every new article reviewed for **clarity**, **accuracy** and **tone**. The three reviews are independent, so you'll run them at the same time and merge the results. Some reviewers are slow or crash, and the merged report must still come out.

**Requirements**
1. Implement `review(article, reviewers, timeout_s)` where `reviewers` is a dict of `section_name → function(article) -> list[str]` (a list of findings). The functions stand in for LLM calls.
2. Run all reviewers concurrently with `concurrent.futures.ThreadPoolExecutor`.
3. If a reviewer raises an exception or exceeds `timeout_s`, record that section as `{"status": "failed", "reason": ...}` instead of crashing.
4. Merge the results into a report whose sections always appear in the order the reviewers were given, regardless of finishing order.
5. The report has an overall `status`: `complete` if every section succeeded, `partial` if at least one failed, `failed` if all failed.

**Example**
```
reviewers = {"clarity": fast_ok, "accuracy": raises_error, "tone": slow_ok}
review(article, reviewers, timeout_s=2)
→ {"status": "partial",
   "sections": {"clarity":  {"status": "ok", "findings": ["Define 'RAG' on first use"]},
                "accuracy": {"status": "failed", "reason": "ValueError: ..."},
                "tone":     {"status": "ok", "findings": []}},
   "elapsed_s": 1.2}
```

**Constraints / hints**
- Use `time.sleep` inside the fake reviewers to prove the run is concurrent: three 1-second reviewers should finish in about 1 second, not 3.
- A thread that times out may keep running in the background; your report must not wait for it.
- Don't let a reviewer's exception message leak a full stack trace into the report; record the type and a short message.

## Part 3: Book-Inspired Exercises

### E1. PEAS for the Support Desk
**Inspired by:** Stuart Russell & Peter Norvig, *Artificial Intelligence: A Modern Approach*, Chapter 2 "Intelligent Agents"
Write a PEAS description (Performance measure, Environment, Actuators, Sensors) for the Lab 5 support-desk system. Then classify its task environment on three dimensions: fully vs partially observable, episodic vs sequential, and static vs dynamic. Finally, explain in two sentences how your classification supports using a workflow instead of an agent.

### E2. Spot the Pattern
**Inspired by:** Antonio Gulli, *Agentic Design Patterns*, chapters on Prompt Chaining, Routing and Parallelization
For each of these four features, name the workflow pattern(s) you would use (chaining, routing, sectioning, voting) and one gate or check you'd add: (a) translating a product page into five languages; (b) a moderation filter that must be very confident before auto-deleting a post; (c) turning a meeting transcript into action items, then into calendar invites; (d) a single inbox that receives sales leads, job applications and spam.

### E3. Compounding Errors
**Inspired by:** Chip Huyen, *AI Engineering*, Chapter 6 "RAG and Agents" (the discussion of agent failure modes)
Suppose each step of a pipeline is correct 95% of the time, independently. (a) Compute the end-to-end success rate for 3, 10 and 20 steps. (b) A gate between steps catches 80% of the errors at each step and a single retry then succeeds. Estimate the new per-step success rate and the new 10-step success rate. (c) In two sentences, explain what this says about adding autonomy (more steps) without adding checks.

### E4. Orthogonal Steps
**Inspired by:** Andrew Hunt & David Thomas, *The Pragmatic Programmer* (20th Anniversary Edition), Chapter 2 "A Pragmatic Approach", topic "Orthogonality"
Take your Lab 5 pipeline. List each step and what it depends on (the model client, the prompt file, the Pydantic schema, other steps). Identify one place where changing the LLM provider or a prompt would force changes in an unrelated step, and refactor the design (on paper) so each step could be swapped between "LLM call" and "plain code" without touching the others.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | B | The chapter maps the knowledge cut-off to retrieval: the system looks up current information and puts it into the context. |
| 2 | D | The augmented LLM is the model plus retrieval, tools and memory; every system in the course composes these calls with ordinary code. |
| 3 | A | The defining difference is who chooses the next step: your code (workflow) or the model in a loop (agent). Call count, tool use and framework choice don't define it. |
| 4 | C | The input is classified first and then sent to a different pipeline depending on the label; that is routing. |
| 5 | C | The chapter's central judgement is "use the least autonomy that solves the problem": start with a workflow and add autonomy only where the next step can't be known in advance. |
| 6 | A | A gate is a programmatic check between chain steps that stops invalid output early. |
| 7 | B | Running the same task several times and aggregating the results is voting; sectioning splits a task into different independent sub-tasks. |
| 8 | D | More autonomy brings flexibility but also more cost, latency, unpredictability and risk. |
| 9 | A | The steps are known in advance, so a chain with validation gates is enough; autonomy would add cost and variance without benefit. |
| 10 | C | An agent is justified when the next step depends on what was observed, which is the nature of an investigation. |
| 11 | D | Sectioning runs different independent sub-tasks concurrently and merges them; option A is voting, B is routing, C is reflection. |
| 12 | B | The four patterns are reflection, tool use, planning and multi-agent collaboration; routing is a workflow pattern. |
| 13 | C | `Counter.most_common` keeps first-inserted order among equal counts, so with completion-order input the tie winner depends on thread timing. Lab 5 asks for deterministic tie handling, e.g. collect votes in submission order and apply an explicit tie rule. |
| 14 | A | Routing lets cheap models handle easy cases and reserves expensive models for hard ones. |
| 15 | D | Verification and reflection are mapped to hallucination: checking output against something external catches made-up content. |
| 16 | B | Parsing, compiling and writing files are deterministic code; interpreting messy natural-language text is where an LLM adds value. |
| 17 | C | In CN08, 10 of 18 stages never call an LLM, the others call it under narrow conditions, and every LLM role has a deterministic fallback. |
| 18 | A | A fake LLM makes the routing decision reproducible, and the test can assert exactly which steps ran for each label. |
| 19 | D | LLM API calls are stateless; memory is something the application provides by storing state and resending relevant context. |
| 20 | B | The data shows a small gain at three times the calls; the numbers support a trade-off decision, not a blanket rule. Parallel calls don't make voting faster than one call. |

### P1 solution
```pseudocode
dataclass Step: name, make_prompt, gate, retries = 1, fallback = None
dataclass ChainResult: status, final_output, trace, llm_calls

function run_chain(steps, first_input, llm):
    prev = first_input; trace = []; calls = 0
    for step in steps:
        accepted = None
        for attempt in 1 .. step.retries + 1:
            raw = llm(step.make_prompt(prev)); calls += 1
            out = raw.strip()
            ok = step.gate(out)
            trace.append({step: step.name, attempt, output: raw, gate_passed: ok})
            if ok: accepted = out; break
        if accepted is None:
            if step.fallback is not None:
                trace.append({step: step.name, fallback_used: step.fallback})
                accepted = step.fallback
            else:
                return ChainResult("gate_failed", None, trace, calls) with failed_step = step.name
        prev = accepted
    return ChainResult("ok", prev, trace, calls)

fake_llm(replies): it = iter(replies); return lambda prompt: next(it)
```
**Edge cases:** an empty step list (return the input with status `ok`); a gate that raises an exception (treat as rejected); a fake LLM that runs out of replies (the test should fail loudly, not hang); `retries=0`. **Common mistakes:** retrying forever; passing the rejected output to the next step; counting the fallback as an LLM call; hard-coding email labels inside the runner.

### P2 solution
```pseudocode
RULES = {faq: [hours, open, address], billing: [charge, charged, invoice, refund, bill],
         technical: [crash, crashes, error, login, bug]}   # list inflected forms explicitly; \b stops "bill" matching "billion"
PRICES = {small: 1, large: 10}; CLASSIFIER_COST = 1
HANDLER_FOR = {faq: small, billing: large, technical: large}

function classify(q):
    matches = {cat for cat, words in RULES if any(regex(r"\b" + w + r"\b", q, IGNORECASE))}
    if len(matches) == 1: return (only(matches), "rule", 0)
    label = small_llm(q).strip().lower()
    if label in RULES: return (label, "llm", CLASSIFIER_COST)
    return ("technical", "default", CLASSIFIER_COST)

function route_all(questions):
    results = []; routed = 0
    for q in questions:
        label, how, cost = classify(q)
        h = HANDLER_FOR[label]; answer = HANDLERS[h](q)
        cost += PRICES[h]; routed += cost
        results.append({q, label, decided_by: how, handler: h, cost, answer})
    all_large = len(questions) * PRICES[large]
    return results, {routed_cost: routed, all_large_cost: all_large,
                     saving: 1 - routed / all_large if all_large else 0}
```
**Edge cases:** an empty question list (avoid division by zero); a question with no keywords; LLM labels with different case or trailing whitespace; a negative "saving" when many questions need the classifier and the large model. **Common mistakes:** substring matching ("bill" in "billion"); forgetting the classifier's own cost; making `faq` the default even though a wrong cheap answer to a technical question is worse.

### P3 solution
```pseudocode
function review(article, reviewers, timeout_s):
    start = now(); deadline = start + timeout_s
    pool = ThreadPoolExecutor(max_workers = len(reviewers))
    futures = {name: pool.submit(fn, article) for name, fn in reviewers}   # dict keeps order
    sections = {}
    for name, fut in futures:                          # iterate in given order
        remaining = max(0, deadline - now())
        try:
            sections[name] = {status: ok, findings: fut.result(timeout = remaining)}
        except TimeoutError:
            sections[name] = {status: failed, reason: "timeout"}
        except Exception as e:
            sections[name] = {status: failed, reason: type(e).__name__ + ": " + short(str(e))}
    pool.shutdown(wait = False, cancel_futures = True)   # don't wait for stragglers
    ok = count(s.status == ok for s in sections)
    status = complete if ok == len(sections) else (failed if ok == 0 else partial)
    return {status, sections, elapsed_s: now() - start}
```
**Edge cases:** an empty `reviewers` dict (decide and document: `complete` with no sections, or `failed`); a reviewer returning a non-list (validate and mark failed); all reviewers timing out. **Common mistakes:** using a per-future timeout of `timeout_s` each, so total time becomes `n × timeout_s` (use a shared deadline); using `with ThreadPoolExecutor()` whose exit waits for slow threads; building the report with `as_completed`, so section order changes between runs.

### E1 solution
- **P:** correct ticket type, useful reply draft, complete issue reports, low cost per email, latency.
- **E:** the inbox and its emails, ticket system, customers.
- **A:** writing a label, a draft reply and an issue report.
- **S:** the email text and metadata.

Classification: **partially observable** (the email may lack details), **episodic** (each email is handled independently; one decision doesn't affect the next), and **static** while a single email is processed. An episodic, static task with a known procedure doesn't need a model to choose the next step, so a workflow is enough. An agent would be justified only if handling required sequential exploration, such as looking up the customer's history depending on what the email says.

### E2 solution
- (a) **Sectioning**: one translation per language in parallel. Check: placeholders and links are preserved, and the length ratio is within bounds.
- (b) **Voting**: auto-delete only when, say, 3 of 3 votes agree; otherwise send to a human. Check: unanimity threshold.
- (c) **Chaining**: extract action items → validate (owner and date present) → create invites. Gate: schema validation before any invite is sent.
- (d) **Routing**: classify, then use a specialised handler per type; spam is dropped. Check: the label must be in the allowed set, with a fallback to human triage.

### E3 solution
(a) 0.95³ ≈ 0.857; 0.95¹⁰ ≈ 0.599; 0.95²⁰ ≈ 0.358.
(b) Per step: 0.95 + 0.05 × 0.8 = 0.99 (errors that are caught get fixed by the retry). Over 10 steps: 0.99¹⁰ ≈ 0.904.
(c) Every extra step multiplies in another chance of failure, so long autonomous runs degrade quickly. Checks between steps are what keep multi-step systems reliable, and they are cheaper than a bigger model.

### E4 solution
A typical finding is that `classify.py` builds the provider client itself and returns a provider-specific response object, which `route.py` then reads (e.g. `resp.choices[0]...`). Changing provider breaks routing, which is unrelated. Refactor:
- every step has the signature `step(input: Model) -> Model` with plain Pydantic types;
- LLM steps receive an injected `llm(prompt) -> str` function;
- prompts live in files that only their own step reads.

Now `classify` can be swapped for a keyword classifier (as in P2) without touching `route.py`, and tests inject a fake `llm`.
