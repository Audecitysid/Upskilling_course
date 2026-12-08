# Chapter 9 Assessment: LangGraph — Explicit Control Flow for Agents

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
In a graph-based agent, what does a **conditional edge** do?

- A) It runs two nodes at the same time and keeps whichever finishes first.
- B) It calls a routing function on the current state and uses the returned value to choose the next node.
- C) It asks the LLM to pick the next node from a list of node names.
- D) It retries the previous node until that node stops raising exceptions.

### Q2.
What is the job of a **reducer** on a state key?

- A) It shrinks the state by deleting keys that no node has read recently.
- B) It compresses old messages into a summary when the state gets too large.
- C) It defines how a node's returned update is merged into the existing value of that key, for example replace or append.
- D) It validates the state against a schema and rejects the update if a type is wrong.

### Q3.
Read the state definition. Two nodes run in the same step, and each returns `{"errors": [...]}` with one new error.

```python
class State(TypedDict):
    errors: Annotated[list[str], append_lists]   # append_lists(old, new) -> old + new
    status: str                                   # no reducer: last write replaces
```

Before the step, `errors == ["e0"]`. What is `errors` after the step?

- A) A list with three items: `"e0"` plus the two new errors.
- B) A list with only the error returned by whichever node finished last.
- C) `["e0"]`, because parallel updates to the same key are discarded.
- D) A list with two items: the two new errors, because the old value is replaced.

### Q4.
A `fix` node needs to know how many times it has already run in this run. Where should that counter live?

- A) In a module-level global variable inside the `fix` node's file.
- B) In the LLM prompt, so the model can count its own attempts.
- C) In a class attribute of the graph builder.
- D) In the graph state, updated through the value the node returns.

### Q5.
A teammate's routing function calls an LLM to decide whether to retry or package. What is the main problem?

- A) Routing functions are not allowed to read the state.
- B) The routing decision is no longer a pure function of state, so it is non-deterministic, costs money and cannot be unit-tested without a model.
- C) LLM calls inside a router always run in parallel with the next node.
- D) There is no problem; LLM routing is the recommended default for production graphs.

### Q6.
Read the router. What does it return for `{"errors": ["E1"], "fix_attempts": 3, "router_iterations": 7, "build_ok": False}`?

```python
MAX_FIX, MAX_ITER = 3, 20

def route(s: dict) -> str:
    if s["router_iterations"] > MAX_ITER:
        return "package"
    if s["build_ok"]:
        return "package"
    if s["errors"] and s["fix_attempts"] < MAX_FIX:
        return "fix"
    return "package"
```

- A) `"package"`
- B) `"fix"`
- C) `"build"`
- D) It raises a `KeyError`.

### Q7.
Why does a supervisor graph need a **global** iteration cap even when every loop already has its own retry counter?

- A) The global cap replaces per-loop counters, so they can be removed.
- B) LLM providers reject requests after 20 calls in one run.
- C) A bug in routing logic, or an interaction between loops, can still cycle forever; the global cap guarantees termination whatever the cause.
- D) The cap makes the graph run faster by skipping nodes.

### Q8.
In the ScriptSupervisor router (ALG13), the error classifier has already been attempted but the errors are still unclassified. What does the router do?

- A) It calls the classifier again until classification succeeds.
- B) It raises an exception so an operator can investigate.
- C) It jumps back to the test generator to produce new code.
- D) It routes to packaging rather than looping on a failed classification.

### Q9.
What does a `Send`-style fan-out give you?

- A) A way to send the final state to an external webhook.
- B) One invocation of a node per item (map), each with its own input, whose updates are then merged (reduce) through the state's reducers.
- C) A guarantee that the items are processed one at a time in list order.
- D) A way to pause the graph until a human sends approval.

### Q10.
You fan out a `summarise` node over 8 documents. Each worker returns `{"summaries": [one_summary]}`, but after the join the state holds only one summary. What is the most likely cause?

- A) The `summaries` key has no append reducer, so each update replaced the previous value.
- B) The fan-out ran the node only once.
- C) The checkpointer deletes all but the most recent update.
- D) Parallel nodes cannot write to state at all.

### Q11.
What is the main reason to put one phase of a large graph into a **subgraph**?

