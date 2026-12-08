# Chapter 2 Assessment: Python Engineering for AI Services

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Using Pydantic v2 with default settings, what does this print?

```python
from pydantic import BaseModel

class Job(BaseModel):
    retries: int

print(repr(Job.model_validate({"retries": "5"}).retries))
```

- A) `'5'`
- B) `5`
- C) It raises `ValidationError` because `"5"` is a string
- D) `None`

### Q2.
Using Pydantic v2, what is `Ticket(priority=" HIGH ").priority`?

```python
from pydantic import BaseModel, field_validator

class Ticket(BaseModel):
    priority: str

    @field_validator("priority")
    @classmethod
    def normalize(cls, v: str) -> str:
        v = v.strip().lower()
        if v not in {"low", "medium", "high"}:
            raise ValueError("unknown priority")
        return v
```

- A) `" HIGH "`
- B) `"HIGH"`
- C) `"high"`
- D) It raises `ValidationError`

### Q3.
You annotate the parsed LLM reply as a `TypedDict` called `Extraction`. A reply arrives with `"priority": 7` where the type says `str`. What happens at runtime when you build the dict and pass it around?

- A) Nothing: `TypedDict` only informs static type checkers; at runtime it is a plain `dict` and the bad value flows through
- B) Python raises `TypeError` when the dict is created
- C) The value is coerced to `"7"`
- D) Python raises `ValidationError`, just as Pydantic would

### Q4.
A teammate writes this settings model "so the app starts on any laptop":

```python
class Settings(BaseSettings):
    MODEL_PROVIDER: str = "groq"
    API_KEY: str = "sk-dev-1234"
```

What is the most serious problem?

- A) `BaseSettings` can't have default values
- B) `MODEL_PROVIDER` should be an `int`
- C) The settings will be loaded too slowly
- D) The secret now lives in source control, and a missing `API_KEY` silently uses the default instead of failing fast at startup

### Q5.
A database helper in a long-running pipeline does this:

```python
def save_status(task_id, status):
    try:
        repo.update(task_id, status=status)
    except Exception:
        pass
```

What is the most likely production consequence?

- A) The pipeline crashes whenever the database is slow
- B) Failed writes disappear without trace, so task status goes stale and nobody knows why
- C) Python logs the exception automatically at `ERROR` level
- D) The exception is re-raised at the end of the program

### Q6.
What does this print?

```python
def log_calls(fn):
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

@log_calls
def summarize(text):
    """Summarize text."""

print(summarize.__name__)
```

- A) `wrapper`
- B) `summarize`
- C) `log_calls`
- D) It raises `AttributeError`

### Q7.
Given a decorator used as `@retry(times=3)` above `def call_llm(): ...`, what does Python do at definition time?

- A) It calls `retry(call_llm, times=3)` once
- B) It calls `call_llm` three times to check it works
- C) It first evaluates `retry(times=3)`, then calls the returned object with `call_llm` and binds the result to the name `call_llm`
- D) It stores `times=3` as an attribute on `call_llm` and leaves the function unchanged

### Q8.
This timer is meant to record a stage's duration "even when the block raises". What happens when the body of `with stage_timer("parse", sink):` raises `ValueError`?

```python
from contextlib import contextmanager
import time

@contextmanager
def stage_timer(name, sink):
    start = time.perf_counter()
    yield
    sink[name] = time.perf_counter() - start
```

- A) The duration is recorded, then the `ValueError` propagates
- B) The duration is recorded and the `ValueError` is suppressed
- C) A `RuntimeError` replaces the `ValueError`
- D) The `ValueError` is raised at the `yield`, the line after it never runs, so nothing is recorded

### Q9.
A class-based context manager's `__exit__(self, exc_type, exc, tb)` logs the exception and returns `True`. What happens when the `with` block raises?

- A) The exception propagates after logging
- B) The exception is suppressed and execution continues after the `with` statement
- C) The `with` block is re-run once
- D) Python raises `TypeError` because `__exit__` must return `None`

