# Part A: Foundations (Chapters 1–4)

> **How to read a chapter.** Each chapter follows the same path:
> - **Topics:** read and watch, in order.
> - **🛠 Workshop:** a guided build.
> - **🧪 Lab:** you build something on your own, then [self-assess](../guides/self_assessment_guide.md).
> - **🧩 Practice:** short exercises on public coding platforms, plus design problems.
> - **📝 Review:** a checklist of concepts.
> - **✅ Quiz.**
>
> Times (⏱) appear only on workshops and quizzes and are approximate. (P) marks a paid resource.

---

## Chapter 1: Orientation — What You Will Build and How

**Why this chapter matters.** Everyone has chatted with an LLM, but few engineers have built software in which an LLM *does work*: reading documents, calling tools, writing files and checking its own output. This chapter covers three things:
- what such systems are;
- the real system this course is modelled on;
- a working setup, so you can run code from Chapter 2 onwards.

**By the end you can:**
- explain in two sentences what a large language model (LLM) does and what it can't do on its own;
- describe the three real-world agents this course studies and the problem each one solves;
- run a Python script that talks to a hosted LLM **or** a free local model;
- follow the course workflow, including how to [self-assess](../guides/self_assessment_guide.md) your labs.

### Topics

#### 1.1 An engineer's intuition for LLMs
An LLM is a neural network trained to **predict the next token** (a word piece) given the text so far. Everything it "knows" is compressed into its weights during training. At run time it only sees what you put in its **context window**, the text of the current conversation. Because of that:
- it can't act in the world by itself;
- it has a knowledge cut-off;
- it remembers nothing between calls unless you send the history again;
- it sometimes produces fluent but false text, called **hallucination**.

Keep these four limits in mind. Every agent technique in this course exists to work around one of them.
- 📘 Video: 3Blue1Brown, *Large Language Models explained briefly* (8 min): https://www.youtube.com/watch?v=LPZh9BOjkQs
- 📘 Video: Andrej Karpathy, *[1hr Talk] Intro to Large Language Models*: https://www.youtube.com/watch?v=zjkBMFhNj_g
- 📘 Optional deep dive: Andrej Karpathy, *Deep Dive into LLMs like ChatGPT* (3.5 h; covers training, hallucinations and tool use): https://www.youtube.com/watch?v=7xTGNNLPyMI

#### 1.2 A first look at "agentic" systems (a preview)
An *agentic* system wraps an LLM in ordinary software that lets it:
- **use tools** (search, run code, call APIs);
- **work in steps** (plan, act, check);
- **improve its output** (critique and revise).

This chapter only gives you the vocabulary. Chapter 5 builds the full bridge from LLM to agent.
- 📘 Video: Andrew Ng, *What's next for AI agentic workflows* (Sequoia, 13 min): https://www.youtube.com/watch?v=sal78ACtGTc

#### 1.3 The case study: three agents that automated test engineering
This course is modelled on a real platform with three cooperating agents:
- one turns web pages into code;
- one turns spreadsheet test cases into a runnable test project;
- one turns a PDF API document and a spreadsheet into an API test suite.

You won't need test-automation skills. These systems are the running example of *how production agents are engineered*.
- 📂 [Case Note CN01: Why our team built agents for test automation](../additional_notes_and_case_studies/CN01_why_test_automation.md)

#### 1.4 How this course works
Every chapter uses the same blocks. You'll also self-assess labs using tests plus an LLM reviewer. Read the guide once now.
- 📘 [Self-Assessment Guide](../guides/self_assessment_guide.md)

#### 1.5 Environment setup
Install:
- **Python 3.12+**;
- **uv** (a fast project and package manager);
- **VS Code**;
- **Git**.

Then get model access in at least one of these ways:
- **Hosted, free tier:** a Google AI Studio (Gemini) API key or a Groq API key.
- **Local, free:** Ollama, with a small model such as `llama3.2` or `qwen` (check the library for current tags).
- **Paid, optional:** an OpenAI, Azure OpenAI or Anthropic key.

Keep keys in a `.env` file that is **never committed**.
- 📘 uv getting started: https://docs.astral.sh/uv/getting-started/
- 📘 Ollama: https://ollama.com/ (model library: https://ollama.com/library)
- 📘 Gemini API quickstart: https://ai.google.dev/gemini-api/docs/quickstart
- 📘 Groq quickstart: https://console.groq.com/docs/quickstart

### 🛠 Workshop
- **Hugging Face Agents Course, Unit 0 (onboarding) and the first section of Unit 1 ("What is an Agent?")**: https://huggingface.co/learn/agents-course. ⏱ ≈ 1 h
- **Microsoft *AI Agents for Beginners*, Lesson 01 (Intro to AI Agents and use cases)**: https://github.com/microsoft/ai-agents-for-beginners. ⏱ ≈ 45 min

### 🧪 Lab 1: "Hello, LLM" (a provider-agnostic CLI)