- A) Subgraphs run on a separate machine automatically.
- B) Subgraphs bypass the parent graph's state, so they need no inputs.
- C) The phase can be built, tested and reasoned about on its own, with a clear input/output boundary.
- D) Subgraphs remove the need for routing functions.

### Q12.
What does a **checkpointer** provide?

- A) A cache of LLM responses keyed by prompt text.
- B) A linter that checks the graph for unreachable nodes.
- C) A log of tokens used per node.
- D) A saved copy of the state after each step, so a run with the same run/thread identifier can resume after a crash or be inspected later.

### Q13.
You add a human-approval **interrupt** before `package`. Why must the graph also have a checkpointer?

- A) The run's state must be persisted while it waits, possibly for hours, so it can continue from exactly that point when the human answers.
- B) Interrupts only work when the LLM temperature is 0.
- C) The checkpointer sends the approval email to the human.
- D) Without a checkpointer the interrupt is ignored and the node runs twice.

### Q14.
What is **streaming** node events mainly used for?

- A) Reducing the number of tokens the LLM produces.
- B) Showing progress to a UI or log while the run is still going, such as "node `build` started/finished".
- C) Replacing the checkpointer for crash recovery.
- D) Running nodes in parallel.

### Q15.
A run is killed while the `notify_customer` node is halfway through. After resuming from the last checkpoint, `notify_customer` runs again. What design rule does this teach?

- A) Checkpointers are unreliable and should not be used with side effects.
- B) The node should catch `KeyboardInterrupt` and skip itself.
- C) Nodes with external side effects should be idempotent (for example, use an idempotency key), because the step that was in progress at the crash can be re-executed.
- D) Resume should always restart the whole run from the beginning.

### Q16.
How should you test every branch of a pure routing function?

- A) Run the whole graph end-to-end with a real LLM for each branch.
- B) Record production runs and replay them through the router.
- C) Test it only through the checkpointer's history.
- D) Call it directly with small hand-built state dicts, one per branch, and assert the returned node name; no LLM needed.

### Q17.
Read this code. What is the bug?

```python
def fix(state):
    ...
    return {"fix_attempts": state["fix_attempts"] + 1}

def route(state):
    state["fix_attempts"] += 1
    if state["fix_attempts"] < 3:
        return "fix"
    return "package"
```

- A) The counter is incremented in two places, and the router mutates state, so retries are double-counted and the router is no longer pure.
- B) The router should return a boolean instead of a node name.
- C) `fix` should not return the counter; counters must be global.
- D) There is no bug; incrementing in both places is a safety margin.

### Q18.
The `classify_errors` node asks an LLM for JSON. The reply is not valid JSON even after cleaning. What should the node do?

- A) Raise, so the graph stops and the user retries later.
- B) Fall back to a deterministic default classification (for example a path heuristic) and record a warning, so the graph keeps moving.
- C) Return an empty state update and let the router call the node again forever.
- D) Ask the human to classify every error by hand.

### Q19.
Which requirement most strongly justifies a graph framework over a plain `while` loop?

- A) The agent makes exactly one LLM call.
- B) The task is a fixed three-step chain with no branches.
- C) The run must branch on results, pause for human approval, and resume after a crash with its history intact.
- D) The team wants fewer files in the repository.

### Q20.
Which item should **not** be stored directly in graph state?

- A) A retry counter.
- B) A boolean flag such as `modern_done`.
- C) A short list of error messages.
- D) A 40 MB generated project archive; store a path or artifact reference instead.

## Part 2: Coding Word Problems

### P1. The State Merger
**Difficulty:** Easy
You are writing the small piece of a graph engine that applies a node's update to the shared state. Each key in the state can have a reducer that says how to merge. Keys without a reducer are replaced. Nodes sometimes return keys that do not exist in the schema, which is a bug you want to catch early.

**Requirements**
1. Write `apply_update(state: dict, update: dict, schema: dict) -> dict`. `schema` maps each allowed key to a reducer name: `"replace"`, `"append"` (list concatenation), `"add"` (numeric sum) or `"max"`.
2. Return a **new** dict; never mutate `state` or `update`.
3. Raise `UnknownKeyError` (your own exception) if `update` contains a key that is not in `schema`.
4. For `"append"`, the update value must be a list; raise `TypeError` otherwise. A missing key in `state` counts as `[]` for append, `0` for add, and is simply set for replace and max.
5. Write `apply_all(state, updates, schema)` that applies a list of updates in order (this is what happens after a parallel step).

