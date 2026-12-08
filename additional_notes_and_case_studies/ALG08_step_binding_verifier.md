# ALG08: Static Step-Binding Verifier

**System:** ApiForge, stage "feature/code verifier"
**Teaches:** cheap static verification before the expensive verifier; cross-reference checking
**Chapters:** 13b, 17

## Problem
In BDD projects, each plain-language step ("When I send a POST to /orders") must match exactly one step-definition pattern in code. Unmatched steps fail only at runtime, and this system never executes tests ([ALG06](./ALG06_safety_classification_policy.md)). So binding has to be checked statically.

## Algorithm (no LLM)

```
defs = extract (kind, regex) from step-definition annotations in the generated code
       (kind ∈ Given/When/Then/And/But)
steps = parse every step line from every generated feature file
        (expand outline placeholders with example values)

for step in steps:
    candidates = [d for d in defs if d.kind == step.kind] + [all other defs]
    match = first d in candidates where re.fullmatch(d.regex, step.text)
    record binding(step → d) or unmatched(step)

coverage = matched / total × 100   (2 decimals; 100 if total == 0)
ok = (total > 0) and (unmatched == 0) and (regex_compile_errors == 0)
artifacts: input manifest, step→definition binding map, verification report
```

## Generalization (the transferable skill)
"Every reference in artifact A resolves to exactly one definition in artifact B." The same check works for:
- SQL column → schema;
- function call → module exports;
- template variable → context keys;
- config key → schema.

## Lessons
- Static checks run in milliseconds and pinpoint the exact broken line. A compiler or test run takes minutes and gives noisy errors.
- Note that `ok` requires `total > 0`. **An empty output is not a pass.**

## Exercises
1. Implement it for the course's sample features and step definitions.
2. Extend it to report *ambiguous* steps (more than one match).
