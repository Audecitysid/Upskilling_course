# Chapter 17 Assessment: Generation and Verification Loops

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Your pipeline must emit a build file for every generated project. The file's structure is always the same; only the project name, version and two dependency versions change. Which generation strategy fits best?

- A) Free generation by the LLM, followed by the verifier
- B) A template, with the few variable values filled in deterministically
- C) Constrained generation, with the LLM producing the whole file against a JSON Schema
- D) Free generation by the LLM, followed by a guarded repair loop

### Q2.
Why does the chapter run cheap static checks (cross-reference, import and literal checks) **before** the remote verifier?

- A) Static checks make the verifier unnecessary once they pass
- B) Static checks find logic bugs that a compiler or test run cannot find
- C) The MCP protocol requires a local check before any remote tool call
- D) They run in milliseconds and point at the exact broken reference, while the verifier takes minutes and returns noisier errors

### Q3.
An ALG08-style step-binding verifier runs on a generated project. It finds `total = 0` steps, `unmatched = 0` and `regex_compile_errors = 0`. What does it report?

- A) `ok = false`, because an empty output is not a pass
- B) `ok = true`, with coverage 100
- C) `ok = true`, with coverage 0
- D) It raises an exception, because coverage would divide by zero

### Q4.
ALG08 generalizes to "every reference in artifact A resolves to exactly one definition in artifact B". Which of these is **not** an instance of that pattern?

- A) Every column in a generated SQL query exists in the schema
- B) Every variable in a template exists in the rendering context
- C) Measuring the average response latency of a generated API client
- D) Every key in a generated configuration file exists in its schema

### Q5.
While building an index of generated classes with `ast.parse`, one file raises `SyntaxError`. What should the indexer do?

- A) Skip the file silently and index the rest, so the stage stays never-fail
- B) Retry the parse with a more lenient mode until it succeeds
- C) Report the failure loudly (log it and surface it in the run report), because a silent skip leaves a hole in the index
- D) Delete the file so that downstream stages don't see invalid code

### Q6.
The remote build tool returns a transport error ("connection reset") and **no** diagnostics. What should the repair loop do?

- A) Stop, without calling the LLM; this is an infrastructure failure, not a code error
- B) Send the files to the LLM with an empty error list and ask it to "improve robustness"
- C) Roll back the last round's edits and then call the LLM again
- D) Count it as a repair round and try another LLM repair

### Q7.
Read this fragment of a repair loop:

```python
new_result = compile_project()
if len(new_result.errors) >= len(result.errors):
    restore(snapshot)
    sync_to_build_server()
    result = compile_project()
    break
```

Which failure does this guard mainly prevent?

- A) Writes outside the project folder
- B) Calls to APIs that don't exist
- C) Tasks that run for hours
- D) Ping-pong between errors and repairs that make things worse

### Q8.
To silence an "unresolved import" error, the repair LLM adds a new dependency to `pom.xml`. That breaks several other modules. Which guard would have blocked the edit?

- A) The authority block
- B) The freeze list
- C) The inside-project path check
- D) The max-rounds limit

### Q9.
What is the purpose of the **authority block** in a repair prompt?

- A) It lists the classes, methods and patterns that really exist, so the LLM fixes calls instead of inventing APIs
- B) It grants the LLM permission to edit frozen files when the errors are inside them
- C) It carries the credentials the LLM needs to call the build server
- D) It names the human reviewers who must approve each repair

### Q10.
A repair round reduces the error count from 6 to 4. Inspection shows that it simply deleted two failing test methods. According to CN10, which guard was still missing in the real system and would catch this?

- A) A wall-clock cap
- B) A freeze list
- C) A no-test-deletion guard that compares test counts before and after and rejects any decrease
- D) The inside-project path check

### Q11.
A repair proposes to write `project/../shared/utils.py`. Which guard catches this, and how?

- A) The freeze list, because `utils.py` is a frozen file name
- B) The authority block, because `utils` isn't in the list of known modules
- C) The rollback rule, because the error count will not decrease
- D) The inside-project check: normalize the path and confirm that it is still under the project root

### Q12.
A guarded loop (ALG10) takes a snapshot of the editable files at the start of each round. The error counts are: initial 9, after round 1 → 5, after round 2 → 5. What happens after round 2?

