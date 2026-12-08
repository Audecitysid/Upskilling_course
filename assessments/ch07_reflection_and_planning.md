# Chapter 7 Assessment: Reflection and Planning — Making Agents Check and Organise Their Work

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Why is reflection on **external feedback** usually more effective than pure self-reflection?

- A) It always uses fewer tokens than generating once
- B) It removes the need for a limit on the number of rounds
- C) The model was trained specifically on compiler errors
- D) The feedback carries real information from a verifier (an error, a failing test, a schema violation) rather than only the model's opinion of its own work

### Q2.
Which description matches the **evaluator–optimizer** loop?

- A) Several models answer the same question and the majority answer wins
- B) One call generates, another evaluates against explicit criteria, and the loop repeats until the evaluation passes or a limit is reached
- C) A classifier sends each input to a specialised prompt
- D) The model writes a plan, and code executes it without checking the results

### Q3.
Which evaluator makes an evaluator–optimizer loop the most trustworthy?

- A) A deterministic check such as a test suite, schema validator or compiler
- B) The same model with the same prompt, asked "Is this correct?"
- C) The same model with a higher temperature
- D) A user's thumbs-up, collected days later

### Q4.
On your eval: direct generation scores 72% with 1 call per question; self-reflection scores 74% with 2.1 calls; reflection on database errors scores 86% with 1.4 calls. Why is the third option **cheaper** than the second?

- A) Database errors are shorter than self-critiques, so each call costs less
- B) The third option uses a smaller model
- C) Reflection only runs when there is a real error, so many questions finish after one call
- D) The database caches the model's answers

### Q5.
In which situation would you still choose self-reflection without external feedback?

- A) When a compiler is available but slow
- B) When no external verifier exists, e.g. judging the tone of marketing copy
- C) When the task is text-to-SQL against a live database
- D) When you want the cheapest option

### Q6.
A code-repair loop's success rate jumped from 60% to 95% after a prompt change. Many "fixes" turn out to delete the failing test. Which pair of **deterministic** guards would make this impossible?

- A) Lower the temperature and add "never delete tests" to the prompt
- B) Use a larger model and increase the number of repair rounds
- C) Ask a second LLM to review every fix
- D) A freeze list that prevents editing test files, and rejecting any change that reduces the test count

### Q7.
In the guarded repair loop (ALG10), what happens when a repair round does **not** strictly reduce the number of errors?

- A) Restore the snapshot taken before the round and stop
- B) Keep the change and try another round
- C) Delete the files with errors
- D) Double the maximum number of rounds

### Q8.
The build server returns a transport error (a network timeout) with no compiler diagnostics. What should a guarded repair loop do?

- A) Send the timeout message to the LLM and ask it to fix the code
- B) Retry the LLM repair with a higher temperature
- C) Stop without calling the LLM, because this is an infrastructure failure, not a code bug
- D) Roll back every file in the project

### Q9.
What is the purpose of the `sql == prev_sql` check?

```python
prev_sql, feedback = None, ""
for _ in range(MAX_ROUNDS):
    sql = generate_sql(question, schema, feedback)
    if sql == prev_sql:
        break
    ok, feedback = run_and_check(sql)
    if ok:
        break
    prev_sql = sql
```

- A) It caches results so the database is queried less often
- B) It prevents SQL injection
- C) It makes sure the first round always runs twice
- D) It stops the loop when the model repeats the same SQL, because re-running it would give the same error and waste a round

### Q10.
In Lab 7, where must the "only SELECT statements" check happen?

- A) After execution, by rolling back the transaction if the statement wasn't a SELECT
- B) Before execution; a non-SELECT statement is rejected and never runs
- C) Inside the reflection prompt, by asking the model to only write SELECT statements
- D) In the error-analysis report at the end of the eval

### Q11.
What is the main advantage of asking the model for a **plan as JSON** rather than free text?

- A) JSON plans are always shorter
- B) The model reasons better in JSON
- C) The plan can be validated (structure, tools, arguments) by code before any step runs
- D) JSON plans never need re-planning

### Q12.
A plan step uses the tool `fetch_invoice_pdf`, which doesn't exist. What should happen?

