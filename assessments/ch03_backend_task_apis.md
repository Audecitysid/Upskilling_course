# Chapter 3 Assessment: Backend Services and Task APIs

> Quiz ⏱ 25 min · pass mark 18/20 · answers at the end

## Part 1: Quiz

### Q1.
`POST /tasks` validates an upload, creates a task record, starts background work and responds immediately. Which status code fits, and why?

- A) `200 OK`, because the request succeeded
- B) `201 Created`, because the output file has been created
- C) `202 Accepted`, because the work has been accepted for processing but is not finished
- D) `204 No Content`, because there is no result yet

### Q2.
A client calls `GET /tasks/does-not-exist`. Which response is correct?

- A) `404 Not Found`
- B) `400 Bad Request`
- C) `409 Conflict`
- D) `200 OK` with `{"status": "unknown"}`

### Q3.
A client calls `GET /tasks/{id}/output` while the task is still `running`. In this chapter's contract, which status code is returned?

- A) `404 Not Found`
- B) `500 Internal Server Error`
- C) `202 Accepted`
- D) `409 Conflict`

### Q4.
A user uploads a 40 MB PDF to an endpoint whose limit is 10 MB. Which status code best describes the rejection?

- A) `400 Bad Request`
- B) `413 Content Too Large` (formerly "Payload Too Large")
- C) `415 Unsupported Media Type`
- D) `507 Insufficient Storage`

### Q5.
In a routes → service → repository → models design, where should the rule "a task's output can be downloaded only when its status is completed" live?

- A) In the route handler, next to the HTTP code
- B) In the service layer
- C) In the repository's SQL query
- D) In the database schema as a trigger

### Q6.
A teammate's route handler builds SQL strings and decides whether a task may be retried, all inline. What is the main cost of this design?

- A) Requests become slower because SQL is parsed twice
- B) The web framework can't serialize the response
- C) It makes CORS configuration impossible
- D) The retry rule can't be unit-tested without a web server and a real database, and changing the database means editing route code

### Q7.
What does a repository interface with a fake in-memory implementation let you do?

- A) Unit-test the service layer without a web framework or a real database
- B) Skip validation of uploads
- C) Run background jobs in a separate process
- D) Avoid writing any SQL in production

### Q8.
A Unit of Work wraps "mark task as running" and "insert the first stage record". The second write fails. What does the Unit of Work guarantee?

- A) The first write is kept and the second is retried automatically
- B) Both writes are kept, and the error is logged
- C) Both changes are rolled back together, so the database never shows a half-applied change
- D) The task is marked failed automatically

### Q9.
A teammate calls `create_engine(DATABASE_URL)` inside every request handler. What is the problem?

- A) It is required; engines can't be shared between requests
- B) It disables transactions
- C) Each engine creates its own connection pool, so connections are never reused and can pile up; create one engine per process and a session per unit of work
- D) It makes SQLAlchemy ignore the `DATABASE_URL`

### Q10.
The background worker keeps `progress` and `current_stage` in local variables and writes them to the database only when the job ends. What do users polling `GET /tasks/{id}` experience?

- A) The task shows no progress for the whole run and then jumps to completed; if the process dies mid-run, the stored state never reflects how far it got
- B) Accurate progress, because the API reads the worker's local variables
- C) A `409` on every poll
- D) Faster runs with no visible difference

### Q11.
The background job raises an unexpected `KeyError` in stage 3 and nothing catches it. With a thread-based worker, what does the client most likely see?

- A) `status = failed` with the `KeyError` message
- B) An HTTP `500` on the next poll
- C) The whole web server stops
- D) `status = running` forever, because the thread died before recording a final state

### Q12.
A teammate writes each upload to disk first, then checks its size and extension, deleting it if invalid. What is the problem?

- A) Python can't check the size of a file once it is on disk
- B) Hostile or oversized data reaches the disk before it is rejected; a crash or failed delete leaves it there, and large uploads can fill the disk
- C) The extension check becomes case-sensitive
- D) The task ID can't be generated until the file is deleted