**Example**
```python
schema = {"errors": "append", "fix_attempts": "add", "status": "replace", "best": "max"}
s = {"errors": ["e0"], "fix_attempts": 1, "status": "building", "best": 0.4}
apply_all(s, [{"errors": ["e1"]}, {"errors": ["e2"], "fix_attempts": 1}, {"best": 0.3, "status": "fixing"}], schema)
# -> {"errors": ["e0", "e1", "e2"], "fix_attempts": 2, "status": "fixing", "best": 0.4}
```

**Constraints / hints**
- Plain Python only; no framework needed.
- Use a dict of reducer functions rather than an `if` chain per key.
- Write a test proving that the original `state` is unchanged after the call.

### P2. Resume Where You Crashed
**Difficulty:** Hard
Your team wants to understand checkpointers before trusting one. Build a tiny graph runner that saves the state after every node and can resume a killed run.

**Requirements**
1. `run(nodes: dict[str, Callable], route: Callable, start: str, state: dict, run_id: str, store_dir: Path, max_steps: int = 20) -> dict`.
2. Each node takes the state and returns an update dict; merge it with a simple replace (or reuse P1).
3. After each node, write a checkpoint file `<store_dir>/<run_id>.json` containing `{"step": n, "next": <node name or "END">, "state": {...}}`. Write it **atomically** (temporary file, then rename).
4. `route(state) -> str` returns the next node name or `"END"`.
5. If a checkpoint for `run_id` already exists, `run` must ignore the `start` and `state` arguments and continue from the saved `next` node with the saved state.
6. Stop with `status = "capped"` in the state when `max_steps` is reached; this cap counts steps across resumes.
7. Provide a test that simulates a crash: a node raises on its first call only; the test catches the exception, calls `run` again with the same `run_id`, and asserts the earlier nodes were **not** re-executed.

**Example**
```
nodes: generate -> build -> (route) fix -> build -> package -> END
first call: generate ok, build ok, fix raises  (checkpoint says next="fix", step=2)
second call (same run_id): fix, build, package run; generate is not called again
```

**Constraints / hints**
- Use `json` and `os.replace` for the atomic write.
- Keep the call count of each node in a dict inside the test (not in the state) to prove what ran.
- The node that crashed runs again after resume; think about what that means for side effects.

### P3. Map, Then Reduce
**Difficulty:** Medium
A research agent must summarise a variable number of documents. You will build the fan-out/fan-in step in plain Python, the same shape as a `Send`-based fan-out.

**Requirements**
1. `fan_out(items: list[dict], worker: Callable[[dict], dict], max_parallel: int = 4) -> dict` runs `worker` once per item using a thread pool.
2. Each worker returns `{"summaries": [ {"id": ..., "text": ...} ]}`. Merge all results with an **append** reducer.
3. A worker that raises must not lose the other results: record `{"id": item_id, "error": message}` in an `errors` list and continue.
4. The final `summaries` list must be sorted by the input order of `items`, regardless of completion order, so runs are reproducible.
5. Return `{"summaries": [...], "errors": [...], "stats": {"ok": n_ok, "failed": n_failed}}`.
6. Use a fake worker that sleeps a random 0–50 ms and fails for ids that contain `"bad"`.

**Example**
```python
items = [{"id": "d1"}, {"id": "bad2"}, {"id": "d3"}]
fan_out(items, fake_worker)
# {"summaries": [{"id": "d1", ...}, {"id": "d3", ...}],
#  "errors": [{"id": "bad2", "error": "..."}],
#  "stats": {"ok": 2, "failed": 1}}
```

**Constraints / hints**
- `concurrent.futures.ThreadPoolExecutor` is enough.
- Keep each item's index alongside its future so you can restore order.
- An empty `items` list must return empty lists and zero counts, not raise.

## Part 3: Book-Inspired Exercises

### E1. Exactly Once Is a Myth; Idempotent Is a Plan
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 11 "Stream Processing", section on fault tolerance
A graph node `open_ticket` creates a ticket in an external tracker, then the process crashes before the checkpoint is written. On resume the node runs again. (a) Describe the user-visible bug. (b) Design an idempotency scheme for the node using data already available in the graph state. (c) Explain why "save the checkpoint *before* calling the tracker" is not a complete fix either.

