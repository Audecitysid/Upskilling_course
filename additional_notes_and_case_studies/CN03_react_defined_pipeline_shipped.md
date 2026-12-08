# CN03: We Defined a ReAct Agent but Shipped a Fixed Tool Pipeline

**Chapters:** 6, 18 · **Type:** Design decision

## Situation
PageGen was first designed as a classic ReAct agent with these tools:
- `plan_page`;
- `generate_class`;
- `verify_class`;
- `fix_class`;
- `save_file`.

The agent decided which tool to call next.

## What happened
In production the team kept the agent and tool definitions but **called the tools directly, in a fixed order**:

```
clean → chunk → (plan if chunk ≥ 20 KB) → generate → [deterministic repair → verify → LLM fix] × ≤3 → save
```

## Why
| ReAct agent | Fixed pipeline calling the same tools |
|---|---|
| The order of steps varied from run to run | Same order every time; reproducible |
| Sometimes skipped verification ("looks good to me") | Verification can't be skipped |
| Extra LLM calls just to decide the next step | No routing calls; cheaper and faster |
| Hard to time, trace and test | Each step is timed, logged and testable |
| Flexible on novel inputs | Less flexible; new cases need new code |

The task had a **known, stable procedure**. Autonomy brought cost and variance without adding value.

## Takeaways
- Define tools anyway: they are good module boundaries, and you can reuse them in an agent later.
- Use an agent loop when **the next step truly depends on what you observe** and you can't write it down in advance.
- This matches the advice to "start with the simplest thing" ("Building Effective Agents") and the 12-Factor Agents principle "own your control flow".

## Discussion
- Name one situation in PageGen where a real agent loop *would* be justified. (Hint: an unknown page type that needs exploratory browsing.)
