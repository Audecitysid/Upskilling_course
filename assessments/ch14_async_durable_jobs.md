# Chapter 14 Assessment: Async Jobs, Task Lifecycle and Durable Execution

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
A pipeline runs in a background thread inside the web process, with its status stored in the database. The server is redeployed while the pipeline is running. Unless something else intervenes, what happens to the task's status?

- A) It stays "running" forever, because nothing will ever update it again
- B) It resumes automatically when the new process starts
- C) It is automatically set to "failed" by the database
- D) It is migrated to another replica, which continues the work

### Q2.
Two API replicas run behind a load balancer, and each keeps task status in an in-memory dictionary. A task starts on replica A, and the user's next status poll is routed to replica B. What does the user most likely see?

- A) The correct status, because replicas share Python memory
- B) The correct status, because the load balancer caches it
- C) A "not found" or unknown status, because the state lives only in replica A's memory
- D) The status as reported by the message broker

### Q3.
100 users upload files at once, and each upload starts its own thread. How does a job queue with workers address this?

- A) It makes each thread run faster
- B) Jobs wait in the broker, and a fixed number of workers consume them at a configured concurrency
- C) It drops uploads beyond a fixed limit
- D) It moves the work to a bigger web server

### Q4.
In a queue-based design, what is the API's role when a client creates a task?

- A) It runs the pipeline and returns the result in the response
- B) It keeps the task status in memory for fast polling
- C) It acts as the broker that stores job messages
- D) It is the producer: it records the task, enqueues a job and returns a task id

### Q5.
Topic 14.3 says only the database answers status requests. How should any in-memory copies of task status be treated?

- A) As the authoritative copy, with the database as backup
- B) As forbidden in all circumstances
- C) As caches at best
- D) As the place where status is written first, then synced every hour

### Q6.
What does the `degraded` status mean in the chapter's status model?

- A) The task finished and delivered output, but quality checks found significant problems
- B) The task is still running but slowly
- C) The task failed and is waiting to be retried
- D) The task was cancelled by the user

### Q7.
What does this sweeper return for a task with `status="completed"` whose `heartbeat_at` is 10 minutes old?

```python
from datetime import timedelta

STALE = timedelta(minutes=2)

def sweep(now, task):
    if task.status == "running" and now - task.heartbeat_at > STALE:
        return "failed", "worker_lost"
    return task.status, None
```

- A) `("failed", "worker_lost")`
- B) `("completed", None)`
- C) `("running", None)`
- D) It raises an exception

### Q8.
Lab 14's rubric asks that sweeper logic be "a pure function of (now, heartbeat_at, status)". What is the main benefit?

- A) It makes database queries faster
- B) It removes the need for database locks
- C) Celery requires periodic tasks to be pure functions
- D) It can be unit-tested deterministically, without real clocks, workers or databases

### Q9.
A retried task reaches stage 2. How should the runtime decide whether it can skip stage 2?

- A) Check an in-memory `stage_2_done` flag
- B) Search the logs for "stage 2 finished"
- C) Check that stage 2's artifact exists **and** validates
- D) Check the stage timer from the previous run

### Q10.
A task failed at stage 3 of 6. A user calls `POST /tasks/{id}/retry`. Where should execution resume?

- A) At the first incomplete stage, stage 3
- B) Always at stage 1
- C) At stage 6
- D) At a stage chosen by the worker at random

### Q11.
Workers write a heartbeat as stages progress. The sweeper runs every minute and marks tasks `failed: worker_lost` when the heartbeat is older than 2 minutes. A worker is killed just after writing a heartbeat. Roughly how long, at most, will the task still show "running"?

- A) About 30 seconds
- B) Forever
- C) About 10 minutes
- D) About 3 minutes

### Q12.
An orchestrator task starts a "generate test cases" child task. What must be stored so the lineage can be shown in the status API?

- A) The child's standard output
- B) A `parent_task_id` on the child's row
- C) The child's id in the orchestrator's memory
- D) Nothing; the broker keeps track of it

### Q13.
Design problem 14.1, design (B): a thread plus database status. A redeploy happens at minute 7 of a 12-minute pipeline. What does a status poll return at minute 60?

- A) "running"
- B) 404 Not Found
- C) `failed: worker_lost`
- D) "completed"

### Q14.
What distinguishes **durable execution** engines (Temporal, Azure Durable Functions, LangGraph with a checkpointer) from a plain job queue?

- A) They make LLM calls faster
- B) They remove the need for any database
- C) They record each step, so after a crash the workflow resumes where it stopped
- D) They run every step in a single thread