### Q13.
Which check gives the **strongest** evidence that an uploaded file really is a PDF?

- A) The file's first bytes are `%PDF-`
- B) The file name ends with `.pdf`
- C) The client sent `Content-Type: application/pdf`
- D) The file is larger than zero bytes

### Q14.
Which statement about Server-Sent Events (SSE) is correct?

- A) SSE is bidirectional; the client sends messages on the same channel
- B) SSE requires upgrading the connection to the WebSocket protocol
- C) The server keeps an HTTP response open with `Content-Type: text/event-stream` and writes text events; the browser's `EventSource` reconnects automatically
- D) SSE sends binary frames only, so progress must be base64-encoded

### Q15.
You restrict CORS to `http://localhost:5173`. A teammate says, "Great, now nobody else can call our API." Why is that wrong?

- A) CORS only applies to `GET` requests
- B) CORS is enforced by browsers; scripts, `curl` and other servers ignore it, so the API still needs authentication
- C) CORS only applies to HTTPS origins
- D) The allow-list must also include `*` to take effect

### Q16.
The front end polls `GET /tasks/{id}` every 2 seconds. You add an `ETag` header to responses. When the client sends `If-None-Match` with the current tag and nothing has changed, what should the server return?

- A) `200 OK` with the full body
- B) `204 No Content`
- C) `412 Precondition Failed`
- D) `304 Not Modified` with no body

### Q17.
Which response body is the best `running` state for the status contract designed in this chapter?

- A) `{"state": "RUNNING", "pct": "50%"}`
- B) `{"status": "running", "progress": 50, "error": null, "download_url": "/tasks/42/output"}`
- C) `{"task_id": "42", "status": "running", "progress": 50, "current_stage": "extract", "created_at": "2026-12-07T10:00:00Z", "updated_at": "2026-12-07T10:00:12Z"}`
- D) `{"message": "Your task is about halfway done!"}`

### Q18.
Lab 3 runs jobs in a background thread inside the web process. The server is restarted while three tasks are running. What happens?

- A) The three jobs are lost, and their rows stay `running` unless something reconciles them; a durable queue (Chapter 14) fixes this
- B) The threads resume automatically after the restart
- C) The operating system saves the threads to disk and restores them
- D) The jobs finish, but their output is not zipped

### Q19.
Where should a 200 MB output ZIP be kept?

- A) In a `BLOB` column of the tasks table, so everything is in one place
- B) Base64-encoded inside the JSON status response
- C) In the web process's memory until the client downloads it
- D) In object storage (or a local folder in development), with only its reference stored in the task row

### Q20.
The upload handler saves files as `data/{task_id}/input/{filename}`, using the filename from the client unchanged. A user uploads a file named `../../app/main.py`. What is the risk?

- A) None; the operating system rejects names containing `..`
- B) Path traversal: the write can escape the task folder and overwrite application files; sanitize the name or generate one server-side
- C) The upload is stored twice
- D) The task ID becomes invalid

## Part 2: Coding Word Problems

### P1. Build a Task Status Log Replayer
**Difficulty:** Easy

Your task service writes every status change to an append-only log, but a bug in an old worker sometimes wrote illegal transitions (for example `completed → running`). Build a tool that replays the log, computes each task's true final state and lists every violation.

**Requirements**
1. Write `replay(events: list[tuple[str, str, int]]) -> tuple[dict[str, str], list[str]]`. Each event is `(task_id, status, timestamp)`.
2. Process events in timestamp order; for equal timestamps keep the original log order.
3. Legal transitions: *(none)* → `pending`; `pending` → `running` or `failed`; `running` → `completed` or `failed`. `completed` and `failed` are terminal.
4. An event that repeats the task's current status is a harmless duplicate: ignore it.
5. An illegal event is **not applied**; record a violation string `"{task_id}@{timestamp}: {current} -> {new}"`, using `none` when the task has no state yet.
6. Return the final status of every task that reached at least `pending`, and the violations in processing order.