### E2. Designing the Approval Pause
**Inspired by:** Antonio Gulli, *Agentic Design Patterns*, chapter "Human-in-the-Loop"
Your supervisor graph pauses before `package` when errors remain. Write a one-page policy that answers: what exactly the reviewer is shown; which answers are allowed (approve, reject, edit); what happens if nobody answers within 24 hours; and how the decision is recorded in state so it is auditable after the run.

### E3. When Is the Aggregator Done?
**Inspired by:** Gregor Hohpe and Bobby Woolf, *Enterprise Integration Patterns*, "Message Routing" chapter (Scatter-Gather and Aggregator patterns)
A fan-out sends 6 documents to parallel workers, and the join step waits for all of them. One worker hangs. List three possible completion conditions for the join (for example "all results", "timeout", "first N") and, for each, state what the final state looks like and how downstream nodes learn that results are missing.

### E4. Budgets Are Stability Features
**Inspired by:** Michael T. Nygard, *Release It!* (2nd ed.), Chapter 5 "Stability Patterns" (Timeouts; Fail Fast)
Your graph has a per-loop retry limit and a global iteration cap. Add two more budgets: wall-clock time and total LLM tokens per run. For each budget, specify where it is checked (router or node), what the run's final `status` becomes when it is exceeded, and one test you would write.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | B | A conditional edge calls a routing function on the state; its return value names the next node. |
| 2 | C | A reducer defines how an update merges into a key (replace, append, etc.). |
| 3 | A | The append reducer concatenates: the old item plus both new items. |
| 4 | D | Counters belong in graph state so they are per-run and checkpointed (Design problem 9.1). |
| 5 | B | A router should be a pure function of state; an LLM call makes it non-deterministic, costly and hard to test. |
| 6 | A | Iterations are 7 (not over 20), build is not OK, and `fix_attempts` is 3, which is not `< 3`, so it falls through to `"package"`. |
| 7 | C | Per-loop counters only bound their own loop; a global cap bounds the whole run whatever goes wrong. |
| 8 | D | ALG13 routes to packaging when classification was attempted but failed, to avoid looping. |
| 9 | B | Fan-out runs one node invocation per item and merges their updates through reducers (map-reduce). |
| 10 | A | Without an append reducer, each parallel update replaces the key, so only one survives. |
| 11 | C | Subgraphs give a phase a clear boundary so it can be tested in isolation. |
| 12 | D | Checkpointers persist the state after each step, keyed by run/thread, for resume and inspection. |
| 13 | A | An interrupted run must be persisted while it waits so it can continue from that point. |
| 14 | B | Streaming emits node events so a UI can show progress during the run. |
| 15 | C | The in-flight step re-runs after resume, so side-effecting nodes must be idempotent. |
| 16 | D | A pure router can be tested directly with hand-built states, one per branch. |
| 17 | A | The counter is incremented in both node and router, and the router mutates state, breaking purity and double-counting. |
| 18 | B | The classifier must have a deterministic fallback so a broken LLM never blocks the graph (ALG13). |
| 19 | C | Branching, human pauses and crash-resume are what a graph runtime with checkpointing provides. |
| 20 | D | Keep state small; store large payloads as artifacts and keep only a reference in state. |

### P1 solution
```pseudocode
class UnknownKeyError(Exception)

REDUCERS = {
  "replace": (old, new) -> new,
  "append":  (old, new) -> (old or []) + new,      # new must be list
  "add":     (old, new) -> (0 if old is MISSING else old) + new,
  "max":     (old, new) -> new if old is MISSING else max(old, new),
}

function apply_update(state, update, schema):
    result = shallow_copy(state)
    for key, value in update:
        if key not in schema: raise UnknownKeyError(key)
        kind = schema[key]
        if kind == "append" and not is_list(value): raise TypeError(key)
        old = result.get(key, MISSING)
        if kind == "append": result[key] = list(old if old is not MISSING else []) + list(value)
        else: result[key] = REDUCERS[kind](old, value)
    return result

function apply_all(state, updates, schema):
    s = state
    for u in updates: s = apply_update(s, u, schema)
    return s
```
**Edge cases:** empty update; key missing from state; `max` on a key not yet set; an append value that is a string (a string is not a list). **Common mistakes:** using `result[key].extend(...)`, which mutates the caller's list through the shallow copy; silently ignoring unknown keys; treating `0` or `[]` as "missing" with a truthiness check.