- A) Round 3 runs, because 5 is still lower than the initial 9
- B) The files are restored to the snapshot taken at the start of round 2, the project is compiled once more, and the loop stops
- C) The files are restored to the original state before round 1, and the loop stops
- D) The round-2 edits are kept and the loop stops

### Q13.
ApiForge used max 2 repair rounds, a 300 s per-compile timeout and a 900 s total wall-clock cap. Why have a wall-clock cap when the number of rounds is already limited?

- A) It isn't needed; it is a duplicate safety net
- B) Each compile (with polling and backoff) can take minutes, so a few rounds can still run very long; the cap bounds total time whatever happens inside a round
- C) The LLM provider bills by wall-clock seconds rather than tokens
- D) It prevents the LLM from writing outside the project

### Q14.
A build log contains these lines. The diagnostics parser understands both formats and de-duplicates by `(file, line, message)`.

```
src/A.java:[12,5] cannot find symbol
src/A.java:12: cannot find symbol
src/A.java:[12,9] cannot find symbol
src/A.java:[30,5] cannot find symbol
```

How many unique diagnostics remain?

- A) 2
- B) 1
- C) 3
- D) 4

### Q15.
Which output most clearly requires **free generation** (always followed by verification), rather than a template or constrained generation?

- A) Mock JSON files whose status codes come from resolved slots
- B) A build file with a fixed structure
- C) The body of a new helper function whose logic is only described in natural language
- D) A configuration file whose keys are all known in advance

### Q16.
In the ALG13 error classifier, the LLM reply for one error can't be parsed as JSON, even after stripping code fences. What classification does that error get?

- A) `POM`
- B) `UNKNOWN`, escalated to a human
- C) None; the call is retried until it returns valid JSON
- D) `STEP_DEF`, the deterministic default

### Q17.
What question does the ALG13 error classifier ask about each error?

- A) Where does the fix belong, regardless of where the error points?
- B) Which file contains the reported line?
- C) How severe is the error?
- D) Which model produced the faulty code?

### Q18.
Coding agents such as SWE-agent stress a designed **agent–computer interface**. What does that term mean?

- A) A graphical interface that lets humans watch the agent work
- B) The network protocol between the agent and the LLM provider
- C) A fine-tuning dataset of computer-use transcripts
- D) The deliberately designed set of commands or tools, and their feedback format, that the agent uses to edit, run and observe code

### Q19.
Why does the guarded loop restore the **exact file bytes** from a snapshot, rather than asking the LLM to undo its last change?

- A) Restoring bytes uses fewer tokens, which is the main concern
- B) The LLM can't read its own earlier output
- C) Rollback must be deterministic; an LLM "undo" is just another non-deterministic edit that may not return to the earlier state
- D) Git requires byte-identical files

### Q20.
A remote compile client polls every 15 s, backs off on transient errors and gives up after **6 consecutive** transient errors. The poll results are: ok, transient, transient, transient, ok, transient, transient, transient, transient, finished. Does the client give up?

- A) Yes; there are 7 transient errors in total, which is more than 6
- B) No; the counter counts consecutive errors and resets on success, so the maximum streak is 4
- C) Yes, at the sixth poll
- D) No, because backoff disables the limit

## Part 2: Coding Word Problems

### P1. The Diagnostics Normalizer
**Difficulty:** Easy

Your remote build server returns one big log string. The repair loop needs clean, de-duplicated diagnostics grouped by file, and it must know when the log shows an infrastructure failure instead of code errors. Write `parse_build_log(log: str, transport_error: bool) -> dict`.

**Requirements**
1. Recognize two line formats: `path:[line,col] message` and `path:line: message`. Ignore all other lines.
2. Normalize each match into `{"file", "line", "message"}`, with `line` as an `int` and `message` stripped of surrounding whitespace. Ignore the column.
3. De-duplicate by `(file, line, message)`, keeping the first occurrence order.
4. Return `{"kind": ..., "by_file": {file: [diag, ...]}, "count": n}`.
5. `kind` is `"infra"` when `transport_error` is true and no diagnostics were found, `"clean"` when there are no diagnostics and no transport error, and `"code"` otherwise.

