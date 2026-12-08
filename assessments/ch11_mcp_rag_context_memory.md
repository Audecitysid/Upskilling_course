# Chapter 11 Assessment: MCP, Retrieval, Context Engineering and Memory

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
Which description of MCP's architecture is correct?

- A) The server embeds the LLM and calls the host's tools.
- B) Every tool must be compiled into the host application.
- C) Clients and servers both run inside the model provider's cloud.
- D) A host application (such as an IDE or agent app) runs clients, and each client connects to an MCP server that exposes capabilities.

### Q2.
A server wants to expose the read-only contents of a project's `README.md` so the application can put it into the model's context. Which MCP primitive fits best?

- A) A tool.
- B) A resource.
- C) A prompt.
- D) A transport.

### Q3.
Which MCP primitive is meant for a reusable, parameterised message template that a user or application can pick, such as "review this diff for security issues"?

- A) A prompt.
- B) A resource.
- C) A tool.
- D) A sampling request.

### Q4.
You are connecting an agent to (1) a small helper process on the same machine and (2) a shared service run by another team. Which transports are the natural fit?

- A) HTTP for the local helper; stdio for the remote service.
- B) stdio for both.
- C) stdio for the local subprocess; HTTP for the remote service.
- D) Neither; MCP only works through a message queue.

### Q5.
A compile tool takes 2–8 minutes. What is the recommended shape for exposing it to agents?

- A) One blocking call that holds the connection until the build finishes.
- B) Ask the LLM to guess the compile result to save time.
- C) Run the build inside the prompt as a code block.
- D) `submit` returns a job id; the client polls `status` with backoff and then fetches `result`, with an overall timeout.

### Q6.
The remote build server's transport fails and returns no diagnostics at all. According to CN05, what should the pipeline do?

- A) Stop and report an infrastructure error; do not start an LLM repair, because there are no code errors to repair.
- B) Start the LLM repair loop with an empty error list.
- C) Treat the build as successful.
- D) Retry forever until diagnostics appear.

### Q7.
Your verifier MCP server reads its auth token from an environment variable. What does **fail closed** mean here?

- A) If the token is missing, the server runs without authentication so developers are not blocked.
- B) If the token is missing, the server refuses to start (or rejects every call) rather than running unprotected.
- C) If the token is missing, the server falls back to a default token stored in the code.
- D) The server closes each connection after one call.

### Q8.
A tool accepts `project_path` and must only allow paths inside `ALLOWED_ROOT`. Which check is correct?

- A) `if project_path.startswith(ALLOWED_ROOT): allow`
- B) `if ".." not in project_path: allow`
- C) Resolve both paths to absolute, normalised real paths (following symlinks), then allow only if the resolved path is inside the resolved root.
- D) Allow any path the LLM produced, because the model was told to stay inside the root.

### Q9.
Which order matches the basic RAG pipeline?

- A) Embed the query → generate the answer → chunk documents → retrieve.
- B) Retrieve → chunk → embed → store → generate.
- C) Generate an answer → search for citations that support it.
- D) Chunk documents → embed chunks → store in an index → retrieve top-k for a query → generate an answer with citations.

### Q10.
Here, recall@5 means "the fraction of queries for which at least one relevant chunk appears in the top 5 results". On 20 test queries, a relevant chunk appears in the top 5 for 14 of them. What is recall@5?

- A) 0.70
- B) 0.14
- C) 0.30
- D) 0.25

### Q11.
Your RAG assistant gives wrong answers. You measure recall@5 = 0.35 on a labelled query set. What should you work on first?

- A) The answer-generation prompt, because the model is ignoring good context.
- B) Retrieval (chunking, embeddings, query handling), because the right content usually never reaches the model.
- C) Switching to a larger generator model.
- D) Increasing the generator temperature.

### Q12.
An agent's conversation is getting long, so you replace the oldest 30 turns with a short summary. Which context-engineering strategy is this?

- A) Write.
- B) Select.
- C) Compress.
- D) Isolate.

### Q13.
You give a deep-research sub-task to a sub-agent with its own fresh context window, and the main agent receives only the sub-agent's short report. Which strategy is this?

- A) Write.
- B) Select.
- C) Compress.
- D) Isolate.

### Q14.
An agent saves its plan and intermediate findings to a scratchpad file outside the context window, and reads them back later. Which strategy is this?

- A) Write.
- B) Select.
- C) Compress.
- D) Isolate.