### Q10.
A teammate applies this sync-only decorator to an `async def fetch()` that raises `TimeoutError` when awaited:

```python
def best_effort(default):
    def deco(fn):
        def wrapper(*args, **kwargs):
            try:
                return fn(*args, **kwargs)
            except Exception:
                return default
        return wrapper
    return deco
```

What happens on `await fetch()`?

- A) `wrapper` returns the coroutine object immediately, so the `try` never sees the error; awaiting it raises `TimeoutError`
- B) `default` is returned, as intended
- C) Python refuses to decorate an `async def` function
- D) The `TimeoutError` is converted into `None`

### Q11.
Your service must make 20 calls to an LLM using a **synchronous (blocking)** HTTP client library, and you want them to run concurrently with the least code change. What is the best fit?

- A) `asyncio.gather` over the 20 synchronous calls
- B) A `multiprocessing.Pool` with 20 processes
- C) `concurrent.futures.ThreadPoolExecutor`
- D) A `for` loop, since the GIL prevents any I/O overlap

### Q12.
Ten threads each run `counts[key] += 1` a thousand times on a shared dict without a lock. A teammate says "the GIL makes this safe". Is that right?

- A) Yes: the GIL makes every Python statement atomic
- B) Yes: dict operations are implemented in C, so they can't interleave
- C) No, but only on machines with more than one CPU core
- D) No: `+=` is a read, an add and a store, and a thread switch between them can lose an update

### Q13.
A background thread does `task["status"] = "running"` and later `task["progress"] = 50` on a shared dict; a request handler reads both fields. Users sometimes see `progress=50` with `status="pending"`. Which change makes every read consistent?

- A) Make `task` a global variable
- B) Do each multi-field update inside one `with lock:` block, and have the reader copy the record inside a `with lock:` block on the same lock
- C) Lock only the writer; reads don't need a lock
- D) Add `time.sleep(0.1)` after each write so the reader catches up

### Q14.
Inside an `async def` request handler, a teammate calls `time.sleep(2)` to "wait for the model". What breaks?

- A) The whole event loop is blocked for 2 seconds, so every other request on that loop stalls too
- B) Only that request waits; other requests run normally
- C) Python raises `RuntimeError` because blocking calls are forbidden in coroutines
- D) The handler returns immediately and the sleep runs in the background

### Q15.
Roughly how long does this take to run?

```python
import asyncio

async def fake_call():
    await asyncio.sleep(1)

async def main():
    await asyncio.gather(fake_call(), fake_call(), fake_call())

asyncio.run(main())
```

- A) About 3 seconds
- B) About 0 seconds, because nothing is awaited
- C) About 1 second
- D) It never finishes because `gather` deadlocks

### Q16.
You extract a ZIP member named `name` into `dest` (a `pathlib.Path`). Which check correctly rejects members that would land outside `dest`, including `../` traversal and absolute paths?

- A) `if ".." in name: reject()`
- B) `if not os.path.join(str(dest), name).startswith(str(dest)): reject()`
- C) `if name.startswith("/"): reject()`
- D) `if not (dest / name).resolve().is_relative_to(dest.resolve()): reject()`

### Q17.
Your ZIP extractor already rejects traversal and any single member over 100 MiB. Which addition closes the remaining decompression-bomb risk?

- A) Cap the total extracted bytes and the number of entries
- B) Extract into a temporary directory first
- C) Reject members whose names contain spaces
- D) Use `zipfile.ZipFile.extractall` instead of extracting members one by one

### Q18.
Which string does `json.loads` parse successfully?

- A) `"{'a': 1}"`
- B) `'{"a": 1,}'`
- C) `'{"a": 1} // note'`
- D) `'[1, 2, 3]'`

### Q19.
A teammate's payload resolver sends **every** spreadsheet cell to an LLM "to fix the JSON", even cells that already parse. Compared with the ladder in ALG04, what is the main problem?