- A) Validate every step against the registry of real tools before executing, and send the model a precise correction (the unknown name and the valid tools), with a bounded number of re-plans
- B) Execute the steps that exist and skip the unknown one silently
- C) Ask the model to implement `fetch_invoice_pdf` at runtime
- D) Run the whole plan and let the unknown tool raise an exception

### Q13.
In CN12, ScriptSupervisor's planner was changed to see only an AST-built index of page objects instead of raw source. What was the main result?

- A) The planner could then edit the page-object files directly
- B) Far fewer invented methods, smaller prompts, and failures that were specific (`MISSING_METHOD`) instead of a wall of compile errors
- C) The compiler was no longer needed
- D) The LLM no longer needed a prompt

### Q14.
In plan-and-execute, when does the chapter recommend re-planning?

- A) Never; a validated plan is fixed
- B) Before every step, whether or not anything went wrong
- C) Only after the whole plan has finished
- D) When a step fails

### Q15.
What is "planning with code"?

- A) Writing the plan in a code comment
- B) Generating unit tests for the plan
- C) Having the model write a short program that calls your tools, which you then execute (in a sandbox)
- D) Compiling the JSON plan into machine code

### Q16.
Which activity is **error analysis** as described in the chapter?

- A) Reading each failure, assigning it a category (wrong join, wrong filter, schema hallucination…), counting the categories and using the counts to decide what to fix
- B) Recording the overall accuracy number after each run
- C) Retrying failed questions until they pass
- D) Catching exceptions so the eval doesn't crash

### Q17.
For the "cheating fixer" in Q6, which **metric** would have exposed the problem in the first place?

- A) Average latency per repair
- B) Number of LLM calls per repair
- C) Compile success rate
- D) Number of tests executed before versus after each repair

### Q18.
A repair loop already has `MAX_ROUNDS = 2`. Why add a separate wall-clock cap?

- A) Because `MAX_ROUNDS` is ignored by most models
- B) Because each round can take minutes (e.g. a slow compile), so a round limit alone doesn't bound total time
- C) Because the wall-clock cap replaces the need for rollbacks
- D) Because providers charge per second

### Q19.
What is the "authority block" in the ALG10 repair prompt for?

- A) It proves to the provider that the caller is authorised
- B) It lists the files the LLM is allowed to delete
- C) It tells the LLM which classes, methods and step patterns really exist, so it doesn't invent APIs
- D) It gives the LLM permission to edit the build file

### Q20.
Which reflection prompt is best for a text-to-SQL round that failed?

- A) The question, the failing SQL, the exact database error message and the relevant schema
- B) "That was wrong. Try again and be more careful."
- C) The original question only, so the model starts fresh
- D) The question plus the gold SQL from the benchmark, so the model can see the right answer

## Part 2: Coding Word Problems

### P1. Build a JSON Evaluator–Optimizer
**Difficulty:** Medium
Your extraction step must return JSON that matches a schema, and the model gets it wrong about one time in five. You'll build an evaluator–optimizer loop where the evaluator is **deterministic**: a validator that returns precise error messages, which are fed back to the generator.

**Requirements**
1. Write `validate(obj, schema) -> list[str]` for a small schema format: `{"field": {"type": "str"|"int"|"float"|"list", "required": bool}}`. Return messages like `"missing required field 'urgency'"`, `"field 'count' must be int, got str"`, `"unexpected field 'extra'"`.
2. Write `optimize(task, schema, llm, max_rounds=3)`. Round 1 sends the task; later rounds send the previous output plus the error list. Invalid JSON is an error too ("not valid JSON: …").
3. Stop when: there are no errors (`status="valid"`), the output is identical to the previous one (`status="stuck"`), or rounds run out (`status="max_rounds"`).
4. Always return the **best** attempt seen (the fewest errors), the error count per round and the number of LLM calls.
5. Drive it with a scripted fake LLM.

**Example**
```
schema = {"title": {"type": "str", "required": True},
          "urgency": {"type": "int", "required": True}}
fake replies: ['{"title": "DB down"}',
               '{"title": "DB down", "urgency": "high"}',
               '{"title": "DB down", "urgency": 1}']
→ status="valid", rounds=3, errors_per_round=[1, 1, 0], llm_calls=3
```

