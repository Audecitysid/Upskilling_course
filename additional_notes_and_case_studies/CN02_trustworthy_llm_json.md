# CN02: Making LLM JSON Trustworthy

**Chapters:** 4, 12 · **Type:** Design pattern from production

## Situation
Almost every LLM call in the platform needed **structured output**: operations, rows, choices, classifications. In practice, replies sometimes arrived:
- wrapped in Markdown code fences;
- with prose before or after the JSON;
- truncated, or as invalid JSON;
- as valid JSON with the wrong types (a string instead of a list) or invalid values (method `"FETCH"`).

> The exact frequencies were not recorded. The "8%" figure used in course discussions is illustrative.

## The pattern that emerged (used across many stages)

```
reply = LLM(prompt)
text  = strip_code_fences(reply)
data  = try_json(text)
if data is None or not isinstance(data, expected_type):
    reply2 = LLM(repair_prompt(original_reply=text, error=...))     # exactly ONE repair call
    data = try_json(strip_code_fences(reply2))
if data is None:
    return deterministic_fallback()                                 # never crash
data = sanitize(data):
    coerce types (list/object/string/bool)
    clamp enums (method ∈ allowed verbs, else use trusted value)
    drop unknown keys
    validate ranges (status 100–599)
confidence = f(warnings)   # e.g., max(0.5, 0.9 − 0.1 × warnings); 0.3 for deterministic-only
```

## Key decisions
- **One repair attempt, not N.** After one failed repair, more retries rarely help and cost grows linearly.
- **The trusted value wins.** When the deterministic layer already knows something (e.g., the method from a regex anchor), the LLM can't override it. A disagreement becomes a *warning*.
- **Confidence scores travel with the data**, so later stages and reviewers can see how much to trust each record.
- **Lazy LLM initialization:** the client is created on first use. If configuration is missing, `llm_available()` returns false and the whole pipeline runs in deterministic mode.

## Where you'll see it
[ALG01](./ALG01_layered_pdf_anchor_scanner.md) (operation enrichment), [ALG02](./ALG02_tiered_column_mapper.md) (row extraction), [ALG03](./ALG03_contract_grounding_scoring.md) (tie-breaker index validation), [ALG13](./ALG13_supervisor_router.md) (classification).

## Exercises
- Lab in Ch 4 ("Reliable Extractor") implements exactly this pattern.
- Compare it with schema-constrained decoding (structured outputs). What does the pattern still add? (Hint: value sanitization and trusted overrides.)
