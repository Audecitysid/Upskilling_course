# ALG04: Payload Precedence Ladder and Deterministic JSON Repair

**System:** ApiForge, stage "payload and assertion resolver"
**Teaches:** ordered fallbacks; the LLM as last-ditch repairer
**Chapters:** 2, 15

## Problem
Request bodies typed into spreadsheet cells are often broken JSON:
- single quotes;
- trailing commas;
- `//` comments;
- smart quotes;
- truncated text.

Some cases have no body at all, but the API document has an example.

## Payload ladder (first success wins)

```
1. case body already parsed as JSON                         → source=case
2. deterministic repair of the raw cell text                → source=repaired
3. LLM repair, ONLY if the raw text "looks JSON-shaped"     → source=llm_repaired
   (starts with { or [, contains ':' …)
4. example body from the matched API operation              → source=operation_example
5. body synthesized from the operation's schema             → source=synthesized
6. empty body for GET / HEAD / DELETE                       → source=empty_by_method
7. none                                                     → source=none (+ warning)
```

Each resolved payload records its `source` and a confidence value. Reviewers can see which bodies are real and which are invented.

## Deterministic JSON repair (step 2)

```
strip code fences / BOM
remove // and /* */ comments (outside strings)
replace smart quotes with straight quotes
convert single-quoted keys/strings to double quotes (when unambiguous)
remove trailing commas before } or ]
try json.loads → success? return
optionally balance unclosed brackets (see LeetCode 1249) → try again
fail → hand off to the next rung of the ladder
```

## Assertions
These are built deterministically from:
- expected-status columns;
- JSON key/value expectations;
- text-substring expectations;
- response-header expectations;
- operation response definitions.

They are deduplicated and validated. No LLM is used for assertions.

## Lessons
- Deterministic repair fixes most real breakage for free. The LLM rung is rarely reached.
- Recording *provenance* (`source`) is what makes "synthesized" bodies safe. They can be flagged for human review.

## Exercises
1. Implement `repair_json(text) -> dict | None`. Write 50 broken samples yourself, covering every breakage type in this note (single quotes, trailing commas, `//` and `/* */` comments, smart quotes, code fences/BOM, truncated or unbalanced brackets) plus a few that cannot be repaired. Record the expected result for each (a dict, or `None`), and test against all 50.
2. Add the ladder and report the distribution of sources.
3. Property test: for any valid JSON `j`, `repair_json(dumps(j)) == j` (use Hypothesis).
