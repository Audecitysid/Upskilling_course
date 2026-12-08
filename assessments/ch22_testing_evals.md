# Chapter 22 Assessment: Testing and Evaluating Agentic Systems

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Which statement best describes the test pyramid for an agentic pipeline in this chapter?

- A) Most tests should be end-to-end runs with the real model, because only they show real behaviour
- B) Evals replace unit tests once the eval set has at least 50 items
- C) Most tests are unit and contract tests of deterministic code that need no LLM; evals and a few end-to-end runs sit on top
- D) Snapshot tests form the base because they cover the most code per test

### Q2.
Which statement correctly separates *tests* from *evals*?

- A) Tests check deterministically that code does what it should and pass or fail per case; evals measure statistically, over a dataset, whether LLM-driven behaviour is good enough
- B) Tests run in CI and evals run only in production
- C) Tests use pytest and evals must use a dedicated eval framework
- D) Tests check the prompt text and evals check the Python code

### Q3.
```python
import pytest

@pytest.mark.parametrize("raw, expected", [
    ('{"a": 1}', {"a": 1}),
    ('```json\n{"a": 1}\n```', {"a": 1}),
    ("not json", None),
])
def test_parse_llm_json(raw, expected):
    assert parse_llm_json(raw) == expected
```
How many test cases does pytest collect from this function?

- A) 1
- B) 2
- C) 6
- D) 3

### Q4.
You want a test proving that startup fails closed when `LLM_API_KEY` is missing, without affecting other tests. Which approach is best?

- A) Temporarily rename your local `.env` file during the test run
- B) Use the `monkeypatch` fixture to delete the variable (`monkeypatch.delenv("LLM_API_KEY", raising=False)`) and assert that loading settings raises
- C) Call `os.environ.pop("LLM_API_KEY")` at the top of the test module
- D) Skip the test in CI, because CI always has the key

### Q5.
Tests that call a real model are decorated with `@pytest.mark.llm` and the marker is registered. What does `pytest -m "not llm"` do?

- A) Runs every collected test except those marked `llm`
- B) Runs only the tests marked `llm`
- C) Runs all tests but replaces the real LLM with a fake automatically
- D) Fails, because `-m` only accepts a single marker name

### Q6.
You are writing a fake LLM for the "gap-filler" role. To test every fallback path, what should it be able to return?

- A) Only a perfect, valid JSON reply, so tests are stable
- B) A random reply from a list on each call, to simulate real variability
- C) Scripted replies including valid JSON, fenced JSON, invalid JSON, wrong field types, and raising a timeout or "unavailable" error
- D) Whatever a smaller real model returns, to keep it realistic

### Q7.
What is the main purpose of VCR-style record-and-replay (for example, vcrpy) in an agent test suite, and its main caveat?

- A) It makes the real model deterministic by fixing its random seed; the caveat is extra latency
- B) It records real HTTP responses once and replays them in CI without network; recordings must be scrubbed of secrets and re-recorded when prompts or models change
- C) It generates synthetic responses with a smaller model; the caveat is lower quality
- D) It records only latencies for performance tests; the caveat is disk space

### Q8.
In CN15, stage 04 can emit `MATCHED_WITH_REPAIR`, but stage 05b treats only `MATCHED` as contract-confirmed. Which test would have caught this?

- A) A snapshot test of stage 05b's output for one fixed input
- B) A Hypothesis test that generates random strings for the endpoint field
- C) An LLM-as-judge eval that rates the final feature files
- D) A cross-stage contract test asserting that every verdict value stage 04 can emit has defined handling in stage 05b

### Q9.
A snapshot test fails after a refactor. A teammate runs the "update snapshots" command and commits without looking. What is the risk?

- A) None; snapshot tests are designed to be updated automatically
- B) Snapshot files will become too large for Git
- C) The snapshot becomes a rubber stamp: a real regression in the generated output is now frozen as "expected"
- D) The contract tests will start failing, because snapshots replace them

### Q10.
In this variant, `repair_json(text)` returns the repaired JSON **text** (not a parsed dict).
```python
import json
from hypothesis import given, strategies as st

@given(st.dictionaries(st.text(), st.integers()))
def test_repair_keeps_valid_json(d):
    s = json.dumps(d)
    assert json.loads(repair_json(s)) == d
```
What property does this test check?

