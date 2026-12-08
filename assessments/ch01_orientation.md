# Chapter 1 Assessment: Orientation — What You Will Build and How

> Quiz ⏱ 12 min · pass mark 9/10 · answers at the end

## Part 1: Quiz

### Q1.
At its core, what is a large language model trained to do?

- A) Look up answers in a database of verified facts
- B) Predict the next token given the text so far
- C) Execute the instructions in a prompt like a program
- D) Search the web and summarize the top results

### Q2.
Your script makes two separate API calls to a hosted LLM. In the first call the user says "My name is Priya." In the second call you send only "What is my name?" and the model can't answer. Why?

- A) The provider deleted the first message for privacy reasons
- B) The temperature was too low for the model to recall the name
- C) The model remembers nothing between calls; you must re-send the earlier messages in the context window
- D) The model's knowledge cut-off is earlier than the first call

### Q3.
You ask a model how to read a CSV file with a popular library. It answers confidently and uses a function that has never existed in that library. What is this behaviour called?

- A) Hallucination
- B) Knowledge cut-off
- C) Context overflow
- D) Tokenization error

### Q4.
A model gives an outdated answer about a library release that happened after it was trained. Which approach addresses this limit **without** retraining the model?

- A) Raise the temperature so the model explores more answers
- B) Ask the model to "think harder" in the system prompt
- C) Send the same question several times and take the majority answer
- D) Fetch the current information with ordinary code (for example, a search or docs tool) and put it in the context window

### Q5.
Which description best matches an **agentic** system as defined in this chapter?

- A) A larger LLM with more parameters and a longer context window
- B) Ordinary software that wraps an LLM so it can use tools, work in steps and critique and revise its output
- C) A chatbot with a friendly persona and a long system prompt
- D) A model fine-tuned on a company's private documents

### Q6.
Which case-study agent takes a **PDF API document plus spreadsheet test cases** and produces a compilable API test project and a reviewer report?

- A) ApiForge
- B) PageGen
- C) ScriptSupervisor
- D) None of them; API tests are written by hand in the case study

### Q7.
All three case-study agents run as asynchronous tasks behind an HTTP API (upload → status → download). What is the main reason for this design?

- A) HTTP APIs are required by every LLM provider
- B) It hides the LLM provider's name from users
- C) A run can take minutes, far longer than a client should keep a single HTTP request open
- D) Asynchronous tasks make LLM output deterministic

### Q8.
A classmate's Lab 1 repository contains `.env` with a real API key, committed last week. Which practice from this chapter would have prevented it?

- A) Hard-coding the key in `cli.py` instead, so `.env` isn't needed
- B) Putting the key in `README.md` so classmates can run the tool quickly
- C) Renaming `.env` to `config.txt`
- D) Listing `.env` in `.gitignore` and committing only a `.env.example` with variable names and no values

### Q9.
In the course's self-assessment protocol, what decides whether your lab is **correct**?

- A) The LLM reviewer's overall verdict
- B) Deterministic checks: tests, linters and the lab's acceptance-criteria checklist
- C) Agreement between two different LLM reviewers
- D) Whether the code looks similar to the reference solution

### Q10.
According to Case Note CN01, which property of the test-automation domain made it a good fit for LLM-based generation?

- A) The inputs were always clean, well-formed OpenAPI files
- B) The generated tests were run directly against production systems for validation
- C) It had a strong automatic verifier for generated output: the compiler
- D) No deterministic code was needed because the LLM handled every step

## Part 2: Coding Word Problems

### P1. Build a `.env` Consistency Checker
**Difficulty:** Easy

Your team shares a `.env.example` file listing the variable names each tool needs. New joiners keep forgetting a variable, leaving one empty, or (worse) forgetting to ignore `.env` in git. Build a small checker that a teammate can run before their first `uv run`.

**Requirements**
1. Write `check_env(example_text: str, env_text: str, gitignore_text: str) -> list[str]` that returns a list of one-line problems (an empty list means all good).
2. Parse both env texts line by line: ignore blank lines and lines starting with `#`; split on the **first** `=`; strip whitespace around names and values; strip one pair of matching surrounding quotes from values.
3. Report `missing: NAME` for every name in the example that is absent from `.env`.
4. Report `empty: NAME` for every name present in `.env` whose value is empty.
5. Report `unexpected: NAME` for names in `.env` that are not in the example (they may be typos).
6. Report `not ignored: .env` unless some non-comment line in the gitignore text, after stripping, equals `.env` or `/.env`.
7. Never include a variable's **value** in any message.
8. Return the problems sorted alphabetically so the output is stable.

**Example**
```
example_text   = "MODEL_PROVIDER=\nGROQ_API_KEY=\n# optional\nTIMEOUT_S="
env_text       = "MODEL_PROVIDER=groq\nGROQ_API_KEY=\"\"\nGROQ_APIKEY=abc123"
gitignore_text = "__pycache__/\n.venv/\n"

check_env(...) →
[
  "empty: GROQ_API_KEY",
  "missing: TIMEOUT_S",
  "not ignored: .env",
  "unexpected: GROQ_APIKEY",
]
```