**Example**
```
events = [
  ("t1", "pending", 1), ("t1", "running", 2), ("t2", "running", 3),
  ("t1", "completed", 9), ("t1", "running", 10), ("t2", "pending", 4),
  ("t1", "completed", 11),
]
replay(events) →
({"t1": "completed", "t2": "pending"},
 ["t2@3: none -> running", "t1@10: completed -> running"])
```
`t2@3` is illegal (no `pending` yet) and is **not applied**, so at `t=4` `t2` has no state and `none -> pending` is legal. `t1@11` repeats `completed` and is ignored.

**Constraints / hints**
- Store the allowed transitions as data (a dict of sets), not nested `if`s.
- `sorted(events, key=lambda e: e[2])` is stable, which gives you requirement 2 for free.
- Status values not in the state machine at all (e.g. `"paused"`) are violations too.

### P2. Build a Server-Sent Events Encoder and Parser
**Difficulty:** Medium

Your front end will receive task progress over SSE. You want a tiny, well-tested encoder for the server, plus a parser so your tests can read the stream back without a browser.

**Requirements**
1. Write `format_event(data, event: str | None = None, id: str | None = None) -> str`.
2. If `data` is not a `str`, serialize it with `json.dumps`. Split the data on `\n` and emit one `data: <line>` line per piece.
3. Emit `event: <name>` and `id: <id>` lines before the data lines when given. Raise `ValueError` if `event` or `id` contains `\n` or `\r` (otherwise a caller could inject extra fields).
4. Terminate every event with a blank line, so the result ends in `"\n\n"`.
5. Write `parse_stream(text: str) -> list[dict]` returning `{"event": name or "message", "id": id or None, "data": str}` for each event.
6. In the parser: split events on blank lines; ignore lines starting with `:` (comments/heartbeats); for `field: value`, remove a single space after the colon; join multiple `data` lines with `\n`; skip events that have no `data` lines.

**Example**
```
format_event({"progress": 40}, event="progress", id="7")
→ 'event: progress\nid: 7\ndata: {"progress": 40}\n\n'

format_event("line one\nline two")
→ 'data: line one\ndata: line two\n\n'

parse_stream(': heartbeat\n\n' + format_event({"progress": 40}, event="progress", id="7"))
→ [{"event": "progress", "id": "7", "data": '{"progress": 40}'}]
```

**Constraints / hints**
- Plain string handling only; no web framework needed.
- A heartbeat comment every ~15 seconds keeps proxies from closing an idle stream; your parser must tolerate it.
- Round-trip property: for any string `s` without `\r`, `parse_stream(format_event(s))[0]["data"] == s`.

### P3. Build a Safe CORS Origin Matcher
**Difficulty:** Medium

A previous incident shipped `allow_origins=["*"]`. Your team now wants an explicit allow-list that also supports preview deployments on subdomains, without the classic matching bugs.

**Requirements**
1. Write `cors_headers(origin: str | None, allowed: list[str]) -> dict[str, str]`.
2. Entries in `allowed` are either exact origins (`scheme://host[:port]`) or a subdomain wildcard such as `https://*.example.com`.
3. A wildcard matches one or more subdomain labels of the base domain with the same scheme and port; it does **not** match the base domain itself.
4. Compare scheme and host case-insensitively. The origin must be exactly `scheme://host[:port]`: anything with a path, query, user info or trailing slash is rejected.
5. The literal origin `null` is never allowed.
6. If `origin` is `None` (not a cross-origin browser request), return `{}`.
7. If allowed, return `{"Access-Control-Allow-Origin": <origin as received>, "Vary": "Origin"}`; otherwise return `{"Vary": "Origin"}`.

**Example**
```
allowed = ["http://localhost:5173", "https://*.example.com"]

"http://localhost:5173"        → allowed
"http://localhost:5174"        → not allowed (port)
"https://app.example.com"      → allowed
"https://a.b.example.com"      → allowed
"https://example.com"          → not allowed (base domain)
"https://example.com.evil.io"  → not allowed
"https://evilexample.com"      → not allowed
"http://app.example.com"       → not allowed (scheme)
"null"                         → not allowed
```