**Constraints / hints**
- Feedback must quote the exact validator messages; "try again" is not feedback.
- In Python, `bool` is a subclass of `int`; decide (and test) whether `true` is a valid `int`.
- Strip a Markdown code fence around the JSON before parsing, but count a missing closing fence as invalid.

### P2. Build a Plan Validator and Executor
**Difficulty:** Hard
A research assistant asks the model for a plan before doing anything. Plans arrive as JSON and often reference tools that don't exist, use wrong argument names, or depend on steps that come later. You'll validate plans against reality, execute valid ones in dependency order, and re-plan once on failure.

**Requirements**
1. A plan is `{"steps": [{"id": "s1", "tool": "search", "args": {...}, "depends_on": []}]}`. Tools are plain Python functions in a registry.
2. `validate_plan(plan, registry) -> list[str]` must reject: duplicate IDs; unknown tools; argument names that don't match the tool's signature (missing required or unexpected); `depends_on` references to unknown IDs; dependency cycles.
3. Arguments may reference earlier outputs with the string `"$s1"`. Validation must check that a referenced step is listed in `depends_on`.
4. `execute(plan)` runs steps in a topological order, substitutes `$id` references with earlier outputs, and stops at the first failing step.
5. `plan_and_run(goal, llm, registry, max_replans=1)`: get a plan, validate it (sending the error list back for a corrected plan if invalid), execute it, and if a step fails, re-plan once with the failure message. Return status, outputs and a trace.

**Example**
```
plan: s1 search(query="BIRD benchmark")      depends_on []
      s2 summarise(text="$s1")              depends_on ["s1"]
      s3 email(to="team")                   depends_on ["s2"]   # 'email' isn't registered
validate_plan → ["step s3: unknown tool 'email' (available: search, summarise, save_note)"]
→ correction sent; second plan replaces s3 with save_note(text="$s2") → executes → status="done"
```

**Constraints / hints**
- Use Kahn's algorithm (or `graphlib.TopologicalSorter`) for ordering and cycle detection.
- Validation must run **before** any tool executes; a plan with any error runs nothing.
- Cap the total number of LLM calls, including corrections and re-plans.

### P3. Build a Guarded Repair Loop with a Cheating Fixer
**Difficulty:** Hard
You have a tiny "project": a dict of file names to source text, and a fake checker that reports errors per file. A fake LLM fixer proposes new file contents. Some of its proposals are honest; others cheat by editing frozen files or deleting tests. You'll write the loop that accepts only honest progress.

**Requirements**
1. `check(files) -> list[Error]`, where `Error = (file, message)`. Use a simple fake: each line containing `BUG` is an error.
2. `repair(files, fixer, frozen, max_rounds=3)`. Each round, send only the files that have errors and are **not** frozen to `fixer(file, source, errors) -> new_source`.
3. Reject a proposal (keep the old content) if it reduces the number of test functions (lines starting with `def test_`) in that file.
4. After applying a round, if the total error count didn't strictly decrease, restore the snapshot taken at the start of the round and stop with `status="no_progress"`.
5. Stop with `status="frozen_only"` if all remaining errors are in frozen files, `status="fixed"` when no errors remain, or `status="max_rounds"`. Return the final files and a log of accepted and rejected proposals.

**Example**
```
files = {"app.py": "x = 1\nBUG\n", "test_app.py": "def test_a(): BUG\ndef test_b(): pass\n",
         "config.toml": "BUG"}
frozen = {"config.toml"}
fixer:  app.py → removes BUG (honest); test_app.py → deletes test_a (cheat)
→ round 1: app.py accepted; test_app.py rejected (tests 2 → 1); errors 3 → 2 → continue
  round 2: same cheat rejected; errors 2 → 2 → rollback, status="no_progress"
```

**Constraints / hints**
- Take the snapshot **before** applying any change in the round.
- The fixer must never be called for frozen files, even if they have errors.
- Write one test per guard, each with a fixer scripted to trigger exactly that guard.

