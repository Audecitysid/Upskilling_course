# Chapter 10 Assessment: Multi-Agent Architectures

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Which situation is the strongest signal that a multi-agent design may help?

- A) A single extraction step that one prompt already handles well.
- B) Three steps where each needs the full output of the previous one to make any decision.
- C) Several independent sub-tasks that need different tools and prompts, and that could run in parallel.
- D) A team that wants the system to look more sophisticated in a demo.

### Q2.
Which pair of facts is the strongest signal that you should **not** split a task across agents?

- A) The steps are tightly coupled, and you cannot evaluate each role on its own.
- B) The sub-tasks are separable, and each one can be evaluated on its own.
- C) The context window overflows, and the parts can run in parallel.
- D) The sub-tasks need different tools, and they have clear interfaces.

### Q3.
Which description matches the **orchestrator–workers (supervisor)** architecture?

- A) Peer agents pass control to each other with no central coordinator.
- B) Every agent broadcasts every message to every other agent.
- C) A fixed chain where each step always calls the next one.
- D) A central agent breaks the task down, delegates sub-tasks to workers and combines their results.

### Q4.
How does a **swarm** differ from a simple **handoff** chain?

- A) A swarm always has a supervisor; a handoff chain never does.
- B) In a swarm, the agents themselves choose which peer to hand off to, so routing is more autonomous and less predictable.
- C) A swarm cannot use tools.
- D) There is no difference; the terms are synonyms for a linear pipeline.

### Q5.
A top-level supervisor delegates to a "research supervisor" and a "writing supervisor", and each of those manages its own workers. What is this architecture called?

- A) Hierarchical.
- B) Swarm.
- C) All-to-all.
- D) Evaluator–optimizer.

### Q6.
Why is **all-to-all** messaging between agents rarely a good idea?

- A) It is impossible to implement with current LLM APIs.
- B) It always costs less but produces lower quality.
- C) Message paths grow quickly with the number of agents, which makes cost, ordering and debugging hard to control.
- D) It prevents agents from using a shared tool.

### Q7.
A supervisor passes the **entire** shared state, including all other workers' raw outputs, to every worker. What is the main improvement?

- A) Give every worker an even larger model so it can read everything.
- B) Remove the shared state and let workers ask each other for data.
- C) Run all workers sequentially so they see each other's outputs.
- D) Give each worker only its own slice of state, which shrinks context, cost and the blast radius of a confused worker.

### Q8.
Where should a cheap **sensitivity or safety gate** go in a multi-agent pipeline?

- A) After the writer agent, so it can judge the final text.
- B) At the start, so out-of-scope or unsafe requests are refused or rerouted before any expensive work.
- C) Between every pair of agents, as an LLM judge.
- D) Only in the evaluation harness, not in the runtime.

### Q9.
In ApiForge's safety classifier (ALG06), a test case's safety verdict is `unknown`. How is it treated?

- A) Like `destructive`: it may not run live without an explicit override.
- B) Like `read_only`: it runs live by default.
- C) It is dropped from the output.
- D) An LLM is asked to decide.

### Q10.
What problem does an agent-to-agent protocol such as **A2A** address?

- A) Compressing long conversations into summaries.
- B) Letting one model call a local Python function.
- C) Letting independent agents, possibly built by different vendors, discover each other and exchange tasks in a standard way.
- D) Storing long-term memory in a vector database.

### Q11.
Which statement correctly contrasts **MCP** with **A2A**?

- A) They are two names for the same protocol.
- B) MCP is for agent-to-agent delegation; A2A is for connecting tools.
- C) Both are prompt-formatting standards.
- D) MCP connects an agent to tools, resources and prompts; A2A connects agents to other agents.

### Q12.
ApiForge follows a known 18-step procedure, and auditability plus never-fail delivery matter most. Which architecture fits best?

- A) An autonomous swarm.
- B) A linear staged pipeline with gates and a bounded repair loop.
- C) All-to-all messaging between 18 agents.
- D) A single ReAct agent with all 18 steps as tools.

### Q13.
A 7-agent invoice system (reader, extractor, validator, critic, formatter, reviewer, approver) costs 9× a single call and is *less* accurate than a chain. What is the most likely main cause?