### P2 solution
```pseudocode
function save_checkpoint(dir, run_id, data):
    tmp = dir / (run_id + ".json.tmp")
    write_json(tmp, data); flush; fsync
    os.replace(tmp, dir / (run_id + ".json"))

function run(nodes, route, start, state, run_id, dir, max_steps=20):
    path = dir / (run_id + ".json")
    if exists(path):
        cp = read_json(path)
        step, next, state = cp.step, cp.next, cp.state
    else:
        step, next = 0, start
        save_checkpoint(dir, run_id, {step, next, state})
    while next != "END":
        if step >= max_steps:
            state.status = "capped"
            save_checkpoint(dir, run_id, {step, next: "END", state})
            return state
        update = nodes[next](state)          # may raise; checkpoint still says next=<this node>
        state = merge(state, update)
        step += 1
        next = route(state)
        save_checkpoint(dir, run_id, {step, next, state})
    return state
```
**Edge cases:** resume of an already finished run (checkpoint `next == "END"`, return the state immediately); unknown node name from `route` (raise a clear error); crash during the checkpoint write (the old checkpoint survives because of the rename). **Common mistakes:** writing the checkpoint before the node runs with `next` already advanced, which skips the crashed node on resume; resetting `step` on resume so the cap never triggers; non-atomic writes that leave a half-written JSON file.

### P3 solution
```pseudocode
function fan_out(items, worker, max_parallel=4):
    if items is empty: return {summaries: [], errors: [], stats: {ok: 0, failed: 0}}
    results = array of size len(items), all None
    errors = []
    with ThreadPool(max_parallel) as pool:
        futures = {pool.submit(worker, item): index for index, item in enumerate(items)}
        for f in as_completed(futures):
            i = futures[f]
            try: results[i] = f.result()["summaries"]
            except Exception as e: errors.append((i, {id: items[i].id, error: str(e)}))
    summaries = []
    for r in results: if r is not None: summaries = summaries + r    # append reducer, input order
    errors = [e for (_, e) in sorted(errors by index)]
    return {summaries, errors, stats: {ok: count(non-None results), failed: len(errors)}}
```
**Edge cases:** all workers fail; a worker returns an empty summaries list (counts as ok); duplicate ids in the input. **Common mistakes:** appending in completion order, which makes outputs non-reproducible; letting one exception escape `f.result()` and lose every other result; sharing a mutable list across threads without a reducer or lock.

### E1 solution
(a) The tracker gets two identical tickets for one run. (b) Derive a key such as `hash(run_id, node_name, input_fingerprint)`, store it in state, and send it to the tracker (or look up "ticket with this key exists?" before creating); on a re-run, the node finds the existing ticket and records its id. (c) Saving first only moves the gap: if the crash happens after the checkpoint but before the call completes, resume skips a call that never succeeded. Only idempotency, or a two-phase "intent then confirm" record, closes it.

### E2 solution
A good policy shows the remaining errors, the diff or files affected and the cost so far. It allows approve (package as is, marked degraded), reject (end with `status = rejected`) and edit (human patches, then the graph goes back to `build`). A timeout produces a defined outcome, such as auto-reject with a notification, never silent approval. The decision, reviewer identity and timestamp are written to state fields such as `approval = {decision, by, at, note}`, so the checkpoint history records them.

### E3 solution
"All results": the join never completes if one worker hangs, so it needs a timeout anyway. "Timeout": state holds the 5 summaries plus an `errors` or `missing` entry for the 6th. "First N or quorum": state is marked partial with the ids that were not included. In every case, downstream nodes learn about the gap from explicit state fields (`missing_ids`, `partial: true`), never from the absence of data alone.

### E4 solution
Wall-clock budget: record `started_at` in state and check it in the router before each transition; when exceeded, route to `package` with `status = "timed_out"` (delivered but degraded). Token budget: each LLM-calling node adds its usage to a `tokens_used` counter (append/add reducer); the router checks it and ends with `status = "budget_exceeded"`. Tests: a fake clock that jumps past the deadline, and a fake LLM that reports large token counts. Both assert the run ends with the right status within a bounded number of steps.
