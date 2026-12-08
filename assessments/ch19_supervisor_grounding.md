# Chapter 19 Assessment: Reference Architecture 2 — Supervisor Orchestrator with Grounding Indexes

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
The ALG13 router receives this state: `use_v2 = False`, `v2_done = False`, `tests_generated = True`, `bug_fixer_done = True`, `classified = False`, `classification_attempted = True`, and `router_iterations` is 5 before the increment. Where does it route?

- A) `classify_errors`
- B) `generate_tests`
- C) `analyze_pom`
- D) `package_output`

### Q2.
The router receives `use_v2 = False`, `v2_done = False`, `tests_generated = False`, and `router_iterations` becomes 21 after the increment. Where does it route?

- A) `generate_tests`, because the tests haven't been generated yet
- B) `package_output`, because the global cap (more than 20 iterations) is checked before the legacy steps
- C) `run_v2_pipeline`
- D) `fix_stepdefs`

### Q3.
ALG13 has a per-loop counter (`pom_fix_attempts < max_retries`) **and** a global `router_iterations` cap. Why both?

- A) The per-loop counter bounds one repair cycle; the global cap bounds the whole graph against cycles nobody anticipated
- B) They are redundant; the global cap alone would be enough in every case
- C) The global cap limits token cost, and the per-loop counter limits wall-clock time
- D) The per-loop counter exists only because LangGraph has a recursion limit

### Q4.
ALG13 keeps the routing logic in a **pure function of the state**. What is the main benefit?

- A) LangGraph can't run routers that have side effects
- B) Pure functions run faster than graph nodes
- C) Every branch, including the caps, can be unit-tested without running nodes or LLMs
- D) It allows an LLM to make the routing decisions

### Q5.
The `classify_errors` **node** crashes as a whole (not just one LLM call). What fallback does ALG13 use?

- A) Every error is classified as `STEP_DEF`
- B) A path heuristic: if "pom" appears in the path or the file is under the POM output, it's POM; otherwise it's a step definition
- C) The graph aborts, and the task is marked failed
- D) The errors are sent to a human reviewer queue

### Q6.
Why does the planner see only the AST index, and never the raw source of the existing classes?

- A) Raw source may not be shared with an LLM for licensing reasons
- B) The index contains the full method bodies, so it carries more information
- C) LLMs can't read Java source reliably
- D) The index is small, exact and cheap; raw source invites invented names and wrong arity, and bloats the prompt

### Q7.
The sanitizer de-duplicates methods by **(name, parameter count)** and keeps the first. A class declares, in this order, `login(user)`, `login(user, pwd)` and `login(name)`. What remains?

- A) `login(user)` and `login(user, pwd)`
- B) All three methods
- C) Only `login(user)`
- D) `login(name)` and `login(user, pwd)`

### Q8.
The planner maps 10 steps to indexed methods. The validator finds that 2 mappings target methods that don't exist. What does the ALG14 planner do next?

- A) It regenerates the whole 10-step plan with a stricter prompt
- B) It accepts the plan and lets the compiler catch the 2 bad calls
- C) It sends a corrective prompt for only the 2 mismatches; anything still unresolved after the retries is marked `MISSING_METHOD`
- D) It marks all 10 steps `MISSING_METHOD`, so that the augmenter handles them together

### Q9.
Step "choose express shipping" is `MISSING_METHOD` on `CheckoutPage`. The augmenter finds no evidence for it in the graph, the HTML or the metadata. What should happen?

- A) The step is marked as skipped; the augmenter never invents a method
- B) A stub method that raises `NotImplementedError` is added
- C) A method is added with an LLM-guessed locator
- D) The step is mapped to the nearest existing method by name similarity

### Q10.
The augmenter has evidence for a missing method. It runs a constrained "append one method" rewrite and splices it into the class. What must happen before the next step?

- A) Compile the whole project
- B) Parse-check the class and refresh the index
- C) Ask the vision model to confirm the new method
- D) Commit the change to Git