### Q15.
A planner must call methods on 60 existing page-object classes using their exact names. Which grounding approach fits best?

- A) Embed all the source files and retrieve the top 5 chunks.
- B) Build a deterministic index from the AST (classes, methods, signatures) and let the planner look up exact names, with a validator on the plan.
- C) Paste all 60 source files into the prompt.
- D) Ask the LLM to recall the method names from training data.

### Q16.
While building the AST index, the parser fails on 3 of 60 files. What should the index builder do?

- A) Skip them silently; the planner will cope.
- B) Ask an LLM to guess the missing methods and add them to the index.
- C) Report the failures loudly (warnings or a gate), because a silent hole in the index later shows up as confusing "missing method" errors.
- D) Delete the 3 files from the project.

### Q17.
A planner using raw source in its prompt produces a call to `clickSubmitButton`, but the real method is `clickBtnSubmit`. What is the most effective fix?

- A) Increase the temperature so the model explores more names.
- B) Add "do not invent methods" to the prompt and change nothing else.
- C) Retrieve more raw source chunks so the model sees more code.
- D) Plan against an exact index and validate every planned target against it, sending only mismatches back in a corrective retry.

### Q18.
Which statement about agent memory is correct?

- A) Short-term memory is the current conversation or graph state; long-term memory is stored outside the model and retrieved when needed.
- B) Long-term memory is the model's weights, updated after each conversation.
- C) Short-term memory survives across sessions; long-term memory is cleared after each step.
- D) An agent with a large context window needs no memory design.

### Q19.
An agent stores "how to fix the recurring dependency-version build error in this repo" so it can apply the same fix next time. Which kind of long-term memory is this?

- A) Episodic memory: a record of one specific past event.
- B) Procedural memory: a learned way of doing something.
- C) Semantic memory: a general fact about the world.
- D) Short-term memory.

### Q20.
Why does the verifier server enforce an **output-size cap** on job results?

- A) MCP forbids responses larger than one kilobyte.
- B) Large outputs make the build itself slower.
- C) A huge log would flood the agent's context window and cost, so the server should return parsed, bounded diagnostics instead.
- D) The cap makes it impossible for the job to fail.

## Part 2: Coding Word Problems

### P1. Pack the Context Window
**Difficulty:** Medium
Your agent keeps hitting the context limit. Each turn it has many candidate snippets (instructions, memory notes, retrieved chunks, tool results), and someone has to decide what goes in. You will write that "select and compress" step.

**Requirements**
1. Input: `candidates` = list of `{"id", "kind", "text", "score", "pinned": bool}`, and `budget_tokens: int`. Count tokens as `len(text.split())` (a stand-in for a real tokenizer).
2. Pinned items (such as system instructions) are always included first. If pinned items alone exceed the budget, raise `ContextOverflow`.
3. Fill the remaining budget with unpinned items in descending `score` order (ties: shorter first, then `id`).
4. If the next item does not fit but at least 40 tokens remain, include a **compressed** version: its first `remaining - 1` words followed by `"…"`, marked `compressed: true`. Then stop.
5. Output the selected items in their **original input order** (not score order), plus a report `{"used_tokens", "dropped_ids", "compressed_ids"}`.
6. Never include the same `id` twice; if duplicates exist in the input, keep the higher-scored one.

**Example**
```
budget 100; pinned "system" (30 words); unpinned a (score .9, 50 words), b (.8, 60 words), c (.2, 10 words)
-> system + a = 80 tokens; b does not fit and only 20 tokens remain (< 40), so it is not compressed;
   selection stops at the first misfit, so c is dropped too.
-> used 80, dropped ["b", "c"], compressed []

same input with budget 130:
-> system + a = 80; b does not fit, 50 remain (>= 40) -> b compressed to 49 words + "…"; stop.
-> used 130, dropped ["c"], compressed ["b"]
```

**Constraints / hints**
- Write the selection as a pure function; tests should cover the overflow, compression and duplicate rules.
- Stopping at the first misfit is deliberate: it keeps the most relevant content contiguous and the behaviour predictable.

### P2. Measure Your Retriever
**Difficulty:** Medium
Before you blame the generator, you need numbers for retrieval. Build a tiny retriever and an evaluator, with no embedding model.