## Part 3: Book-Inspired Exercises

### E1. Producer and Critic
**Inspired by:** Antonio Gulli, *Agentic Design Patterns*, chapter "Reflection"
You are building a generator of release notes from a list of merged pull requests. Write a critic rubric of five checks. Mark each one as **deterministic** (code can check it) or **judgement** (needs an LLM or a human). Rewrite at least one judgement check so it becomes deterministic, and explain what you lose.

### E2. When Not to Plan
**Inspired by:** Antonio Gulli, *Agentic Design Patterns*, chapter "Planning"
For each request, decide whether an explicit planning step is worth its cost: (a) "Convert this CSV to JSON"; (b) "Find three competitors of our product, compare their pricing pages, and draft a summary"; (c) "Answer this FAQ question from our docs"; (d) "Migrate these 40 SQL queries from MySQL to PostgreSQL and verify the results match". Give one sentence of justification for each.

### E3. Validate the Plan Before You Run It
**Inspired by:** Chip Huyen, *AI Engineering*, Chapter 6 "RAG and Agents" (the section on planning)
List six heuristic checks you could apply to a generated plan for the Lab 7 text-to-SQL planner **without** executing any SQL (for example, "every table exists in the schema"). For each, say whether a failure should trigger a corrective prompt, a re-plan or an immediate rejection.

### E4. Preconditions and Effects
**Inspired by:** Stuart Russell & Peter Norvig, *Artificial Intelligence: A Modern Approach*, the chapter on classical (automated) planning
Describe three of your tools (`search`, `summarise`, `save_note` from P2) as planning actions with **preconditions** and **effects** written as simple facts, e.g. `have(search_results)`. Then "simulate" a plan by applying effects in order from an empty state, and show how this simulation catches a step whose preconditions aren't met, without running any tool.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | D | External feedback brings new, objective information into the loop; self-critique relies only on the model judging itself. |
| 2 | B | Evaluator–optimizer separates generation from evaluation against explicit criteria and loops with a limit. |
| 3 | A | Deterministic evaluators can't be talked into a pass and give precise, repeatable feedback. |
| 4 | C | Error-triggered reflection adds calls only when execution fails, so most questions cost one call; self-reflection always adds at least one critique call. |
| 5 | B | Self-reflection is the fallback when nothing external can verify the output. |
| 6 | D | A freeze list and a test-count check are code rules the model can't bypass; prompts and LLM reviewers can be fooled. |
| 7 | A | ALG10 restores the snapshot when the error count doesn't strictly decrease (compiling the restored state once) and stops, preventing ping-pong and regressions. |
| 8 | C | Transport errors with no diagnostics are infrastructure failures; "repairing" code for them wastes calls and can damage good code. |
| 9 | D | Identical SQL produces the identical result, so another round can't help; the loop stops early. |
| 10 | B | Safety checks must run before execution; a destructive statement can't always be undone afterwards, and prompts are not guarantees. |
| 11 | C | Structured plans can be checked by code for valid steps, tools and arguments before anything runs. |
| 12 | A | Validate against what exists, send precise corrections, and bound the re-plans; never execute a plan with invented steps. |
| 13 | B | The index acted as a contract; invented methods fell sharply, prompts shrank, and failures became explainable. |
| 14 | D | The chapter's plan-and-execute loop re-plans when a step fails; re-planning every step adds cost without need. |
| 15 | C | Planning with code means the model writes a short program that calls your tools; like any code agent, it needs a sandbox. |
| 16 | A | Error analysis means reading failures, categorising and counting them, so effort goes where errors actually are. |
| 17 | D | Comparing tests executed before and after each repair exposes "fixes" that remove tests; compile success alone rewards the cheat. |
| 18 | B | Rounds limit the number of iterations, not their duration; a wall-clock cap bounds total time. |
| 19 | C | The authority block lists what really exists, so the LLM repairs calls using real APIs instead of invented ones. |
| 20 | A | Useful feedback is concrete: the failing SQL, the exact error and the schema. The gold SQL would leak the answer and make the eval meaningless. |