**Constraints / hints**
- Plain Python only; no `python-dotenv` needed for this exercise.
- A line without `=` is malformed: report `malformed line N` (1-based) instead of crashing.
- Values may contain `=` (for example base64 keys), which is why you split on the first `=` only.

### P2. Build a Conversation History Trimmer
**Difficulty:** Medium

An LLM remembers nothing between calls, so your chat CLI re-sends the history every turn. After a long session the request exceeds the model's context window and the provider rejects it. Build a trimmer that keeps the request inside a token budget while keeping the parts that matter most.

**Requirements**
1. Write `trim_history(messages: list[dict], budget: int, count_tokens) -> list[dict]`. Each message is `{"role": "system" | "user" | "assistant", "content": str}`. `count_tokens(text) -> int` is passed in.
2. Always keep every `system` message, in its original position relative to the kept messages.
3. Always keep the **last** message (the new user request).
4. Fill the remaining budget with the most recent other messages, walking backwards from the end.
5. Stop at the first message that does not fit; don't skip over it to squeeze in older messages (that would create confusing gaps in the conversation).
6. Return messages in their original order.
7. If the system messages plus the last message alone exceed the budget, raise `ValueError` with a clear message.

**Example**
```
count_tokens = lambda s: len(s.split())        # toy counter: 1 token per word
messages = [
  {"role": "system",    "content": "You are terse."},            # 3
  {"role": "user",      "content": "Name three rivers."},        # 3
  {"role": "assistant", "content": "Nile, Amazon, Yangtze."},    # 3
  {"role": "user",      "content": "Which is longest?"},         # 3
  {"role": "assistant", "content": "The Nile, by most measures."}, # 5
  {"role": "user",      "content": "And the second?"},           # 3
]
trim_history(messages, budget=12, count_tokens=count_tokens)
→ system (3) + "The Nile, by most measures." (5) + "And the second?" (3)  = 11 tokens
  (adding "Which is longest?" would make 14 > 12, so stop)
```

**Constraints / hints**
- Real token counts depend on the model's tokenizer; injecting `count_tokens` keeps the function testable and provider-agnostic. A rough English heuristic is about 4 characters per token.
- Leave headroom for the reply: callers should pass `budget = context_limit - max_output_tokens`.
- Don't mutate the input list.

## Part 3: Book-Inspired Exercises

### E1. A Tracer Bullet Through Lab 1
**Inspired by:** Andrew Hunt & David Thomas, *The Pragmatic Programmer* (20th Anniversary Ed.), Chapter 2 "A Pragmatic Approach", topic "Tracer Bullets"

Before writing any provider-specific code for Lab 1, sketch a *tracer-bullet* version of `hello_llm`: the thinnest path that goes all the way from the command line to a reply on screen. List (a) every layer the path touches, (b) what each layer does in its simplest form, and (c) the first two things you would thicken next. Then explain in two sentences why this is different from building a throwaway prototype.

### E2. Does This Product Need an LLM?
**Inspired by:** Chip Huyen, *AI Engineering*, Chapter 1 "Introduction to Building AI Applications with Foundation Models" (section on planning AI applications)

For each idea below, decide whether an LLM is (i) unnecessary, (ii) useful inside a fixed workflow, or (iii) worth an autonomous agent. For each, name the **one** bare-LLM limit from topic 1.1 that most affects the design and say how you'd compensate.
1. Convert a date string such as `2026-12-07` into `7 Dec 2026`.
2. Summarize each incoming support email into one sentence for a dashboard.
3. Answer questions about this week's on-call schedule stored in a database.
4. Investigate a failing nightly build: read logs, inspect recent commits, rerun one test and report a likely cause.

### E3. Next-Token Prediction by Hand
**Inspired by:** Jay Alammar & Maarten Grootendorst, *Hands-On Large Language Models*, Chapter 1 "An Introduction to Large Language Models"

Take the prompt `"The capital of Australia is"`. (a) Write the three continuations you think a model would rank highest and why a plausible-but-wrong one is on your list. (b) Explain, using only the idea "predict the next token from patterns in training data", why a model can produce a fluent false answer. (c) Explain why the same model can't tell you yesterday's exchange rate unless you give it to the model. Keep each answer to three sentences or fewer.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | B | An LLM is trained to predict the next token from the preceding text; everything else (chat, reasoning-like behaviour) emerges from that objective. It is not a fact database or a program interpreter. |
| 2 | C | Each call sees only what is in its context window. "Memory" in chat apps is the client re-sending earlier messages; temperature has nothing to do with it. |
| 3 | A | Fluent but false output is called hallucination. A knowledge cut-off explains missing *recent* facts, not invented functions. |
| 4 | D | The knowledge cut-off is fixed in the weights, so you supply fresh facts through the context, typically via a tool. Temperature changes and majority voting only resample the same stale knowledge. |
| 5 | B | The chapter defines an agentic system as software around an LLM that adds tool use, multi-step work and self-improvement. A bigger model or a persona is still a bare LLM. |
| 6 | A | ApiForge turns a PDF API doc plus spreadsheet cases into an API test project with a reviewer report. PageGen handles web pages; ScriptSupervisor builds BDD projects from spreadsheets and page objects. |
| 7 | C | Runs take minutes, so the service accepts the job, lets the client poll status and offers the result for download. Async tasks don't make output deterministic. |
| 8 | D | Keys live in an ignored `.env`; the repository only carries `.env.example` with names. Renaming the file or hard-coding the key still puts the secret in git. |
| 9 | B | Tests, linters and the acceptance checklist are the authority on correctness; the LLM rubric review is advice that finds what tests miss. |
| 10 | C | CN01 lists "a strong verifier: the compiler" as the first success factor. The inputs were messy, and generated tests were never run against real systems (generate-only safety). |