**Requirements**
1. `chunk(doc_id, text, size=50, overlap=10) -> list[{"chunk_id", "doc_id", "text"}]`: split by words into windows of `size` words that overlap by `overlap` words. `chunk_id` is `f"{doc_id}#{i}"`.
2. `retrieve(query, chunks, k) -> list[chunk_id]`: score each chunk by the number of distinct lowercase query words (excluding a small stop-word list) that appear in it; break ties by `chunk_id`. Return the top `k`.
3. `evaluate(queries, chunks, k)` where each query has `{"q", "relevant_docs": set[str]}`. A retrieved chunk is relevant if its `doc_id` is in `relevant_docs`.
4. Report per query: `recall@k = |relevant docs found in top k| / |relevant_docs|`, and the reciprocal rank of the first relevant chunk (0 if none). Report the mean of each.
5. Print the three worst queries by recall, with their top-k chunk ids, so you can inspect failures.
6. Validate inputs: `overlap < size`, `k >= 1`, and every query has at least one relevant doc.

**Example**
```
docs: d1 "The Eiffel Tower is in Paris ...", d2 "Mount Fuji is in Japan ..."
query "where is the eiffel tower" relevant {d1}
top-3: ["d1#0", "d2#0", ...] -> recall@3 = 1.0, RR = 1.0
```

**Constraints / hints**
- Count *documents* found, not chunks, so overlapping chunks from one doc do not inflate recall.
- A document shorter than `size` produces one chunk; the last window may be shorter.
- Keep the retriever behind a function interface so you can swap in embeddings later and reuse the evaluator.

### P3. The Patient Poller
**Difficulty:** Hard
Your agent calls a remote verifier that follows submit → status → result. The network is flaky. Write the client that waits correctly and never confuses an infrastructure failure with a code failure.

**Requirements**
1. The server is a fake object with `submit(payload) -> job_id`, `status(job_id) -> "queued" | "running" | "done" | "error"` and `result(job_id) -> {"ok": bool, "diagnostics": [...]}`. Any of these may raise `TransientError`.
2. `verify(server, payload, clock, poll_s=15, max_backoff_s=60, max_transient=6, timeout_s=600) -> dict`. `clock` provides `now()` and `sleep(s)` so tests run instantly.
3. Poll every `poll_s` seconds. After a transient error, double the wait (capped at `max_backoff_s`); reset to `poll_s` after a successful call.
4. Give up with `{"kind": "infra", "reason": "transient_errors"}` after `max_transient` **consecutive** transient errors, and with `{"kind": "infra", "reason": "timeout"}` when `timeout_s` elapses.
5. If `status` returns `"error"` (the server failed to run the job), return `{"kind": "infra", "reason": "job_error"}`.
6. On `"done"`, return `{"kind": "result", "ok": ..., "diagnostics": [...]}` with diagnostics deduplicated by `(file, line, message)`.
7. The caller must be able to tell, from `kind` alone, whether a repair loop is appropriate.

**Example**
```
submit -> "j1"; status: running, Transient, Transient, running, done; result ok=False with 3 diagnostics (1 duplicate)
waits: 15, 30, 60, 15, ... -> {"kind": "result", "ok": False, "diagnostics": [2 unique]}
```

**Constraints / hints**
- Wrap `submit` and `result` in the same transient-retry logic as `status`.
- Test the timeout with a fake clock that advances only in `sleep`.
- Infrastructure failures must never be passed to an LLM repair step.

## Part 3: Book-Inspired Exercises

### E1. Exact Words Versus Meaning
**Inspired by:** Jay Alammar and Maarten Grootendorst, *Hands-On Large Language Models*, Chapter 8 "Semantic Search and Retrieval-Augmented Generation"
Your users search a code-help knowledge base with queries like "TinyDB `upsert` example" and "how do I update only some fields?". Explain why dense (embedding) search may do well on the second and badly on the first. Design a hybrid retrieval scheme, and a 10-query evaluation that would show whether the hybrid beats each method alone.

### E2. Choosing a Chunk Size With Evidence
**Inspired by:** Chip Huyen, *AI Engineering*, Chapter 6 "RAG and Agents" (retrieval and chunking)
You must pick a chunk size for a manual of 300 pages. Design an experiment with three chunk sizes and one overlap setting: list what you hold constant, what you measure (at least recall@k and prompt tokens per answer), and how you would decide if a smaller chunk wins on recall but loses on answer quality.

### E3. Keeping the Index Honest
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 3 "Storage and Retrieval" (indexes and their trade-offs)
An AST index speeds up planning, but the code it describes keeps changing. Describe what goes wrong when the index is stale, and design an update strategy using per-file content hashes: when to rebuild, what to rebuild, and how the planner learns that the index might be out of date.