### Q15.
When is adopting durable execution most clearly worth its added complexity?

- A) For every request that takes about 2 seconds
- B) For simple CRUD endpoints
- C) When the system has no database
- D) For long, multi-step, expensive workflows

### Q16.
Lab 14 requires that "with two workers, a task is executed by exactly one of them". Which mechanism best ensures this?

- A) An in-memory lock in the API process
- B) The broker delivering each job to one worker, plus an atomic database claim such as `UPDATE ... SET status='running' WHERE id=? AND status='pending'`
- C) Each worker sleeping for a random interval before starting
- D) Both workers writing heartbeats

### Q17.
ApiForge could not create its own table because of a storage cap, so it reused another agent's table with a description prefix (CN07). What does the chapter say about such workarounds?

- A) They should never ship
- B) They should be hidden from other teams
- C) They can ship, but must be documented and have a planned migration
- D) They are preferable to creating a dedicated table

### Q18.
In CN07, ScriptSupervisor's admin "mark orphan" endpoint only moves tasks from `processing` to `failed`; any other state returns a conflict. Why is that restriction useful?

- A) It prevents overwriting a terminal status such as `completed`
- B) It makes the endpoint faster
- C) It frees memory in the worker
- D) It allows retrying tasks that already completed

### Q19.
Which of these is **not** a failure mode of in-process background threads listed in Topic 14.1?

- A) A deployment or crash kills running tasks
- B) Each replica keeps a private in-memory state
- C) There is no back-pressure, retry or cancellation
- D) A thread cannot make network calls to an LLM API

### Q20.
Lab 14 adds an `attempt` column to the task row. What is it mainly for?

- A) Making workers run faster
- B) Capping retries and distinguishing one execution of a task from another
- C) Routing jobs to a specific broker queue
- D) Replacing the heartbeat

## Part 2: Coding Word Problems

### P1. The Sweeper with a Retry Budget
**Difficulty:** Easy
Your workers write heartbeats, but some of them die mid-task. Write the sweeper that finds those tasks and decides, for each one, whether to re-queue it or give up. It must be a pure function so you can test it without a clock.

**Requirements**
1. Write `sweep(now: datetime, tasks: list[dict], stale_after: timedelta, max_attempts: int) -> tuple[list[dict], list[str]]`. Each task has `id`, `status`, `heartbeat_at` (datetime or `None`), `attempt` (int) and `error` (str or `None`).
2. Only tasks with `status == "running"` are considered. A running task is stale if `heartbeat_at` is `None` or `now - heartbeat_at > stale_after`.
3. For a stale task with `attempt < max_attempts`: set `status="pending"`, increment `attempt`, set `error="worker_lost; requeued"`, and add its id to the returned re-queue list.
4. For a stale task with `attempt >= max_attempts`: set `status="failed"` and `error="worker_lost"`.
5. Never modify tasks in any other status, and never mutate the input list: return new dicts.
6. Return `(updated_tasks, ids_to_requeue)`, preserving the input order.

**Example**
```python
now = datetime(2026, 1, 1, 12, 0)
tasks = [
  {"id": "t1", "status": "running",   "heartbeat_at": now - timedelta(minutes=5), "attempt": 1, "error": None},
  {"id": "t2", "status": "running",   "heartbeat_at": now - timedelta(seconds=30), "attempt": 1, "error": None},
  {"id": "t3", "status": "completed", "heartbeat_at": now - timedelta(hours=1),    "attempt": 1, "error": None},
  {"id": "t4", "status": "running",   "heartbeat_at": None,                        "attempt": 3, "error": None},
]
updated, requeue = sweep(now, tasks, timedelta(minutes=2), max_attempts=3)
# t1 -> pending, attempt 2, "worker_lost; requeued"; t2 unchanged; t3 unchanged; t4 -> failed, "worker_lost"
# requeue == ["t1"]
```

**Constraints / hints**
- No database or broker; plain dictionaries.
- Use `copy.deepcopy` or `dict(task)` to avoid mutating the input.
- Test the exact boundary: a heartbeat exactly `stale_after` old is **not** stale.

### P2. Resume from the First Incomplete Stage
**Difficulty:** Medium
Lab 14 asks you to resume a retried task from the first incomplete stage. Build the core of that logic without Celery: a stage runner that skips any stage whose artifact already exists and validates, and that can be "killed" mid-run.

