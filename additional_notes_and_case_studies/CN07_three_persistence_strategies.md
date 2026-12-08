# CN07: Three Agents, Three Persistence Strategies

**Chapter:** 14 · **Type:** Comparative case study

All three agents expose the same API shape (create task → poll status → download output). All three run work in an **in-process daemon thread**. Their persistence differs:

| | PageGen | ScriptSupervisor | ApiForge |
|---|---|---|---|
| Task status | **In-memory dict only** (a DB model and repository exist but aren't used on the live path) | **Database row is the source of truth**; parent/child task lineage | In-memory dict **plus** a database row (DB is authoritative) |
| Table | Own table (unused) | Own table | **Borrows ScriptSupervisor's table** because a storage cap blocked creating a new one |
| Crash recovery | None: status is lost on restart | Admin "mark orphan" endpoint: `processing` → `failed` (only from `processing`; any other state returns a conflict) | Active-task set plus a once-per-process sweep of stale intermediates |

## The "borrowed table" workaround (ApiForge)
- Rows are tagged with a fixed **description prefix** so the two agents' rows can be told apart.
- Fields that have no column are serialized as **JSON into a spare text column** (an errors column).
- An extra outcome field is stored in an existing status column.

It worked, and it shipped. The costs:
- every query must filter by the prefix;
- schema meaning is now implicit;
- the overflow JSON can't be queried efficiently;
- a future migration is needed.

## Failure modes of the shared design (daemon threads)
1. A **pod or process restart** kills running tasks. Their status stays "processing" forever unless something sweeps them.
2. **Multiple workers or replicas:** an in-memory status on replica A is invisible to a status request served by replica B.
3. **No back-pressure:** 50 uploads start 50 threads.
4. **No cancellation**, and no retry policy.

## What a better design looks like (Ch 14)
- A durable queue (Celery or RQ) or durable execution (Temporal / Durable Functions / LangGraph checkpointing).
- The DB as the only source of truth, with heartbeats and a sweeper.
- Explicit states: pending → running → completed / failed / **degraded**.
- Idempotent stages, so a resumed task can skip stages whose artifacts already exist ([ALG15](./ALG15_never_fail_pipeline_runtime.md)).

## Discussion
- "The pod restarts at minute 7." Write down what the user sees from each of the three agents.
- When is a borrowed-table workaround acceptable? What must you write down when you do it?