### Q11.
A plan row has `target_class = "PaymentsPage"`, but no such class exists in the index. What does the owner-scoped writer do with it?

- A) It assigns the row to the most similar existing class
- B) It drops the row silently, because it can't be bound
- C) It creates a new `PaymentsPage` class
- D) It puts the row in an orphan bucket and lists it in the orphan report

### Q12.
While generating glue code for the `LoginPage` bucket, what does the writer LLM see?

- A) The full index of every class
- B) The raw source of all the page classes
- C) Only `LoginPage`'s method surface
- D) Only the feature file, without any methods

### Q13.
Read this binding audit:

```python
calls = {("LoginPage", "enter_user"), ("LoginPage", "click_submit"), ("CartPage", "checkout")}
index = {"LoginPage": {"enter_user", "click_btn_submit"},
         "CartPage": {"checkout", "remove_item"}}
bad = sorted(c for c in calls if c[1] not in index.get(c[0], set()))
```

What is `bad`?

- A) `[]`
- B) `[("LoginPage", "click_submit")]`
- C) `[("CartPage", "remove_item")]`
- D) `[("LoginPage", "click_btn_submit")]`

### Q14.
The spec author expects test IDs TC1 to TC10. After the first pass, the output covers TC1 to TC8 plus a duplicate TC3. A targeted retry recovers TC10, but TC9 is still missing after the maximum number of retries. What is the result?

- A) `authored`, because 9 of 10 is good enough
- B) `failed`, because one ID is missing
- C) `authored`, with TC9 silently dropped
- D) `authored_with_gaps`, with TC9 reported as missing and TC3 reported as a duplicate

### Q15.
During indexing, one file of the existing library fails to parse, and the indexer returns nothing for it. What symptom do you expect downstream?

- A) The file's methods look missing, so the planner produces spurious `MISSING_METHOD` results and the augmenter tries to fill gaps that don't really exist
- B) The compiler fails immediately on the next step
- C) The planner crashes, because the index is malformed
- D) Nothing; the other files cover the same methods

### Q16.
CN15 found that, in the modern pipeline, utility-bound code was injected **after** the compile stage. What is the consequence, and which test would catch it?

- A) Builds were slower; a timing test would catch it
- B) Methods were duplicated; a sanitizer test would catch it
- C) That code shipped unverified despite a "compiled" status; an integration test that compiles the final ZIP would catch it
- D) Secrets leaked into the output; a secret scan would catch it

### Q17.
The augmenter processes up to 4 pages in parallel, but handles the methods of one page **serially**. Why serially within a page?

- A) Appending several methods to the same class at once would race on the same file and the same index entries
- B) The LLM provider allows only one request per page
- C) Methods must be added in alphabetical order
- D) The vision model must check each method before the next one is added

### Q18.
Design problem 19.1: generated glue calls `inventory.reserve_stock()`, but the library only has `inventory.hold_items()`. Which stage should **prevent** this from happening?

- A) The compile-and-repair loop
- B) The planner validator, which checks every target against the index
- C) The packaging stage
- D) The binding audit

### Q19.
Which log line best follows the chapter's advice for a validator rejection?

- A) `planning failed`
- B) `error in step 7`
- C) A full Python stack trace, with no other message
- D) `step 'reserve stock' -> target Inventory.reserve_stock not in index; nearest: Inventory.hold_items, Inventory.release_items`

### Q20.
A `MISSING_METHOD` is auth- or session-like, for example `login_as_admin`. How does the ALG14 augmenter treat it?

- A) Like any other gap: it probes for evidence and appends a method
- B) It moves the step to the orphan report
- C) It treats it as framework-owned and does nothing (a no-op)
- D) It marks the step as skipped with an error

## Part 2: Coding Word Problems

### P1. The API Index Builder
**Difficulty:** Medium

Your planner must never read raw source again. Build the contract it reads instead: an index of a small Python library, built with the `ast` module. Write `build_index(files: dict[str, str]) -> dict`, where `files` maps a path to its source text.

