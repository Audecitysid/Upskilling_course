# ALG12: Three-Pass Journey Graph Correction (Deterministic → Vision → Harvest)

**System:** PageGen, "journey bundle" path
**Teaches:** building a canonical model from noisy evidence; vision as a gated second opinion
**Chapter:** 18

## Input
A recorder produces a bundle:
- a manifest;
- a journey event log;
- a site graph;
- HTML snapshots;
- screenshots.

**Detection:** the bundle is recognized only if the manifest, journey log and site graph are all present (one nested folder is allowed). Otherwise the legacy HTML-only path runs.

## Seed graph (first non-empty wins)
1. site-graph markdown;
2. site-graph JSON;
3. synthesized from the journey log;
4. otherwise an empty seed, marked `degraded`.

## Pass 1: deterministic correction
Rule-based cleanup of nodes (pages) and edges (transitions). Structural split or merge decisions that need visual similarity are **deferred** to vision.

## Pass 2: vision correction (optional, per node that has a usable screenshot)

```
for node in graph.nodes with screenshot:
    for attempt in 1..3:
        reply = VisionLLM(screenshot, known_elements(node))
        if valid strict JSON: break; else re-prompt
    if no valid reply: leave node unchanged; continue
    if reply.page_confidence ≥ 0.70: may rename page
    additions = [e for e in reply.missing_elements
                 if reply.page_confidence ≥ 0.70 and e.confidence ≥ 0.70
                 and signature(role,label) not already present][:8]   # cap 8 per node
    add(additions)
    title/purpose/action enrichment: advisory, may be kept below the floor
```

## Pass 3: deterministic HTML selector harvest
Parse each node's HTML. For visible elements with **stable attribute anchors** (not text-only), enrich the matching graph elements with real selectors, or insert missing elements.

## Output
`canonical_graph.json` contains:
- a schema version;
- the degraded flag;
- nodes, edges, scenarios and data values.

This is the **source of truth** for later stages and for other agents. If any top-level step fails, the system falls back to the legacy HTML path.

## Why this order?
- Deterministic first (cheap, explainable).
- Vision only to *correct or complete*, gated by confidence and capped.
- Deterministic again at the end, so that **every locator comes from real HTML, never from the image model**.

## Exercises
1. Build a canonical graph from the course's synthetic recorder bundle (3 pages, 5 transitions).
2. Mock the vision model so it returns a confidence of 0.65 for an element. Verify that it is *not* added.