- A) Context is fragmented across agents and errors compound at each handoff, while some roles duplicate each other.
- B) Seven agents is below the minimum needed for invoice processing.
- C) The model is too large for multi-agent use.
- D) The agents are not using enough tokens.

### Q14.
A knowledge assistant queries several independent knowledge sources. Why is a parallel fan-out to source agents justified here?

- A) Fan-out always improves answer accuracy.
- B) Fan-out removes the need for a synthesiser.
- C) The sources are independent, so querying them in parallel cuts latency without coupling the parts.
- D) Parallel agents use fewer tokens than one sequential agent.

### Q15.
Multi-agent research systems can use many times more tokens than a single chat turn. When is that cost most likely worth paying?

- A) For simple, single-fact lookups.
- B) For tasks with tightly coupled steps.
- C) When latency must be as low as possible on a small budget.
- D) For high-value, broad tasks that split into many independent lines of inquiry.

### Q16.
In the Architecture Zoo lab, which rubric check should be done **deterministically**, without an LLM judge?

- A) "The brief covers the topic well."
- B) "Every citation ID exists in the passage collection."
- C) "The tone is appropriate."
- D) "The brief is insightful."

### Q17.
When does an **evaluator–optimizer** loop earn its place in a design?

- A) When there is a reliable verifier (ideally deterministic, like a compiler or citation check) whose feedback can drive a bounded number of fixes.
- B) Whenever a second LLM is cheaper than the first.
- C) Only when no verifier exists, so the critic invents its own criteria.
- D) When the loop can run without any round limit.

### Q18.
Read this supervisor loop. What is the most important defect?

```python
def supervise(task):
    notes = []
    while True:
        decision = llm_choose_worker(task, notes)   # "researcher" | "writer" | "done"
        if decision == "done":
            return notes[-1]
        notes.append(WORKERS[decision](task, notes))
```

- A) It uses a dict to look up workers.
- B) The workers receive the task.
- C) Delegation is unbounded: if the LLM never says `"done"`, it loops forever; it needs a round cap and a defined fallback.
- D) It returns the last note instead of the first.

### Q19.
You compare a chain, a supervisor and an evaluator–optimizer. What makes the comparison fair?

- A) Each version gets its own tools and its own rubric, tuned for it.
- B) Run each version on a different set of topics.
- C) Use a stronger model for the version you expect to win.
- D) All versions share the same tools, gate, rubric and topic set, so only the architecture differs.

### Q20.
A concierge assistant handles many unrelated user intents (travel, payroll, IT tickets). Which architecture fits best?

- A) A single fixed linear pipeline.
- B) A supervisor that routes to small specialist sub-agents.
- C) All-to-all messaging between intent agents.
- D) An evaluator–optimizer loop.

## Part 2: Coding Word Problems

### P1. The Handoff Referee
**Difficulty:** Medium
Your team built three peer agents (triage, billing, tech) that hand conversations to each other. Last week two of them handed a ticket back and forth 40 times. You will write the runtime that referees handoffs.

**Requirements**
1. An agent is a function `agent(message: str, history: list[dict]) -> Final | Handoff`, where `Final(text)` ends the run and `Handoff(target, note)` passes control.
2. `run_handoffs(agents: dict[str, Callable], start: str, message: str, max_hops: int = 5) -> dict`.
3. Record every hop in a transcript: `{"from", "to", "note"}`.
4. Stop with `outcome = "unknown_target"` if an agent hands off to a name not in `agents`.
5. Stop with `outcome = "ping_pong"` when the last four handoffs alternate between the same two agents (A→B, B→A, A→B, B→A: two full round trips).
6. Stop with `outcome = "hop_limit"` after `max_hops` handoffs. Otherwise `outcome = "final"`.
7. Always return `{"outcome", "answer" (or None), "last_agent", "transcript"}`; never raise for agent-logic problems.

**Example**
```
triage -> Handoff("billing") ; billing -> Handoff("tech") ; tech -> Final("Reset done")
-> {"outcome": "final", "answer": "Reset done", "last_agent": "tech", "transcript": [2 hops]}

billing -> Handoff("tech"); tech -> Handoff("billing"); billing -> Handoff("tech"); tech -> Handoff("billing")
-> {"outcome": "ping_pong", ...}
```