- A) For many generated dictionaries, `repair_json` does not change the meaning of input that is already valid JSON
- B) `repair_json` turns any invalid JSON into valid JSON
- C) `repair_json` runs once, on one random dictionary
- D) `repair_json` finishes within Hypothesis's default time limit for large inputs, which is the only thing it checks

### Q11.
Your router has a global cap: after 20 iterations it must route to `package_output`. Which test verifies the cap best?

- A) Run the full graph with the real LLM on a hard input and check that it eventually finishes
- B) Test only the happy path; the cap is a safety net and rarely triggers
- C) Mock the router function itself to return `package_output`
- D) Build the graph with fake nodes where the fixing step never succeeds, run it, and assert that it ends at `package_output` within the cap

### Q12.
```python
def route(state: dict) -> str:
    if state["use_v2"] and not state["v2_done"]:
        return "run_v2"
    if state["v2_done"]:
        return "package"
    if state["iterations"] > 20:
        return "package"
    if not state["tests_generated"]:
        return "generate_tests"
    return "package"

route({"use_v2": False, "v2_done": False, "iterations": 25, "tests_generated": False})
```
What does the call return?

- A) `"run_v2"`
- B) `"package"`
- C) `"generate_tests"`
- D) It raises `KeyError`

### Q13.
You are starting evals for a new extraction agent. What should you do first?

- A) Error analysis: read a sample of real outputs and traces, write notes on what went wrong, and group the failures into categories
- B) Choose a popular generic metric, such as a 1–10 "helpfulness" score, and compute it for every run
- C) Build an LLM-as-judge prompt that rates overall quality
- D) Collect 1,000 synthetic inputs before looking at any output

### Q14.
Why does the chapter recommend **binary** pass/fail criteria over 1–5 rating scales?

- A) Binary criteria need fewer tokens when an LLM judge is used, which is the only reason
- B) Rating scales cannot be computed in Python
- C) Pass/fail criteria tied to observed failures are easier to label consistently and to act on; the difference between a 3 and a 4 is vague
- D) Binary criteria guarantee 100% agreement between human labellers

### Q15.
Your LLM judge for "the summary mentions every blocking issue" agrees with your human labels on 70% of 40 items. Following the Lab 22 rule, what do you do?

- A) Use it as a merge gate anyway, because 70% is better than nothing
- B) Don't use it as a gate; study the disagreements, refine the criterion or the judge prompt, and re-measure on labelled data
- C) Replace the human labels with the judge's labels, since the judge is more consistent
- D) Raise the judge's temperature to make it less biased

### Q16.
You have 100 human-labelled items: 90 pass and 10 fail. A lazy judge outputs "pass" for everything. Which statement is correct?

- A) The judge is good: 90% agreement is above the 80% bar
- B) The judge is good, but only for this dataset
- C) The judge is bad only because it was not run at temperature 0
- D) Raw agreement is misleading under class imbalance; the judge catches 0 of the 10 failures, so you must also report agreement on failing items (the judge's recall on human-labelled failures)

### Q17.
ALG09's real implementation computed:
```python
was_repaired = bool(case.original_endpoint or case.original_method)
```
Which unit test exposes the bug?

- A) A case with no original endpoint or method; expect `PRESERVED`
- B) A matched case whose original endpoint and method are identical to the canonical ones, with no drops; expect `PRESERVED`, not `REPAIRED`
- C) A case with grounding verdict `UNRESOLVED`; expect `QUARANTINED`
- D) An empty list of cases; expect a rate of `0.0`

### Q18.
Which CI layout matches topic 22.9's cost-aware tiers?

- A) Every push runs the full end-to-end suite with the real model; nightly runs only lint
- B) Evals run on every push; unit tests run nightly because they are slow
- C) Every push runs unit, contract and snapshot tests with no LLM; merges to main run the eval set with a real model and a threshold gate; a nightly run does full end-to-end
- D) No tier uses a real model, because real-model calls are never allowed in CI

### Q19.
After a "small prompt tweak", field accuracy fell from 94% to 81% and nobody noticed for two weeks. Which addition would most directly have blocked the merge?