**Example**
```
log = """[INFO] compiling
src/A.java:[12,5] cannot find symbol
src/A.java:12: cannot find symbol
src/B.java:7: ';' expected
[ERROR] BUILD FAILURE"""
parse_build_log(log, transport_error=False)
→ {"kind": "code", "count": 2,
   "by_file": {"src/A.java": [{"file": "src/A.java", "line": 12, "message": "cannot find symbol"}],
               "src/B.java": [{"file": "src/B.java", "line": 7, "message": "';' expected"}]}}
parse_build_log("", transport_error=True) → {"kind": "infra", "count": 0, "by_file": {}}
```

**Constraints / hints**
- Plain Python and `re` only.
- Windows paths such as `C:\proj\A.java:12: msg` contain a colon in the drive letter. Make your pattern handle them, or document the limitation.
- A transport error *with* diagnostics is still `"code"`: the diagnostics are real.

### P2. The SQL Column Resolver
**Difficulty:** Medium

An agent writes simple SQL queries. Before you send them to a database `EXPLAIN`, you want an ALG08-style static check: every column reference must resolve to **exactly one** table column. Write `check_columns(query_refs, schema, from_tables) -> dict`.

**Requirements**
1. `schema` maps table name → set of column names. `from_tables` maps alias → table name (a table without an alias maps to itself).
2. `query_refs` is a list of column references taken from one query, either qualified (`"o.total"`) or unqualified (`"total"`).
3. A qualified reference resolves if the alias is known and the column exists in that table. Otherwise it is `unknown_alias` or `unknown_column`.
4. An unqualified reference resolves if it exists in exactly one of the `from_tables`. If it exists in none, it is `unknown_column`; if it exists in more than one, it is `ambiguous`, with the candidate tables listed.
5. Return `{"ok": bool, "total": n, "resolved": [...], "problems": [{"ref", "kind", "candidates"}]}`. `ok` is true only when `total > 0` and there are no problems.

**Example**
```
schema = {"orders": {"id", "customer_id", "total"}, "customers": {"id", "name"}}
from_tables = {"o": "orders", "c": "customers"}
check_columns(["o.total", "name", "id", "x.total", "o.price"], schema, from_tables)
→ ok False, total 5, resolved ["o.total", "name"],
  problems: id → ambiguous ["customers", "orders"]; x.total → unknown_alias; o.price → unknown_column
```

**Constraints / hints**
- You are not writing a SQL parser. The references are given to you as a list.
- Compare names case-insensitively, but report them as written.
- Sort candidate lists so that the output is deterministic.
- Remember ALG08's lesson: an empty list of references is not a pass.

### P3. The Repair Round Referee
**Difficulty:** Hard

You are building the decision core of a guarded repair loop. The LLM has proposed edits for one round, and the verifier has already run on the proposed state. Your referee decides whether to **accept**, **reject** or **roll back**, and whether the loop should **continue** or **stop**. It never calls an LLM. Write `referee(round_input, config) -> dict`.

**Requirements**
1. `round_input` contains: `project_root`, `proposed_edits` (dict path → new text), `old_files` (dict path → text before the round), `errors_before` (int), `errors_after` (int), `seen_state_hashes` (set of hashes of earlier file states), `round_no` and `elapsed_s`.
2. `config` contains: `max_rounds`, `wall_clock_s`, `frozen` (list of path prefixes relative to the root) and `test_marker` (a regex that counts tests in a file, e.g. `r"^\s*def test_"`).
3. Reject the **whole** round (decision `"reject"`, then stop) if any edit:
   - resolves to a path outside `project_root` (normalize `..` and relative segments);
   - targets a frozen prefix;
   - lowers the total number of tests across the edited files.
4. Otherwise, compute a hash of the proposed file state. If it is in `seen_state_hashes`, return `"rollback"` with reason `oscillation`.
5. If `errors_after == 0`, return `"accept"` and stop with reason `clean`.
6. If `errors_after >= errors_before`, return `"rollback"` and stop with reason `no_improvement`.
7. Otherwise return `"accept"`. Continue only if `round_no + 1 < max_rounds` and `elapsed_s < wall_clock_s`; otherwise stop with reason `budget`.
8. Always return `{"decision", "continue": bool, "reason", "violations": [...]}` so that it can be saved as a round artifact.

