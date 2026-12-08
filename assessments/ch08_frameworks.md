# Chapter 8 Assessment: Agent Frameworks — LangChain and the Landscape

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Which principle does the chapter ask you to keep when adopting any agent framework?

- A) Own your prompts, your context and your control flow, and use frameworks where they save real work
- B) Use the framework's default prompts, because they are tuned by experts
- C) Pick the framework with the most integrations and adapt your design to it
- D) Avoid frameworks entirely in production

### Q2.
According to the chapter, what is the main **cost** of using a framework?

- A) Frameworks can't switch between model providers
- B) Frameworks always make agents slower at runtime
- C) Frameworks can hide prompts and control flow, which makes debugging harder
- D) Frameworks don't support tools

### Q3.
In the chapter's three layers of the stack, which layer is LangGraph?

- A) Harness
- B) Runtime
- C) Framework
- D) Protocol

### Q4.
In the same layering, what is Deep Agents?

- A) A runtime
- B) A model provider
- C) A framework
- D) A harness

### Q5.
What is **middleware** in an agent framework used for?

- A) Training the model on your traces
- B) Converting tools into a vector database
- C) Wrapping model and tool calls to add behaviour such as logging, limits, PII redaction or human approval, without changing the tools themselves
- D) Replacing the agent loop with a fixed pipeline

### Q6.
Which set of fields should a telemetry record for **each** LLM call contain, according to the chapter?

- A) Task label, model, input and output tokens, latency and errors
- B) The full prompt and response only
- C) The user's name and IP address
- D) Only the total cost per day

### Q7.
Your company built 12 agents on Framework X, and version 2 of X changes its agent API. Which architectural rule would have made the upgrade cheapest?

- A) Pin Framework X to version 1 forever
- B) Put each prompt inside the framework's prompt classes, so it moves with the framework
- C) Write each agent's business logic inside framework callbacks
- D) Keep business logic and tools framework-free, with thin framework adapters, prompts in your own files and LLM calls behind your own gateway

### Q8.
Many frameworks (LangChain's `@tool` among them) build a tool from a decorated Python function. Which parts of the function typically become what the model sees?

```python
@tool
def get_weather(city: str) -> str:
    """Return the current weather for a city. Do not use for forecasts."""
    ...
```

- A) The function body, which is sent to the model as source code
- B) The name, the docstring (as the description) and the type hints (as the argument schema)
- C) Only the return type annotation
- D) Nothing; the model must be told about the tool separately in the system prompt

### Q9.
Which framework does the chapter describe as **role-based multi-agent teams**, high-level with less control?

- A) CrewAI
- B) Pydantic AI
- C) smolagents
- D) LlamaIndex

### Q10.
What is smolagents (Hugging Face) known for in the chapter's landscape?

- A) Being the official runtime underneath LangChain
- B) Type-safe agents built on Pydantic
- C) A small library with code agents, easy to read end to end
- D) Cloud-vendor integration

### Q11.
Your project is mostly about agents over documents and retrieval. Which framework does the chapter describe as data- and retrieval-centric?

- A) CrewAI
- B) OpenAI Agents SDK
- C) smolagents
- D) LlamaIndex

### Q12.
Which description matches Pydantic AI?

- A) A role-based multi-agent team framework
- B) Type-safe, Pydantic-first agents
- C) A graph runtime for control flow
- D) A cloud-vendor framework

### Q13.
Why does this telemetry wrapper re-raise the exception after logging it?

```python
import time

def logged(call_llm, log):
    def wrapper(task_label, messages, **kw):
        start = time.perf_counter()
        try:
            resp = call_llm(messages, **kw)
            log(task_label=task_label, ok=True,
                latency=time.perf_counter() - start, usage=resp.usage)
            return resp
        except Exception as e:
            log(task_label=task_label, ok=False,
                latency=time.perf_counter() - start, error=type(e).__name__)
            raise
    return wrapper
```

- A) Because Python requires every `except` block to re-raise
- B) So the error is logged twice
- C) So that adding telemetry doesn't change the agent's behaviour: callers still see the same errors as before
- D) To force the framework to retry the call automatically

### Q14.
Why does the course have you build the agent loop by hand (Chapter 6) before using a framework?

- A) So that frameworks stop being magic, and you can debug any of them because you know what the loop does underneath
- B) Because frameworks can't call tools
- C) Because hand-written loops are always faster in production
- D) Because frameworks are not allowed in Lab 8

### Q15.
Lab 8 compares a scratch agent, a LangChain port and one alternative. What makes the comparison fair?