- A) A labelled eval set, run with the real model on every merge that touches prompts, with a per-field accuracy threshold that fails the check
- B) More fake-LLM unit tests for the JSON parser
- C) Raising line coverage of deterministic modules from 80% to 100%
- D) Snapshot tests of the prompt templates

### Q20.
Lab 22 requires `pytest -m "not llm"` to pass with no network access. Which practice best guarantees that unmarked tests never reach a real model?

- A) Rely on CI not having an API key, so real calls fail
- B) Set temperature to 0 everywhere so real calls are cheap and deterministic
- C) Wrap every LLM call in `try/except` and return `None` on error
- D) Inject the LLM client as a dependency, provide a fake through a fixture by default, block network access in the unit tier, and mark real-model tests `llm`

## Part 2: Coding Word Problems

### P1. Can We Trust the Judge?
**Difficulty:** Medium
You built an LLM-as-judge for the criterion "the generated scenario covers the expected status code". Before it can gate merges, Lab 22 says you must measure how well it agrees with your human labels. Build the calculator that produces `judge_agreement.md`.

**Requirements**
1. Write `judge_report(human: dict[str, str], judge: dict[str, str], *, min_agreement=0.8, min_fail_recall=0.7) -> dict`. Keys are item IDs; values are `"pass"` or `"fail"`.
2. Compare only IDs present in both mappings. Report the IDs missing from either side in `missing_in_judge` and `missing_in_human` (sorted).
3. Normalize labels (strip, lowercase). Raise `ValueError` naming the item if a label is anything other than `pass` or `fail`.
4. Compute the confusion counts with **fail as the positive class**: `tp` (both fail), `tn` (both pass), `fp` (judge fail, human pass), `fn` (judge pass, human fail).
5. Report `n`, `agreement`, `tpr` (the share of human-fail items the judge also fails) and `tnr` (the share of human-pass items the judge also passes), rounded to 3 decimals. Use `None` when the denominator is 0.
6. `usable_as_gate` is `True` only if there are at least 20 compared items, `agreement >= min_agreement`, and `tpr` is not `None` and `tpr >= min_fail_recall`.
7. Include up to 5 example IDs of each disagreement type (`fp_examples`, `fn_examples`) so you can read them during error analysis.

**Example**
```text
human = {"c1": "pass", "c2": "fail", "c3": "pass", "c4": "fail"}
judge = {"c1": "pass", "c2": "pass", "c3": "pass", "c5": "fail"}
judge_report(human, judge)
-> {"n": 3, "agreement": 0.667, "tp": 0, "tn": 2, "fp": 0, "fn": 1,
    "tpr": 0.0, "tnr": 1.0, "missing_in_judge": ["c4"], "missing_in_human": ["c5"],
    "fn_examples": ["c2"], "fp_examples": [], "usable_as_gate": False}
```

**Constraints / hints**
- With fail as the positive class, `tpr` is the failure recall: "how many real failures the judge catches". A judge that says "pass" to everything has high agreement on an imbalanced set but `tpr = 0`, and it must never be usable as a gate.
- Use only the standard library. Write parametrized pytest cases for the all-pass judge, a perfect judge and an empty overlap.

### P2. The Scripted Fake LLM
**Difficulty:** Medium
Every LLM role in your pipeline (gap-filler, tie-breaker, repairer, polisher) has fallback paths that never run in a normal demo. Build a reusable fake model and a parser so you can test the happy path, fenced JSON, invalid JSON, a wrong type and an unavailable LLM, all without network.

**Requirements**
1. Write `class ScriptedLLM` whose constructor takes a list of *steps*. A step is either a string (returned as the reply) or an exception instance (raised).
2. `llm.complete(prompt: str, **params) -> str` consumes the next step and records `(prompt, params)` in `llm.calls`.
3. When the script is exhausted, raise `AssertionError("ScriptedLLM: unexpected extra call #N")`, so tests detect unexpected retries.
4. Write `extract_fields(llm, text, *, retries=1) -> dict`. It asks the model for JSON `{"endpoint": str, "method": str}`, strips Markdown code fences, parses the JSON and validates both types. On invalid output it retries up to `retries` times. If it still fails, or the model raises `TimeoutError` or `ConnectionError`, it returns the deterministic fallback `{"endpoint": None, "method": None, "degraded": True}`.
5. Write a parametrized pytest test that covers at least: valid JSON, fenced JSON, invalid then valid (one retry), invalid twice (fallback), a wrong type (`"method": 5`) and `TimeoutError`. Assert the result **and** `len(llm.calls)`.