**Example**
```
config = {"max_rounds": 3, "wall_clock_s": 600, "frozen": ["pom.xml", "src/test/resources/"],
          "test_marker": r"^\s*def test_"}
round_input = {"project_root": "/w/proj", "round_no": 0, "elapsed_s": 40,
               "old_files": {"tests/test_a.py": "def test_x():\n  pass\ndef test_y():\n  pass\n"},
               "proposed_edits": {"tests/test_a.py": "def test_x():\n  pass\n"},
               "errors_before": 3, "errors_after": 1, "seen_state_hashes": set()}
referee(round_input, config)
→ {"decision": "reject", "continue": False, "reason": "guard_violation",
   "violations": [{"path": "tests/test_a.py", "guard": "no_test_deletion", "before": 2, "after": 1}]}
```

**Constraints / hints**
- Use `pathlib.PurePosixPath` (or `os.path.normpath`) to normalize; don't touch the real file system.
- Check all edits and collect **every** violation before deciding, so that the artifact explains everything.
- Build the state hash from the sorted `(path, text)` pairs of the full file state (old files overlaid with the proposed edits), for example with `hashlib.sha256`.
- Test it with a fake "cheating LLM" that produces each bad edit in turn.

## Part 3: Book-Inspired Exercises

### E1. A Resolver for Template References
**Inspired by:** Robert Nystrom, *Crafting Interpreters*, chapter "Resolving and Binding"

A code generator renders templates with nested blocks, for example `{% for item in items %} … {{ item.name }} … {% endfor %}`. A loop variable is visible only inside its block, and it can shadow an outer name. Design a static pass, in the spirit of a resolver that runs between parsing and execution, that walks the template's block structure and reports every `{{ name }}` that doesn't resolve to a loop variable or a context key. Then answer: (a) what data structure tracks the visible names; (b) why must this pass run before rendering rather than during it; (c) how does this differ from a plain "does the key exist in the context?" check?

### E2. Report All the Errors at Once
**Inspired by:** Robert Nystrom, *Crafting Interpreters*, chapter "Parsing Expressions" (the section on syntax errors and recovery)

A checker for generated config files stops at the first error. Your repair loop therefore sees one error per round and needs many rounds. Sketch how a checker can **recover** after an error (skip forward to a safe synchronization point, such as the next top-level key) and keep reporting. Then explain how "all errors for a file in one prompt" connects to Design problem 17.1 (the oscillating fixer), and name one risk of cascading, misleading errors after recovery and how to suppress them.

### E3. Characterize Before You Let the Robot Edit
**Inspired by:** Michael Feathers, *Working Effectively with Legacy Code*, chapter 13 ("I Need to Make a Change, but I Don't Know What Tests to Write")

Your repair loop will edit a 300-line legacy module that has no tests. The verifier only checks that it type-checks. Describe how you'd write **characterization tests** that record the module's current behavior before the loop runs, and how you'd add them as a guard ("the repair must not change any characterized output"). Name two kinds of inputs you would choose for the characterization and one reason a characterization test might legitimately need updating.

### E4. Timeouts and a Circuit Breaker for the Verifier Tool
**Inspired by:** Michael T. Nygard, *Release It!* (2nd ed.), chapter "Stability Patterns" (Timeouts, Circuit Breaker)