**Scenario.** Your team will use several model providers during the course. You need one small command-line tool that can talk to any of them, so every later lab can reuse it.

**You start with:** an empty folder.

**Tasks**
1. Create a uv project called `hello_llm`.
2. Write `hello_llm/cli.py` that:
   - takes a prompt and `--provider` (`ollama` | `gemini` | `groq` | `openai`) and `--model`;
   - reads API keys **only** from environment variables (load `.env` with `python-dotenv`);
   - prints the reply, the token usage (when the provider reports it) and the latency in milliseconds.
3. If the required key for a hosted provider is missing, exit with a clear one-line error, not a stack trace.
4. Add a `README.md` with setup steps and an example run for two providers.

**Expected deliverables**
```
hello_llm/
├─ pyproject.toml
├─ .env.example          # variable names only, no values
├─ .gitignore            # includes .env
├─ README.md
└─ hello_llm/cli.py
```
Example run:
```
$ uv run hello-llm "Say hi in 3 words" --provider ollama --model llama3.2
reply: Hi there, friend!
tokens: in=14 out=5   latency: 412 ms
```

**Acceptance criteria**
- [ ] Works with at least **two** providers, one of which is local or free-tier.
- [ ] No key appears anywhere in the code or git history; `.env` is ignored.
- [ ] A missing key gives a one-line error and a non-zero exit code.
- [ ] The README lets a classmate run it in under 5 minutes.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Provider selection is isolated in one function or class (adding a provider changes one place).`
- `L2. Secrets are read only from the environment; there are no default keys in code.`
- `L3. Errors from the provider (timeout, auth) are caught and reported clearly.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Exercism (Python) | Join the track and solve any 3 "learning exercises": https://exercism.org/tracks/python | Getting fluent with the CLI test workflow |
| Real Python | *Python & APIs: Reading Public Data* quiz: https://realpython.com/quizzes/python-api/ | Calling HTTP APIs from Python |

**Design problem 1.1: chatbot, workflow or agent?**
- **Scenario:** a QA team keeps 2,000 manual test cases in spreadsheets. They want each one turned into an automated test that compiles and runs in their existing framework.
- **Your task:** in at most 300 words, say whether you'd build (a) a chatbot, (b) a fixed multi-step workflow that uses an LLM in some steps, or (c) an autonomous agent that decides its own steps. Justify the choice using the four LLM limits from topic 1.1.
- **A good answer:**
  - names which limits matter (no actions, no memory, hallucination);
  - explains how the chosen design compensates for them;
  - says what a human must still check.

### 📝 Review
- [ ] I can state the four limits of a bare LLM.
- [ ] I can describe each of the three case-study agents in one sentence.
- [ ] I have at least one working model provider and my keys are not in git.
- [ ] I know the self-assessment steps.

### ✅ Quiz
- Hugging Face Agents Course, **Unit 1 Quick Quiz 1** (inside the course). ⏱ 10 min
- Google ML Crash Course, *LLMs: Test your knowledge*: https://developers.google.com/machine-learning/crash-course/llm/quiz. ⏱ 15 min
- Course assessment, Chapter 1: [quiz, coding problems and book exercises](../assessments/ch01_orientation.md), with answers at the end of the file (10 questions). ⏱ 15 min

---

## Chapter 2: Python Engineering for AI Services

**Why this chapter matters.** Agent code is mostly ordinary Python: data models, configuration, error handling, concurrency, files and JSON. The LLM call is one line. The reliability comes from everything around it. This chapter sharpens exactly the Python features that production agent code relies on.

**By the end you can:**
- model inputs and outputs with type hints and **Pydantic v2**, and load configuration safely from the environment;
- write **decorators** and **context managers** for cross-cutting concerns (timing, retries, best-effort fallbacks);
- choose between `threading`, `concurrent.futures` and `asyncio`, and protect shared state;
- handle files, ZIP uploads and JSON defensively.

**Builds on:** basic Python (functions, classes, modules).

### Topics

#### 2.1 Types and data models
Type hints document intent and let tools catch mistakes. In AI services, every boundary needs a precise shape: HTTP requests, LLM outputs, pipeline artifacts. **Pydantic v2** turns those shapes into runtime validation: bad data fails loudly at the edge instead of deep inside your pipeline. Learn `BaseModel`, field validators, nested models and `model_dump`/`model_validate`. Know when a plain `dataclass` or `TypedDict` is enough.
- 📘 Real Python, *Pydantic: Simplifying Data Validation in Python*: https://realpython.com/python-pydantic/
- 📘 Pydantic docs, "Models" and "Validators": https://docs.pydantic.dev/latest/

#### 2.2 Configuration and secrets (12-factor)
Configuration belongs in environment variables, not code, and secrets must never have defaults. Load the configuration once into a typed `Settings` object (e.g., `pydantic-settings`) and **fail fast at startup** when a required value is missing.
- 📘 The Twelve-Factor App, *Config*: https://12factor.net/config
- 📘 pydantic-settings: https://docs.pydantic.dev/latest/concepts/pydantic_settings/
- 📂 Why this matters in production: [CN14, Secrets in the source tree](../additional_notes_and_case_studies/CN14_secrets_in_source_tree.md) (rows 1–2)

