# Verified practice exercises for the agentic-AI Python course

## Summary

Every URL below was fetched or HEAD-checked in Dec 2026 and returned HTTP 200. For HackerRank, Codewars, Real Python and Exercism I also read the returned page title or confirmed that a bogus slug gives 404, so the slugs are real.

**Not verifiable by fetch (bot-blocked).**
- **Kaggle** serves a reCAPTCHA page. The Kaggle URLs here load but I could not read their content. They are well-known pages, so treat them as likely valid.
- **OpenAI cookbook web pages** return 403. I verified the notebooks through GitHub and raw.githubusercontent instead.
- **Hugging Face course pages** return 403. I verified the course source via the GitHub repos.
- **regexcrossword.com** and **rosettacode.org** return 403.

**Not found (404 or unreachable).**
- Real Python has no quiz at these slugs: decorators, logging, pytest, queue, zipfile, regex. I found no equivalents.
- Exercism has no `processing-logs` or `decorators` exercise. `decorators` exists only as a concept page.
- I found no usable public "pytest-exercises" repo. `okken/pytest-exercises`, `pythonhubdev/pytest-exercises`, `gotealeaf/pytest-exercises` and `ArjanCodes/2021-tdd-python` all failed. A Python-Morsels URL also failed.

**Difficulty labels.** These are my estimates, not platform data. Where I know a Codewars kyu from memory I note it as approximate. Codewars shows the real kyu on each kata page.

## Platform summary

| Platform | Cost | Auto-grades? |
|---|---|---|
| Exercism (Python track) | Free; local CLI plus optional mentoring | Yes. Runs the test suite locally (`exercism test`), and the website shows results after submit. |
| Codewars | Free | Yes (online test runner) |
| HackerRank | Free for practice | Yes |
| Codecademy | Free tier covers intro lessons; many courses and paths are Pro | Partly. Checkpoints are auto-checked in-browser. |
| freeCodeCamp | Free | Yes (in-browser tests) |
| Real Python quizzes | Quizzes are public; many articles and courses are paywalled | Self-scored multiple choice |
| Kaggle Learn | Free; notebooks run in the browser | Yes. Exercises have a `check()` helper; the free Learn tracks end in a certificate. |
| Advent of Code | Free | Numeric answer only: you paste a number and it says right or wrong. |
| Project Euler | Free | Numeric answer only |
| CheckiO | Free, with a premium tier | Yes (tests) |
| Edabit | Free | Yes |
| W3Schools | Free | Yes, but only fill-in-the-blank multiple-choice style |
| SQLBolt, SQLZoo, RegexOne | Free | Yes (in-browser) |
| regex101 | Free | No. It is a tester, not a graded exercise site. |
| GitHub Skills | Free | Yes, via Actions bots in a repo you create |
| Notebook sources (OpenAI, Anthropic, HF, Gemini) | Free to read; **runnable only with an API key or free-tier model** | No |

## A. Decorators, context managers, error handling

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Exercism | Concept: Decorators (read before exercises) | https://exercism.org/tracks/python/concepts/decorators | Intro | No standalone exercise exists, but the concept page links to practice. |
| Exercism | Concept: Context Manager Customization | https://exercism.org/tracks/python/concepts/context-manager-customization | Intermediate | Writing `__enter__`/`__exit__` is the pattern behind tool/session cleanup. |
| Exercism | Error Handling | https://exercism.org/tracks/python/exercises/error-handling | Easy–Med | Raise and catch custom errors, as you would around tool calls. |
| Exercism | Concept: Raising and Handling Errors | https://exercism.org/tracks/python/concepts/raising-and-handling-errors | Easy | Theory for the exercise above. |
| HackerRank | Standardize Mobile Number Using Decorators | https://www.hackerrank.com/challenges/standardize-mobile-number-using-decorators/problem | Easy | A decorator wrapping a function that transforms its input. |
| HackerRank | Decorators 2 – Name Directory | https://www.hackerrank.com/challenges/decorators-2-name-directory/problem | Easy–Med | A decorator that reformats output, like a retry or format wrapper. |
| HackerRank | Exceptions | https://www.hackerrank.com/challenges/exceptions/problem | Easy | `try/except` on bad input. |
| Real Python | Context Managers and `with` Statement (quiz) | https://realpython.com/quizzes/python-with-statement/ | Intermediate | A quick check of context-manager concepts. |
| Real Python | Python Exceptions: An Introduction (quiz) | https://realpython.com/quizzes/python-exceptions/ | Beginner | Exception fundamentals. |
| W3Schools | Python Try/Except exercise | https://www.w3schools.com/python/exercise.asp?filename=exercise_try_except1 | Beginner | A short fill-in-the-blank warm-up. |