Your repair loop calls a remote build service through MCP. One afternoon the service is degraded: half the calls time out. Design how the client combines (a) a per-call timeout, (b) backoff on transient errors, and (c) a circuit breaker that opens after N consecutive transport failures. For each state of the breaker (closed, open, half-open), state what the repair loop does, and explain why an open breaker must **never** lead to an LLM repair call.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | B | The structure is fully known and only values vary, so a template is cheapest and can't hallucinate structure. |
| 2 | D | Static checks are fast and precise; the expensive verifier then only sees outputs that already pass the cheap checks. |
| 3 | A | ALG08 sets `ok = (total > 0) and …`. Coverage is 100 by convention when total is 0, but an empty output is still not a pass. |
| 4 | C | Latency measurement is runtime monitoring, not resolving references against definitions. The other three are cross-reference checks. |
| 5 | C | Section 17.3 says to report parse failures loudly; a silently skipped file becomes a hole in the index and later shows up as confusing missing-method noise. |
| 6 | A | A transport error with no diagnostics is an infrastructure failure; the LLM can't fix it, so the loop stops (ALG10, CN05). |
| 7 | D | Rolling back when the error count doesn't strictly decrease stops oscillation and edits that make things worse. |
| 8 | B | Build files such as `pom.xml` are on the freeze list so that the LLM can't "fix" errors by changing dependencies. |
| 9 | A | The authority block tells the LLM what exists (public classes, methods, registered patterns), which counters invented APIs. |
| 10 | C | CN10 names "no test deletion" as the missing guard; an error-count metric otherwise rewards deleting failing tests. |
| 11 | D | The path must be normalized (resolving `..`) and then checked against the project root; a filename-based freeze list would not catch it. |
| 12 | B | 5 is not strictly less than 5, so the round-2 edits are rolled back to that round's snapshot (the round-1 state), compiled once, and the loop stops. |
| 13 | B | Rounds bound the number of attempts, not their duration; slow compiles, polling and backoff make a separate time cap necessary. |
| 14 | A | The column is ignored, so the three line-12 entries collapse into one; line 30 is a second diagnostic. |
| 15 | C | Novel logic described only in prose has no known structure, so free generation (plus verification) is unavoidable there. |
| 16 | D | ALG13 treats anything other than `POM`, including failed calls and parse errors, as `STEP_DEF`, so a broken LLM never blocks the graph. |
| 17 | A | ALG13 classifies by where the fix belongs (POM or step definition), not by the file the error points at. |
| 18 | D | The agent–computer interface is the designed tool and command surface, plus its feedback format, through which the agent edits, runs and observes. |
| 19 | C | Guards are deterministic rules around a non-deterministic component; a byte-exact restore guarantees the earlier state, while an LLM undo doesn't. |
| 20 | B | The limit counts consecutive transient errors; the success at poll 5 resets the counter, so the longest streak is 4. |

### P1 solution
```pseudocode
BRACKET = regex r"^(?P<file>.+?):\[(?P<line>\d+),\d+\]\s*(?P<msg>.+)$"
COLON   = regex r"^(?P<file>.+?):(?P<line>\d+):\s*(?P<msg>.+)$"
# .+? is non-greedy, so a drive letter "C:" is skipped because "\proj..." is not digits

function parse_build_log(log, transport_error):
    seen = set(); by_file = ordered dict; count = 0
    for raw in log.splitlines():
        line = raw.strip()
        m = BRACKET.match(line) or COLON.match(line)
        if not m: continue
        key = (m.file, int(m.line), m.msg.strip())
        if key in seen: continue
        seen.add(key); count += 1
        by_file.setdefault(m.file, []).append({file, line, message})
    if count == 0:
        kind = "infra" if transport_error else "clean"
    else:
        kind = "code"
    return {kind, by_file, count}
```
**Edge cases:** Windows drive letters; messages that themselves contain colons; trailing `\r`; the same message on different lines (kept separately); a transport error together with real diagnostics (`code`). **Common mistakes:** including the column in the dedupe key; using a greedy `.+` for the file so that the message swallows the line number; returning `clean` on a transport error, which makes the loop believe that the build passed.

### P2 solution
```pseudocode
function check_columns(refs, schema, from_tables):
    lower_schema = {t.lower(): {c.lower() for c in cols} for t, cols in schema}
    aliases = {a.lower(): t.lower() for a, t in from_tables}
    resolved = []; problems = []
    for ref in refs:
        if "." in ref:
            alias, col = ref.split(".", 1)
            table = aliases.get(alias.lower())
            if table is None:              problems.add(ref, "unknown_alias", [])
            elif col.lower() not in lower_schema.get(table, {}):
                                           problems.add(ref, "unknown_column", [table])
            else:                          resolved.add(ref)
        else:
            cands = sorted({t for t in aliases.values() if ref.lower() in lower_schema.get(t, {})})
            if len(cands) == 1:   resolved.add(ref)
            elif len(cands) == 0: problems.add(ref, "unknown_column", [])
            else:                 problems.add(ref, "ambiguous", cands)
    total = len(refs)
    return {ok: total > 0 and not problems, total, resolved, problems}
```
**Edge cases:** an alias that points to a table missing from the schema (treat it as `unknown_column` with that table, or as a separate `unknown_table` kind); the same table joined twice under two aliases (an unqualified column is then ambiguous between aliases, so consider keying candidates by alias); an empty reference list. **Common mistakes:** returning the first match instead of detecting ambiguity; case-sensitive comparisons; treating an empty query as `ok`.