#### 2.3 Logging and error-handling strategy
Use the `logging` module with levels and context (task id, stage name), never `print`. Decide deliberately per layer when to **raise**, when to **recover with a fallback** and when to **record and continue**. An exception that is swallowed silently is the most expensive bug in long-running pipelines.
- 📘 Python docs, *Logging HOWTO*: https://docs.python.org/3/howto/logging.html
- 📘 Real Python, *Python Exceptions: An Introduction*: https://realpython.com/python-exceptions/

#### 2.4 Decorators and context managers
A decorator wraps a function to add behaviour: timing, retries, or "best-effort: log the error and return a default". A context manager wraps a block (`with timer("stage"):`). Together they keep cross-cutting concerns out of business logic. Production pipelines use exactly these two tools to make every stage safe and measurable.
- 📘 Real Python, *Primer on Python Decorators*: https://realpython.com/primer-on-python-decorators/
- 📘 Video: ArjanCodes, *Building A Custom Context Manager In Python*: https://www.youtube.com/watch?v=14z_Tf3p2Mw
- 📘 Video playlist: Corey Schafer, *Python Advanced Topics* (decorators, decorators with arguments, generators): https://www.youtube.com/playlist?list=PLqe6ebGBfwQKPuYXh_6R8Rxxhf16Nj2Vg
- 📂 How a real pipeline uses them: [ALG15, Never-fail pipeline runtime](../additional_notes_and_case_studies/ALG15_never_fail_pipeline_runtime.md) (section 1, "Error shields")

#### 2.5 Concurrency for I/O-bound AI work
LLM calls are slow network I/O, so concurrency gives large speedups:
- **threads** or `ThreadPoolExecutor` for simple parallel calls;
- **asyncio** when you have many concurrent requests.

Shared mutable state (such as a dict of task statuses) needs a **lock**. The GIL doesn't make compound updates safe.
- 📘 Real Python, *Speed Up Your Python Program With Concurrency*: https://realpython.com/python-concurrency/
- 📘 Real Python, *Python Thread Safety: Using a Lock*: https://realpython.com/python-thread-lock/
- 📘 Real Python, *Async IO in Python: A Complete Walkthrough*: https://realpython.com/async-io-python/

#### 2.6 Files, archives and untrusted input
Agents ingest user uploads, so treat every path as hostile:
- resolve paths and make sure they stay inside the target directory;
- reject archive members that escape it ("zip slip");
- cap file sizes and file counts.
- 📘 Real Python, *Python's pathlib Module*: https://realpython.com/python-pathlib/
- 📘 OWASP, *File Upload Cheat Sheet*: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html

#### 2.7 JSON in the real world
`json.loads` either succeeds or raises an error. Real inputs (spreadsheet cells, LLM replies) contain fences, comments, single quotes and trailing commas. Learn to parse strictly first, then repair deterministically, and only then fall back.
- 📘 Real Python, *Working With JSON Data in Python*: https://realpython.com/python-json/
- 📂 [ALG04, Payload precedence ladder and deterministic JSON repair](../additional_notes_and_case_studies/ALG04_payload_precedence_ladder.md)

### 🛠 Workshop
- **freeCodeCamp Python certification**: the modules on classes and objects, error handling and data structures: https://www.freecodecamp.org/learn. ⏱ ≈ 4–6 h, depending on prior knowledge
- **Real Python, *An Intro to Threading in Python*** (follow along, typing the code): https://realpython.com/intro-to-python-threading/. ⏱ ≈ 1.5 h

### 🧪 Lab 2: "Resilience Kit" (utilities you'll reuse all course)

**Scenario.** Later chapters build pipelines where any step may fail, run slowly or receive hostile input. You'll write a small, well-tested utility package now and import it in every later lab.

**You start with:** the uv project from Lab 1 (or a new one called `resilience_kit`).

**Tasks**
1. `@best_effort(default=..., log=logger)`: on an exception, log it with the function name and return `default`. On success, return the result unchanged. Support both sync and async functions.
2. `stage_timer(name, sink: dict)`: a context manager that records elapsed seconds into `sink[name]`, even when the block raises an exception.
3. `safe_extract_zip(zip_path, dest, max_files=500, max_total_bytes=100_000_000)`. It must reject:
   - absolute paths;
   - `..` traversal;
   - more files than the limit;
   - more bytes than the limit.

   It returns the list of extracted paths.
4. `Settings`: a Pydantic settings model with `MODEL_PROVIDER` (required), `API_KEY` (a required secret string) and `TIMEOUT_S` (default 30). Instantiating it without the required variables must raise an error.
5. `TaskStore`: a thread-safe in-memory store with `create`, `update(task_id, **fields)` and `get`. 10 threads × 1,000 updates must lose **no** writes.
6. Write pytest tests for every item, including the failure paths.