- A) Each version uses the prompts its framework recommends, with different question sets to avoid overfitting
- B) Each version is run once on whichever questions it handles best
- C) Only lines of code are compared, since accuracy depends on the model
- D) Same tools, same questions, same eval and the same model across all versions

### Q16.
What does a framework's **structured output** feature give you?

- A) Faster token generation
- B) A response parsed and validated into a typed object (e.g. matching a Pydantic model) instead of free text you parse yourself
- C) A guarantee that the content is factually correct
- D) Automatic retries on network errors

### Q17.
What is **short-term memory** in an agent built with a framework like LangChain?

- A) The conversation state within a session or thread (e.g. the messages so far), carried across turns
- B) Updates to the model's weights after each conversation
- C) A permanent store of every user's history across all sessions
- D) The provider's prompt cache

### Q18.
Where does a **human-approval** middleware add the most value?

- A) Before every model call, including read-only ones
- B) After the final answer, to grade it
- C) Before sensitive tool calls such as `send_email` or `delete_record`, so a person can approve or reject them
- D) During framework installation

### Q19.
How does the chapter describe the OpenAI Agents SDK?

- A) A graph runtime with checkpoints and reducers
- B) Lightweight agents with handoffs and guardrails, and minimal abstractions
- C) A retrieval-first data framework
- D) A role-based crew framework

### Q20.
An internal architecture document lists which pipeline stages call the LLM, but it disagrees with the code (CN08). What is the recommended fix?

- A) Update the document by hand after every release
- B) Remove the document, since documentation always drifts
- C) Ask the LLM to summarise the code into a new document
- D) Treat the code as the truth, and generate the "LLM call map" automatically from telemetry task labels

## Part 2: Coding Word Problems

### P1. Build a Middleware Chain for Tool Calls
**Difficulty:** Medium
You like how frameworks let you wrap tool calls with middleware, but your scratch agent from Lab 6 has nothing like it. You'll build a small middleware system in plain Python and prove that the **order** of middleware matters.

**Requirements**
1. A middleware is a function `mw(call, next) -> result`, where `call` is `{"tool": str, "args": dict}` and `next(call)` invokes the rest of the chain. Write `compose(middlewares, handler)` that returns a single function `run(call)`.
2. Implement four middlewares:
   - `logging_mw`: appends `{tool, args, latency_ms, ok}` to a list;
   - `limit_mw(max_calls)`: returns `"Error: tool call limit reached"` once exceeded;
   - `redact_mw`: replaces e-mail addresses in string arguments with `"[EMAIL]"` before the call;
   - `approval_mw(sensitive, approve)`: for tools in `sensitive`, calls `approve(call)`; if it returns `False`, returns `"Blocked: approval denied"` without calling `next`.
3. A middleware may short-circuit (return without calling `next`) or modify the call or the result.
4. Show with tests that putting `redact_mw` **before** `logging_mw` keeps e-mail addresses out of the log, and putting it **after** doesn't.
5. Plug `run` into a scripted fake-LLM loop so every tool call goes through the chain.

**Example**
```
chain = compose([redact_mw, logging_mw, approval_mw({"send_email"}, deny_all), limit_mw(3)], handler)
run({"tool": "send_email", "args": {"to": "ana@example.com"}})
→ "Blocked: approval denied"
   log: [{"tool": "send_email", "args": {"to": "[EMAIL]"}, "ok": false, ...}]
```

**Constraints / hints**
- `compose` can be written with `functools.reduce` or a simple recursive index.
- Never mutate the caller's `args` dict in place; copy it before redacting.
- Decide what `ok` means for a short-circuited call and document it.

### P2. Build a Provider-Agnostic LLM Gateway
**Difficulty:** Medium
Your team uses two model providers, and every call site has its own response-parsing code. You'll build one gateway function that every part of the system calls, so swapping providers or frameworks touches one file.

**Requirements**
1. Two fake providers return different shapes: provider A returns `{"output_text": str, "usage": {"in": int, "out": int}}`; provider B returns `{"choices": [{"text": str}], "tokens": {"prompt": int, "completion": int}}`.
2. Write adapters that convert each shape into one `LLMResponse(text, input_tokens, output_tokens, model, provider)` dataclass.
3. `gateway.call(task_label, messages, model)` picks the provider from a config dict `model → provider`, calls it, and returns an `LLMResponse`.
4. Retry transient errors (a fake `TransientError`) up to 2 times with backoff; don't retry other errors.
5. Write one JSON line per call to a telemetry file: `task_label`, `model`, `provider`, tokens, `latency_ms`, `attempts`, `ok`, `error`, and `cost` from a price table per 1,000 tokens.