**Constraints / hints**
- Parse with `urllib.parse.urlsplit` and compare components, never raw string prefixes or suffixes.
- For wildcards, check `host.endswith("." + base)`; the leading dot is what stops `evilexample.com`.
- `Vary: Origin` tells caches that the response differs per origin; omit it and a cache can serve one origin's headers to another.

## Part 3: Book-Inspired Exercises

### E1. A Repository You Can Fake
**Inspired by:** Harry Percival & Bob Gregory, *Architecture Patterns with Python*, Chapter 2 "Repository Pattern"

Define an abstract `TaskRepository` with `add(task)`, `get(task_id)` and `list_by_status(status)`. Implement `FakeTaskRepository` backed by a dict. Then write a `TaskService.request_download(task_id)` that raises `TaskNotFound` or `TaskNotReady` and returns the output reference when completed. Write three unit tests using only the fake, and explain in two sentences what you would have to set up to write the same tests if the service talked to SQLAlchemy directly.

### E2. A Unit of Work for Stage Updates
**Inspired by:** Harry Percival & Bob Gregory, *Architecture Patterns with Python*, Chapter 6 "Unit of Work Pattern"

Write a `FakeUnitOfWork` context manager that exposes `tasks` (your fake repository) and a `committed` flag. It must roll back (discard pending changes) when the block exits without an explicit `commit()`, **and** when the block raises. Write a service function `advance_stage(uow, task_id, stage)` that updates progress and appends a stage record inside one unit of work. Test that a failure after the first change leaves the repository unchanged.

### E3. The Lost Progress Update
**Inspired by:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 7 "Transactions" (section on preventing lost updates)

Two workers process different stages of the same task, and each does: read the task row, compute a new `stages_done` list, write the row back. Draw a timeline that loses one stage. Then propose two fixes in SQL terms: (a) an atomic update that doesn't need a read, and (b) optimistic concurrency with a `version` column (compare-and-set). For (b), write the `UPDATE … WHERE …` statement and say what the worker does when zero rows are updated.

### E4. Where Can the Task Service Hang?
**Inspired by:** Michael T. Nygard, *Release It!* (2nd ed.), Chapter 5 "Stability Patterns" (Timeouts, Fail Fast)

List every place in your Lab 3 service that can wait forever or fail late: database calls, object-storage uploads, the future LLM call, the SSE stream, the client download. For each, give (a) the timeout you would set and why, and (b) one **fail-fast** check you could do before starting the background job so that a doomed task is rejected in the `POST` instead of failing ten minutes later.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | C | `202 Accepted` means the request was accepted for processing that hasn't completed, which is exactly the submit-then-poll pattern. `201` would claim the resource or result already exists. |
| 2 | A | An unknown resource ID is `404`. `400` is for malformed requests, and `200` with a fake status hides the client's mistake. |
| 3 | D | The task exists, but its current state conflicts with the request, so the lab contract uses `409`. `404` would wrongly say the task doesn't exist. |
| 4 | B | `413` is the status for a request body larger than the server will accept; `415` is for a wrong media type. Plain `400` is less precise. |
| 5 | B | This is a business rule, so it belongs in the service layer, where it can be tested without HTTP or a database. Routes translate the resulting error into `409`. |
| 6 | D | Mixing HTTP, SQL and business rules couples everything, so the rule can't be tested in isolation and a storage change ripples into routes. Performance and CORS are unaffected. |
| 7 | A | Depending on an abstract repository lets tests substitute a fake, so service tests run fast with no framework or database. Production still uses a real implementation. |
| 8 | C | A Unit of Work makes a group of changes atomic: commit all or roll back all. It doesn't retry or change task status by itself. |
| 9 | C | The engine owns the connection pool and is meant to be created once per process and shared. Sessions are the short-lived, per-unit-of-work objects. |
| 10 | A | Pollers read the database, so they see nothing until the end, and a crash loses all progress information. Rubric L2 requires persisting each transition before the next stage. |
| 11 | D | An uncaught exception ends the thread silently from the client's point of view; nothing records `failed`. Wrap the job so every failure ends in `status=failed` with an error (rubric L4). |
| 12 | B | Validation must happen before anything is written (rubric L3); otherwise hostile or oversized data is stored, at least temporarily, and cleanup can fail. |
| 13 | A | The extension and `Content-Type` are chosen by the client and trivially faked; the magic bytes come from the content itself. It still isn't proof of a well-formed PDF, but it is the strongest of the four. |
| 14 | C | SSE is a one-way, text-based stream over a normal HTTP response, and `EventSource` reconnects automatically. WebSockets are the bidirectional alternative. |
| 15 | B | CORS tells browsers which origins may read responses; it doesn't stop non-browser clients. Access control requires authentication and authorization on the server. |
| 16 | D | A matching `If-None-Match` means the client's copy is current, so the server returns `304 Not Modified` with no body, saving bandwidth on every unchanged poll. |
| 17 | C | It uses stable lower-case field names, numeric progress, the current stage and explicit timestamps. Option B advertises a download link and an `error` field while the task is still running. |
| 18 | A | Threads live in the process's memory, so a restart kills them and nothing updates their rows. Durable queues and reconciliation come in Chapter 14. |
| 19 | D | Large artifacts belong in object storage, with only references in the database; BLOB columns, base64 JSON and process memory all scale badly. |
| 20 | B | A client-controlled name with `..` can traverse out of the task folder; the OS happily resolves `..`. Sanitize the name (keep the last component) or generate the stored name server-side. |