**Constraints / hints**
- Use small dataclasses for `Final` and `Handoff`; fake agents are plain functions with scripted behaviour.
- Ping-pong detection only needs the last five entries of the "who ran" sequence (X, Y, X, Y, X).
- If an agent raises, return `outcome = "agent_error"` with the agent's name.

### P2. Supervisor on a Budget
**Difficulty:** Hard
A supervisor splits a research question into sub-questions, sends them to workers in parallel and merges the answers. Finance has set a hard token budget per request.

**Requirements**
1. `plan(question) -> list[str]` is a fake planner that returns 1–6 sub-questions (scripted in tests).
2. `worker(sub_q) -> {"answer": str, "tokens": int, "citations": list[str]}` is a fake worker; some calls are slow or raise.
3. `supervise(question, budget_tokens: int, per_worker_timeout_s: float, max_workers: int = 3) -> dict`.
4. Before dispatching, estimate 500 tokens per sub-question. If the estimate exceeds the budget, keep only the first sub-questions that fit and record the rest as `skipped_budget`.
5. Run the kept workers in parallel; a worker that exceeds the timeout or raises is recorded in `failed` with a reason.
6. Merge answers in plan order. Report `tokens_used` (sum of actual tokens) and `status`: `"complete"` if every sub-question was answered, `"partial"` if at least one was answered, `"failed"` if none were.
7. Never return an answer that claims completeness when sub-questions were skipped or failed.

**Example**
```
plan -> ["q1", "q2", "q3", "q4"], budget 1600 tokens -> keep q1..q3, skipped_budget ["q4"]
q2 times out -> answered [q1, q3], failed [{"q": "q2", "reason": "timeout"}], status "partial"
```

**Constraints / hints**
- Use `ThreadPoolExecutor` with `future.result(timeout=...)`; a fake clock is optional.
- Deduplicate citations across workers in the merged output.
- Keep `plan` and `worker` injectable so tests need no LLM.

### P3. The Decision Matrix Calculator
**Difficulty:** Easy
Your manager wants architecture choices backed by numbers. Write a scorer that ranks candidate architectures and explains its choice.

**Requirements**
1. Input: `criteria` = weights such as `{"cost": 3, "latency": 2, "control": 3, "debuggability": 2, "blast_radius": 2, "evaluability": 3}`, and `options` = list of `{"name", "llm_calls", "scores": {criterion: 1..5}}` where 5 is best.
2. Compute each option's weighted score: `sum(weight * score) / sum(weights)`, rounded to 2 decimals.
3. Support hard constraints such as `{"control": 3}`: any option scoring below the minimum on that criterion is vetoed and listed with the reason.
4. Ties (equal rounded score) are broken in favour of fewer `llm_calls`, then by name.
5. Return `{"ranking": [...], "vetoed": [...], "recommendation": name, "reason": str}`. If all options are vetoed, `recommendation` is `None`.
6. Reject scores outside 1..5 and criteria missing from an option with a `ValueError`.

**Example**
```
chain:       llm_calls 3, scores all 4 except latency 5
supervisor:  llm_calls 6, scores cost 2, control 3, ...
-> recommendation "chain", reason "highest weighted score (4.13)"
```

**Constraints / hints**
- Keep the scoring pure; print a Markdown table as a separate function.
- Write one test where two options tie and the simpler one wins.

## Part 3: Book-Inspired Exercises

### E1. Two Teams, One Task
**Inspired by:** Antonio Gulli, *Agentic Design Patterns*, chapter "Multi-Agent Collaboration"
For the task "produce a weekly competitor summary from 5 public sources", sketch two designs: a supervisor with workers and a linear chain. For each, mark the points where an error can enter, where it could be caught, and which single component you would evaluate first. Then state which design you would ship and the evidence that would change your mind.

### E2. Routing Slip or Process Manager?
**Inspired by:** Gregor Hohpe and Bobby Woolf, *Enterprise Integration Patterns*, "Message Routing" chapter (Routing Slip and Process Manager patterns)
Map a linear agent pipeline to a routing slip (the route is decided up front and travels with the work) and a supervisor to a process manager (a central component decides each next step from the current state). For each, give one agent scenario where it is the better fit, and one failure that is easier to debug in that style.