**Requirements**
1. For each file, parse it with `ast.parse`. If parsing fails, add `{"file", "line", "error"}` to `parse_failures` and **continue** with the other files.
2. Record public top-level functions and public classes. "Public" means the name doesn't start with `_`.
3. For each public class, record public methods (excluding `__init__` and any name starting with `_`). For each method, record `params` (excluding `self` and `cls`), `required` (the number of parameters without defaults), the `returns` annotation as text (or `None`), and the first line of its docstring (or `""`).
4. Output: `{"symbols": {"module.Class.method" or "module.func": {...}}, "classes": {"module.Class": [method names]}, "parse_failures": [...]}`. Derive the module name from the path (`pkg/db.py` → `pkg.db`).
5. Output must be deterministic: sort keys and method lists.

**Example**
```
files = {"lib/store.py": "class Store:\n  def __init__(self): ...\n  def get(self, key, default=None) -> dict:\n    '''Fetch one.'''\n  def _cache(self): ...\n",
         "lib/bad.py": "def broken(:\n"}
build_index(files)
→ symbols: {"lib.store.Store.get": {"params": ["key", "default"], "required": 1,
                                    "returns": "dict", "doc": "Fetch one."}}
  classes: {"lib.store.Store": ["get"]}
  parse_failures: [{"file": "lib/bad.py", "line": 1, "error": "..."}]
```

**Constraints / hints**
- Use `ast.unparse` for annotations, `ast.get_docstring` for docstrings, and `e.lineno` from the `SyntaxError`.
- Count keyword-only parameters as well, and decide whether `*args` and `**kwargs` appear in `params` (document your choice).
- Add a test proving that a parse failure appears in the output, so that it can't be silently lost.

### P2. The Validated Planner with Targeted Retries
**Difficulty:** Medium

A fake LLM planner maps natural-language steps to index entries, and it sometimes invents methods. Wrap it in a validator that retries **only** the bad mappings and marks what can't be fixed. Write `plan(steps, index, llm, max_retries=2) -> dict`.

**Requirements**
1. `index` maps a method id (`"CartPage.add_item"`) to `{"required": int, "params": [...]}`. `llm(prompt: str) -> str` returns JSON: a list of `{"step", "target", "args"}`.
2. First call: send every step plus the compact index (ids and params only; never source code).
3. Validate each mapping: the target must exist, and `required ≤ len(args) ≤ len(params)`. Invalid JSON counts as "every step failed".
4. Retry only the failed steps. The corrective prompt lists each failed step, the reason, and up to 3 nearest valid ids (use `difflib.get_close_matches`).
5. After `max_retries` corrective rounds, mark the remaining steps `{"status": "MISSING_METHOD", "requested": <last target>, "nearest": [...]}`.
6. Return `{"plan": [...in original step order...], "llm_calls": n, "log": [...]}`, where each log entry names the step, the requested target and the nearest candidates.

**Example**
```
index = {"CartPage.add_item": {"required": 1, "params": ["sku"]},
         "CartPage.checkout": {"required": 0, "params": []}}
steps = ["add SKU-1 to cart", "pay now"]
fake llm round 1 → [{"step": "add SKU-1 to cart", "target": "CartPage.add_item", "args": ["SKU-1"]},
                    {"step": "pay now", "target": "CartPage.pay", "args": []}]
fake llm round 2 (only "pay now") → [{"step": "pay now", "target": "CartPage.checkout", "args": []}]
→ both steps valid, llm_calls 2
```

**Constraints / hints**
- Make the fake LLM a scripted list of replies, and assert on the prompts it received. The round-2 prompt must **not** contain "add SKU-1 to cart".
- Match replies to steps by the `step` text. Ignore replies for steps that you didn't ask about.
- A reply that omits a step counts as a failure for that step.

### P3. The Owner Buckets and the Binding Audit
**Difficulty:** Hard