## B. Concurrency, threads, queues, async

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Exercism | Bank Account | https://exercism.org/tracks/python/exercises/bank-account | Medium | The task is a thread-safe account with locks and an open/closed state. |
| Exercism | Parallel Letter Frequency | https://exercism.org/tracks/python/exercises/parallel-letter-frequency | Medium | Fan-out work across workers, like parallel tool calls. |
| Exercism | Circular Buffer | https://exercism.org/tracks/python/exercises/circular-buffer | Medium | A bounded queue with overflow semantics, as for message or log buffers. |
| Exercism | Concept: Generators | https://exercism.org/tracks/python/concepts/generators | Intermediate | Lazy iteration, as for streaming LLM tokens. |
| Exercism | Plane Tickets | https://exercism.org/tracks/python/exercises/plane-tickets | Easy–Med | Generator-based practice. |
| Real Python | Python Threading (quiz) | https://realpython.com/quizzes/python-threading/ | Intermediate | Thread basics. |
| Real Python | Thread Safety: Using a Lock (quiz) | https://realpython.com/quizzes/python-thread-lock/ | Intermediate | Races and locks. |
| Real Python | asyncio: A Hands-On Walkthrough (quiz) | https://realpython.com/quizzes/async-io-python/ | Intermediate | The async model that LLM clients use. |
| Real Python | Python Concurrency (quiz) | https://realpython.com/quizzes/python-concurrency/ | Intermediate | Choosing threads, processes or async. |
| GitHub | `pytest-asyncio` repo (reference for async tests) | https://github.com/pytest-dev/pytest-asyncio | Intermediate | The docs show how to test coroutines. |

## C. Safe file/path handling, zip parsing, input validation

I found no dedicated zip-safety exercise on the public platforms. Combine these:

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Real Python | pathlib: Taming the File System (quiz) | https://realpython.com/quizzes/python-pathlib/ | Intermediate | Path joins and resolution, a first step to path-traversal checks. |
| Codewars | Battleship field validator | https://www.codewars.com/kata/52bb6539a4cf1b12d90005b7 | Hard (~3 kyu) | Rule-based validation of untrusted structured input. |
| Codewars | Is a number prime? | https://www.codewars.com/kata/5262119038c0985a5b00029f | Easy (~6 kyu) | Basic input and edge-case discipline. |
| Exercism | Phone Number | https://exercism.org/tracks/python/exercises/phone-number | Medium | Validate and clean messy input against rules. |
| HackerRank | Validating and Parsing Email Addresses | https://www.hackerrank.com/challenges/validating-named-email-addresses/problem | Easy–Med | Validate with regex plus a parser. |
| GitHub | Falsehoods Programmers Believe (reading) | https://github.com/kdeldycke/awesome-falsehood | Reading | A catalogue of validation pitfalls (names, paths, URLs). |

Follow-up for the course author: write your own zip-slip exercise. I verified no public one.