**Expected deliverables**
```
resilience_kit/
├─ resilience_kit/{decorators.py, timing.py, archives.py, settings.py, store.py}
├─ tests/{test_decorators.py, test_timing.py, test_archives.py, test_settings.py, test_store.py}
└─ SELF_REVIEW.md
```

**Acceptance criteria**
- [ ] `pytest` passes; there are at least 15 tests, and at least 5 of them cover failure paths.
- [ ] A crafted ZIP containing `../evil.txt` is rejected and no file is written outside `dest`.
- [ ] The concurrency test passes in 20 consecutive runs (`pytest --count=20` with `pytest-repeat`).
- [ ] `ruff check .` reports no errors.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. best_effort preserves the wrapped function's name/docstring (functools.wraps) and supports async.`
- `L2. stage_timer records time in a finally block.`
- `L3. safe_extract_zip checks the resolved path of every member before writing it.`
- `L4. TaskStore guards every read-modify-write with the same lock.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| HackerRank | Standardize Mobile Number Using Decorators: https://www.hackerrank.com/challenges/standardize-mobile-number-using-decorators/problem | Decorators that transform input |
| HackerRank | Decorators 2 – Name Directory: https://www.hackerrank.com/challenges/decorators-2-name-directory/problem | Decorators that reformat output |
| Exercism | Error Handling: https://exercism.org/tracks/python/exercises/error-handling | Raising and handling custom errors |
| Exercism | Bank Account: https://exercism.org/tracks/python/exercises/bank-account | Locks and thread-safe state |
| Exercism | Parallel Letter Frequency: https://exercism.org/tracks/python/exercises/parallel-letter-frequency | Fan-out work across workers |
| Exercism | Phone Number: https://exercism.org/tracks/python/exercises/phone-number | Validating and cleaning messy input |
| Codewars | Valid Braces: https://www.codewars.com/kata/5277c8a221e209d3f6000b56 | The stack logic behind JSON repair |

**Design problem 2.1: the lost update**
- **Scenario:** a web service keeps task status in a module-level dict. A background thread sets `status = "running"` and then, later, `progress = 50`. At the same moment, a request handler reads the task to return its status. Users sometimes see `progress = 50` with `status = "pending"`.
- **Your task:**
  - explain step by step how this interleaving can happen;
  - write the smallest code change that makes reads and updates consistent;
  - say what this design still can't survive (hint: process restarts).
- **A good answer:**
  - shows the two threads' operations on a timeline;
  - uses one lock around the whole read and the whole update;
  - names persistence as the remaining gap (Chapter 14 solves it).

**Design problem 2.2: when to swallow an error**
- **Scenario:** a 10-step document pipeline. Step 3 (extract the title) sometimes throws an exception. Step 7 (write the output file) sometimes throws because the disk is full.
- **Your task:** for each step, choose *raise*, *fallback and continue*, or *record and stop*, and justify the choice.
- **A good answer:**
  - lets step 3 continue with a placeholder title and record a warning;
  - stops the run at step 7, because continuing would lose data silently.

### 📝 Review
- [ ] I can explain when to use Pydantic, `dataclass` or `TypedDict`.
- [ ] I can write a decorator with arguments that preserves function metadata.
- [ ] I know why a dict update in threads needs a lock.
- [ ] I can list four checks for safe ZIP extraction.

### ✅ Quiz
- Real Python, *Primer on Python Decorators* quiz: https://realpython.com/quizzes/decorators/. ⏱ 15 min
- Real Python, *Context Managers and the `with` Statement* quiz: https://realpython.com/quizzes/python-with-statement/. ⏱ 10 min
- Real Python, *Python Thread Safety: Using a Lock* quiz: https://realpython.com/quizzes/python-thread-lock/. ⏱ 10 min
- Real Python, *Working With JSON Data* quiz: https://realpython.com/quizzes/python-json/. ⏱ 10 min
- Course assessment, Chapter 2: [quiz, coding problems and book exercises](../assessments/ch02_python_engineering.md), with answers at the end of the file (20 questions, pass mark 18/20). ⏱ 25 min

---

## Chapter 3: Backend Services and Task APIs

**Why this chapter matters.** An agent that takes ten minutes can't answer an HTTP request directly. Production agents sit behind a **task API**: you submit work, poll its status and download the result. This chapter builds that service shell, which every later chapter plugs into.

**By the end you can:**
- build a layered web service (**routes → service → repository → models**) in Flask or FastAPI;
- accept and validate file uploads;
- implement the `create task → get status → download output` pattern with a background worker;
- persist task state with SQLAlchemy and store large artifacts in object storage;
- stream progress to a client and configure CORS safely.

**Builds on:** Chapter 2 (Pydantic, threading, safe file handling).

### Topics

#### 3.1 Web framework basics
Learn routing, request parsing, responses and application structure.
- **Flask** uses Blueprints to group routes.
- **FastAPI** uses routers plus Pydantic models for automatic validation and documentation.

Pick one for your labs; the concepts transfer.
- 📘 Flask docs, *Modular Applications with Blueprints*: https://flask.palletsprojects.com/en/stable/blueprints/
- 📘 FastAPI tutorial: https://fastapi.tiangolo.com/tutorial/
- 🛠 Miguel Grinberg, *The Flask Mega-Tutorial*: https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world-2024

#### 3.2 Layered architecture
Keep HTTP concerns in **routes**, business rules in a **service layer**, and storage behind a **repository** interface. You can then test business logic without a web server or database, and swap SQLite for SQL Server without touching the logic.
- 📘 Book (free online), *Architecture Patterns with Python* ("Cosmic Python"): Ch 2 *Repository Pattern* and Ch 4 *Service Layer*: https://www.cosmicpython.com/book/preface.html

#### 3.3 The task API pattern
Long jobs follow three endpoints:
- `POST /tasks` validates the input, stores it, creates a task record, starts background work and returns `202` with a `task_id`.
- `GET /tasks/{id}` returns the state (`pending → running → completed | failed`) and progress.
- `GET /tasks/{id}/output` returns the result once it is completed.

In this chapter the background work runs in a thread. Chapter 14 replaces it with a durable queue.
- 📘 FastAPI, *Background Tasks*: https://fastapi.tiangolo.com/tutorial/background-tasks/
- 📘 Video: *FastAPI Background Jobs from Base to Production with Celery, Redis & Docker* (Code Goat): https://www.youtube.com/watch?v=V9z13NUJDhs. Watch the first half now; the Celery half is for Chapter 14.

#### 3.4 Persistence: SQLAlchemy and transactions
Learn engines and connection pools, sessions, and committing or rolling back. A **Unit of Work** groups changes so they succeed or fail together.
- 📘 SQLAlchemy 2.0 *Unified Tutorial*: https://docs.sqlalchemy.org/en/20/tutorial/
- 📘 Cosmic Python, Ch 6 *Unit of Work*: https://www.cosmicpython.com/book/chapter_06_uow.html

#### 3.5 Object storage for artifacts
Uploads, intermediate files and output ZIPs don't belong in database rows. Store them in object storage (Azure Blob, S3, or a local folder in development) and keep only the references in the database.
- 📘 Azure Blob Storage Python quickstart: https://learn.microsoft.com/azure/storage/blobs/storage-quickstart-blobs-python

#### 3.6 Progress to the user, and CORS
Clients can poll, or receive pushed updates through **Server-Sent Events (SSE)**, which are simple and one-way. **CORS** controls which browser origins may call your API. `*` is convenient and dangerous.
- 📘 MDN, *Using server-sent events*: https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
- 📘 MDN, *Cross-Origin Resource Sharing (CORS)*: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS

### 🛠 Workshop
- **FastAPI official tutorial**: "First Steps" through "Request Files" and "Background Tasks": https://fastapi.tiangolo.com/tutorial/. ⏱ ≈ 3 h
- **Cosmic Python, Chapters 2 and 4**: type the code along with the book: https://www.cosmicpython.com/. ⏱ ≈ 3 h

### 🧪 Lab 3: "Task Service"

**Scenario.** Build the HTTP shell that will host your agents. For now, the "agent" is a fake job that sleeps and reports progress.

**You start with:** your `resilience_kit` from Lab 2.

**Tasks**
1. `POST /tasks`:
   - accepts a multipart upload (a `.txt`, `.csv` or `.pdf` file, ≤ 10 MB) plus an optional JSON `options` field;
   - stores the file under `data/{task_id}/input/`;
   - creates a DB row with `status = pending`;
   - starts a background job;
   - returns `202 {"task_id": ...}`.
2. The background job runs 5 "stages" of 4 seconds each. After each stage it updates `progress` (0–100) and `current_stage`, and it writes `data/{task_id}/stage_N.json`.
3. When it finishes, the job zips the stage files into `data/{task_id}/output.zip` and sets `status = completed`. On an exception it sets `status = failed` and stores `error`.
4. `GET /tasks/{id}` returns status, progress, current stage and timestamps. It returns `404` for unknown IDs.
5. `GET /tasks/{id}/output` streams the ZIP. It returns `409` if the task is not yet completed.
6. `GET /tasks/{id}/events` is an SSE stream of progress updates. This is stretch goal 1.
7. Restrict CORS to `http://localhost:5173`.
8. Use a repository interface with a SQLite implementation.