### P1 solution
```pseudocode
ALLOWED = { "none": {"pending"},
            "pending": {"running", "failed"},
            "running": {"completed", "failed"},
            "completed": {}, "failed": {} }

function replay(events):
    state = {}                      # task_id -> status
    violations = []
    for (task_id, new, ts) in stable_sort(events, key=timestamp):
        current = state.get(task_id, "none")
        if new == current: continue                     # harmless duplicate
        if new in ALLOWED.get(current, {}):
            state[task_id] = new
        else:
            violations.append(task_id + "@" + ts + ": " + current + " -> " + new)
    return state, violations
```
**Edge cases:** an empty log; unknown statuses such as `paused`; a task whose only events are illegal (never appears in the result); equal timestamps; a duplicate terminal event. **Common mistakes:** applying illegal events anyway; flagging duplicates as violations; sorting with a non-stable method or by a tuple that reorders equal timestamps; returning tasks whose state is still `none`.

### P2 solution
```pseudocode
function format_event(data, event=None, id=None):
    for value in (event, id):
        if value is not None and ("\n" in value or "\r" in value):
            raise ValueError("field values must be single-line")
    text = data if data is str else json.dumps(data)
    lines = []
    if event is not None: lines.append("event: " + event)
    if id is not None:    lines.append("id: " + id)
    for piece in text.split("\n"): lines.append("data: " + piece)
    return join(lines, "\n") + "\n\n"

function parse_stream(text):
    events = []
    for block in text.split("\n\n"):
        name = None; eid = None; data_lines = []
        for line in block.split("\n"):
            if line == "" or line.startswith(":"): continue
            field, sep, value = line.partition(":")
            if sep == "": value = ""             # a bare field name has an empty value
            if value.startswith(" "): value = value[1:]
            if field == "data":  data_lines.append(value)
            elif field == "event": name = value
            elif field == "id":    eid = value
            # unknown fields (e.g. retry) are ignored
        if data_lines:
            events.append({"event": name or "message", "id": eid, "data": join(data_lines, "\n")})
    return events
```
**Edge cases:** empty data (`format_event("")` gives `data: \n\n` and parses back to `""`); data containing a blank line (each piece gets its own `data:` prefix, so the stream stays valid); trailing heartbeats; a value that itself starts with a space (only one space is removed). **Common mistakes:** writing multi-line data in a single `data:` line, which ends the event early; forgetting the blank line terminator, so the browser never dispatches the event; allowing newlines in `event`/`id`; stripping all leading whitespace instead of one space.