## D. JSON parsing/repair, stack-based parsing, regex extraction

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Codewars | Valid Braces | https://www.codewars.com/kata/5277c8a221e209d3f6000b56 | Easy (~6 kyu) | The classic stack check for balanced brackets, the core of JSON repair. |
| Codewars | Valid Parentheses | https://www.codewars.com/kata/valid-parentheses | Easy | A variant of the above. |
| HackerRank | Balanced Brackets | https://www.hackerrank.com/challenges/balanced-brackets/problem | Medium | A stack, as used to close truncated JSON. |
| Codewars | Strip Comments | https://www.codewars.com/kata/51c8e37cee245da6b40000bd | Medium (~4 kyu) | Line-based text cleanup. |
| Exercism | SGF Parsing | https://exercism.org/tracks/python/exercises/sgf-parsing | Hard | A recursive-descent parser for a tree format. |
| Exercism | Dot DSL | https://exercism.org/tracks/python/exercises/dot-dsl | Medium | Convert a nested structure to and from a graph description. |
| HackerRank | Detect HTML Tags, Attributes and Attribute Values | https://www.hackerrank.com/challenges/detect-html-tags-attributes-and-attribute-values/problem | Medium | Regex extraction from messy text. |
| HackerRank | Tag Content Extractor | https://www.hackerrank.com/challenges/tag-content-extractor/problem | Medium | Pull content out of tags. |
| RegexOne | Interactive regex lessons | https://regexone.com/ | Beginner | Step-by-step regex with auto-check. |
| regex101 | Online regex tester | https://regex101.com/ | Tool | Debug extraction patterns; not graded. |
| Real Python | Working With JSON Data in Python (quiz) | https://realpython.com/quizzes/python-json/ | Beginner | `json.loads` and `dumps` behaviour. |
| W3Schools | Python JSON / RegEx references | https://www.w3schools.com/python/python_json.asp, https://www.w3schools.com/python/python_regex.asp | Beginner | Quick reference pages. |
| AoC | 2022 Day 13 "Distress Signal" | https://adventofcode.com/2022/day/13 | Medium | Parse nested lists and compare them. |
| AoC | 2023 Day 1 "Trebuchet?!" | https://adventofcode.com/2023/day/1 | Easy | Extraction edge cases, such as overlapping spelled-out digits. |

## E. Fuzzy matching, edit distance, record linkage

Fuzzy matching has the weakest coverage here. I found no verified dedicated edit-distance kata or exercise, so these are partial matches:

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Codewars | Mumbling | https://www.codewars.com/kata/mumbling | Easy | String-transformation warm-up. |
| Codewars | Help the bookseller! | https://www.codewars.com/kata/54dc6f5a224c26032800005c | Easy | Aggregating records by key, a record-linkage-lite task. |
| Exercism | Acronym | https://exercism.org/tracks/python/exercises/acronym | Easy | Text normalisation. |
| Exercism | Word Count | https://exercism.org/tracks/python/exercises/word-count | Medium | Tokenise and normalise before matching. |
| HackerRank | Find a string | https://www.hackerrank.com/challenges/find-a-string/problem | Easy | Counting overlapping substrings. |
| HackerRank | The Minion Game | https://www.hackerrank.com/challenges/the-minion-game/problem | Medium | Substring enumeration. |