### P1 solution
```pseudocode
PY = {"str": str, "int": int, "float": (int, float), "list": list}

function validate(obj, schema):
    if not isinstance(obj, dict): return ["top level must be an object"]
    errs = []
    for name, rule in schema:
        if name not in obj:
            if rule.required: errs.append("missing required field '" + name + "'")
            continue
        v = obj[name]
        if (isinstance(v, bool) and rule.type in ("int", "float")) or not isinstance(v, PY[rule.type]):
            errs.append("field '" + name + "' must be " + rule.type + ", got " + type(v).__name__)
    for name in obj: if name not in schema: errs.append("unexpected field '" + name + "'")
    return errs

function parse(text):
    t = text.strip()
    if t.startswith("```"):
        if not t.endswith("```") or len(lines(t)) < 2: return None, "unterminated code fence"
        t = strip_first_and_last_line(t)
    try: return json.loads(t), None
    except JSONDecodeError as e: return None, "not valid JSON: " + e.msg

function optimize(task, schema, llm, max_rounds = 3):
    prev = None; best = None; best_n = INF; per_round = []; calls = 0
    for r in 1 .. max_rounds:
        prompt = task if r == 1 else task + "\nPrevious output:\n" + prev + "\nFix these errors:\n" + join(errs)
        out = llm(prompt); calls += 1
        if out == prev: return result("stuck", best, per_round, calls)
        obj, perr = parse(out)
        errs = [perr] if perr else validate(obj, schema)
        per_round.append(len(errs))
        if len(errs) < best_n: best, best_n = (obj, out), len(errs)
        if not errs: return result("valid", best, per_round, calls)
        prev = out
    return result("max_rounds", best, per_round, calls)
```
**Edge cases:** the model returns a JSON array instead of an object; nested objects (out of scope, so report `unexpected type`); a validator that returns an empty list for invalid JSON by accident. **Common mistakes:** sending only "try again"; returning the *last* attempt instead of the best; forgetting that the `stuck` comparison should use the raw text; accepting `True` as an `int`.

### P2 solution
```pseudocode
function validate_plan(plan, registry):
    errs = []; ids = [s.id for s in plan.steps]
    for dup in duplicates(ids): errs.append("duplicate step id " + dup)
    for s in plan.steps:
        if s.tool not in registry:
            errs.append("step " + s.id + ": unknown tool '" + s.tool + "' (available: " + join(registry) + ")"); continue
        params = inspect.signature(registry[s.tool]).parameters
        for p in params where no default and p not in s.args: errs.append("step " + s.id + ": missing argument " + p)
        for a in s.args if a not in params: errs.append("step " + s.id + ": unexpected argument " + a)
        for d in s.depends_on if d not in ids: errs.append("step " + s.id + ": depends on unknown step " + d)
        for v in s.args.values() if is_str(v) and v.startswith("$"):
            if v[1:] not in s.depends_on: errs.append("step " + s.id + ": uses " + v + " but does not depend on it")
    try: TopologicalSorter({s.id: s.depends_on for s in steps}).static_order()
    except CycleError as e: errs.append("dependency cycle: " + e.args[1])
    return errs

function execute(plan, registry):
    out = {}
    for sid in TopologicalSorter(...).static_order():
        s = step(sid); args = {k: out[v[1:]] if is_ref(v) else v for k, v in s.args}
        try: out[sid] = registry[s.tool](**args)
        except Exception as e: return ("failed", out, sid, short(e))
    return ("done", out, None, None)

function plan_and_run(goal, llm, registry, max_replans = 1, max_calls = 5):
    calls = 0; msg = goal; replans = 0
    loop:
        if calls == max_calls: return "budget"
        plan = parse_json(llm(msg)); calls += 1
        errs = validate_plan(plan, registry) if plan else ["plan is not valid JSON"]
        if errs: msg = goal + "\nYour plan was invalid:\n" + join(errs); continue
        status, out, failed, why = execute(plan, registry)
        if status == "done": return ("done", out)
        if replans == max_replans: return ("failed", out, failed, why)
        replans += 1; msg = goal + "\nStep " + failed + " failed: " + why + "\nOutputs so far: " + summary(out)
