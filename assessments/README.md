# Assessments

One file per chapter. Each file has four parts, and **all answers are at the end** so learners can attempt everything first.

| Part | What | Count |
|---|---|---|
| **1. Quiz** | Multiple choice, one correct answer out of A–D. Many are scenario or code-reading questions. Pass mark: 90%. | 20 questions (10 for Ch 1 and Ch 13b) |
| **2. Coding word problems** | freeCodeCamp-style "build a…" problems: a story, numbered requirements, an example, constraints and hints | 3 per chapter (2 for Ch 1, Ch 13 and Ch 13b) |
| **3. Book-inspired exercises** | Short, original exercises in the spirit of well-known books. The book chapter is cited for further reading; no book text is reproduced | 3–5 per chapter |
| **Answer Key** | Quiz answers with explanations, then problem solutions as **pseudocode**, then exercise solutions | — |

## How to use
1. Read the chapter, then do the workshop and the lab.
2. Take the quiz **without looking at the key**. Score yourself. If you score below 90%, re-read the topics behind the questions you missed.
3. Solve the coding problems in real Python. Compare your approach with the pseudocode, which shows one valid design, not the only one.
4. Do the book-inspired exercises. If you own the book, read the cited chapter first.

## Files
| Chapter | File |
|---|---|
| 1 | [ch01_orientation.md](./ch01_orientation.md) |
| 2 | [ch02_python_engineering.md](./ch02_python_engineering.md) |
| 3 | [ch03_backend_task_apis.md](./ch03_backend_task_apis.md) |
| 4 | [ch04_working_with_llms.md](./ch04_working_with_llms.md) |
| 5 | [ch05_llm_to_agents_bridge.md](./ch05_llm_to_agents_bridge.md) |
| 6 | [ch06_tools_and_agent_loop.md](./ch06_tools_and_agent_loop.md) |
| 7 | [ch07_reflection_and_planning.md](./ch07_reflection_and_planning.md) |
| 8 | [ch08_frameworks.md](./ch08_frameworks.md) |
| 9 | [ch09_langgraph.md](./ch09_langgraph.md) |
| 10 | [ch10_multi_agent.md](./ch10_multi_agent.md) |
| 11 | [ch11_mcp_rag_context_memory.md](./ch11_mcp_rag_context_memory.md) |
| 12 | [ch12_base_framework.md](./ch12_base_framework.md) |
| 13 | [ch13_domain_analysis.md](./ch13_domain_analysis.md) |
| 13b | [ch13b_test_automation_briefing.md](./ch13b_test_automation_briefing.md) |
| 14 | [ch14_async_durable_jobs.md](./ch14_async_durable_jobs.md) |
| 15 | [ch15_deterministic_first.md](./ch15_deterministic_first.md) |
| 16 | [ch16_staged_pipelines_artifacts.md](./ch16_staged_pipelines_artifacts.md) |
| 17 | [ch17_generation_verification_loops.md](./ch17_generation_verification_loops.md) |
| 18 | [ch18_evidence_to_code.md](./ch18_evidence_to_code.md) |
| 19 | [ch19_supervisor_grounding.md](./ch19_supervisor_grounding.md) |
| 20 | [ch20_never_fail_pipeline.md](./ch20_never_fail_pipeline.md) |
| 21 | [ch21_security.md](./ch21_security.md) |
| 22 | [ch22_testing_evals.md](./ch22_testing_evals.md) |
| 23 | [ch23_observability_ops.md](./ch23_observability_ops.md) |

---

## Authoring format (course team)

The validator `python tools/validate_assessments.py` enforces this structure.

````markdown
# Chapter N Assessment: <Title>

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
<stem, may include a short ```python snippet>

- A) ...
- B) ...
- C) ...
- D) ...

## Part 2: Coding Word Problems

### P1. <Title>
**Difficulty:** Easy | Medium | Hard
<story paragraph>
**Requirements**
1. ...
**Example**
...
**Constraints / hints**
- ...

## Part 3: Book-Inspired Exercises

### E1. <Title>
**Inspired by:** <Author, *Book*, chapter/section>
<short exercise>

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | B | ... |

### P1 solution
```pseudocode
...
```
**Edge cases:** ... **Common mistakes:** ...

### E1 solution
...
````

### Rules
- **Accuracy over cleverness.** Every question must be answerable from the chapter's topics and resources. Avoid version-fragile trivia such as exact parameter names that change between library releases.
- **Exactly one defensible answer.** Distractors must be plausible but clearly wrong to someone who studied the chapter.
- **Balanced keys.** In a 20-question quiz, each letter is the correct answer 3–7 times.
- **No copyrighted text.** Book-inspired exercises are original; cite the book for further reading only.
- **Anonymity.** Refer to the case-study systems only by their aliases (PageGen, ScriptSupervisor, ApiForge). Never use internal names.