**Expected deliverables**
```
task_service/
├─ app/{main.py, routes.py, service.py, repository.py, models.py, worker.py}
├─ tests/{test_api.py, test_service.py}
├─ data/            # git-ignored
└─ SELF_REVIEW.md
```

**Acceptance criteria**
- [ ] The happy path works end to end: create → poll until completed → download a valid ZIP containing 5 stage files.
- [ ] Wrong file type and oversized files are rejected with `400`/`413` before anything is stored.
- [ ] An unknown task returns `404`; downloading early returns `409`.
- [ ] The service layer has unit tests that run **without** the web framework or a real database (use a fake repository).
- [ ] CORS only allows the configured origin.

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Routes contain no SQL or business rules; the service layer has no HTTP objects.`
- `L2. Every status transition is persisted before the next stage starts.`
- `L3. Upload validation happens before the file is written to disk.`
- `L4. A failing background job always ends in status=failed with an error message.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Exercism | REST API: https://exercism.org/tracks/python/exercises/rest-api | Implementing GET/POST handlers over a store |
| SQLBolt | Lessons 1–12: https://sqlbolt.com/lesson/select_queries_introduction | SQL fundamentals |
| HackerRank | The Report: https://www.hackerrank.com/challenges/the-report/problem | JOINs with conditions |
| Real Python | *Python, SQLite, and SQLAlchemy* quiz: https://realpython.com/quizzes/python-sqlite-sqlalchemy/ | ORM vs raw SQL |
| Real Python | *Python's Requests Library* quiz: https://realpython.com/quizzes/python-requests/ | Being an HTTP client |