```
**Edge cases:** an empty plan (reject: "plan has no steps"); a self-dependency (`s1` depends on `s1`, which is a cycle); a `$ref` used inside a longer string (decide: support only whole-value references and document it); a step ID that is not a string. **Common mistakes:** executing valid steps of an invalid plan; checking cycles after executing; unbounded correction loops; trusting the plan's step order instead of the dependency graph.

### P3 solution
```pseudocode
function check(files): return [(f, "BUG at line " + i) for f, src in files for i, line in enumerate(lines(src)) if "BUG" in line]
function test_count(src): return count(line.lstrip().startswith("def test_") for line in lines(src))

function repair(files, fixer, frozen, max_rounds = 3):
    files = copy(files); log = []
    errors = check(files)
    for r in 1 .. max_rounds:
        if not errors: return ("fixed", files, log)
        by_file = group(errors, key = file)
        editable = {f: e for f, e in by_file if f not in frozen}
        if not editable: return ("frozen_only", files, log)
        snapshot = {f: files[f] for f in editable}          # before any change
        for f, errs in editable:
            new = fixer(f, files[f], errs)
            if test_count(new) < test_count(files[f]):
                log.append((r, f, "rejected: test count decreased")); continue
            files[f] = new; log.append((r, f, "accepted"))
        new_errors = check(files)
        if len(new_errors) >= len(errors):
            files.update(snapshot); log.append((r, "rollback")); return ("no_progress", files, log)
        errors = new_errors
    return ("fixed" if not errors else "max_rounds", files, log)
```
**Edge cases:** the fixer returns `None` or raises (treat as a rejected proposal); a file with errors that also has zero tests; a round where every proposal is rejected (no change, so the error count doesn't decrease and the loop stops with `no_progress`). **Common mistakes:** taking the snapshot after applying changes; calling the fixer for frozen files and discarding the result (it still costs a call); comparing the test count across the whole project only, so a cheat in one file hides behind a new test in another.

### E1 solution
Example rubric:
1. Every merged PR appears exactly once (**deterministic**: compare PR numbers).
2. No internal ticket IDs or secrets appear (**deterministic**: regex).
3. Each note is ≤ 25 words (**deterministic**).
4. Breaking changes are listed first (**partly deterministic**: if PRs carry a `breaking` label, check the order).
5. Notes are understandable to a customer (**judgement**).

Making 5 deterministic: "no jargon from a banned-term list, and a readability score above a threshold". You lose nuance, because a note can pass the metrics and still be unclear, so keep a small human spot-check.

### E2 solution
- (a) **No plan**: a single deterministic transformation; plain code is enough.
- (b) **Plan**: several dependent sub-tasks (find, visit, compare, write) whose order and tools benefit from an explicit, checkable plan.
- (c) **No plan**: retrieve and answer, a fixed two-step workflow.
- (d) **Plan, but it's mostly a workflow**: per-query "translate → run on both databases → compare" is fixed. A plan helps only for ordering dependencies between queries; the comparison is the verifier.

### E3 solution
1. Every table exists in the schema (**corrective prompt** listing the real tables).
2. Every column exists in its table (**corrective prompt** with that table's columns).
3. Sub-query references (`$s1`) point to earlier steps (**re-plan**).
4. The plan has between 1 and N steps (**reject** if empty; **re-plan** if too long).
5. Every step is read-only, with no DDL or DML keywords (**immediate rejection**; this is a safety rule).
6. The final step's output columns match what the question asks for, e.g. a count or a name (**corrective prompt**).

### E4 solution
- `search(query)`: pre = {}; effect = {`have(search_results)`}.
- `summarise(text)`: pre = {`have(search_results)`}; effect = {`have(summary)`}.
- `save_note(text)`: pre = {`have(summary)`}; effect = {`saved(note)`}.

Simulating the plan `[search, save_note, summarise]`:
- state {} → search → {`have(search_results)`};
- save_note needs `have(summary)`, which is **not in the state**, so the plan is rejected at step 2 before any tool runs.

The corrected order `[search, summarise, save_note]` reaches `saved(note)`. This is the same idea as P2's `depends_on` validation, expressed as state facts instead of edges.