### P3 solution
```pseudocode
function parse_origin(text):
    parts = urlsplit(text)
    if parts.scheme not in {"http", "https"} or parts.hostname is None: return None
    if parts.path or parts.query or parts.fragment or parts.username or parts.password: return None
    return (parts.scheme.lower(), parts.hostname.lower(), parts.port)   # port may be None

function cors_headers(origin, allowed):
    if origin is None: return {}
    vary = {"Vary": "Origin"}
    if origin == "null": return vary
    o = parse_origin(origin)
    if o is None: return vary
    for entry in allowed:
        if "*." in entry:
            scheme, rest = entry.split("://", 1)
            base_host, _, base_port = rest[2:].partition(":")     # drop "*."
            port = int(base_port) if base_port else None
            if o.scheme == scheme.lower() and o.port == port
               and o.host.endswith("." + base_host.lower()):
                return {"Access-Control-Allow-Origin": origin} + vary
        else:
            if parse_origin(entry) == o:
                return {"Access-Control-Allow-Origin": origin} + vary
    return vary
```
**Edge cases:** `https://example.com/` (trailing slash, rejected as a path); an explicit default port such as `:443` (doesn't match an entry without a port under this exact-match rule — document it); upper-case hosts; IPv6 literals; a malformed port, which makes `urlsplit(...).port` raise `ValueError` (catch it and treat as not allowed). **Common mistakes:** `origin.startswith(entry)` or `endswith("example.com")`, which accept `example.com.evil.io` or `evilexample.com`; echoing the origin without checking it (equivalent to `*` but worse, because it also works with credentials); allowing `null`; omitting `Vary: Origin`.

### E1 solution
The abstract class declares the three methods; the fake stores tasks in a dict keyed by ID and filters by status in `list_by_status`. `request_download` does `task = repo.get(id)`; `None` raises `TaskNotFound`; `task.status != "completed"` raises `TaskNotReady`; otherwise it returns `task.output_ref`. Tests: unknown ID, a running task, a completed task. Without the repository you would need a database engine, schema creation, session handling and cleanup between tests just to check a three-line rule, and those tests would be slower and more brittle.

### E2 solution
`__enter__` snapshots the repository state (for a dict-backed fake, a deep copy) and returns `self`. `commit()` sets `committed = True` and discards the snapshot. `__exit__` restores the snapshot when `commit()` wasn't called or an exception occurred, and returns `False` so exceptions propagate. `advance_stage` does `with uow: task = uow.tasks.get(id); task.progress = …; uow.tasks.add_stage(...); uow.commit()`. The test makes `add_stage` raise, asserts the exception propagates, and checks that `progress` is unchanged. Key point: rollback is the **default**; committing is explicit.

### E3 solution
Timeline: W1 reads `[1,2]`; W2 reads `[1,2]`; W1 writes `[1,2,3]`; W2 writes `[1,2,4]`, so stage 3 is lost. (a) Make the database do the read-modify-write atomically, for example insert one row per completed stage into a `task_stages` table, or `UPDATE tasks SET stages_done = stages_done + 1 WHERE id = :id` for a counter. (b) `UPDATE tasks SET stages_done = :new, version = version + 1 WHERE id = :id AND version = :read_version`. If zero rows are updated, someone else changed the row: re-read, recompute and retry (with a small limit), or report a conflict.

### E4 solution
A good answer covers: database calls (a connection/statement timeout of a few seconds — the pool should not wait forever for a connection); object-storage uploads (a per-request timeout plus a bounded retry); the LLM call (a timeout near the provider's typical worst case, e.g. 60–120 s, then fall back); the SSE stream (heartbeats and a server-side maximum stream duration); the download (stream in chunks so a slow client doesn't hold the whole file in memory). Fail-fast checks in `POST`: validate type and size before storing; check that the required configuration (model provider, storage credentials) is present; check free disk space or storage reachability; reject when the worker queue is already full instead of accepting work you can't start.