Glue code is generated per owning class. Before anything is compiled, you want two deterministic safety nets: bucketing that never silently reassigns a step, and an AST audit of the generated Python. Write `bucket(plan, index)` and `audit(owner, code, bucket_rows, index)`.

**Requirements**
1. `bucket(plan, index)`: group validated plan rows by the class part of `target` (`"LoginPage.enter_user"` → `LoginPage`). Rows whose class isn't in the index go to `"_orphans"`. Return the buckets plus an orphan report listing each orphan step with its requested class.
2. `audit(owner, code, bucket_rows, index)`: parse `code` with `ast` (a parse failure is itself an audit finding).
3. **Binding audit:** every call of the form `page.<method>(...)` must target a method of `owner` in the index, with a valid argument count (positional plus keyword arguments, between the method's required and total parameter counts).
4. **Step audit:** every row in `bucket_rows` must have a generated function whose decorator's first argument is exactly the row's step text, for example `@step("enter user name")`.
5. **Import audit:** every `from X import Y` must refer to a symbol present in the index or in an allow-list of standard modules you define.
6. Return `{"ok": bool, "unknown_calls", "arity_errors", "unbound_steps", "bad_imports", "parse_error"}`.

**Example**
```
code = '''
from pages.login import LoginPage
@step("enter user name")
def s1(page): page.enter_user("bob")
@step("submit")
def s2(page): page.click_submit()
'''
index has LoginPage.enter_user(required 1) and LoginPage.click_btn_submit(required 0)
→ ok False, unknown_calls ["click_submit"], unbound_steps [], bad_imports [] (if pages.login.LoginPage is indexed)
```

**Constraints / hints**
- Walk the tree with `ast.walk`, and look for `ast.Call` nodes whose `func` is an `ast.Attribute` on `ast.Name(id="page")`.
- Decorator arguments are `ast.Constant` nodes; ignore decorators whose argument isn't a literal and report them.
- Keep orphan handling in `bucket`, not in `audit`. Each function has one job.

## Part 3: Book-Inspired Exercises

### E1. The Index Is a Symbol Table
**Inspired by:** Aho, Lam, Sethi & Ullman, *Compilers: Principles, Techniques, and Tools* (2nd ed.), section 2.7 "Symbol Tables"

A compiler records each declared name once and answers "what is this name?" quickly during later phases. Treat `api_index.json` the same way. (a) Which entries and attributes would your symbol table store, and what is the lookup key? (b) How do you represent "owner scope", so that the writer for `LoginPage` can only resolve `LoginPage` methods? (c) Two classes in different modules are both named `Utils`. How does your key avoid ambiguity, and what should the planner see? (d) Which phase "declares" names (sanitize and index) and which only "uses" them (plan and write), and why must use never add declarations, except through the augmenter's controlled path?

### E2. Rules First, Models as Fallback in a Router
**Inspired by:** Antonio Gulli, *Agentic Design Patterns*, the chapter "Routing"

Routing can be done by rules, by an LLM or by a mix of both. ALG13 routes by a pure rule function, and uses an LLM only to classify errors (with a deterministic default). Design a router for a new supervisor that must choose between three paths: "modern pipeline", "legacy repair" and "ask a human". (a) Which decisions can be rules over the typed state? (b) Which single decision might use an LLM, and what is its strict contract and default? (c) Write four table-driven test cases (state → expected route), including the global cap.

### E3. Where Does Generated Glue Code Plug In?
**Inspired by:** Michael Feathers, *Working Effectively with Legacy Code*, chapter 4 "The Seam Model"

You may not edit the existing library (it's frozen), but your generated code must call into it and be testable. Identify the **seams** in a typical page-object library, meaning places where you can alter or extend behavior without editing the code there: for example, constructor parameters, subclassing, step-registration decorators and module-level registries. For each seam, state whether generated code should use it, and how the binding audit would verify that the generated code only touches allowed seams.

### E4. The Phantom Method and Change Function Declaration
**Inspired by:** Martin Fowler, *Refactoring* (2nd ed.), chapter 6, "Change Function Declaration"

Your generated code keeps asking for `reserve_stock(items)`, but the library offers `hold_items(items)`. A teammate proposes renaming `hold_items` to `reserve_stock` in the library, "because that's what the LLM expects". Using the migration approach of introducing the new declaration while keeping the old one working, describe the safe way to do it if the team really wants the new name: steps, deprecation and index refresh. Then argue whether the rename is the right fix at all, compared with the alternative of fixing the plan with the authority block and the validator.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | D | Classification already ran and failed (`classification_attempted` is true), so the router packages instead of looping on a failing classifier. |
| 2 | B | The v2 checks don't apply, and the global cap of 20 is checked before the legacy steps, so the router goes to `package_output`. |
| 3 | A | The two guards cover different risks: one bounds a known loop, and the other bounds the whole graph against unexpected cycles between nodes. |
| 4 | C | A pure routing function can be tested branch by branch with plain state objects (ALG13 lessons, Ch 22). |
| 5 | B | A failed single call defaults to `STEP_DEF`, but a node-level failure falls back to the path heuristic. |
| 6 | D | CN12 and ALG14: the index is small, exact and cheap, while raw source caused invented names, wrong parameter counts and token bloat. |
| 7 | A | De-duplication by name and arity keeps the first `login` with one parameter and keeps the two-parameter overload; the later one-parameter `login` is dropped. |
| 8 | C | Validator-driven retries target only the mismatches, and anything still unresolved becomes `MISSING_METHOD`. |
| 9 | A | Without evidence the step is marked skipped; ALG14's rule is to never invent. |
| 10 | B | Each augmentation is parse-checked and the index refreshed, so later stages see the new method and broken code never enters the index. |
| 11 | D | Unknown owners go to an orphan bucket and report; they are never silently assigned. |
| 12 | C | The writer sees only the owning class's method surface, so it can only call those methods. |
| 13 | B | `click_submit` isn't among LoginPage's indexed methods; `remove_item` and `click_btn_submit` are index entries, not calls. |
| 14 | D | Coverage-driven authoring reports expected, covered, missing and duplicate IDs, and the decision is `authored_with_gaps` when IDs remain missing. |
| 15 | A | A parse failure leaves a silent hole in the index (CN12), which shows up later as `MISSING_METHOD` noise. |
| 16 | C | Code injected after compilation never went through the verifier; compiling the delivered ZIP in an integration test would expose it. |
| 17 | A | Methods for the same page modify the same class file and index entries, so serial processing avoids conflicting edits. |
| 18 | B | Prevention happens at planning: the validator rejects any target not in the index. The binding audit is the detection layer. |
| 19 | D | Design problem 19.1 asks every log line to name the step, the requested target and the nearest indexed candidates. |
| 20 | C | ALG14 treats auth and session-like methods as framework-owned, so the augmenter doesn't add them. |

### P1 solution
```pseudocode
function module_name(path): strip ".py", replace "/" and "\" with "."

function method_entry(fn):
    a = fn.args
    params = [p.arg for p in a.posonlyargs + a.args if p.arg not in ("self","cls")]
             + [p.arg for p in a.kwonlyargs]
    positional = [p for p in a.posonlyargs + a.args if p.arg not in ("self","cls")]
    required = len(positional) - len(a.defaults)
               + count(d is None for d in a.kw_defaults)
    returns = ast.unparse(fn.returns) if fn.returns else None
    doc = (ast.get_docstring(fn) or "").splitlines()[0] if docstring else ""
    return {params, required, returns, doc}

function build_index(files):
    symbols = {}; classes = {}; failures = []
    for path in sorted(files):
        try: tree = ast.parse(files[path])
        except SyntaxError as e: failures.append({file: path, line: e.lineno, error: e.msg}); continue
        mod = module_name(path)
        for node in tree.body:
            if FunctionDef/AsyncFunctionDef and public(node.name):
                symbols[mod+"."+node.name] = method_entry(node)
            if ClassDef and public(node.name):
                names = []
                for m in node.body:
                    if FunctionDef/AsyncFunctionDef and public(m.name):  # excludes __init__ too
                        symbols[mod+"."+node.name+"."+m.name] = method_entry(m); names.append(m.name)
                classes[mod+"."+node.name] = sorted(names)
    return {symbols: sort_by_key(symbols), classes: sort_by_key(classes), parse_failures: failures}
```
**Edge cases:** an empty file (a valid index with no entries); `@staticmethod` methods without `self` (still public methods); decorated or async methods; nested classes (decide whether to include them); a file with a BOM or a non-UTF-8 encoding. **Common mistakes:** a `try/except` around the whole loop that stops at the first bad file; including `_private` methods; computing `required` without subtracting defaults; non-deterministic ordering from iterating over sets.

### P2 solution
```pseudocode
function valid(m, index):
    e = index.get(m.target)
    if e is None: return "unknown_target"
    if not (e.required <= len(m.args) <= len(e.params)): return "bad_arity"
    return None

function plan(steps, index, llm, max_retries):
    compact = [{id, params} for id, e in sorted(index)]
    result = {}; pending = list(steps); last = {}; calls = 0; log = []
    prompt = build_initial(steps, compact)
    for attempt in 0..max_retries:
        reply = llm(prompt); calls += 1
        try: rows = {r.step: r for r in json.loads(reply) if r.step in pending}
        except: rows = {}
        failed = []
        for s in pending:
            r = rows.get(s)
            reason = "missing_in_reply" if r is None else valid(r, index)
            if reason is None: result[s] = {...r, status: "OK"}
            else:
                last[s] = r.target if r else None
                near = get_close_matches(last[s] or s, index.keys(), n=3)
                failed.append((s, reason, near)); log.append({step: s, requested: last[s], reason, nearest: near})
        pending = [s for s, _, _ in failed]
        if not pending or attempt == max_retries: break
        prompt = build_corrective(failed, compact)    # only the failed steps
    for s in pending:
        result[s] = {step: s, status: "MISSING_METHOD", requested: last.get(s),
                     nearest: get_close_matches(last.get(s) or s, index.keys(), n=3)}
    return {plan: [result[s] for s in steps], llm_calls: calls, log}
```
**Edge cases:** duplicate step texts (key by position instead of text); the LLM returns a dict instead of a list; `args` is missing or not a list; an empty index (every step becomes `MISSING_METHOD` after the retries, and nearest is empty). **Common mistakes:** re-sending valid steps in the corrective prompt; counting the first call as a retry, so there is one retry too few or too many; accepting a target with the right name but the wrong arity; losing the original step order.

### P3 solution
```pseudocode
function bucket(plan, index):
    classes = {id.split(".")[0] for id in index}
    buckets = defaultdict(list); orphans = []
    for row in plan:
        owner = row.target.split(".")[0] if row.target else None
        if owner in classes: buckets[owner].append(row)
        else: buckets["_orphans"].append(row); orphans.append({step: row.step, requested_class: owner})
    return buckets, {orphans}

function audit(owner, code, rows, index, allowed_modules):
    try: tree = ast.parse(code)
    except SyntaxError as e: return {ok: False, parse_error: str(e), ...empty lists}
    unknown = []; arity = []; bad_imports = []; bound = set()
    for node in ast.walk(tree):
        if Call and node.func is Attribute and node.func.value is Name("page"):
            mid = owner + "." + node.func.attr
            e = index.get(mid)
            n = len(node.args) + len(node.keywords)
            if e is None: unknown.append(node.func.attr)
            elif not (e.required <= n <= len(e.params)): arity.append((node.func.attr, n))
        if FunctionDef:
            for d in node.decorator_list:
                if Call(d) and d.args and Constant(d.args[0]) and isinstance(value, str): bound.add(d.args[0].value)
        if ImportFrom:
            for alias in node.names:
                if node.module in allowed_modules: continue
                if not index_has_symbol(node.module, alias.name): bad_imports.append(node.module + "." + alias.name)
    unbound = [r.step for r in rows if r.step not in bound]
    ok = not (unknown or arity or unbound or bad_imports)
    return {ok, unknown_calls: unknown, arity_errors: arity, unbound_steps: unbound, bad_imports, parse_error: None}
```
**Edge cases:** calls through another variable name (`p = page; p.x()`, so report unknown receivers or restrict the generated style); `*args` in a call (the arity is unknown, so flag it); relative imports (`node.module` can be `None`); the same step bound twice (ambiguous, report it). **Common mistakes:** checking calls against the whole index instead of the owner's surface; silently assigning orphan rows to a default class; treating a parse failure as "no findings" and therefore `ok`.

### E1 solution
(a) Store one entry per declared symbol, with attributes kind (class, method or function), owner class, module, parameter names and types, required count, return type, locators used and source file. The key is the fully qualified name `module.Class.method`. (b) Scope it hierarchically: a lookup of `enter_user` "in scope `LoginPage`" consults only that class's table (plus a small framework scope, if you allow one). The writer gets a scoped view, not the global table. (c) Key by the qualified name (`pages.checkout.Utils` and `helpers.Utils`). The planner sees qualified ids, or a unique alias generated when the index is built, so it never has to guess between bare `Utils` names. (d) Sanitize and index declare names, and plan and write only use them. If a use could create a declaration, an LLM's invented name would become "real" without evidence. The augmenter is the only controlled declaration path: it requires evidence, appends one method, parse-checks it and re-indexes.

### E2 solution
(a) Rules: "use the modern path unless the flag is off", "modern done → package", "iterations over the cap → package", "required inputs missing → ask a human", "build ok → package", "fixable errors and attempts left → legacy repair", "otherwise → package". (b) One LLM decision might be "is this failure fixable by code changes?", called only when the rules can't decide. Contract: `{fixable: bool, reason ≤ 240 chars}` at temperature 0, with a strict parse. The default on any failure is `fixable = false`, which leads to "ask a human" or packaging, never another loop. (c) Example tests: `{use_v2: True, v2_done: False}` → modern; `{use_v2: False, iterations: 21}` → package; `{use_v2: False, build_ok: False, attempts: 1, max: 3, fixable_errors: 2}` → legacy repair; `{inputs_missing: True}` → ask a human.

### E3 solution
Seams in a page-object library include: (1) **constructor injection**, where a page takes a driver or session object; generated code may pass one in, which is allowed. (2) **Subclassing**, where you can override or extend a page; avoid it for generated code, because it hides calls from the index. (3) **Step-registration decorators**, the main seam; generated glue registers functions here without touching the library. (4) **Module-level registries or hooks**, such as before and after hooks; these are framework-owned, so generated code doesn't touch them. The audit enforces this: generated files may only import indexed public classes, may only call `page.<indexed method>`, may define functions only under the step decorator, and must not define subclasses of library classes (check for `ast.ClassDef` whose bases name an indexed class). Library files are on the freeze list, so writes to them are rejected.

### E4 solution
If the team really wants the new name: (1) add `reserve_stock(items)` to the library as the real implementation, and make `hold_items(items)` a thin wrapper that calls it, marked deprecated; (2) rebuild the index, so that both names appear and the old one is tagged deprecated; (3) migrate the existing callers, with tests passing after each step; (4) remove `hold_items` only after no indexed caller uses it, in a new contract version. But the rename is usually the wrong fix. Changing a frozen, human-owned API to match a model's guess lets the model drive your design, and the next model will guess a different name. The right fix keeps the library as the authority: the authority block and the validator steer the planner to `hold_items`, and the binding audit catches anything that slips through. Rename only when humans independently decide that the new name is better.