**Example**
```
config = {"small-a": "A", "large-b": "B"}
gateway.call("classify", msgs, "small-a")   → LLMResponse(text="Incident", input_tokens=120, output_tokens=3, ...)
gateway.call("draft", msgs, "large-b")      # first attempt raises TransientError, second succeeds
telemetry.jsonl:
{"task_label": "classify", "model": "small-a", "provider": "A", "attempts": 1, "ok": true, ...}
{"task_label": "draft", "model": "large-b", "provider": "B", "attempts": 2, "ok": true, ...}
```

**Constraints / hints**
- `task_label` is required; raise `ValueError` if it is empty, so no call goes unlabelled.
- Inject the sleep function so tests don't really wait during backoff.
- An unknown model is a configuration error and should fail fast, not be retried.

### P3. Build an LLM Call Map Report
**Difficulty:** Easy
CN08 says to generate your "where is the LLM called" map from telemetry instead of writing it by hand. You'll write the report generator that turns a telemetry JSONL file into a Markdown table.

**Requirements**
1. Read a JSONL file where each line has `task_label`, `model`, `input_tokens`, `output_tokens`, `latency_ms`, `ok` and `cost`.
2. Group by `task_label` and compute: number of calls, error rate, median and 95th-percentile latency, total tokens and total cost.
3. Sort the table by total cost, highest first, and add a final "TOTAL" row.
4. Output a Markdown table to stdout or a file.
5. Report malformed lines (bad JSON or missing fields) in a separate count; don't crash.

**Example**
```
| task_label | calls | error rate | p50 ms | p95 ms | tokens | cost |
|---|---|---|---|---|---|---|
| draft      | 50 | 2.0% | 1840 | 3100 | 61,200 | 0.92 |
| classify   | 150 | 0.0% | 410 | 690 | 19,950 | 0.06 |
| TOTAL      | 200 | 0.5% | — | — | 81,150 | 0.98 |
malformed lines: 1
```

**Constraints / hints**
- Use `statistics.median` and `statistics.quantiles(data, n=20)[18]` (or a nearest-rank method; say which) for p95, and handle groups with a single value.
- Compute the TOTAL error rate from total errors and total calls, not as an average of the group rates.
- Keep the computation separate from the formatting so you can unit-test the numbers.

## Part 3: Book-Inspired Exercises

### E1. Decouple from the Framework
**Inspired by:** Andrew Hunt & David Thomas, *The Pragmatic Programmer* (20th Anniversary Edition), Chapter 5 "Bend, or Break", topic "Decoupling"
Take your Lab 8 LangChain port. List every place where your own code touches a framework type (imports, message classes, decorators, callbacks). Classify each as **adapter** (fine) or **leak** (framework types inside business logic or tools). Propose a refactoring that removes the leaks so that switching to the alternative framework changes only adapter files.

### E2. A Decorator That Keeps Its Identity
**Inspired by:** Luciano Ramalho, *Fluent Python* (2nd ed.), Chapter 9 "Decorators and Closures"
Write a `@timed` decorator that records each call's latency. First write it **without** `functools.wraps`, then stack it under a framework-style `@tool` decorator that reads `__name__` and `__doc__` to build the tool description. Explain what the model would see in each case, and why `functools.wraps` fixes it.

### E3. Gateway or Framework?
**Inspired by:** Chip Huyen, *AI Engineering*, Chapter 10 "AI Engineering Architecture and User Feedback" (the model gateway and monitoring)
Draw a box diagram of your Lab 8 system with three boxes: your application logic, the agent framework, and an LLM gateway. Assign each of these responsibilities to exactly one box and justify each in one line: provider switching, retries, token and cost telemetry, the agent loop, tool schemas, rate limiting, prompt files, human approval.

