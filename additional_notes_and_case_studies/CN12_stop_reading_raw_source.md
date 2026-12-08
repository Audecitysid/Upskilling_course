# CN12: Why We Stopped Letting the LLM Read Raw Source

**Chapters:** 7, 19 · **Type:** Design story (the full algorithm is in [ALG14](./ALG14_index_grounded_planning.md))

## Situation
In ScriptSupervisor's legacy path, the LLM received the feature file **plus the raw page-object source files** and wrote the glue code (step definitions) in one pass. The resulting failures were typical:
- calls to **methods that didn't exist** (plausible names: `clickSubmitButton` when the real method was `clickBtnSubmit`);
- wrong parameter counts;
- token bloat: dozens of page classes in context;
- errors discovered only at compile time, then sent to an expensive repair loop.

## Decision: an index as the contract
1. **Sanitize** page objects (deduplicate methods, drop unused imports) so they parse reliably.
2. **Build `pom_index.json` with an AST parser:**
   - classes;
   - public methods with parameter types and return types;
   - locator fields;
   - which locators each method uses.
3. **The planner sees only the index.** A **validator** checks that every planned target exists. Mismatches get a corrective prompt, and anything still unresolved is marked `MISSING_METHOD`.
4. **The augmenter** fills real gaps. It does so only when there is evidence (graph or HTML) that the element exists, and it parse-checks each change and refreshes the index.
5. **The writer** sees only *one owning class's surface* at a time. Its audits reject any call that isn't in the index.

## Cross-agent effect
The index became the **interface between PageGen and ScriptSupervisor**. PageGen started sanitizing its output specifically to avoid breaking the AST parser downstream. When parsing failed, the file silently produced no index entry, which shows up later as `MISSING_METHOD` noise. *Contracts between agents need the same care as public APIs.*

## Results (qualitative)
- Far fewer invented methods reach the compiler.
- Prompts got smaller and cheaper.
- Failures became **specific and explainable** ("step X → `MISSING_METHOD` on page Y") instead of a wall of compile errors.

## Public parallel
Code agents such as Aider use a tree-sitter "repo map" for the same reason.

## Exercise
Build an index-first planner for a small Python library (Ch 19 lab). Measure the invented-method rate with and without the index.