- A) LLMs can't output JSON
- B) `json.loads` is slower than an LLM call
- C) It pays for a slow, non-deterministic call on inputs that strict parsing or deterministic repair would handle for free and repeatably
- D) Deterministic repair can never fix trailing commas

### Q20.
In a 10-step document pipeline, step 3 (extract the title) sometimes throws, and step 7 (write the output file) sometimes throws because the disk is full. Which policy matches the chapter's guidance?

- A) Swallow both errors silently so the pipeline always finishes
- B) Step 3: fall back to a placeholder title and record a warning; step 7: record the error and stop the run
- C) Step 3: stop the run; step 7: fall back and continue
- D) Retry both steps forever until they succeed

## Part 2: Coding Word Problems

### P1. Build a Retry Decorator with Exponential Backoff
**Difficulty:** Medium

LLM providers occasionally time out or drop connections. Your team wants one decorator that retries *transient* failures with growing delays, but never retries a bug such as a `KeyError`.

**Requirements**
1. Write `retry(times=3, base_delay=0.5, exceptions=(TimeoutError, ConnectionError), sleep=time.sleep)`, used as `@retry(...)`.
2. `times` is the total number of attempts including the first. Raise `ValueError` at decoration time if `times < 1`.
3. Before attempt *k* (k ≥ 2), call `sleep(base_delay * 2 ** (k - 2))`, so the delays are 0.5, 1.0, 2.0, …
4. Retry only exceptions that are instances of `exceptions`; any other exception propagates immediately with no sleep.
5. If every attempt fails, re-raise the **last** exception unchanged (same type, same traceback).
6. Log each retry at `WARNING` with the function name and attempt number.
7. Preserve the wrapped function's `__name__` and docstring.

**Example**
```
calls = []
@retry(times=3, base_delay=0.5, sleep=calls.append)
def flaky():
    flaky.n += 1
    if flaky.n < 3:
        raise TimeoutError("slow")
    return "ok"
flaky.n = 0

flaky()        → "ok"
calls          → [0.5, 1.0]
flaky.__name__ → "flaky"
```

**Constraints / hints**
- Injecting `sleep` lets tests run instantly and assert the exact delays.
- Use `functools.wraps`.
- Stretch: if the wrapped function is a coroutine function, return an `async` wrapper that uses `await asyncio.sleep(...)` (check with `inspect.iscoroutinefunction`).

### P2. Build an Upload Filename Sanitizer
**Difficulty:** Easy

Your task service stores uploads under `data/{task_id}/input/`. Users upload files with names like `..\..\boot.ini`, `Report Q3 (final).PDF` or `invoice.pdf.exe`. Build the function that turns any client-supplied name into a safe, unique file name, or rejects it.

**Requirements**
1. Write `safe_upload_name(original: str, allowed_ext: set[str], existing: set[str]) -> str`.
2. Keep only the final path component, treating both `/` and `\` as separators.
3. Replace every character outside `A–Z a–z 0–9 . _ -` with `_`, then strip leading dots and surrounding whitespace.
4. The extension is the last suffix, lower-cased. If it is not in `allowed_ext` (e.g. `{".pdf", ".csv", ".txt"}`), raise `ValueError`.
5. If the stem is empty, or equals a Windows reserved device name (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`, case-insensitive), raise `ValueError`.
6. Truncate the stem so the full name is at most 100 characters.
7. If the result collides with a name in `existing` (case-insensitive), append `_1`, `_2`, … to the stem until it is unique.

**Example**
```
safe_upload_name("C:\\Users\\bob\\..\\Report Q3 (final).PDF",
                 {".pdf", ".csv", ".txt"},
                 {"report_q3__final_.pdf"})
→ "Report_Q3__final__1.pdf"

safe_upload_name("invoice.pdf.exe", {".pdf"}, set())   → ValueError (".exe" not allowed)
safe_upload_name("../../.csv", {".csv"}, set())        → ValueError (".csv" is a hidden-file name with no stem; after stripping the dot no extension is left)
```