**Requirements**
1. Write `run_pipeline(task_id, stages, store, crash_at=None) -> list[str]`. `stages` is an ordered list of `(name, fn, validate)` where `fn(inputs: dict) -> dict` returns the stage's artifact and `validate(artifact) -> bool`. `store` is a dict acting as artifact storage, keyed by `(task_id, stage_name)`.
2. For each stage in order: if `store` has a valid artifact for it, log `"skip:<name>"` and continue. Otherwise run `fn` with a dict of all earlier stages' artifacts, validate the result, store it, and log `"run:<name>"`.
3. If a stored artifact exists but fails validation, delete it, log `"invalid:<name>"`, and re-run the stage.
4. If a freshly produced artifact fails validation, raise `StageError(name)` without storing it.
5. If `crash_at == name`, raise `WorkerCrash` **before** running that stage (simulating a killed worker).
6. Return the log list. Running the same task twice with no crash must produce identical artifacts, and the second run's log must be all `skip:` entries.

**Example**
```python
store = {}
stages = [("parse", parse, ok), ("match", match, ok), ("render", render, ok)]
try:
    run_pipeline("t1", stages, store, crash_at="render")
except WorkerCrash:
    pass
run_pipeline("t1", stages, store)
# ['skip:parse', 'skip:match', 'run:render']
```

**Constraints / hints**
- Use small deterministic stage functions in tests (e.g., uppercase a string, count words).
- The run log is your "stage timings" evidence; assert on it.
- Count how many times each `fn` was called to prove skipped stages did not re-run.

### P3. Task State Machine with Lineage
**Difficulty:** Hard
Your status API must report honest states for both parent and child tasks. Build a small state machine that rejects illegal transitions and derives a parent's status from its children.

**Requirements**
1. States: `pending`, `running`, `completed`, `failed`, `degraded`. Legal transitions: `pending→running`, `running→completed|failed|degraded`, `failed→pending` (retry), `degraded→pending` (retry). All others raise `IllegalTransition(from, to)`.
2. Write a `TaskStore` class with `create(task_id, parent_id=None)`, `transition(task_id, new_state)`, `get(task_id) -> dict` and `children(task_id) -> list[str]`. Each task records `history` as a list of `(state, sequence_number)`, where the sequence number increases by one on every successful transition across the store.
3. Write `derive_parent_status(parent_own_state, child_states: list[str], required: set[int]) -> str`, where `required` holds the indexes of children whose failure fails the parent:
   - if the parent's own state is `pending` or `running`, return it unchanged;
   - else if any child is `pending` or `running`, return `running`;
   - else if any **required** child is `failed`, return `failed`;
   - else if any child is `failed` or `degraded`, or the parent's own state is `degraded`, return `degraded`;
   - else return the parent's own state.
4. `TaskStore.status_view(task_id)` returns `{"id", "state", "derived_state", "children": [{"id", "state"}]}`, using `derive_parent_status`. A task's children are all marked required unless created with `required=False`.

**Example**
```python
s = TaskStore()
s.create("p"); s.create("c1", parent_id="p"); s.create("c2", parent_id="p", required=False)
for t in ["p", "c1", "c2"]: s.transition(t, "running")
s.transition("c1", "completed"); s.transition("c2", "failed"); s.transition("p", "completed")
s.status_view("p")["derived_state"]   # 'degraded'  (optional child failed)
s.transition("c1", "running")         # raises IllegalTransition('completed', 'running')
```

**Constraints / hints**
- Keep the transition table as data (a dict of sets), not as nested `if`s.
- `derive_parent_status` must be pure; test it with a table of cases.
- Think about what the user should see while a child is still running after the parent's own work is done.

## Part 3: Book-Inspired Exercises

### E1. At-Least-Once Means "Maybe Twice"
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 11 "Stream Processing" (acknowledgments, redelivery and idempotence)
A worker finishes stage 4 (it writes an artifact and calls an external API that sends a notification email), then crashes before acknowledging the job. The broker redelivers the job to another worker. Describe what happens with your Lab 14 design. Which side effect is safe to repeat and which is not? Propose a change (for example, an idempotency key stored in the database) that makes stage 4 safe under redelivery.

### E2. Bulkheads for LLM-Heavy Workers
**Inspired by:** Michael T. Nygard, *Release It!* (2nd ed.), Chapter 5 "Stability Patterns" (Timeouts, Bulkheads, Circuit Breaker)
Your workers run two kinds of job: quick validation jobs (seconds) and long LLM-heavy generation jobs (minutes). When the LLM provider slows down, validation jobs also queue for 20 minutes. Design a worker layout that isolates them, and specify a timeout for each job type. Explain which failure each pattern contains.