**Example**
```text
llm = ScriptedLLM(["not json", '```json\n{"endpoint": "/users", "method": "GET"}\n```'])
extract_fields(llm, "doc text", retries=1)  -> {"endpoint": "/users", "method": "GET"}
len(llm.calls)                              -> 2

llm = ScriptedLLM([TimeoutError("slow")])
extract_fields(llm, "doc text")             -> {"endpoint": None, "method": None, "degraded": True}
```

**Constraints / hints**
- Use only the standard library and pytest.
- Make the fake a fixture factory (`make_llm(steps)`) so each test builds its own script.
- Do not catch bare `Exception` inside `extract_fields`. An unexpected `AssertionError` from the fake must still fail the test.

### P3. The Eval Gate
**Difficulty:** Medium
Merges that touch prompts run the eval set with a real model. You need the small program at the end of that job that decides whether the merge is blocked. It reads per-item results for several binary criteria and compares them with thresholds and with the last accepted baseline.

**Requirements**
1. Write `eval_gate(results, thresholds, baseline=None, *, max_drop=0.03, min_items=20) -> GateResult`. `results` is a list of dicts like `{"id": "c1", "criteria": {"endpoint_correct": True, "no_invented_fields": False}}`.
2. For each criterion, compute the pass rate over the items that have a value for it (`None` means "not applicable" and is excluded). Round to 3 decimals.
3. A criterion **fails** if its rate is below `thresholds[criterion]`, or if `baseline` has a rate for it and the new rate is lower than the baseline by more than `max_drop`.
4. A criterion with fewer than `min_items` applicable items fails with the reason `"insufficient data"`. Too little data must not pass silently.
5. A criterion in `thresholds` that never appears in `results` fails with `"missing criterion"`.
6. `GateResult` has `passed: bool`, `rates: dict`, and `failures: list[str]` with one readable reason per failing criterion, for example `"endpoint_correct: 0.820 < threshold 0.900"` or `"endpoint_correct: dropped 0.120 from baseline 0.940"`.
7. Write a `main()` that loads results from a JSONL file and thresholds from a JSON file, prints the report, and exits with code 1 if the gate fails.

**Example**
```text
thresholds = {"endpoint_correct": 0.90}
baseline   = {"endpoint_correct": 0.94}
# 50 items, 41 endpoint_correct=True
eval_gate(results, thresholds, baseline)
-> GateResult(passed=False, rates={"endpoint_correct": 0.82},
              failures=["endpoint_correct: 0.820 < threshold 0.900",
                        "endpoint_correct: dropped 0.120 from baseline 0.940"])
```

**Constraints / hints**
- Keep `eval_gate` pure, with no file I/O, so it can be unit-tested; only `main()` touches files.
- Compare with a small epsilon, or round both sides, so that `0.9 - 0.87` floating-point noise doesn't flip a decision.
- Test the "drop" rule separately from the "threshold" rule.

## Part 3: Book-Inspired Exercises

### E1. Parametrize and Mark Your Fallback Matrix
**Inspired by:** Brian Okken, *Python Testing with pytest* (2nd ed.), Chapter 5 "Parametrization" and Chapter 6 "Markers"
Draw a matrix with your LLM roles as rows and the five failure modes from Lab 22 as columns (happy path, fenced JSON, invalid JSON, wrong type, unavailable). Turn the whole matrix into **one** parametrized test using readable `ids`. Then add an `llm` marker to a second, tiny test that calls the real model, register the marker in your configuration, and show the commands that run each tier separately.

### E2. Where Should the Mock Go?
**Inspired by:** Vladimir Khorikov, *Unit Testing Principles, Practices, and Patterns*, Chapter 5 "Mocks and test fragility"
List every collaborator of one LLM stage in your project (the model client, the artifact store, the schema validator, the clock, the logger, helper functions). For each, decide whether it is a *managed* dependency you should use for real in tests, or an *unmanaged* one at the system edge whose interactions are observable from outside and may be faked. Rewrite one existing test that mocks an internal helper so that it fakes only the model client and asserts on the stage's output artifact instead.