**Constraints / hints**
- Use `str.rpartition` or `os.path.splitext`-style logic on the cleaned name, not `pathlib` on the raw name (pathlib on Linux does not treat `\` as a separator).
- This function never touches the filesystem; that keeps it trivially testable.
- A safe name is not a safe file: content checks (size, magic bytes) still happen elsewhere.

### P3. Build a Lenient JSON Loader for Spreadsheet Cells
**Difficulty:** Hard

Testers type request bodies into spreadsheet cells. Many are almost-JSON: wrapped in code fences, with smart quotes, `//` comments or trailing commas. Build the deterministic repair rung from ALG04 that fixes these for free before anyone considers an LLM.

**Requirements**
1. Write `lenient_loads(text: str) -> tuple[object, list[str]] | None`.
2. First try `json.loads(text)`; on success return `(value, [])`.
3. Otherwise apply these repairs **in order**, recording a step's name only if it changed the text, and trying `json.loads` after each one: `"stripped_fences"` (remove a leading BOM and a surrounding Markdown code fence with optional language tag), `"smart_quotes"` (replace `“ ” „` with `"` and `‘ ’` with `'`), `"comments"` (remove `//` comments to end of line, **outside strings only**), `"trailing_commas"` (remove a comma followed only by whitespace and then `}` or `]`, **outside strings only**).
4. Return `(value, steps)` on the first successful parse, or `None` if all repairs fail.
5. Never raise.

**Example**
````
text = '```json\n{“name”: "Ana", // the user\n "tags": ["a", "b",],}\n```'
lenient_loads(text)
→ ({"name": "Ana", "tags": ["a", "b"]},
   ["stripped_fences", "smart_quotes", "comments", "trailing_commas"])

lenient_loads('{"url": "http://x.io/a,]"}')   → ({"url": "http://x.io/a,]"}, [])
lenient_loads("not json at all")               → None
````

**Constraints / hints**
- Write one small character scanner that tracks `in_string` and backslash escapes; reuse it for both comment and trailing-comma removal.
- Remove comments before trailing commas, because `"b", // last\n]` only exposes the trailing comma after the comment is gone.
- Single-quote conversion is deliberately left out: it is ambiguous (apostrophes inside values). Treat it as a stretch goal.

## Part 3: Book-Inspired Exercises

### E1. Closures That Count
**Inspired by:** Luciano Ramalho, *Fluent Python* (2nd ed.), Chapter 9 "Decorators and Closures"

Write a decorator `count_calls` that stores how many times the wrapped function has been called in a variable of the **enclosing** function (not a global, not a function attribute) and exposes it through a `calls()` helper attached to the wrapper. Then: (a) remove the `nonlocal` declaration and predict the exact error on the first call; (b) explain what `functools.wraps` adds to the wrapper besides `__name__` and `__doc__` that is useful when debugging stacked decorators.

### E2. Suppress Only What You Mean To
**Inspired by:** Luciano Ramalho, *Fluent Python* (2nd ed.), Chapter 18 "with, match, and else Blocks"

Implement `record_errors(sink: list, *exc_types)` twice: once as a class with `__enter__`/`__exit__`, once with `@contextlib.contextmanager`. It must append `repr(exc)` to `sink` and suppress the exception **only** if it is an instance of one of `exc_types`; anything else must propagate. Write three tests: no exception, a listed exception, an unlisted exception. Explain in one sentence how "suppress" is expressed differently in the two implementations.

### E3. Threads Help Waiting, Not Computing
**Inspired by:** Brett Slatkin, *Effective Python* (3rd ed.), chapter "Concurrency and Parallelism"

Write two workloads: `fake_llm_call()` that does `time.sleep(0.5)`, and `crunch()` that sums the squares of the first 3 million integers. Time 10 runs of each (a) sequentially and (b) with `ThreadPoolExecutor(max_workers=10)`. Record the four timings in a table and explain the difference in two or three sentences. Finally, name the tool you would reach for if `crunch` were the real bottleneck.

### E4. Three Ways to Model a Stage Result
**Inspired by:** Patrick Viafore, *Robust Python*, Part II "Defining Your Own Types" (data classes) and the chapter on runtime checking with pydantic

Model `StageResult(stage: str, seconds: float, ok: bool)` three ways: a `TypedDict`, a `@dataclass`, and a Pydantic `BaseModel`. Feed each the data `{"stage": "extract", "seconds": "fast", "ok": True}` from an untrusted JSON file. Record what each one does at runtime, then state one place in a pipeline where each of the three is the right choice.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | B | Pydantic v2's default (lax) mode coerces a numeric string such as `"5"` to the `int` 5. A non-numeric string such as `"five"` would raise `ValidationError`. |
| 2 | C | The field validator runs after the `str` check, strips and lower-cases the value, finds `"high"` in the allowed set and returns it; the returned value is what gets stored. A `ValueError` would only occur for unknown values. |
| 3 | A | `TypedDict` exists for static type checkers only; at runtime it builds an ordinary `dict` with no validation. Use Pydantic at untrusted boundaries such as LLM replies. |
| 4 | D | Secrets must never have defaults: the key leaks into git and a missing variable no longer fails fast at startup. `BaseSettings` does allow defaults for non-secret values such as timeouts. |
| 5 | B | A blanket `except Exception: pass` turns every failure into silence, so status rows go stale with no log or alert (CN14 row 5). Python does not log swallowed exceptions for you. |
| 6 | A | Without `functools.wraps`, the decorated name is bound to `wrapper`, so its metadata (name, docstring) is the wrapper's. |
| 7 | C | `@retry(times=3)` is an expression evaluated first; it must return a decorator, which is then called with the function. That is why decorators with arguments need an extra nesting level. |
| 8 | D | With `@contextmanager`, an exception in the block is thrown into the generator at `yield`; without `try/finally`, the recording line is skipped. Wrap the `yield` in `try/finally` to record on every path. |
| 9 | B | A truthy return value from `__exit__` tells Python to suppress the exception. Return `False`/`None` to let it propagate. |
| 10 | A | Calling an `async def` function only creates a coroutine; no code runs and nothing raises inside `wrapper`. The error surfaces later at `await`, outside the `try`, so async functions need an `async` wrapper that awaits inside the `try`. |
| 11 | C | Threads overlap blocking network I/O because the GIL is released while waiting, and `ThreadPoolExecutor` needs almost no code change. `asyncio.gather` can't overlap blocking sync calls, and processes are heavier than needed for I/O. |
| 12 | D | The GIL guarantees one thread runs bytecode at a time, but a compound read-modify-write spans several bytecodes and a switch can happen between them. This happens on single-core machines too. |
| 13 | B | The writer must make the multi-field change atomically and the reader must take a snapshot under the same lock; locking only the writer still lets the reader observe a half-applied update. Sleeps only make the race rarer. |
| 14 | A | `time.sleep` blocks the thread running the event loop, so no other coroutine can run; use `await asyncio.sleep(...)` or run blocking work in a thread. |
| 15 | C | `gather` runs the three coroutines concurrently on one loop, and each `asyncio.sleep(1)` yields control, so the total is about 1 second. |
| 16 | D | Resolving the joined path normalizes `..` and handles absolute member names, and `is_relative_to` compares path components. Option B is fooled because `os.path.join` doesn't normalize `..` and string prefixes match sibling directories like `dest2`. |
| 17 | A | A bomb can use thousands of members each under the per-file limit; capping total bytes and entry count closes that gap (CN14 row 6). Neither a temp directory nor `extractall` limits size. |
| 18 | D | A JSON array of numbers is valid. Single quotes, trailing commas and comments are all invalid in strict JSON, which is exactly what deterministic repair addresses. |
| 19 | C | The ladder tries strict parsing, then deterministic repair, and reaches the LLM only for JSON-shaped leftovers. Calling the LLM first adds cost, latency and non-determinism for no benefit on cells that already work. |
| 20 | B | A missing title is recoverable with a placeholder plus a warning, while continuing after a failed write would lose data silently, so that step must stop the run and record the error. |

### P1 solution
```pseudocode
function retry(times=3, base_delay=0.5, exceptions=(TimeoutError, ConnectionError), sleep=time.sleep):
    if times < 1: raise ValueError("times must be >= 1")
    function decorator(fn):
        @wraps(fn)
        function wrapper(*args, **kwargs):
            for attempt in 1..times:
                if attempt >= 2:
                    delay = base_delay * 2 ** (attempt - 2)
                    log.warning("retrying %s, attempt %d/%d after %.2fs", fn.__name__, attempt, times, delay)
                    sleep(delay)
                try:
                    return fn(*args, **kwargs)
                except exceptions:
                    if attempt == times: raise     # bare raise keeps type and traceback
                    # otherwise loop and retry
                # any other exception type is not caught and propagates at once
        return wrapper
    return decorator
```
**Edge cases:** `times=1` (no retries, no sleep); an unlisted exception on attempt 2 (propagates immediately); `exceptions` given as a single class rather than a tuple (`except` accepts both); a function that returns `None` successfully (must not be retried). **Common mistakes:** catching `Exception` and retrying bugs; sleeping after the final failure; raising a new generic exception and losing the original; off-by-one in the backoff exponent; forgetting `wraps`; using a mutable default argument for `exceptions`.

### P2 solution
```pseudocode
RESERVED = {"CON","PRN","AUX","NUL"} ∪ {"COM1".."COM9"} ∪ {"LPT1".."LPT9"}

function safe_upload_name(original, allowed_ext, existing):
    name = original.replace("\\", "/").rsplit("/", 1)[-1]
    name = regex_replace(name, "[^A-Za-z0-9._-]", "_")
    name = name.strip().lstrip(".")
    stem, dot, ext = name.rpartition(".")
    if dot == "": raise ValueError("no extension")
    ext = "." + ext.lower()
    if ext not in allowed_ext: raise ValueError("extension not allowed: " + ext)
    if stem == "" or stem.upper() in RESERVED: raise ValueError("invalid file name")
    stem = stem[: 100 - len(ext)]
    taken = {e.lower() for e in existing}
    candidate = stem + ext; n = 0
    while candidate.lower() in taken:
        n += 1
        suffix = "_" + str(n)
        candidate = stem[: 100 - len(ext) - len(suffix)] + suffix + ext
    return candidate
```
**Edge cases:** names that are only dots or separators; `.pdf` alone (empty stem after stripping the leading dot, so no extension and rejected); Unicode letters (replaced by `_`); a name of exactly 100 characters plus a collision suffix (truncate again); `CON.txt`. **Common mistakes:** checking the *first* extension (`invoice.pdf.exe` passes); using `pathlib.Path(name).name` on Linux, where `\` is not a separator; comparing collisions case-sensitively on a case-insensitive filesystem; sanitizing after checking the extension instead of before.

### P3 solution
```pseudocode
function scan_outside_strings(text, on_char):
    # yields characters with a flag telling whether we are inside a JSON string
    in_string = false; escaped = false
    for i, ch in enumerate(text):
        if in_string:
            if escaped: escaped = false
            elif ch == "\\": escaped = true
            elif ch == '"': in_string = false
            emit(ch, inside=true)
        else:
            if ch == '"': in_string = true
            emit(ch, inside=false)

function remove_comments(text):
    out = []; i = 0
    walk text with in_string tracking:
        if not in_string and text[i:i+2] == "//":
            skip characters until (not including) the next "\n" or end of text
        else: out.append(text[i])
    return join(out)

function remove_trailing_commas(text):
    out = []
    walk text with in_string tracking:
        if not in_string and ch == ",":
            j = index of next non-whitespace character after i
            if j exists and text[j] in "}]": continue    # drop this comma
        out.append(ch)
    return join(out)

function strip_fences(text):
    t = text.lstrip("\ufeff").strip()
    if t.startswith("```"):
        t = t.split("\n", 1)[1] if "\n" in t else ""
        if t.rstrip().endswith("```"): t = t.rstrip()[:-3]
    return t.strip()

function lenient_loads(text):
    try: return (json.loads(text), [])
    except: pass
    steps = []
    repairs = [("stripped_fences", strip_fences),
               ("smart_quotes", replace “ ” „ with " and ‘ ’ with '),
               ("comments", remove_comments),
               ("trailing_commas", remove_trailing_commas)]
    current = text
    for (name, fix) in repairs:
        fixed = fix(current)
        if fixed != current: steps.append(name); current = fixed
        try: return (json.loads(current), steps)
        except: continue
    return None
```
**Edge cases:** `//` and `,]` inside string values (must survive, as in the URL example); escaped quotes `\"` inside strings; a fence with no closing fence; an empty string; text that is valid JSON but contains smart quotes inside strings (strict parse succeeds first, so it is never altered). **Common mistakes:** regex-only repairs that corrupt string contents; removing trailing commas before comments; catching exceptions too broadly inside the scanner and hiding bugs; replacing smart quotes inside already-valid JSON; letting `json.loads` exceptions escape.

### E1 solution
```python
import functools

def count_calls(fn):
    count = 0
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        nonlocal count
        count += 1
        return fn(*args, **kwargs)
    wrapper.calls = lambda: count
    return wrapper
```
(a) Without `nonlocal`, `count += 1` makes `count` a local variable of `wrapper`, so the first call raises `UnboundLocalError` (it is read before assignment). (b) `functools.wraps` also sets `wrapper.__wrapped__` to the original function (and copies `__module__`, `__qualname__` and `__dict__`), so tools such as `inspect.signature` and debuggers can see through stacked decorators to the real function.

### E2 solution
Class version: `__enter__` returns `self`; `__exit__` returns `True` after appending `repr(exc)` when `exc is not None and isinstance(exc, self.exc_types)`, otherwise returns `False`. Generator version: `try: yield` / `except exc_types as e: sink.append(repr(e))` with no re-raise; unlisted exceptions are not caught, so they propagate through the generator. Tests: no exception leaves `sink` empty; a listed exception is recorded and the code after `with` runs; an unlisted exception is raised (`pytest.raises`) and `sink` stays empty. The difference: the class suppresses by **returning a truthy value from `__exit__`**, while the generator suppresses by **catching the exception and not re-raising it**.

### E3 solution
Typical results: `fake_llm_call` takes about 5 s sequentially and about 0.5 s with 10 threads; `crunch` takes roughly the same time (or slightly more) with threads as sequentially. Sleeping and network waits release the GIL, so threads overlap them; pure-Python computation holds the GIL, so on the standard CPython build only one thread computes at a time. For a CPU-bound bottleneck use `ProcessPoolExecutor` (or move the hot loop into a library implemented in C, such as NumPy). Note that free-threaded CPython builds can change the CPU-bound result; record which build you used.

### E4 solution
- `TypedDict`: no runtime effect; you get a plain dict holding `"fast"`. A static checker only complains if the bad value is written literally in code. Right choice: internal dict-shaped data passed between trusted functions, such as JSON you just produced yourself.
- `@dataclass`: no validation by default; it happily stores `seconds="fast"`. Right choice: trusted in-memory values inside your own code where you want methods, defaults and readable `repr`.
- Pydantic: raises `ValidationError` naming the `seconds` field (`"fast"` is not a float). Right choice: every untrusted boundary — HTTP requests, LLM replies, artifacts loaded from disk.