**Design problem 3.1: designing the status contract**
- **Scenario:** a front-end developer will poll your `GET /tasks/{id}` every 2 seconds and show a progress bar, the current step name and a download button.
- **Your task:**
  - write the JSON response for each state: pending, running, completed, failed;
  - list the HTTP status codes for every endpoint and error;
  - explain one change that would cut polling traffic by 90%.
- **A good answer:**
  - uses stable field names and explicit timestamps;
  - gives an error message only when the state is failed;
  - proposes SSE, or a longer poll interval with ETags.

### 📝 Review
- [ ] I can draw the request flow from route → service → repository.
- [ ] I can explain why long jobs return `202` and a `task_id`.
- [ ] I know what a Unit of Work guarantees.
- [ ] I can explain why `allow_origins=["*"]` is risky.

### ✅ Quiz
- Real Python, *Introduction to Python SQL Libraries* quiz: https://realpython.com/quizzes/python-sql-libraries/. ⏱ 10 min
- W3Schools SQL Quiz: https://www.w3schools.com/sql/sql_quiz.asp. ⏱ 15 min
- Course assessment, Chapter 3: [quiz, coding problems and book exercises](../assessments/ch03_backend_task_apis.md), with answers at the end of the file (20 questions, pass mark 18/20). ⏱ 25 min

---

## Chapter 4: Working with LLMs — Messages, Prompts, Structured Output and First Evals

**Why this chapter matters.** Before building agents you must be able to call an LLM **reliably**. That means:
- knowing what you actually send to it (messages and tokens);
- writing prompts that work;
- getting **machine-readable** output;
- measuring whether a change made things better.

Leading agent courses (DeepLearning.AI, Anthropic Academy) teach evaluation from the very start. We do too.

**By the end you can:**
- explain tokens, context windows, sampling (temperature) and their effect on cost and quality;
- structure a request as **system / user / assistant messages**, and know what a chat template does;
- apply core prompt patterns, and get validated JSON out of a model with Pydantic;
- recover from malformed output (strip → parse → repair → retry once → fall back);
- split long inputs into chunks that fit a token budget;
- build a tiny evaluation set and measure a prompt change.

**Builds on:** Chapters 1–2 (your provider CLI and Pydantic).

### Topics

#### 4.1 Tokens, context windows and sampling
Models read and write **tokens**, not characters. Pricing, latency and context limits are all counted in tokens.
- **Temperature** controls randomness. Temperature 0 makes output *more* repeatable, but it's not guaranteed to be identical.
- Long inputs cost more and can "lose" details in the middle.
- 📘 OpenAI *Tokenizer* (try it yourself): https://platform.openai.com/tokenizer
- 📘 Google ML Crash Course, *Large language models* module: https://developers.google.com/machine-learning/crash-course/llm

#### 4.2 Messages and chat templates
Chat APIs take a **list of messages** with roles:
- **system** sets the rules;
- **user** is the request;
- **assistant** holds the model's earlier replies;
- in later chapters, **tool** carries tool results.

Under the hood, a *chat template* converts these into one token sequence with special tokens. "Memory" is just you re-sending earlier messages.
- 📘 Hugging Face Agents Course, Unit 1, *Messages and Special Tokens*: https://huggingface.co/learn/agents-course

#### 4.3 Prompt engineering for developers
These patterns cover most needs:
- clear, specific instructions;
- delimiters around data;
- a few examples (few-shot);
- an explicit output format;
- negative constraints ("never invent field names");
- asking the model to reason before answering when the task needs it.

