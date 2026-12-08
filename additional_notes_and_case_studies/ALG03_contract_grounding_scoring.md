# ALG03: Contract Grounding — Scoring, Verdicts and the LLM Tie-Breaker

**System:** ApiForge, stage "contract grounding"
**Teaches:** the LLM as tie-breaker only; explicit, explainable verdicts
**Chapters:** 15, 20

## Problem
Each spreadsheet test case names an endpoint loosely (`/v1/policy/123/detail`, "policy details API", or a full URL with a gateway prefix). Each case must be matched to exactly one operation from the API document ([ALG01](./ALG01_layered_pdf_anchor_scanner.md)), or explicitly marked as unresolved.

## Path scoring (deterministic)

```
tokenize both paths into segments (lowercase, strip empty)
score strictly first; then retry with leading infrastructure prefix segments
(e.g. api, ext, int) removed from BOTH paths and subtract 0.05

segment-level score:
    exact segment-sequence match              → 1.00
    placeholder/template match ({id} ~ 123)   → 0.90
    near-miss (both segs ≥ 4 chars, edit distance ≤ 1) → 0.85
    suffix match                               → 0.75
    trailing-overlap ratio                     → ≤ 0.60 (capped)

method adjustment:
    case method == operation method → +0.15 (cap at 1.0)
    conflicting methods             → −0.40 (floor at 0)

rank candidates by (total score, path-only score)
```

## Verdicts

```
ACCEPT = 0.75
top, second = best two candidates

if top.score ≥ ACCEPT:
    if top.score < 0.90 and (top.score − second.score) < 0.10 → AMBIGUOUS
    else → MATCHED
elif top.path_score ≥ 0.85:
    if (top.path_score − second.path_score) < 0.10 → UNRESOLVED
    else → MATCHED_WITH_REPAIR      # adopt the operation's canonical method + path
else → UNRESOLVED
```

`MATCHED_WITH_REPAIR` means the path clearly matches but the method was wrong or missing in the spreadsheet. The contract's method and path are adopted, and the original values are kept for auditing.

## LLM tie-breaker
- **Called only when the verdict is AMBIGUOUS** and an LLM is available.
- Input: the case plus the candidate list. Output: `chosen_index` (an integer, or −1 for "none").
- The answer is accepted only if it is −1 or a valid candidate index. On an invalid answer, an error or no LLM, the deterministic verdict stands.

## Why it works
- Most cases are decided by explainable scores.
- The LLM sees a *short multiple-choice question*, not open-ended matching, so hallucination is limited to choosing among valid options.
- Every decision records its candidates and reasons, which makes it auditable.

## Exercises
1. Implement the scorer and run it on 30 cases × 12 operations. Print a confusion table of verdicts against labels.
2. Change the 0.10 margin to 0.05 and to 0.20. How do the AMBIGUOUS and wrong-MATCHED counts move?
3. Add the tie-breaker with a mocked LLM and write tests for invalid indices.