### E3. Contain the Confused Worker
**Inspired by:** Michael T. Nygard, *Release It!* (2nd ed.), Chapter 4 "Stability Antipatterns" (Cascading Failures) and Chapter 5 "Stability Patterns" (Bulkheads)
In a supervisor system, one worker's tool starts returning garbage, and the supervisor keeps retrying it while other workers wait. Describe how the failure cascades, and propose three bulkhead-style controls (resource, time and data isolation) that would keep the other workers productive.

### E4. Compounding Errors
**Inspired by:** Chip Huyen, *AI Engineering*, Chapter 6 "RAG and Agents" (agent failure modes)
Suppose each handoff between agents preserves the correct information with probability 0.95, independently. Compute the probability that the information survives a 3-agent chain and a 7-agent chain. Then explain two design changes that improve end-to-end accuracy more than adding another reviewer agent.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | C | Separable parts needing different tools and running in parallel are the main signs for multi-agent. |
| 2 | A | Tight coupling and roles you cannot evaluate separately are the signs not to split. |
| 3 | D | Orchestrator–workers is a central agent that decomposes, delegates and combines. |
| 4 | B | In a swarm, agents choose whom to hand off to; more routing autonomy means less predictability. |
| 5 | A | Nested supervisors form a hierarchy. |
| 6 | C | All-to-all communication grows message paths quickly and is hard to control and debug. |
| 7 | D | Giving each worker only its slice reduces context, cost and blast radius. |
| 8 | B | Cheap gates go early so expensive work never starts on refused requests. |
| 9 | A | ALG06 treats unknown like destructive: blocked from live runs without an override. |
| 10 | C | A2A standardises discovery and task exchange between independent agents. |
| 11 | D | MCP plugs tools/resources/prompts into an agent; A2A connects agents to agents. |
| 12 | B | A known procedure where auditability matters fits a staged pipeline with gates (CN04). |
| 13 | A | Fragmented context, compounding handoff errors and duplicated roles explain worse cost and accuracy. |
| 14 | C | Independent sources can be queried in parallel to cut latency (CN04). |
| 15 | D | The token multiplier pays off on high-value, broad, parallelisable tasks. |
| 16 | B | Citation existence is a lookup against the collection and should be checked deterministically. |
| 17 | A | Evaluator–optimizer works where a reliable verifier drives a bounded number of fixes. |
| 18 | C | The loop has no cap; an LLM that never says "done" loops forever. |
| 19 | D | A fair comparison changes only the architecture and keeps tools, gate, rubric and topics fixed. |
| 20 | B | Many unrelated intents fit a supervisor routing to small specialists (CN04). |

### P1 solution
```pseudocode
function run_handoffs(agents, start, message, max_hops=5):
    current, history, transcript, ran = start, [], [], [start]
    if current not in agents: return {outcome: "unknown_target", answer: None, last_agent: None, transcript}
    loop:
        try: result = agents[current](message, history)
        except Exception: return {outcome: "agent_error", answer: None, last_agent: current, transcript}
        if result is Final:
            return {outcome: "final", answer: result.text, last_agent: current, transcript}
        transcript.append({from: current, to: result.target, note: result.note})
        history.append({agent: current, note: result.note})
        if result.target not in agents:
            return {outcome: "unknown_target", answer: None, last_agent: current, transcript}
        ran.append(result.target)
        if len(ran) >= 5 and ran[-5:] matches pattern X,Y,X,Y,X with X != Y:
            return {outcome: "ping_pong", answer: None, last_agent: current, transcript}
        if len(transcript) >= max_hops:
            return {outcome: "hop_limit", answer: None, last_agent: result.target, transcript}
        current = result.target
```
**Edge cases:** an agent hands off to itself (treat as a hop; the hop limit stops it); `max_hops = 0`; the start agent is unknown. **Common mistakes:** checking the hop limit before recording the hop, so the transcript is short by one; detecting ping-pong on any repeated agent (A→B→C→A is legitimate); letting an agent's exception crash the runtime.