Treat prompts as code: version them, test them and keep them small.
- 📘 Video: Anthropic, *Prompting 101 | Code w/ Claude*: https://www.youtube.com/watch?v=ysPbXH0LpIE
- 📘 Prompt Engineering Guide (DAIR.AI): https://www.promptingguide.ai/
- 📘 Anthropic, *Prompt engineering overview*: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview

#### 4.4 Structured output
Downstream code needs JSON, not prose. Approaches, from weakest to strongest:
1. Ask for JSON in the prompt.
2. Use JSON mode.
3. Use **schema-constrained structured outputs**.
4. Validate every reply with **Pydantic**. Libraries such as *Instructor* add validation errors to an automatic retry.

Always validate, even when the provider promises a schema.
- 📘 OpenAI Cookbook notebook, *Structured Outputs Intro*: https://github.com/openai/openai-cookbook/blob/main/examples/Structured_Outputs_Intro.ipynb
- 📘 Gemini Cookbook notebook, *JSON mode*: https://github.com/google-gemini/cookbook/blob/main/quickstarts/JSON_mode.ipynb
- 📘 Instructor library docs: https://python.useinstructor.com/

#### 4.5 Making LLM output trustworthy
In production, replies arrive fenced, truncated or with wrong types. The robust pattern:
1. Strip the fences.
2. Parse.
3. If that fails, make **one** repair call.
4. If that still fails, fall back deterministically.
5. On success, **sanitize** the values: clamp enums and keep trusted values.
6. Attach a **confidence** score.
- 📂 [CN02, Making LLM JSON trustworthy](../additional_notes_and_case_studies/CN02_trustworthy_llm_json.md)

#### 4.6 Long inputs: chunking
When input exceeds your budget, split it. Use fixed windows with overlap for prose, and **structure-aware** splitting for HTML, code or tables (keep elements whole). Merge the per-chunk results deterministically.
- 📂 [ALG11, DOM-aware chunking and chunk merging](../additional_notes_and_case_studies/ALG11_dom_aware_chunking_and_merge.md)

#### 4.7 Images as input (multimodal)
Many models accept images such as screenshots. They are good at *perception* ("is there a login button?") and poor at *precision*: exact selectors and coordinates.
- 📘 OpenAI, *Images and vision* guide: https://platform.openai.com/docs/guides/images-vision

#### 4.8 Your first evals
An **eval** is a small, labeled dataset plus a scoring rule that tells you whether a change helped. Start with 20–50 examples and **binary pass/fail** checks. Look at the failures yourself (error analysis) before inventing metrics.
- 📘 Hamel Husain, *Your AI Product Needs Evals*: https://hamel.dev/blog/posts/evals/
- 📘 Video: Hamel Husain and Shreya Shankar, *LLM Evals: Common Mistakes*: https://www.youtube.com/watch?v=GL0XhAj5LPE

### 🛠 Workshop
- **Anthropic, *Interactive Prompt Engineering Tutorial*** (Jupyter, 9 chapters with exercises; works with any provider if you adapt the client): https://github.com/anthropics/prompt-eng-interactive-tutorial. ⏱ ≈ 4 h
- **Kaggle *5-Day Gen AI Intensive*, Day 1**: prompting codelab plus evaluation and structured-output codelab: https://www.kaggle.com/learn-guide/5-day-genai. ⏱ ≈ 2 h
- **Hugging Face Agents Course, Unit 1**, sections *What are LLMs?* and *Messages and Special Tokens*: https://huggingface.co/learn/agents-course. ⏱ ≈ 1 h

### 🧪 Lab 4: "Reliable Extractor" with an eval

**Scenario.** Support tickets arrive as free-text emails. For routing, you must extract `{queue, priority (low|medium|high), type, summary}`. The extractor must never crash. It must still work, less accurately, without an LLM, and you must prove that a prompt change improved it.

