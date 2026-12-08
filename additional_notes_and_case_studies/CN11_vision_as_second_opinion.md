# CN11: Vision as a Second Opinion

**Chapter:** 18 · **Type:** Design decision (the full algorithm is in [ALG12](./ALG12_three_pass_graph_correction.md))

## Situation
PageGen gained a "journey bundle" input: a browser recorder captured each page's HTML **and a screenshot** while a tester clicked through a flow. The obvious idea was to send the screenshot to a vision model and let it generate the page object.

## Decision
Vision was used **only to correct and complete a graph built deterministically**, never to produce locators or code.

```
seed graph (from recorder data)  → deterministic correction
→ VISION: rename pages / add missing elements, only if confidence ≥ 0.70, ≤ 8 additions per node,
          no duplicates, 3 attempts with strict JSON, failure = node unchanged
→ deterministic HTML harvest: real selectors come ONLY from HTML
→ canonical_graph.json (source of truth for downstream agents)
```

Page-object *generation* stayed HTML-based. The generation interface even accepts a screenshot parameter, but deliberately ignores it.

## Why
| Risk with vision-led generation | Mitigation chosen |
|---|---|
| Invented selectors (an image has no DOM) | Selectors come only from the HTML harvest |
| Plausible but wrong element names | A confidence floor of 0.70 on both the page and the element |
| Over-eager additions ("there's also a footer link…") | A cap of 8 additions per node; signature deduplication |
| Cost (one image per page) | Optional pass; only nodes with usable screenshots |
| Flaky model output | Strict JSON with 3 attempts; on failure, no change |

## Side work done safely
Per-page metadata (titles, purposes) is generated in **background threads**, one per node, registered against the task. Before publishing, the service **drains** them with a **60-second timeout**. A metadata failure never fails the main output.

## Lessons
- Use multimodal models for **perception and correction**. Keep **identity and precision** in deterministic code.
- Every model contribution is gated (confidence), bounded (cap) and reversible (failure = no change).

## Discussion
- When would vision-first generation be worth the risk? (Hint: canvas-rendered UIs with no usable DOM.)