### E4. What to Remember, What to Forget
**Inspired by:** Antonio Gulli, *Agentic Design Patterns*, chapter "Memory Management"
A support agent stores long-term memories about users. Write a memory policy with four rules: what is written (and what never is, e.g. secrets), when it is read, how conflicting memories are resolved, and when memories expire. Give one test case per rule.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | D | A host runs MCP clients, each connected to a server that exposes tools, resources and prompts. |
| 2 | B | Read-only data provided as context is a resource. |
| 3 | A | Prompts are reusable, parameterised templates exposed by a server. |
| 4 | C | stdio suits a local subprocess; HTTP suits a remote service. |
| 5 | D | Long-running tools use submit → poll (with backoff) → result, with an overall timeout. |
| 6 | A | Transport failures are infrastructure errors; only real code errors go into repair (CN05). |
| 7 | B | Fail closed means a missing token stops the server instead of running it unprotected. |
| 8 | C | Only resolved, normalised paths can be compared safely; prefix and `..` checks are bypassable. |
| 9 | D | Chunk, embed, store, retrieve top-k, then generate with citations. |
| 10 | A | 14 of the 20 queries have a relevant chunk in the top 5, so recall@5 = 14 / 20 = 0.70. |
| 11 | B | With low recall the right content rarely reaches the model, so fix retrieval first. |
| 12 | C | Summarising and trimming old turns is compression. |
| 13 | D | Running a sub-task in a separate context window is isolation. |
| 14 | A | Saving notes outside the context window is the write strategy. |
| 15 | B | Exact names need an exact index; it is cheap and avoids near-miss hallucinations. |
| 16 | C | Parser failures must be loud; a silent gap creates "missing method" noise later (CN12). |
| 17 | D | Validating against an index catches invented names and gives targeted corrective retries (ALG14). |
| 18 | A | Short-term memory is the current state; long-term memory is stored outside and retrieved. |
| 19 | B | A learned way of doing something is procedural memory. |
| 20 | C | Bounded, parsed output protects the agent's context window and cost. |

### P1 solution
```pseudocode
function pack(candidates, budget):
    tokens = item -> len(item.text.split())
    best = {}                                     # dedupe by id, keep higher score
    for c in candidates:
        if c.id not in best or c.score > best[c.id].score: best[c.id] = c
    items = list(best.values)
    pinned = [c for c in items if c.pinned]
    used = sum(tokens(c) for c in pinned)
    if used > budget: raise ContextOverflow
    chosen = set(ids of pinned); compressed = []
    rest = sort [c for c in items if not c.pinned] by (-score, tokens, id)
    stop_index = len(rest)
    for i, c in enumerate(rest):
        if used + tokens(c) <= budget:
            chosen.add(c.id); used += tokens(c)
        else:
            remaining = budget - used
            if remaining >= 40:
                c.text = first (remaining - 1) words of c.text + " …"; c.compressed = true
                chosen.add(c.id); compressed.append(c.id); used += remaining
            stop_index = i; break
    dropped = [c.id for c in rest if c.id not in chosen]
    output = [c for c in candidates_in_original_order if c.id in chosen, first occurrence kept]
    return output, {used_tokens: used, dropped_ids: dropped, compressed_ids: compressed}
```
**Edge cases:** budget exactly equal to pinned tokens; an empty candidate list; duplicate ids where one copy is pinned (keep it pinned). **Common mistakes:** returning items in score order, which scrambles instructions and evidence; continuing after the first misfit and quietly mixing low-score items in; counting the `"…"` marker inconsistently so `used_tokens` exceeds the budget.

