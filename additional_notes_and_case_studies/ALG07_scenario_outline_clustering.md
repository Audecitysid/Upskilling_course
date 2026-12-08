# ALG07: Clustering Similar Cases into Parameterized Scenarios

**System:** ApiForge, stage "feature author"
**Teaches:** deterministic generation with a narrowly scoped LLM "polish"
**Chapters:** 15, 20

## Problem
50 spreadsheet rows often contain 10 variations of the same test with different data. Emitting 50 near-identical scenarios is noisy. Emitting one table-driven scenario (a Gherkin *Scenario Outline* with *Examples*) is what a human would write.

## Grouping

```
join each case with its safety verdict (missing → unknown / generate_only / override)
bucket key = (UPPER(method), path_template)
if method or path missing, or case is in blocking_case_ids → bucket "_unresolved"
one feature file per bucket
```

## Scenario construction (deterministic)
Given / When / Then steps are built from resolved slots, payloads and assertions. Steps are **never** written by the LLM.

## Optional LLM polish (cosmetic only)

```
if any scenario title is "generic":
    (len < 5, or matches "Test case N", "Untitled", or "ensure … API … working")
    send ≤ 12 scenarios as {id, current_name, safety_verdict} + method/path
    accept: feature description + new names ONLY for ids that were supplied
    on error / bad JSON / empty → keep deterministic names
```

## Outline clustering

```
fingerprint(scenario) = (
    when_step,
    exact then_steps,
    tags excluding per-case id tags,
    given_steps with the body replaced by a marker
)
group by fingerprint; a group becomes an Outline only if:
    ≥ 2 members
    every body is a FLAT dict of scalars, ≤ 200 serialized chars
    identical key sets across members
    identical safety / non-case tags
outline: replace body values by <key> placeholders; one Examples row per member
otherwise keep individual scenarios
```

## Lessons
- Strict eligibility rules mean clustering never changes meaning. When in doubt, don't cluster.
- The LLM receives only *names*, never logic, so it can make the output read better but cannot break the tests.

## Exercises
1. Implement fingerprinting and clustering for the course's 40-case dataset. How many outlines are formed?
2. Allow nested bodies by flattening them to dotted keys. What new risks appear?