### E3. Characterize Before You Change
**Inspired by:** Michael Feathers, *Working Effectively with Legacy Code*, Chapter 13 "I Need to Make a Change, but I Don't Know What Tests to Write"
Pick a deterministic stage in your project that has no tests (for example, a column mapper or the preservation metric). Write characterization tests that record what it **currently** does for 8–10 inputs, including odd ones, without judging whether the behaviour is right. Then mark each test as "intended" or "suspicious". For every suspicious test, write the issue you would file, and only then fix the code. Compare this with how the CN15 metric bug (row 2) could have been found.

### E4. From Error Analysis to a Validated Judge
**Inspired by:** Chip Huyen, *AI Engineering*, Chapter 4 "Evaluate AI Systems"; Hamel Husain, *Using LLM-as-a-Judge* (hamel.dev)
Take 30 real runs of your pipeline. (1) Write a one-line note for each failure, then group the notes into 3–6 categories with counts. (2) Turn the two most frequent categories into binary criteria and decide for each whether a code check is possible. (3) For the one criterion that truly needs judgement, write a judge prompt with two pass and two fail examples, run it on your labelled items, and report agreement and failure recall. (4) Write down what you will do if it falls below 80%.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | C | Topic 22.1: unit tests, then contract tests, snapshot tests, evals, and a few end-to-end runs, with most tests needing no LLM. End-to-end runs are slow, costly and flaky, so they stay at the top. |
| 2 | A | Tests are deterministic checks of code behaviour; evals are statistical measures of LLM-driven quality over a dataset. Both can run in CI and neither is tied to a specific tool. |
| 3 | D | `parametrize` creates one test case per tuple in the list: three. |
| 4 | B | `monkeypatch` undoes its changes after the test, so other tests are not affected. `os.environ.pop` at module level leaks the change into every later test. |
| 5 | A | `-m` takes a marker expression; `not llm` deselects tests with that marker and runs the rest. |
| 6 | C | Topic 22.3: scripted replies, including malformed JSON, wrong types and timeouts, exercise every fallback path deterministically. Random replies make tests flaky. |
| 7 | B | Record-and-replay gives realistic, network-free regression tests. Cassettes can capture API keys or PII and go stale when prompts or models change. |
| 8 | D | CN15 row 1 is contract drift between stages; a contract test over the full enum of emitted values catches it. A single snapshot may not contain a repaired case at all. |
| 9 | C | A snapshot is only useful if each diff is reviewed; blind updates freeze regressions as the new "expected" output. |
| 10 | A | This is the property from topic 22.5, "repair(valid JSON) == the same JSON" (repair must not change already-valid input), checked across many generated inputs, not once. |
| 11 | D | Topic 22.6: test that caps hold when a node always fails, using fakes so the run is deterministic and free. Mocking the router tests nothing. |
| 12 | B | `use_v2` is false and `v2_done` is false, so the first two branches are skipped; `iterations > 20` returns `"package"` before `tests_generated` is checked. All keys exist, so no `KeyError`. |
| 13 | A | "Look at your data first." Generic metrics and judges built before error analysis measure things that may not matter for your failures. |
| 14 | C | Binary criteria derived from observed failures are clearer to label and to act on. They reduce disagreement but don't guarantee perfect agreement. |
| 15 | B | Below 80%, the judge isn't used as a gate. You improve it by examining disagreements and re-validating against human labels, never by trusting it over them. |
| 16 | D | An always-pass judge scores 90% raw agreement but catches no failures; per-class rates expose this. |
| 17 | B | The bug is a truthiness check instead of `original != canonical`. An identical original and canonical pair should be PRESERVED, but the buggy code says REPAIRED (CN15 row 2). |
| 18 | C | This is topic 22.9 exactly: cheap deterministic tiers on every push, a real-model eval with a threshold on merge, full end-to-end nightly. |
| 19 | A | Only a real-model eval with a threshold detects a behaviour change caused by a prompt. Fake-LLM tests and coverage check code, not model behaviour (Design problem 22.1). |
| 20 | D | Dependency injection with a default fake, plus blocking the network, makes accidental real calls fail loudly. A missing key or a `try/except` would hide the problem instead. |