### P1 solution
```pseudocode
function parse_env(text):
    values = {}, problems = []
    for (n, line) in enumerate(text.splitlines(), start=1):
        s = line.strip()
        if s == "" or s.startswith("#"): continue
        if "=" not in s: problems.append("malformed line " + n); continue
        name, value = s.split("=", 1)
        name = name.strip(); value = value.strip()
        if len(value) >= 2 and value[0] == value[-1] and value[0] in {'"', "'"}:
            value = value[1:-1]
        values[name] = value
    return values, problems

function check_env(example_text, env_text, gitignore_text):
    expected, p1 = parse_env(example_text)
    actual,   p2 = parse_env(env_text)
    problems = p1 + p2
    for name in expected: if name not in actual: problems.append("missing: " + name)
    for name, value in actual:
        if value == "": problems.append("empty: " + name)
        if name not in expected: problems.append("unexpected: " + name)
    ignore_lines = [l.strip() for l in gitignore_text.splitlines()
                    if l.strip() and not l.strip().startswith("#")]
    if ".env" not in ignore_lines and "/.env" not in ignore_lines:
        problems.append("not ignored: .env")
    return sorted(problems)
```
**Edge cases:** values containing `=`; quoted empty values (`""`) count as empty; CRLF line endings (handled by `splitlines`); a gitignore line such as `.env.example` must not count as ignoring `.env`; duplicate names (last one wins). **Common mistakes:** splitting on every `=`; printing values in messages (leaks secrets into terminals and CI logs); substring-matching `.env` in the gitignore text, so `.env.local` falsely passes; returning unsorted output that makes tests flaky.

### P2 solution
```pseudocode
function trim_history(messages, budget, count_tokens):
    if messages is empty: return []
    last_index = len(messages) - 1
    keep = set of indexes where role == "system"
    keep.add(last_index)
    used = sum(count_tokens(messages[i].content) for i in keep)
    if used > budget:
        raise ValueError("system prompt + latest message need " + used + " tokens; budget is " + budget)
    for i from last_index - 1 down to 0:
        if i in keep: continue                 # system messages are already counted
        cost = count_tokens(messages[i].content)
        if used + cost > budget: break         # stop; never leave gaps
        keep.add(i); used += cost
    return [messages[i] for i in sorted(keep)] # original order, new list
```
**Edge cases:** an empty list; a history that already fits (returned unchanged); the last message is itself a system message; several system messages; a single huge old message that blocks everything older. **Common mistakes:** dropping the system prompt to save space (the model loses its rules); skipping a large message and keeping older ones, producing a history with holes; forgetting to reserve room for the reply; mutating the caller's list.

### E1 solution
A good answer lists the layers: argument parsing → configuration/env loading → provider selection → one HTTP call → reply formatting and printing. In tracer-bullet form, each is minimal but real: one hard-wired provider (say Ollama), `argparse` with a prompt only, print the raw reply text. Next to thicken: (1) provider selection behind one function so a second provider is one change (rubric L1); (2) the missing-key error path with a non-zero exit. A tracer bullet is **kept and grown** into the product, so it is written with production habits; a prototype is thrown away after it answers a question.

### E2 solution
1. **Unnecessary**: deterministic date parsing is exact and free. Limit: hallucination, which you avoid entirely by not using an LLM.
2. **Fixed workflow**: one LLM call per email inside a pipeline. Limit: hallucination; compensate by delimiting the email as data, limiting length and spot-checking with an eval.
3. **Fixed workflow with retrieval**: code queries the database and puts the rows in the context. Limit: knowledge cut-off and no access to private data; the model only phrases the answer from supplied rows.
4. **Agent (bounded)**: the steps depend on what each log reveals. Limit: it can't act on its own; compensate with tools (read logs, list commits, rerun a test), a step limit and a human who reviews the conclusion.

### E3 solution
(a) Likely candidates: " Canberra", " Sydney", " a". "Sydney" appears because it co-occurs with "Australia" very often in text, so it is statistically plausible even though it is wrong. (b) The model scores continuations by how well they fit patterns learned in training, not by checking a source of truth; when the wrong pattern is strong, the fluent output is false, which is hallucination. (c) Its knowledge is frozen at training time (the knowledge cut-off) and it can't act in the world, so an up-to-date rate must be fetched by ordinary code and placed in the context window.
