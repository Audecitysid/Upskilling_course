# CN04: One Platform, Many Architectures

**Chapter:** 10 · **Type:** Architecture survey

The same platform hosted about 12 agents. Each was built with the architecture its problem called for. These are the anonymized patterns:

| Agent (anonymized) | Architecture | Why this one |
|---|---|---|
| Knowledge assistant | **Supervisor → sensitivity gate → router → parallel source agents (fan-out) → synthesizer** | Questions may hit several knowledge sources; sensitive questions must be stopped early; sources run in parallel to cut latency |
| Concierge assistant | **Supervisor + specialist sub-agents** | Many unrelated user intents; each specialist stays small |
| Business-process assistant | **Graph with subgraphs** | Long multi-step flows; subgraphs keep each phase testable |
| Bug-fixing agent | **Planner → builder → fixer** (plan-and-execute + repair) | Fixing needs a plan, then build/verify cycles |
| ScriptSupervisor | **Router over a modern linear pipeline and a legacy repair graph** ([ALG13](./ALG13_supervisor_router.md)) | Safe migration: the new path is the default, the old path remains as a fallback |
| ApiForge | **18-stage linear pipeline with gates and a repair loop** ([CN13](./CN13_eighteen_stages_one_rule.md)) | A known procedure; auditability and never-fail delivery matter most |
| PageGen | **Fixed tool pipeline + evaluator–optimizer loop** ([CN03](./CN03_react_defined_pipeline_shipped.md)) | A stable procedure; quality comes from verify/fix |
| Document ingestion | **Background job pipeline** | Throughput and retries, not reasoning |

## Patterns that repeat
1. **Gates early** (sensitivity, safety). Refuse cheaply before doing expensive work.
2. **Fan-out only where the parts are independent** (knowledge sources, page chunks, page groups).
3. **Supervisors when intents vary; pipelines when the procedure is fixed.**
4. **Evaluator–optimizer wherever there is a deterministic verifier** (compiler, static checks).
5. **Hybrids are normal:** a LangGraph router at the top, plain Python pipelines inside.

## Discussion
- For each row, describe what would go wrong with the *opposite* choice (e.g., an autonomous agent for ApiForge).