### P1 solution
```pseudocode
function judge_report(human, judge, min_agreement=0.8, min_fail_recall=0.7):
    norm = lambda id, v: (v.strip().lower() if v.strip().lower() in {"pass","fail"}
                          else raise ValueError(f"bad label for {id}: {v!r}"))
    ids = sorted(human.keys() & judge.keys())
    tp = tn = fp = fn = 0; fp_ex = []; fn_ex = []
    for id in ids:
        h = norm(id, human[id]); j = norm(id, judge[id])
        if h == "fail" and j == "fail": tp += 1
        elif h == "pass" and j == "pass": tn += 1
        elif h == "pass" and j == "fail": fp += 1; fp_ex.append(id) if len(fp_ex) < 5
        else:                              fn += 1; fn_ex.append(id) if len(fn_ex) < 5
    n = len(ids)
    ratio = lambda a, b: round(a / b, 3) if b else None
    agreement = ratio(tp + tn, n); tpr = ratio(tp, tp + fn); tnr = ratio(tn, tn + fp)
    usable = (n >= 20 and agreement is not None and agreement >= min_agreement
              and tpr is not None and tpr >= min_fail_recall)
    return {n, agreement, tp, tn, fp, fn, tpr, tnr,
            missing_in_judge: sorted(human.keys() - judge.keys()),
            missing_in_human: sorted(judge.keys() - human.keys()),
            fp_examples: fp_ex, fn_examples: fn_ex, usable_as_gate: usable}
```
**Edge cases:** no overlap (`n = 0`, all rates `None`, not usable); a dataset with no human failures (`tpr` is `None`, so not usable, because you can't show the judge catches failures); labels like `" PASS "`; unknown labels such as `"maybe"`. **Common mistakes:** reporting only raw agreement; dividing by zero; silently dropping missing IDs instead of reporting them; mixing up which class is "positive"; declaring a judge usable from five items.

### P2 solution
```pseudocode
class ScriptedLLM:
    init(steps): self.steps = list(steps); self.calls = []
    complete(prompt, **params):
        self.calls.append((prompt, params))
        if len(self.calls) > len(self.steps):
            raise AssertionError(f"ScriptedLLM: unexpected extra call #{len(self.calls)}")
        step = self.steps[len(self.calls) - 1]
        if isinstance(step, BaseException): raise step
        return step

FALLBACK = {"endpoint": None, "method": None, "degraded": True}

function parse(reply):
    body = reply.strip()
    if body starts with "```": drop first line; drop trailing "```"
    data = json.loads(body)                                  # may raise ValueError
    if not (isinstance(data, dict) and isinstance(data.get("endpoint"), str)
            and isinstance(data.get("method"), str)): raise ValueError("schema")
    return {"endpoint": data["endpoint"], "method": data["method"]}

function extract_fields(llm, text, retries=1):
    for attempt in range(retries + 1):
        try:    reply = llm.complete(build_prompt(text), temperature=0)
        except (TimeoutError, ConnectionError): return dict(FALLBACK)
        try:    return parse(reply)
        except ValueError: continue                          # json.JSONDecodeError is a ValueError
    return dict(FALLBACK)

@pytest.mark.parametrize("steps, expected, calls", [
    (['{"endpoint":"/u","method":"GET"}'], ok, 1),
    (['```json\n{"endpoint":"/u","method":"GET"}\n```'], ok, 1),
    (["bad", '{"endpoint":"/u","method":"GET"}'], ok, 2),
    (["bad", "bad"], FALLBACK, 2),
    (['{"endpoint":"/u","method":5}', "bad"], FALLBACK, 2),
    ([TimeoutError()], FALLBACK, 1)], ids=[...])
def test_extract(make_llm, steps, expected, calls): ...
```
**Edge cases:** a fence without a language tag; JSON that is a list, not an object; extra fields (ignore them); returning a shared `FALLBACK` dict that a caller then mutates (return a copy). **Common mistakes:** `except Exception`, which swallows the fake's `AssertionError`; not asserting the call count, so a hidden extra retry goes unnoticed; retrying on timeouts forever.

### P3 solution
```pseudocode
GateResult = dataclass(passed, rates, failures)

function eval_gate(results, thresholds, baseline=None, max_drop=0.03, min_items=20):
    counts = defaultdict(lambda: [0, 0])                 # criterion -> [passed, applicable]
    for item in results:
        for crit, val in item["criteria"].items():
            if val is None: continue
            counts[crit][1] += 1
            if val is True: counts[crit][0] += 1
    rates, failures = {}, []
    for crit, threshold in thresholds.items():
        if crit not in counts: failures.append(f"{crit}: missing criterion"); continue
        p, n = counts[crit]
        if n < min_items: failures.append(f"{crit}: insufficient data ({n} < {min_items})"); continue
        rate = round(p / n, 3); rates[crit] = rate
        if rate + 1e-9 < threshold:
            failures.append(f"{crit}: {rate:.3f} < threshold {threshold:.3f}")
        if baseline and crit in baseline and baseline[crit] - rate > max_drop + 1e-9:
            failures.append(f"{crit}: dropped {baseline[crit]-rate:.3f} from baseline {baseline[crit]:.3f}")
    # criteria in results but not in thresholds: report their rates, but don't gate on them
    return GateResult(passed=not failures, rates=rates, failures=failures)

function main(results_path, thresholds_path, baseline_path=None):
    results = [json.loads(l) for l in open(results_path) if l.strip()]
    gate = eval_gate(results, load_json(thresholds_path), load_json_or_none(baseline_path))
    print(report(gate)); sys.exit(0 if gate.passed else 1)
```
**Edge cases:** an empty results file (every criterion is missing, so the gate fails); criteria values that are strings `"true"` instead of booleans (validate and reject); the first run with no baseline; a criterion that is "not applicable" for most items. **Common mistakes:** treating `None` as a failure, or as a pass; letting a tiny sample pass; exiting 0 on an exception (an unexpected error must also block the merge); file I/O inside `eval_gate`, which makes it hard to test.

### E1 solution
A good answer has one test like `@pytest.mark.parametrize("role, mode", product(ROLES, MODES), ids=lambda v: str(v))` (or explicit `pytest.param(..., id="repairer-invalid_json")`), driven by a dictionary mapping each mode to fake steps and the expected fallback. The `llm` marker is registered under `markers` in `pytest.ini` or `pyproject.toml`. The tier commands are `pytest -m "not llm"` on every push and `pytest -m llm` in the eval job. Registering markers and running with `--strict-markers` catches typos such as `@pytest.mark.lmm`.

### E2 solution
Typical classification: the model client and the external build server are *unmanaged* (external, shared, observable effects), so fake them. The schema validator, helper functions and an in-process artifact store in `tmp_path` are *managed* or internal, so use them for real. The clock is best injected. The logger usually isn't asserted on, unless a log line is a requirement. The rewritten test fakes `llm.complete` and asserts on the written artifact (its fields and its `degraded` flag), not on which internal helpers were called. Such tests survive refactoring.

### E3 solution
Example: the preservation metric receives cases with (a) identical original and canonical values, (b) a different method, (c) no original values, (d) an `UNRESOLVED` verdict, (e) a verbatim JSON body that was unused, and (f) an empty list. Characterization tests record the current outputs; case (a) yields `REPAIRED`, which is marked *suspicious*. The issue would read: "`was_repaired` uses truthiness, not inequality; over-reports repairs." Only then is the code fixed, and the test flips to expect `PRESERVED`. This shows how characterization tests turn a silent metric bug (CN15 row 2) into a visible, reviewed change.

### E4 solution
A strong answer shows real counts, for example "wrong endpoint: 9, invented header: 6, lost body: 5, wrong status: 3, other: 2". It turns "wrong endpoint" into a code check against the contract and "lost body" into a code check against the verbatim cell. Only a subjective criterion, such as "the scenario title describes the intent", gets a judge. It reports agreement and failure recall separately. The fallback plan is to keep the criterion as a dashboard signal only, add few-shot examples from the disagreements, and re-measure on fresh labelled items rather than the ones used to tune the prompt.