### E3. Retry Storms After an Outage
**Inspired by:** Betsy Beyer et al. (eds.), *Site Reliability Engineering* (Google), Chapter 22 "Addressing Cascading Failures"
A database outage lasts 10 minutes. Every running task's heartbeat goes stale, and when the database returns, your sweeper re-queues 400 tasks at once, all of which call the LLM in their first stage. Explain how this can cause a second outage. Propose three mitigations (for example, jittered re-queue delays, a per-minute re-queue cap, and a retry budget) and say where each one lives in your design.

### E4. Claiming a Task Without a Lost Update
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 7 "Transactions" (preventing lost updates)
Two workers read the same `pending` row, both see `pending`, and both write `running`. Write down the interleaving that causes double execution. Then show two fixes: an atomic compare-and-set `UPDATE` with a `WHERE status='pending'` condition (checking the affected row count), and a row lock with `SELECT ... FOR UPDATE`. Which one would you choose for a high-volume queue, and why?

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | A | The thread dies with the process and nothing updates the row, so it stays "running" unless a sweeper intervenes (Topic 14.1). |
| 2 | C | Each replica keeps a private in-memory state, so replica B knows nothing about the task. |
| 3 | B | A broker buffers jobs and workers consume them at a configured concurrency, providing back-pressure (Topic 14.2). |
| 4 | D | The API is the producer; workers in separate processes run the job and update the database. |
| 5 | C | Topic 14.3: only the database answers status requests; in-memory copies are caches at best. |
| 6 | A | `degraded` is a terminal state meaning delivered but with quality problems, distinct from `failed`. |
| 7 | B | The sweeper only acts on `running` tasks; a completed task is returned unchanged. |
| 8 | D | A pure function of its inputs can be tested with fixed timestamps, which the lab rubric (L3) asks for. |
| 9 | C | Skipping must be based on validated artifacts, not on a flag that could be stale (Lab 14 rubric L2). |
| 10 | A | The retry endpoint resumes from the first incomplete stage; earlier stages are skipped via their valid artifacts. |
| 11 | D | Up to 2 minutes for the heartbeat to become stale plus up to 1 minute until the next sweep, matching the "about 3 minutes" acceptance criterion. |
| 12 | B | Topic 14.4: store `parent_task_id` so lineage can be shown and child failures can affect the parent. |
| 13 | A | With no sweeper, the database row still says "running" forever (Design problem 14.1). |
| 14 | C | Durable execution records each step and resumes from where it stopped after a crash (Topic 14.6). |
| 15 | D | Topic 14.6: durable execution pays off for long, multi-step, expensive workflows. |
| 16 | B | Single delivery from the broker plus an atomic conditional claim in the database prevents two workers from running the same task. |
| 17 | C | Topic 14.7 and CN07: such a workaround can ship, but it must be documented and a migration planned. |
| 18 | A | Restricting the transition to `processing → failed` stops an admin action from corrupting a finished task's terminal state. |
| 19 | D | Threads can make network calls; the listed failure modes are lost tasks, private replica state and missing back-pressure, retries and cancellation. |
| 20 | B | `attempt` lets you cap retries and tell executions apart in logs and status. |

### P1 solution
```pseudocode
function sweep(now, tasks, stale_after, max_attempts):
    updated = []; requeue = []
    for task in tasks:
        t = copy(task)
        if t.status == "running":
            stale = t.heartbeat_at is None or (now - t.heartbeat_at) > stale_after
            if stale:
                if t.attempt < max_attempts:
                    t.status = "pending"; t.attempt += 1
                    t.error = "worker_lost; requeued"; requeue.append(t.id)
                else:
                    t.status = "failed"; t.error = "worker_lost"
        updated.append(t)
    return updated, requeue
```
**Edge cases:** heartbeat exactly at the threshold (not stale, because the comparison is strict `>`); `heartbeat_at is None` for a task that crashed before its first heartbeat; `max_attempts = 0`. **Common mistakes:** sweeping `completed` or `degraded` tasks; mutating input dicts; incrementing `attempt` on the give-up path; comparing naive and timezone-aware datetimes.