### E4. Choosing a Framework with Evidence
**Inspired by:** Michael Albada, *Building Applications with AI Agents* (the discussion of agent frameworks and orchestration)
Write a one-page decision record for a team choosing between building on LangChain/LangGraph, an alternative from the chapter's table, and no framework at all. Use five weighted criteria of your choice, score each option, and state which **measurement** from Lab 8 would change your decision if it came out differently.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | A | The chapter's principle is to own prompts, context and control flow and use frameworks where they save real work; it doesn't ban frameworks. |
| 2 | C | Frameworks speed up the common parts but can hide prompts and control flow, which is the debugging cost. |
| 3 | B | The chapter names LangGraph as the runtime layer, LangChain as the framework and Deep Agents as the harness. |
| 4 | D | Deep Agents sits at the harness layer, on top of the framework and runtime. |
| 5 | C | Middleware wraps model and tool calls to add cross-cutting behaviour (logging, limits, redaction, approval) without editing the tools. |
| 6 | A | Section 8.4 lists task label, model, tokens, latency and errors for every call; this becomes the cost dashboard and LLM call map. |
| 7 | D | Design problem 8.1: prompts in your own files, your own gateway, and framework-free business logic with thin adapters make upgrades cheap. |
| 8 | B | Decorator-based tool helpers derive the tool name, description and argument schema from the function's name, docstring and type hints; the body is never sent. |
| 9 | A | CrewAI is the role-based multi-agent team framework in the chapter's table. |
| 10 | C | smolagents is small, centred on code agents, and easy to read end to end. |
| 11 | D | LlamaIndex is described as data- and retrieval-centric and strong for RAG. |
| 12 | B | Pydantic AI is the type-safe, Pydantic-first option. |
| 13 | C | Lab 8's rubric says the telemetry wrapper must not change agent behaviour; swallowing the exception would hide failures from callers. |
| 14 | A | Writing the loop yourself once means frameworks stop being magic, and you can debug any of them. |
| 15 | D | A comparison is only meaningful when everything except the framework is held constant. |
| 16 | B | Structured output returns a validated, typed object; it guarantees shape, not truth. |
| 17 | A | Short-term memory is per-session or per-thread conversation state; long-term memory across sessions is a separate concern. |
| 18 | C | Approval belongs in front of side-effecting, sensitive tool calls; gating every read-only call adds friction without much safety. |
| 19 | B | The chapter describes the OpenAI Agents SDK as lightweight agents with handoffs and guardrails and minimal abstractions. |
| 20 | D | CN08's lesson: the code is the truth, so generate the call map from telemetry labels instead of maintaining it by hand. |

### P1 solution
```pseudocode
function compose(middlewares, handler):
    function run_from(i, call):
        if i == len(middlewares): return handler(call)
        return middlewares[i](call, lambda c: run_from(i + 1, c))
    return lambda call: run_from(0, call)

LOG = []
function logging_mw(call, next):
    start = now()
    try: result = next(call); ok = not str(result).startswith(("Error", "Blocked"))
    except Exception: LOG.append({tool, args, latency_ms, ok: false}); raise
    LOG.append({tool: call.tool, args: call.args, latency_ms: ms_since(start), ok}); return result

function limit_mw(max_calls):
    count = 0
    return mw(call, next): count += 1; if count > max_calls: return "Error: tool call limit reached"; return next(call)

function redact_mw(call, next):
    args = {k: EMAIL_RE.sub("[EMAIL]", v) if is_str(v) else v for k, v in call.args}
    return next({tool: call.tool, args})                 # new dict; caller's args untouched

function approval_mw(sensitive, approve):
    return mw(call, next): if call.tool in sensitive and not approve(call): return "Blocked: approval denied"
                           return next(call)

test order: compose([redact_mw, logging_mw], h) → LOG has "[EMAIL]"
            compose([logging_mw, redact_mw], h) → LOG has the raw address
```
**Edge cases:** an empty middleware list (`run` is just the handler); a middleware calling `next` twice (document as forbidden, or detect it); the handler raising (logging should record `ok=false` and re-raise). **Common mistakes:** mutating `call["args"]` in place, which leaks redacted values back to the caller or the raw values into later logs; placing the limit middleware before approval, so denied calls consume the budget (this may be intended; decide explicitly); building the chain in reverse order.