### P2 solution
```pseudocode
function chunk(doc_id, text, size=50, overlap=10):
    assert overlap < size
    words = text.split(); step = size - overlap; out = []
    for i, start in enumerate(range(0, max(len(words) - overlap, 1), step)):
        out.append({chunk_id: doc_id + "#" + i, doc_id, text: join(words[start:start+size])})
    return out

function retrieve(query, chunks, k):
    q = set(lowercase words of query) - STOP
    scored = [(count(w in set(lowercase words of c.text)) for w in q), c.chunk_id) for c in chunks]
    sort scored by (-score, chunk_id)
    return [id for (_, id) in scored[:k]]

function evaluate(queries, chunks, k):
    doc_of = {c.chunk_id: c.doc_id for c in chunks}
    rows = []
    for q in queries:
        top = retrieve(q.q, chunks, k)
        found = set(doc_of[id] for id in top) ∩ q.relevant_docs
        recall = len(found) / len(q.relevant_docs)
        rr = 0
        for rank, id in enumerate(top, start=1):
            if doc_of[id] in q.relevant_docs: rr = 1 / rank; break
        rows.append({q, recall, rr, top})
    print 3 rows with lowest recall
    return {mean_recall: mean(recall), mrr: mean(rr), rows}
```
**Edge cases:** a query made only of stop words (all scores 0, ties broken by id, so the result is deterministic but meaningless; flag it); `k` larger than the number of chunks; a document of fewer words than the overlap. **Common mistakes:** counting relevant *chunks* rather than documents, so recall can exceed 1; a stride of `size` instead of `size - overlap`; producing an empty trailing chunk.

### P3 solution
```pseudocode
function call(fn, state):               # shared transient handling
    try: r = fn(); state.consecutive = 0; state.wait = poll_s; return OK(r)
    except TransientError:
        state.consecutive += 1
        if state.consecutive >= max_transient: return GIVE_UP
        state.wait = min(state.wait * 2, max_backoff_s); return RETRY

function verify(server, payload, clock, ...):
    start = clock.now(); state = {consecutive: 0, wait: poll_s}
    phase = submit
    loop:
        if clock.now() - start >= timeout_s: return {kind: infra, reason: "timeout"}
        if phase == submit:   r = call(() -> server.submit(payload), state); if OK: job = r; phase = poll; continue without sleeping
        elif phase == poll:   r = call(() -> server.status(job), state)
                              if OK and r == "error": return {kind: infra, reason: "job_error"}
                              if OK and r == "done": phase = fetch; continue without sleeping
        elif phase == fetch:  r = call(() -> server.result(job), state)
                              if OK: return {kind: result, ok: r.ok, diagnostics: dedupe(r.diagnostics by (file, line, message))}
        if r == GIVE_UP: return {kind: infra, reason: "transient_errors"}
        clock.sleep(state.wait)
```
**Edge cases:** the job finishes before the first poll; a transient error on `result` after `done` (retry the fetch, do not resubmit); `timeout_s` smaller than `poll_s`. **Common mistakes:** resetting the consecutive-error counter only on `status` calls; resubmitting the job after a transient error, which creates duplicate jobs; returning `ok: False` for infrastructure failures, which sends the pipeline into a pointless LLM repair.

### E1 solution
Dense search maps meaning, so the paraphrase "update only some fields" can match well, but a rare exact token like `upsert` may be blurred into general "update/insert" meaning and outranked. Hybrid: run a keyword (BM25-style) search and a dense search, merge with reciprocal-rank fusion or weighted scores, optionally boosting exact identifier matches. Evaluation: 10 labelled queries split between identifier-heavy and paraphrase queries; report recall@k for keyword-only, dense-only and hybrid on each group; the hybrid should match or beat the better method on both groups.

### E2 solution
Hold constant the embedding model, k, the query set with labelled relevant passages, the generator and its prompt. Vary chunk size (e.g. 200, 500, 1000 tokens) with fixed overlap. Measure recall@k, prompt tokens per answer, and answer correctness by a binary judge or exact-match checks. If small chunks win recall but lose answer quality, the chunks probably lack surrounding context; try retrieving small chunks but passing their parent section to the generator, and re-measure, deciding on answer quality per token rather than recall alone.

### E3 solution
A stale index lists methods that no longer exist or omits new ones, so plans fail validation or compile in confusing ways. Store `{file: sha256}` alongside the index; before planning, hash the current files, re-parse only changed or new files, delete entries for removed files, and write the updated index atomically. Record an index `built_at` and source fingerprint; if the planner sees a mismatch (or any file failed to parse), it emits a warning or refuses to plan, rather than trusting the index silently.

### E4 solution
Write: only stable, user-confirmed facts and preferences, never secrets, credentials or payment data (test: a message containing an API key produces no memory). Read: retrieve memories relevant to the current request, capped in number and tokens (test: an unrelated memory is not injected). Conflicts: the newer, user-stated fact wins, and the old one is marked superseded, not deleted silently (test: "I moved to Lyon" replaces "lives in Paris"). Expiry: time-sensitive memories have a TTL, and users can ask to forget (test: an expired memory is not returned; "forget my address" removes it).