### P2 solution
```pseudocode
function run_pipeline(task_id, stages, store, crash_at=None):
    log = []; produced = {}
    for (name, fn, validate) in stages:
        key = (task_id, name)
        if key in store:
            if validate(store[key]):
                log.append("skip:" + name); produced[name] = store[key]; continue
            delete store[key]; log.append("invalid:" + name)
        if crash_at == name: raise WorkerCrash
        artifact = fn(copy(produced))
        if not validate(artifact): raise StageError(name)
        store[key] = artifact; produced[name] = artifact
        log.append("run:" + name)
    return log
```
**Edge cases:** a crash at the first stage (nothing stored); a corrupted stored artifact in the middle (re-run it, and downstream stages still run only if their own artifacts are missing or invalid); an empty stage list. **Common mistakes:** skipping based on key existence alone without validating; storing an artifact before validating it; forgetting to load skipped artifacts into `produced`, so later stages receive incomplete inputs. Note: if an upstream stage is re-run and produces different output, a production system should also invalidate downstream artifacts; deterministic stages avoid this.

### P3 solution
```pseudocode
LEGAL = {pending: {running}, running: {completed, failed, degraded},
         failed: {pending}, degraded: {pending}, completed: {}}

class TaskStore:
    tasks = {}; seq = 0
    create(id, parent_id=None, required=True):
        tasks[id] = {id, parent_id, required, state: pending, history: [(pending, seq)]}
    transition(id, new):
        old = tasks[id].state
        if new not in LEGAL[old]: raise IllegalTransition(old, new)
        seq += 1; tasks[id].state = new; tasks[id].history.append((new, seq))
    children(id): return [t.id for t in tasks.values() if t.parent_id == id]
    status_view(id):
        kids = children(id)
        states = [tasks[k].state for k in kids]
        required = {i for i, k in enumerate(kids) if tasks[k].required}
        return {id, state: tasks[id].state,
                derived_state: derive_parent_status(tasks[id].state, states, required),
                children: [{id: k, state: tasks[k].state} for k in kids]}

function derive_parent_status(own, child_states, required):
    if own in {pending, running}: return own
    if any(s in {pending, running} for s in child_states): return running
    if any(child_states[i] == failed for i in required): return failed
    if any(s in {failed, degraded} for s in child_states) or own == degraded: return degraded
    return own
```
**Edge cases:** a parent with no children (derived = own state); a parent `failed` with all children completed (stays `failed`); a child retried after failure (its history must show both attempts). **Common mistakes:** letting `completed → running` through; deriving `completed` while a child is still running; treating an optional child's failure as a parent failure.

### E1 solution
With at-least-once delivery, stage 4 runs twice: the artifact write is harmless if stages are idempotent (the second worker sees a valid artifact and skips, or overwrites with identical content), but the notification email is sent twice. Fix: before the side effect, write an idempotency record such as `(task_id, stage, "email_sent")` in the database within the same logical step, or pass a deterministic idempotency key (e.g., `task_id:stage4`) to the external API so it deduplicates; on redelivery, the stage checks the record and skips the send. Acknowledge the job only after the database reflects completion.

### E2 solution
Use separate queues and worker pools: a `fast` queue with its own workers for validation jobs, and an `llm` queue with a bounded number of workers for generation, so a slow LLM can exhaust only the `llm` pool (a bulkhead). Set a short timeout for validation jobs (e.g., 30 s) and a longer one for generation (e.g., 15 min), plus per-call timeouts on each LLM request so a hung call cannot hold a worker forever. Optionally add a circuit breaker around the LLM client: after repeated failures, fail fast or degrade to deterministic output instead of queueing more work.

### E3 solution
Re-queuing 400 tasks at once creates a synchronized burst of LLM calls and database writes; rate limits and timeouts trigger more failures, which trigger more retries, so load stays above capacity (a cascading failure). Mitigations: (1) add random jitter to re-queue delays (in the sweeper); (2) cap re-queues per sweep or per minute and leave the rest `pending` for the next sweep (in the sweeper/queue policy); (3) a retry budget per task (`max_attempts`) and per system (stop re-queuing when the recent failure rate is high), plus back-off in the LLM client.

### E4 solution
Interleaving: W1 reads `pending`; W2 reads `pending`; W1 writes `running`; W2 writes `running`. Both proceed to execute. Fix 1: `UPDATE tasks SET status='running', worker=? WHERE id=? AND status='pending'`; a worker proceeds only if exactly one row was affected. Fix 2: inside a transaction, `SELECT ... FOR UPDATE` locks the row, then the worker checks the state and updates it. For a high-volume queue, the single conditional `UPDATE` is usually preferable: it is one round trip and holds no lock across application logic (many databases also offer `SKIP LOCKED` to let workers grab different rows without waiting).