### P2 solution
```pseudocode
dataclass LLMResponse: text, input_tokens, output_tokens, model, provider
ADAPTERS = {A: (r, model, p) -> LLMResponse(r.output_text, r.usage.in, r.usage.out, model, p),
            B: (r, model, p) -> LLMResponse(r.choices[0].text, r.tokens.prompt, r.tokens.completion, model, p)}

class Gateway(config, providers, prices, telemetry_path, sleep = time.sleep, max_retries = 2):
    function call(task_label, messages, model):
        if not task_label: raise ValueError("task_label is required")
        if model not in config: raise ValueError("unknown model " + model)   # fail fast
        p = config[model]; attempts = 0; start = now(); err = None; resp = None
        while true:
            attempts += 1
            try: resp = ADAPTERS[p](providers[p](model, messages), model, p); break
            except TransientError as e:
                err = e
                if attempts > max_retries: break
                sleep(0.5 * 2 ** (attempts - 1))
            except Exception as e: err = e; break
        record = {task_label, model, provider: p, attempts, latency_ms: ms_since(start),
                  ok: resp is not None, error: type(err).__name__ if resp is None else None,
                  input_tokens: resp.input_tokens if resp else 0, output_tokens: ...,
                  cost: (in * prices[model].in + out * prices[model].out) / 1000 if resp else 0}
        append_line(telemetry_path, json.dumps(record))
        if resp is None: raise err
        return resp
```
**Edge cases:** provider B returning an empty `choices` list (adapter error, not transient); missing usage fields (record `null`, don't guess); concurrent calls writing the same file (use a lock or one writer). **Common mistakes:** retrying non-transient errors such as bad requests; logging only successes, which hides the error rate; leaving provider-specific shapes outside the gateway; measuring latency per attempt but reporting it as the whole call.

### P3 solution
```pseudocode
REQUIRED = [task_label, model, input_tokens, output_tokens, latency_ms, ok, cost]

function load(path):
    rows = []; bad = 0
    for line in read_lines(path):
        if blank(line): continue
        try: r = json.loads(line) except: bad += 1; continue
        if any(k not in r for k in REQUIRED): bad += 1; continue
        rows.append(r)
    return rows, bad

function p95(xs): return xs[0] if len(xs) == 1 else statistics.quantiles(xs, n = 20)[18]

function summarise(rows):
    groups = group_by(rows, task_label); out = []
    for label, rs in groups:
        lat = [r.latency_ms for r in rs]; errors = count(not r.ok for r in rs)
        out.append({label, calls: len(rs), errors, error_rate: errors / len(rs),
                    p50: median(lat), p95: p95(lat),
                    tokens: sum(r.input_tokens + r.output_tokens), cost: sum(r.cost)})
    out.sort(by cost, descending)
    total = {label: "TOTAL", calls: sum(calls), errors: sum(errors), tokens: sum(tokens), cost: sum(cost)}
    total.error_rate = total.errors / total.calls if total.calls else 0
    return out, total

function to_markdown(out, total, bad): header + one row per group + TOTAL row + "malformed lines: " + bad
```
**Edge cases:** an empty file (print a header and "no calls"); a group with one call; `ok` stored as the string `"true"` (count it as malformed or normalise it, but document the choice). **Common mistakes:** averaging group error rates for the total; computing percentiles on unsorted data with a hand-written index; mixing number formatting into the computation so tests must parse strings.

### E1 solution
Typical leaks:
- tools that take or return framework message objects;
- business rules inside a framework callback;
- prompts defined inline in framework prompt templates;
- the eval script reading framework-specific result fields.

Adapters (fine): the module that builds the agent, the middleware that forwards to your logger, and the function that converts framework messages into your own `Turn` dataclass. Refactoring:
1. Tools become plain typed functions in `tools/`.
2. Prompts move to `prompts/*.md`.
3. One `adapters/langchain.py` wraps the tools with the framework's tool helper and builds the agent.
4. One `adapters/alt.py` does the same for the alternative framework.
5. Business logic and the eval import only your own types.

### E2 solution
Without `functools.wraps`, the wrapper function is called `wrapper` and has no docstring. A `@tool` decorator applied on top would register a tool named `wrapper` with an empty description, and possibly a `(*args, **kwargs)` schema, so the model can't tell what it does or how to call it. `functools.wraps(fn)` copies `__name__`, `__doc__` and other metadata and sets `__wrapped__`, which `inspect.signature` follows. As a result the tool keeps its real name, description and argument schema. Lesson: decorators that sit under framework decorators must preserve the function's identity.

### E3 solution
- **Gateway:** provider switching, retries, token and cost telemetry, and rate limiting. These apply to every LLM call, whether or not a framework is involved.
- **Framework:** the agent loop, and tool schema generation from your functions. These are the parts frameworks save real work on.
- **Application:** prompt files and the human-approval policy, meaning *which* tools need approval. The framework's middleware only *enforces* that policy, because the decision is business logic.

Some designs reasonably let the framework call the gateway as its model client. That is fine, as long as no provider-specific code lives outside the gateway.

### E4 solution
Example criteria and weights:
- debuggability and prompt visibility (30%);
- accuracy on the Lab 8 eval (25%);
- lines of code and maintenance (15%);
- ecosystem and integrations (15%);
- lock-in risk (15%).

A sound record scores each option from the Lab 8 numbers, not from opinion, and names the deciding measurement. For example: "If the alternative's accuracy is within 2 points of LangChain's and its traces show the full prompt, we choose it. If the scratch version's accuracy matched both, we'd choose no framework for this narrow agent." Recommendations that don't change with any measurement are a red flag.