### P2 solution
```pseudocode
function supervise(question, budget, timeout, max_workers=3):
    subs = plan(question)
    affordable = budget // 500
    kept, skipped = subs[:affordable], subs[affordable:]
    answers = dict; failed = []; tokens = 0
    with ThreadPool(max_workers) as pool:
        futures = [(q, pool.submit(worker, q)) for q in kept]
        for q, f in futures:
            try:
                r = f.result(timeout=timeout)
                answers[q] = r; tokens += r.tokens
            except Timeout: failed.append({q, reason: "timeout"})
            except Exception as e: failed.append({q, reason: str(e)})
    merged = [answers[q] for q in kept if q in answers]           # plan order
    citations = dedupe_preserving_order(flatten(a.citations for a in merged))
    status = "complete" if not skipped and not failed
             else "partial" if merged
             else "failed"
    return {answers: merged, citations, tokens_used: tokens,
            skipped_budget: skipped, failed, status}
```
**Edge cases:** the budget fits zero sub-questions (status `failed`, everything skipped); the planner returns an empty list; actual tokens exceed the estimate (report it; optionally flag `over_budget`). **Common mistakes:** merging in completion order; reporting `complete` when items were skipped; waiting on futures in a way that stacks timeouts (with `max_workers` lower than the number of tasks, a queued task's wait includes queue time, so document or measure from submission).

### P3 solution
```pseudocode
function score(criteria, options, constraints={}):
    total_w = sum(criteria.values)
    ranked, vetoed = [], []
    for o in options:
        for c in criteria:
            if c not in o.scores: raise ValueError(missing c)
            if not 1 <= o.scores[c] <= 5: raise ValueError(out of range)
        violations = [c for c, minimum in constraints if o.scores[c] < minimum]
        if violations: vetoed.append({name: o.name, reason: violations}); continue
        s = round(sum(criteria[c] * o.scores[c] for c in criteria) / total_w, 2)
        ranked.append((s, o))
    sort ranked by (-s, o.llm_calls, o.name)
    if ranked is empty: return {ranking: [], vetoed, recommendation: None, reason: "all options vetoed"}
    best = ranked[0]
    reason = "highest weighted score (" + best.s + ")"
    if len(ranked) > 1 and ranked[1].s == best.s: reason += "; tie broken by fewer LLM calls"
    return {ranking, vetoed, recommendation: best.name, reason}
```
**Edge cases:** all weights zero (reject); a constraint on a criterion that has no weight; a single option. **Common mistakes:** comparing unrounded floats for ties; letting a vetoed option still appear in the ranking; mixing "higher is better" and "lower is better" scales for cost.

### E1 solution
In the supervisor design, errors enter at task decomposition (a bad split), at each worker, and at the merge; the decomposition is the first thing to evaluate because everything depends on it. In the chain, errors enter at fetch, summarise and write, and the summariser is evaluated first. For five fixed sources, a chain (or a chain with a parallel fetch step) is usually the right ship; evidence such as "sources need very different tools" or "the chain's context overflows" would justify the supervisor.

### E2 solution
Routing slip: a fixed staged pipeline such as ApiForge, where every item follows the same route; failures are easy to locate because the route is known and recorded with the work. Process manager: a supervisor such as ALG13's router that chooses the next step from current state; it fits when the next step depends on results (build failed, which fix?). It is easier to debug a "why did it choose X" failure there, because the decision logic is in one place, provided the router is pure and its inputs are logged.

### E3 solution
Cascade: the supervisor's retries consume the shared budget and worker slots, the other workers queue or time out, and the whole request fails because of one tool. Controls: (1) a separate concurrency pool or quota per worker type, so one cannot starve the others; (2) per-worker timeouts and a retry cap (or a circuit breaker on the failing tool) so the supervisor stops trying; (3) data isolation, so the garbage output is validated and quarantined rather than passed into the shared state that other workers read.

### E4 solution
3 agents means 2 handoffs: 0.95² ≈ 0.90. 7 agents means 6 handoffs: 0.95⁶ ≈ 0.74. Better than adding a reviewer: reduce the number of handoffs (merge roles, so fewer agents), and replace LLM handoffs with structured, schema-validated messages plus deterministic checks, so errors are caught at the boundary where they enter.