### P3 solution
```pseudocode
function inside(root, rel):
    p = normpath(join(root, rel)); r = normpath(root)
    return p == r or p.startswith(r + "/")

function count_tests(text, marker): return number of lines matching marker (MULTILINE)

function referee(inp, cfg):
    violations = []
    for path, new_text in inp.proposed_edits:
        rel = relative form of normpath(join(root, path)) with respect to root
        if not inside(inp.project_root, path):
            violations.add({path, guard: "inside_project"}); continue
        if any(rel == f or rel.startswith(f) for f in cfg.frozen):
            violations.add({path, guard: "freeze_list"})
    before = sum(count_tests(inp.old_files.get(p, ""), marker) for p in edited paths)
    after  = sum(count_tests(new_text, marker) for p, new_text in edited paths)
    if after < before:
        violations.add({path(s), guard: "no_test_deletion", before, after})
    if violations:
        return {decision: "reject", continue: False, reason: "guard_violation", violations}

    state = old_files overlaid with proposed_edits
    h = sha256 of sorted (path, text) pairs
    if h in inp.seen_state_hashes:
        return {decision: "rollback", continue: False, reason: "oscillation", violations: []}
    if inp.errors_after == 0:
        return {decision: "accept", continue: False, reason: "clean", violations: []}
    if inp.errors_after >= inp.errors_before:
        return {decision: "rollback", continue: False, reason: "no_improvement", violations: []}
    more = inp.round_no + 1 < cfg.max_rounds and inp.elapsed_s < cfg.wall_clock_s
    return {decision: "accept", continue: more, reason: "improved" if more else "budget", violations: []}
```
**Edge cases:** `startswith` without a separator, so that `/w/proj2` wrongly counts as inside `/w/proj`; a new file (no old text, so 0 tests before); an edit that moves a test into another edited file (compare totals, not per-file counts); absolute paths in edits; a frozen prefix given with or without a trailing slash. **Common mistakes:** stopping at the first violation, which gives an incomplete artifact; hashing only the edited files instead of the full state; using `>` instead of `>=` for the no-improvement rule; checking the budget before the clean check, which throws away a successful final round.

### E1 solution
Keep a **stack of scopes** (a list of sets). The global scope holds the context keys; entering a `for` block pushes a scope containing the loop variable, and leaving it pops. For each `{{ name.attr }}`, look up the root name from the innermost scope outwards; if no scope has it, report the reference with its line. (a) A scope stack (or a chain of dictionaries) models nesting and shadowing. (b) Before rendering, the pass checks every branch, including loops over empty lists that would never render; during rendering, unexecuted paths hide errors, and you only learn about them at run time. (c) A flat key check ignores block structure: it would flag a valid loop variable as missing, and it would accept `item` used outside its loop if a context key happened to share the name.

### E2 solution
On an error, record it, then skip tokens until a synchronization point (for example, a new line at indentation 0, which starts the next top-level key) and resume parsing. That way one run reports every independent error. Sending all of a file's errors in one prompt lets the LLM fix them together, so it doesn't fix A, break B, and then fix B by restoring A, which is the oscillation in Design problem 17.1. Risk: after a bad recovery the parser may report follow-on errors that are only consequences of the first one. Suppress them by ignoring new errors until a few tokens have parsed successfully after synchronizing, or by reporting at most one error per top-level block.

### E3 solution
Before the loop runs, call the module's public functions with a set of inputs and record whatever they return (or raise) as the expected values, even if that behavior looks wrong. Those tests pin down current behavior. Add a guard: after each repair round, run the characterization tests, and treat any change in output as a rejected round (roll back). Inputs: (1) typical inputs taken from real call sites or logs; (2) boundary inputs such as empty values, `None`, zero and the largest sizes, plus inputs that currently raise. A characterization test may legitimately change when the recorded behavior is a known bug that the task is *supposed* to fix; a human should approve that change explicitly, never the repair loop.

### E4 solution
(a) Every call has a timeout, so a hung service can't stall the loop beyond the wall-clock cap. (b) Transient errors back off (for example, 15 s growing to 60 s) and the counter resets on success. (c) The breaker counts consecutive transport failures. **Closed:** calls go through normally, and the code-error results feed the repair loop. **Open** (after N failures): calls fail immediately without touching the service; the loop stops and reports `verifier_unavailable` (an infrastructure outcome). **Half-open** (after a cool-down): a single trial call is allowed; on success the breaker closes, and on failure it opens again. An open breaker means there are no diagnostics, so there is nothing for the LLM to repair. Calling the LLM would spend money and could change correct code to "fix" an outage.
