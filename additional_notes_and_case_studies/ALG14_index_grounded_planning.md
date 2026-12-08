# ALG14: Index-Grounded Planning, Augmentation and Binding Audits

**System:** ScriptSupervisor, modern pipeline
**Teaches:** grounding the LLM in a deterministic index of what exists; validator-driven retries
**Chapters:** 11, 19

## Pipeline
```
1. sanitize page objects  → 2. build index (AST)  → [utility probing/profiling]
→ 3. author specs from spreadsheet → 4. plan steps against index → 5. augment missing methods
→ 6. write glue code per owner → audits → 7. assemble + compile/fix → 8. package
```

## 1. Sanitize
- Remove unused imports from a fixed list, but only when the short name is no longer used.
- Deduplicate methods by **(name, parameter count)**, keeping the first; overloads with a different arity are kept.
- Duplicate-body scanning uses brace counting, capped at 200,000 characters.

## 2. Index builder (AST)
- Parse each class with a Java parser.
- **Record:**
  - public non-constructor methods, with parameter names and types, return type and a humanized description;
  - locator fields (kind and value);
  - which locators each method uses.
- **Output:** `pom_index.json`, a **contract** between agents.
- **On parse failure:** return nothing for that file and log a warning, so the index has a hole. This is why the upstream generator (PageGen) sanitizes its output to keep it parseable.

## 3. Spec author (spreadsheet → BDD)
```
rows grouped by test-case id → chunks → LLM emits normalized scenarios (with page vocabulary)
merge → find missing ids → retry ONLY missing ids, up to max_coverage_retries
report: expected / covered / missing / duplicate ids; decision authored | authored_with_gaps
```

## 4. Planner (LLM, validated)
```
input: feature text + compact page-object index + utility index
output: step plan [{step, target_class, target_method, args}]
validator: every target exists in the index
invalid JSON or mismatches → corrective prompt; up to 1 + max_validator_retries attempts
still unresolved → mark step MISSING_METHOD
```

## 5. Augmenter (filling the gaps)
```
for each MISSING_METHOD, grouped by page (≤ 4 pages in parallel, serial within a page):
    probe evidence (graph / raw source / metadata)
    unsupported → mark skipped
    supported   → constrained "append one method" rewrite → splice into class
                 → parse-check → refresh index
    retries: 1 normally, 2 if metadata confirms the gap
auth/session-like methods → framework-owned → no-op
```

## 6. Glue-code writer
- **Bucketing:** plan rows go into one bucket per owning class. Unknown owners go into an *orphan bucket* and a report; they are never silently assigned.
- **Generation:** the LLM sees only that owner's method surface and may call only those methods. Up to 2 validator-driven retries per bucket.
- **Audits:**
  - the expected class is present;
  - every call targets a known method;
  - every feature step is bound (see [ALG08](./ALG08_step_binding_verifier.md));
  - imports are correct.

## Lessons
- **"Plan against the index, never raw source."** The index is small, exact and cheap. Raw source invites hallucination and costs a lot of tokens.
- Validators turn the LLM's free-form output into a checked contract, and retries are targeted at the specific mismatch.
- **Retry only what is missing**, not the whole batch.

## Exercises
1. Build `api_index.json` for a small Python library using the `ast` module.
2. Write a planner validator plus targeted retries, using a mocked LLM that sometimes invents methods.
