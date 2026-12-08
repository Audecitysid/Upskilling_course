# ALG01: Layered Anchor Scanner for API Operations in PDFs

**System:** ApiForge, stage "API document parser"
**Teaches:** deterministic-first extraction; the LLM as enricher, never as the authority on identity
**Chapters:** 15, 20

## Problem
API documentation arrives as PDFs written by humans. There is no OpenAPI file. We need a list of operations (`METHOD /path`) and, for each one, its parameters, body, responses and auth. An LLM reading the whole PDF hallucinates paths and merges operations. Regexes alone miss the details.

## Idea
1. **Find operations deterministically** ("anchors") using layered regex scans, most specific first.
2. **Enrich each operation separately with an LLM**, giving it only a small window of the document around that anchor.
3. **The anchor's method and path are trusted.** If the LLM disagrees, that is recorded as a warning; the LLM never overrides them.

## Algorithm

```
extract text per page → corpus

# Layer 1 – section headings
for each numbered heading containing a [VERB] tag (GET|POST|PUT|PATCH|DELETE):
    take the FIRST credible path inside that section → anchor(source=section)

# Layer 2 – inline "VERB /path"
for each inline match → anchor(source=inline)

# Layer 3 – fallback, only if layers 1 and 2 found nothing
for each standalone [VERB]:
    look ahead up to 2,000 chars for the nearest credible path → anchor(source=bracket)

credible_path(p):
    at least 2 '/' segments; normalize the leading '/'
    reject file-like suffixes (.pdf .json .png .zip .yaml …)
    reject documentation/CMS-like prefixes, MIME-type first segments, URL fragments

merge anchors with identical (method, path):
    count hits and pages; keep the best source: section > inline > bracket
drop an anchor whose path is a strict prefix of a higher-priority anchor's path (same method)
```

Side scans with no LLM:
- **Base URLs:** clean http(s) URLs, at least 15 characters, dotted host, no asset suffixes or doc hosts.
- **Environment labels:** e.g. dev / test / prod.
- **Auth keywords:** captured with excerpts.

## Per-operation enrichment

```
for each anchor:
    context = text of the anchor's first page ± 1 page, capped at 4,000 chars
    if LLM unavailable or context empty:
        emit deterministic operation:
            method/path from anchor, empty details,
            safety from method (GET→read_only, DELETE→destructive, else non_destructive_write)
            confidence = 0.3
    else:
        reply = LLM(context, anchor)  → parse JSON
        if invalid: ONE repair-prompt call → parse again
        if still invalid: deterministic operation (above)
        sanitize:
            method ∉ allowed verbs → use the anchor's method
            path not starting with '/' → use the anchor's path
            coerce lists/objects/strings/bools to their expected types
        confidence = max(0.5, 0.9 − 0.1 × warning_count)
```

Document-level metadata (base URLs, auth) uses one LLM call on the first 4,000 characters plus the deterministic evidence. The results are merged with **LLM items first, deterministic items second**, deduplicated by URL or by scheme (first wins). The LLM adds detail; deterministic evidence fills the gaps.

## Why it works
- Identity (method + path) comes from cheap, auditable regexes.
- The LLM sees about 4K characters instead of 100+ pages, which lowers cost and limits hallucination.
- Every operation carries a confidence value and warnings, so later stages can reason about quality.

## Failure mode to teach
If the PDF text extraction fails (a scanned PDF, or an unusual layout), **zero anchors** are found. Every later stage then degrades, yet the pipeline still "succeeds". See [CN09](./CN09_it_compiled_but_useless.md).

## Exercises
1. Implement layers 1–3 on the course's synthetic API PDF. Report anchors by source.
2. Add a layer 0 that detects OpenAPI-like YAML blocks inside the PDF.
3. Write a quality gate that fails loudly when `anchors == 0` and the spreadsheet has more than 0 rows.