**You start with:**
- your provider CLI (Lab 1);
- `resilience_kit` (Lab 2);
- 40 English tickets from the public **Customer Support Tickets** dataset, with labels for `queue`, `priority` and `type`. Make a third of them deliberately messy. See [datasets guide](../guides/datasets.md#customer-support-tickets-labs-45).

**Tasks**
1. Define `Ticket` as a Pydantic model, with `priority` and `type` as `Enum`s. Map the dataset's label values to your enums once, in one function.
2. Write `extract_llm(text) -> Ticket | None`:
   - prompt with a JSON schema and 2 examples;
   - strip code fences, then validate;
   - on failure, retry **once** with a repair prompt that includes the validation errors;
   - otherwise return `None`.
3. Write `extract_rules(text) -> Ticket` using regexes and keyword lists, e.g. "outage" or "down" → high priority, "invoice" or "refund" → the billing queue. This is your offline fallback.
4. Write `extract(text)`:
   - try the LLM first if it's available, then the rules;
   - sanitize the result, e.g. map unknown priorities to `medium`;
   - attach `source` (`llm` | `llm_repaired` | `rules`) and `confidence`.
5. Write `eval.py`. It runs all 40 tickets and reports accuracy for `queue`, `priority` and `type`, the share of each `source`, the LLM calls made and the average latency. Save the results to `eval_results/<timestamp>.json`.
6. Make **one** prompt improvement and re-run the eval. Write two sentences on what changed and why.

**Expected deliverables**
```
reliable_extractor/
├─ extractor/{models.py, llm.py, rules.py, pipeline.py, prompts/v1.txt, prompts/v2.txt}
├─ eval.py
├─ eval_results/{run_v1.json, run_v2.json}
├─ tests/test_pipeline.py
└─ SELF_REVIEW.md          # include the v1 vs v2 comparison table
```

**Acceptance criteria**
- [ ] `extract` never raises an error on any of the 40 inputs, including when the LLM is switched off (`MODEL_PROVIDER=none`).
- [ ] There are at most 2 LLM calls per ticket (the first try plus one repair).
- [ ] The eval prints per-field accuracy for **both** prompt versions; v2 beats v1 on at least one field, or you explain why not.
- [ ] Tests cover fenced JSON, invalid enum values, truncated JSON and the LLM being unavailable, using a fake LLM (no network in tests).

**Self-assessment.** Follow the [guide](../guides/self_assessment_guide.md). Lab-specific rubric lines:
- `L1. Every LLM reply is validated by Pydantic before use.`
- `L2. The repair prompt includes the original reply and the validation error.`
- `L3. Rules fallback is used when the LLM is unavailable or fails twice.`
- `L4. The eval compares prompt versions on the same dataset and saves results.`

### 🧩 Practice
| Platform | Exercise | Trains |
|---|---|---|
| Codewars | Valid Braces: https://www.codewars.com/kata/5277c8a221e209d3f6000b56 | Detecting unbalanced brackets (truncated JSON) |
| HackerRank | Balanced Brackets: https://www.hackerrank.com/challenges/balanced-brackets/problem | The stack logic used to close broken JSON |
| Codewars | Strip Comments: https://www.codewars.com/kata/51c8e37cee245da6b40000bd | Cleaning text before parsing |
| HackerRank | Detect HTML Tags, Attributes and Attribute Values: https://www.hackerrank.com/challenges/detect-html-tags-attributes-and-attribute-values/problem | Regex extraction from messy markup |
| RegexOne | Lessons 1–15: https://regexone.com/ | Regex fluency for rule-based fallbacks |
| Codewars | PaginationHelper: https://www.codewars.com/kata/515bb423de843ea99400000a | Index arithmetic behind chunking |
| Advent of Code | 2023 Day 1 "Trebuchet?!": https://adventofcode.com/2023/day/1 | Extraction edge cases (overlapping matches) |
| Notebook | OpenAI Cookbook, *Structured Outputs Intro*: https://github.com/openai/openai-cookbook/blob/main/examples/Structured_Outputs_Intro.ipynb | Schema-constrained output with a real model |

**Design problem 4.1: the flaky JSON**
- **Scenario:** your extractor calls a model 10,000 times a day.
  - About 8% of replies are wrapped in Markdown code fences.
  - About 2% are cut off mid-object because of the max-token limit.
  - About 1% have a field with the wrong type (`"severity": 3`).
- **Your task:**
  - design the handling for each of the three cases;
  - estimate how many extra LLM calls per day your design makes;
  - say which case you'd fix at the source instead of in parsing.
- **A good answer:**
  - strips fences for free, with no extra call;
  - handles truncation by raising `max_tokens` or repairing once (about 200 extra calls a day);
  - maps wrong types deterministically, or makes one repair call;
  - fixes truncation at the source.

**Design problem 4.2: chunking a 300-page manual**
- **Scenario:** you must extract every warning from a 300-page product manual (about 400,000 tokens) with a model whose context limit is 32,000 tokens.
- **Your task:**
  - choose a chunk size and overlap and justify both;
  - explain how you'd avoid reporting the same warning twice;
  - say what would change if the manual were HTML with a clear section structure.
- **A good answer:**
  - leaves room in each chunk for the prompt and the output;
  - uses overlap so a warning on a boundary isn't split;
  - deduplicates by normalized text;
  - splits on section boundaries for HTML.

### 📝 Review
- [ ] I can explain why temperature 0 isn't fully deterministic.
- [ ] I can list the message roles and what "memory" really is.
- [ ] I can describe the strip → parse → repair → fallback pattern from memory.
- [ ] I have an eval with at least 40 labeled examples and two compared runs.

### ✅ Quiz
- Google ML Crash Course, *LLMs: Test your knowledge*: https://developers.google.com/machine-learning/crash-course/llm/quiz. ⏱ 15 min. Retake it if you took it in Chapter 1.
- Hugging Face Agents Course, Unit 1 **Quick Quiz 2**. ⏱ 10 min
- Course assessment, Chapter 4: [quiz, coding problems and book exercises](../assessments/ch04_working_with_llms.md), with answers at the end of the file (20 questions, pass mark 18/20). ⏱ 25 min