Gap: Levenshtein is on Rosetta Code (https://rosettacode.org/wiki/Levenshtein_distance, 403 to my fetcher). Otherwise write it yourself with `difflib` and `rapidfuzz`.

## F. Graph traversal, cycle detection, topological sort

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| AoC | 2018 Day 7 "The Sum of Its Parts" | https://adventofcode.com/2018/day/7 | Medium | Topological ordering of step dependencies. A DAG pipeline. |
| AoC | 2020 Day 7 "Handy Haversacks" | https://adventofcode.com/2020/day/7 | Medium | Parse rules into a graph, then traverse it. |
| AoC | 2024 Day 5 "Print Queue" | https://adventofcode.com/2024/day/5 | Medium | Order constraints, which amounts to a topological sort. |
| AoC | 2022 Day 16 "Proboscidea Volcanium" | https://adventofcode.com/2022/day/16 | Hard | Weighted graph search. Stretch goal. |
| HackerRank | BFS: Shortest Reach in a Graph | https://www.hackerrank.com/challenges/ctci-bfs-shortest-reach/problem | Medium | Standard BFS. |
| HackerRank | Journey to the Moon | https://www.hackerrank.com/challenges/journey-to-the-moon/problem | Medium | Connected components via union-find or DFS. |
| Exercism | Two Bucket | https://exercism.org/tracks/python/exercises/two-bucket | Medium | State-space BFS. |
| Exercism | Connect | https://exercism.org/tracks/python/exercises/connect | Medium | Graph search on a grid. |
| Exercism | Satellite | https://exercism.org/tracks/python/exercises/satellite | Medium | Rebuild a tree from traversals. |
| Exercism | POV | https://exercism.org/tracks/python/exercises/pov | Hard | Re-rooting a tree. |
| Exercism | Tree Building | https://exercism.org/tracks/python/exercises/tree-building | Hard | Build and validate a tree from flat records, including duplicate and cycle checks. |

## G. State machines, interpreters, REPL loops

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Exercism | Forth | https://exercism.org/tracks/python/exercises/forth | Hard | A small stack interpreter. Closest analogue to an agent loop. |
| Exercism | Wordy | https://exercism.org/tracks/python/exercises/wordy | Medium | Parse and evaluate natural-language expressions. |
| Exercism | Robot Simulator | https://exercism.org/tracks/python/exercises/robot-simulator | Easy–Med | A command string drives state transitions. |
| Exercism | Circular Buffer | https://exercism.org/tracks/python/exercises/circular-buffer | Medium | Stateful object with error states. |
| Exercism | Locomotive Engineer | https://exercism.org/tracks/python/exercises/locomotive-engineer | Easy–Med | Unpacking, `*args`/`**kwargs`, state dicts. |
| Codewars | RoboScript #2 – Implement the RS1 Specification | https://www.codewars.com/kata/5870fa11aa0428da750000da | Medium | A tiny interpreter for a command language. |
| Codewars | Decode the Morse code | https://www.codewars.com/kata/54b724efac3d5402db00065e | Easy (~6 kyu) | A simple translator loop. |
| Codewars | Evaluate mathematical expression | https://www.codewars.com/kata/52a78825cdfc2cfc87000005 | Very hard (~2 kyu) | A full expression parser and evaluator. Stretch goal. |
| AoC | 2020 Day 8 "Handheld Halting" | https://adventofcode.com/2020/day/8 | Easy–Med | A mini VM with loop detection. |

## H. REST API design and consumption, HTTP clients

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Exercism | REST API | https://exercism.org/tracks/python/exercises/rest-api | Medium–Hard | Implement GET/POST handlers over an in-memory store. |
| Real Python | Python's Requests Library (quiz) | https://realpython.com/quizzes/python-requests/ | Beginner | HTTP client basics. |
| Real Python | Python & APIs: Reading Public Data (quiz) | https://realpython.com/quizzes/python-api/ | Beginner | Call a public API and parse the JSON. |
| freeCodeCamp | Back End Development and APIs | https://www.freecodecamp.org/learn/back-end-development-and-apis/ | Beginner–Med | Project-based API building. Mostly Node, so use it for concepts. |
| W3Schools | Python exercises hub | https://www.w3schools.com/python/python_exercises.asp | Beginner | Warm-ups on dicts and functions. |

I found no verified HackerRank REST API challenge page. The URL I tried returned no title.

## I. SQL and persistence basics

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| SQLBolt | Lesson 1: SELECT queries 101 (full series) | https://sqlbolt.com/lesson/select_queries_introduction | Beginner | Interactive lessons with auto-checked exercises. |
| SQLZoo | SELECT basics | https://sqlzoo.net/wiki/SELECT_basics | Beginner | Progressive query practice. |
| HackerRank | Revising the Select Query I | https://www.hackerrank.com/challenges/revising-the-select-query/problem | Easy | A first graded SQL query. |
| HackerRank | The Report | https://www.hackerrank.com/challenges/the-report/problem | Medium | JOIN with conditional output. |
| HackerRank | New Companies | https://www.hackerrank.com/challenges/the-company/problem | Medium | Multi-table aggregation. |
| HackerRank | SQL domain | https://www.hackerrank.com/domains/sql | Mixed | More problems to pick from. |
| Real Python | Introduction to Python SQL Libraries (quiz) | https://realpython.com/quizzes/python-sql-libraries/ | Intermediate | sqlite3 from Python. |
| Real Python | Python, SQLite and SQLAlchemy (quiz) | https://realpython.com/quizzes/python-sqlite-sqlalchemy/ | Intermediate | ORM versus raw SQL. |
| Kaggle | Intro to SQL | https://www.kaggle.com/learn/intro-to-sql | Beginner | BigQuery-based; I could not read the page (reCAPTCHA). |
| freeCodeCamp | Relational Database | https://www.freecodecamp.org/learn/relational-database/ | Beginner | Postgres and bash; the page content is JS-rendered, so I verified only that the URL loads. |
| W3Schools | SQL Exercises | https://www.w3schools.com/sql/sql_exercises.asp | Beginner | Quick fill-in drills. |
| Anthropic cookbook | How to make SQL queries | https://github.com/anthropics/anthropic-cookbook/blob/main/misc/how_to_make_sql_queries.ipynb | Intermediate | Text-to-SQL with an LLM. |
| Hugging Face cookbook | Agent text-to-SQL | https://github.com/huggingface/cookbook/blob/main/notebooks/en/agent_text_to_sql.ipynb | Intermediate | An agent that writes and runs SQL. |

## J. Templating and string rendering

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Exercism | Pretty Leaflet | https://exercism.org/tracks/python/exercises/pretty-leaflet | Easy | f-strings and format specs. |
| Exercism | Concept: String Formatting | https://exercism.org/tracks/python/concepts/string-formatting | Easy | Theory. |
| Exercism | Markdown | https://exercism.org/tracks/python/exercises/markdown | Medium | Refactor a text-to-HTML renderer. |
| Exercism | Little Sister's Vocab | https://exercism.org/tracks/python/exercises/little-sisters-vocab | Easy | String methods. |
| HackerRank | String Formatting | https://www.hackerrank.com/challenges/python-string-formatting/problem | Easy | Format widths and bases. |
| HackerRank | Text Wrap | https://www.hackerrank.com/challenges/text-wrap/problem | Easy | Layout of text blocks. |
| Real Python | Python String Formatting (quiz) | https://realpython.com/quizzes/python-string-formatting/ | Beginner | Compares `%`, `format` and f-strings. |
| Codewars | Jaden Casing Strings | https://www.codewars.com/kata/5390bac347d09b7da40006f6 | Easy | A small rendering transform. |

## K. Testing with pytest, TDD katas

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Exercism | Every Python exercise ships with a pytest suite | https://github.com/exercism/python | Mixed | A built-in TDD loop; the repo shows the test layout. |
| GitHub | Gilded Rose Refactoring Kata | https://github.com/emilybache/GildedRose-Refactoring-Kata | Medium | Refactor legacy code under tests; has a Python variant. |
| GitHub Skills | Test with Actions | https://github.com/skills/test-with-actions | Beginner | Run tests in CI. |
| GitHub Skills | Introduction to GitHub | https://github.com/skills/introduction-to-github | Beginner | Auto-graded repo workflow. |
| GitHub | `pluralsight/intro-to-pytest` | https://github.com/pluralsight/intro-to-pytest | Beginner | A pytest intro repo. |
| GitHub | `pytest-dev/pytest-mock` | https://github.com/pytest-dev/pytest-mock | Intermediate | Mocking LLM calls in tests. |
| Exercism | Dungeons & Dragons Character | https://exercism.org/tracks/python/exercises/dnd-character | Easy–Med | Classes and randomness, which exercise mocking and seeding. |
| Exercism | List Ops | https://exercism.org/tracks/python/exercises/list-ops | Easy–Med | Reimplement basics against a strict suite. |

## L. Text chunking and text processing

| Platform | Exercise | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| Codewars | PaginationHelper | https://www.codewars.com/kata/515bb423de843ea99400000a | Medium (~5 kyu) | Page and index math, the same as fixed-size chunks with offsets. |
| Codewars | Human readable duration format | https://www.codewars.com/kata/52742f58faf5485cae000b9a | Medium (~4 kyu) | Text rendering with edge cases. |
| HackerRank | Text Wrap | https://www.hackerrank.com/challenges/text-wrap/problem | Easy | Fixed-width splitting. |
| HackerRank | Words Score | https://www.hackerrank.com/challenges/words-score/problem | Easy | Tokenise and score. |
| Exercism | Word Count | https://exercism.org/tracks/python/exercises/word-count | Medium | Tokenisation rules. |
| Exercism | Grep | https://exercism.org/tracks/python/exercises/grep | Medium | File search with flags. |
| Exercism | Bob | https://exercism.org/tracks/python/exercises/bob | Easy | Rule-based classification of text. |

## M. LLM API notebooks (function calling, structured outputs, tools)

Notebooks are free to read. Running them needs an API key (OpenAI, Anthropic or Gemini), or the free tier for Gemini and Hugging Face.

| Source | Notebook | URL | Difficulty | Why relevant |
|---|---|---|---|---|
| OpenAI cookbook | How to call functions with chat models | https://github.com/openai/openai-cookbook/blob/main/examples/How_to_call_functions_with_chat_models.ipynb | Intermediate | The canonical function-calling walkthrough. |
| OpenAI cookbook | Structured Outputs Intro | https://github.com/openai/openai-cookbook/blob/main/examples/Structured_Outputs_Intro.ipynb | Intermediate | JSON-schema-constrained responses. |
| OpenAI cookbook | Orchestrating Agents (raw file) | https://raw.githubusercontent.com/openai/openai-cookbook/main/examples/Orchestrating_agents.ipynb | Intermediate | Routines and handoffs. Use the raw URL, because the GitHub URL with different capitalisation failed. |
| OpenAI cookbook | How to use guardrails | https://raw.githubusercontent.com/openai/openai-cookbook/main/examples/How_to_use_guardrails.ipynb | Intermediate | Validate model output. |
| Anthropic cookbook | Customer service agent | https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/customer_service_agent.ipynb | Intermediate | A multi-tool agent loop. |
| Anthropic cookbook | Calculator tool | https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/calculator_tool.ipynb | Beginner | The minimal tool-use cycle. |
| Anthropic cookbook | Tool use with Pydantic | https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/tool_use_with_pydantic.ipynb | Intermediate | Validate tool inputs. |
| Anthropic cookbook | Extracting structured JSON | https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/extracting_structured_json.ipynb | Intermediate | Schema-driven extraction. |
| Anthropic cookbook | Basic workflows | https://github.com/anthropics/anthropic-cookbook/blob/main/patterns/agents/basic_workflows.ipynb | Intermediate | Chaining, routing, parallelisation. |
| Anthropic cookbook | Evaluator-optimizer | https://github.com/anthropics/anthropic-cookbook/blob/main/patterns/agents/evaluator_optimizer.ipynb | Intermediate | A generate-and-critique loop. |
| Gemini cookbook | Function calling | https://github.com/google-gemini/cookbook/blob/main/quickstarts/Function_calling.ipynb | Beginner–Med | Free-tier friendly. |
| Gemini cookbook | JSON mode | https://github.com/google-gemini/cookbook/blob/main/quickstarts/JSON_mode.ipynb | Beginner | Structured output. |
| Hugging Face cookbook | Agents | https://github.com/huggingface/cookbook/blob/main/notebooks/en/agents.ipynb | Intermediate | Free HF inference options. |
| Hugging Face cookbook | Structured generation | https://github.com/huggingface/cookbook/blob/main/notebooks/en/structured_generation.ipynb | Intermediate | Constrained decoding. |
| HF Agents course | Unit 1 tutorial (source) | https://github.com/huggingface/agents-course/blob/main/units/en/unit1/tutorial.mdx | Beginner | Your first agent. |
| HF Agents course | smolagents Tools (source) | https://github.com/huggingface/agents-course/blob/main/units/en/unit2/smolagents/tools.mdx | Intermediate | Defining tools. |
| Anthropic courses | Tool use course | https://github.com/anthropics/courses/tree/master/tool_use | Intermediate | A multi-notebook course. |
| Anthropic | Prompt engineering interactive tutorial | https://github.com/anthropics/prompt-eng-interactive-tutorial | Beginner | Exercises with built-in answers. |
| Microsoft | AI Agents for Beginners, lesson 4 Tool Use | https://github.com/microsoft/ai-agents-for-beginners/tree/main/04-tool-use | Beginner | Includes agentic design patterns in lesson 3. |
| Microsoft | Generative AI for Beginners, lesson 11 Function Calling | https://github.com/microsoft/generative-ai-for-beginners/tree/main/11-integrating-with-function-calling | Beginner | Course lesson with code. |
| Kaggle | 5-day GenAI and 5-day Agents guides | https://www.kaggle.com/learn-guide/5-day-genai, https://www.kaggle.com/learn-guide/5-day-agents | Intermediate | Codelabs run on Kaggle. I could not read the content (reCAPTCHA). |
| Kaggle | Agents whitepaper | https://www.kaggle.com/whitepaper-agents | Reading | Same caveat. |
| DeepLearning.AI | Learning platform (short courses) | https://learn.deeplearning.ai/ | Mixed | Loads, but I did not verify individual course pages. The old www.deeplearning.ai course URLs redirect (308). |

## N. Observability and logging

I found no verified hands-on logging or observability exercise, and Real Python has no logging quiz at the slugs I tried. The best verified starting points are:

- Exercism's Error Handling exercise, written to log failures: https://exercism.org/tracks/python/exercises/error-handling
- Exercism Bank Account, instrumented with `logging` and request IDs: https://exercism.org/tracks/python/exercises/bank-account
- Any notebook from section M with logging added around tool calls (a Gemini, Anthropic or OpenAI notebook above).

Writing your own "add structured logging and tracing to the REST API exercise" is more practical than any public alternative I found.

## Other verified platform entry points

- **Exercism Python track:** https://github.com/exercism/python
- **Codewars Python search:** https://www.codewars.com/kata/search/python
- **HackerRank Python:** https://www.hackerrank.com/domains/python
- **HackerRank Regex:** https://www.hackerrank.com/domains/regex
- **Codecademy:**
  - Learn Python 3: https://www.codecademy.com/learn/learn-python-3 (loads; free tier only)
  - Learn SQL: https://www.codecademy.com/learn/learn-sql
  - Learn Intermediate Python 3: https://www.codecademy.com/learn/learn-intermediate-python-3
- **freeCodeCamp:**
  - Scientific Computing with Python: https://www.freecodecamp.org/learn/scientific-computing-with-python/
  - Python v9: https://www.freecodecamp.org/learn/python-v9/
  - All three freeCodeCamp pages are JS-rendered, so I confirmed only that they load.
- **Kaggle Learn (reCAPTCHA, unverified content):**
  - Python: https://www.kaggle.com/learn/python
  - Intro to ML: https://www.kaggle.com/learn/intro-to-machine-learning
  - Pandas: https://www.kaggle.com/learn/pandas
- **CheckiO:** https://py.checkio.org/ (home page only; the `/en/mission/` guess gave 404)
- **Edabit:** https://edabit.com/challenges/python3
- **Project Euler:** https://projecteuler.net/problem=22 (Names Scores). It is the only Euler problem I verified and is barely relevant. Skip it unless you want a file-parsing warm-up.
- **Python Morsels:** I couldn't verify it. `www.pythonmorsels.com/exercises/` returned 403 and the hyphenated `www.python-morsels.com` URL gave no response. Treat it as paid.

## Gaps and caveats

- **Kaggle:** content could not be read, so I did not name specific lessons or exercises beyond course landing pages.
- **CodeSignal, DataCamp free, Python Morsels, Regex Crossword, JSON Schema exercises:** not verified. I found no working page for any of them.
- **Dedicated zip-safety, edit-distance and logging exercises:** none found on public platforms.
- **Difficulty:** these are my judgments, not platform data. Codewars kyu values are from memory (approximate).
- **Codewars kata not confirmed:** `Smallest possible sum` and `Next smaller number...` exist (200) but I did not map them to a concept.
- **Missing pages:** Exercism `processing-logs`, Exercism concept `user-defined-exceptions`, and one Codewars kata ID I guessed all returned 404. I left them out.
