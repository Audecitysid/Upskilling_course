# ALG11: DOM-Aware Chunking, Conditional Planning and Chunk Merging

**System:** PageGen
**Teaches:** working within context limits without losing structure; spending LLM calls only where needed
**Chapters:** 4, 18

## 1. HTML cleaning (regex-based)
Removed:
- comments, `<style>`, `<script>`, all `<link>`;
- non-charset `<meta>`;
- inline `style` and `onclick`;
- recorder-only `data-*` attributes.

Kept:
- DOM structure;
- locator-relevant attributes (`id`, `name`, ARIA, `data-test*`, bindings).

Whitespace is then normalized.
*Caveat:* regex cleaning doesn't repair malformed HTML. A real parser is safer.

## 2. DOM-aware chunking

```
THRESHOLD = 50 KB (characters)
if len(html) ≤ THRESHOLD: return [html]
pack top-level body children greedily into chunks ≤ THRESHOLD,
    preferring structural units: form, dialog, tab, card, section, table, div
if one block > THRESHOLD: recurse into its children and pack those
only at a leaf with no child tags: fixed-size character windows (no overlap)

for each chunk:
    manifest = deduplicated visible/enabled interactive elements that have a stable
               attribute anchor (or, in restricted cases, a short text anchor)
    discard the chunk if manifest is empty AND stripped text < 80 chars
```

> **Teaching point:** older code and docs described a 10–20% *overlapping* token chunker. The live path uses **structure-aware splitting without overlap**. Overlap matters for prose (RAG). For DOM, keeping elements intact matters more. Always check what code actually runs ([CN15](./CN15_cross_stage_inconsistencies.md)).

## 3. Conditional planning

```
if len(chunk) < 20 KB: skip planner; generate from HTML + manifest
else: plan = LLM_planner(chunk)  → JSON {page identity, elements+locators, methods}
      invalid JSON → plan = {}
generate(chunk, manifest, plan)
```
Small chunks don't benefit from a planning call, so it's skipped. This saves one LLM call per small chunk.

## 4. Generation constraints (from the prompt, paraphrased)
- **Locator priority:** `id` > `name` > test-id / ARIA > stable CSS > robust XPath as last resort. Avoid counter-like or framework-generated IDs (e.g., ones ending in incrementing numbers).
- **The manifest is a coverage floor:** every element gets a locator field, an action method and a validation method.
- **Naming:** element-type prefix + PascalCase; no `…Locator` suffixes.
- **Banned:** annotation-based element factories, raw element fields, inline selectors inside methods, sleeps, script executors.

## 5. Parallelism
A thread pool with at most **3 workers**, each using a fresh agent instance (no shared mutable LLM state).

## 6. Merging chunk outputs into one class

```
fields: group by case-insensitive name
        survivor = best locator kind: id > name > css > xpath > class > linkText > partialLinkText > tag
        ties → source order; rewrite references to dropped names
methods: drop exact-signature duplicates
         drop case-insensitive-signature duplicates when bodies match after whitespace normalization
then: sanitize header (drop prose/malformed comment lines above the class, dedupe imports),
      validate locator literals (empty, placeholder-like "%s"/"{0}", unbalanced []/())
```

## Exercises
1. Implement DOM-aware chunking with BeautifulSoup. Compare it against fixed windows with overlap on a 300 KB page: count elements split across chunks.
2. Implement the merge with the locator-priority rule and write tests for name collisions.
