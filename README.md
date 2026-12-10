# Building Production Agentic AI Systems

A self-paced course for developers new to LLMs and agents. You will start from a single LLM call and finish by shipping your own **production-style agentic system** that is secure, tested, evaluated and observable.

The course is domain-agnostic. It draws its patterns from a real platform of agents that automated software test engineering, but you never need test-automation skills, and your capstone can be in any field.

---

## How the course works

Every chapter follows the same path:

| Block | What you do |
|---|---|
| **Topics** | Read the short explanation of each topic, then watch or read the 📘 resources placed at that topic. 📂 links point to course notes describing real production decisions and algorithms. |
| **🛠 Workshop** (⏱) | Follow a guided build from a free external course or notebook. |
| **🧪 Lab** | Build something on your own from a specification: tasks, expected files and acceptance criteria. |
| **🧩 Practice** | Short coding exercises on public platforms (Exercism, Codewars, HackerRank, Advent of Code and others), plus written design problems. |
| **📝 Review** | A checklist of what you should now be able to do, plus a case-note discussion. |
| **✅ Quiz** (⏱) | Check your knowledge with an external quiz and/or the course question bank. Pass mark: 90%. |

**Times (⏱)** are given only for workshops and quizzes, and they are approximate. Go at your own pace.

**Grading yourself.** There is no instructor grading. You assess every lab yourself:
1. Run the tests and linters named in the lab's acceptance criteria.
2. Tick the acceptance checklist.
3. Have two LLMs review your code against a rubric.

Follow the **[Self-Assessment Guide](./guides/self_assessment_guide.md)**. Free model options are listed there.

**Data.** Every lab uses public datasets or public practice websites. See the **[Datasets Guide](./guides/datasets.md)**.

---

## Course map

| Part | Chapters | You will learn to… | File |
|---|---|---|---|
| **A. Foundations** | 1–4 | Set up your tools, write robust Python services and task APIs, and call LLMs reliably with structured output and first evals | [part_A_foundations.md](./chapters/part_A_foundations.md) |
| **B. From LLMs to Agents** | 5–12 | Go from one LLM call to workflows, tools and the agent loop, reflection and planning, frameworks, LangGraph, multi-agent systems, MCP, RAG and memory. Then build **your own mini framework** | [part_B_agentic_foundations.md](./chapters/part_B_agentic_foundations.md) |
| **C. Domain Analysis** | 13, 13b | Judge whether a domain suits agents, using the Domain Analysis Canvas, and pick your capstone domain | [part_C_domain_analysis.md](./chapters/part_C_domain_analysis.md) |
| **D. Production Pipelines** | 14–20 | Build durable jobs, deterministic-first design, honest staged pipelines and guarded repair loops, then three reference architectures and your integration project | [part_D_production_pipelines.md](./chapters/part_D_production_pipelines.md) |
| **E. Hardening** | 21–23 | Secure, test, evaluate, observe and deploy your system | [part_E_hardening.md](./chapters/part_E_hardening.md) |
| **F. Capstone** | 24 | Ship and defend your own production agentic system | [part_F_capstone.md](./chapters/part_F_capstone.md) |

Your labs build on each other into one system:

| Labs | What you build |
|---|---|
| 1–4 | Utilities, a task service and a reliable extractor |
| 5–11 | Workflows, a from-scratch agent, a supervisor graph and an MCP toolset |
| 12 | Your **mini-forge** framework |
| 13–20 | Domain analysis and a production pipeline in your own domain |
| 21–23 | Security, tests and evals, and observability for that pipeline |
| 24 | Your capstone |

---

## 🚀 Start here

**Begin with [Chapter 1: Orientation](./chapters/part_A_foundations.md#chapter-1-orientation--what-you-will-build-and-how)** in `part_A_foundations.md`.

That chapter walks you through:
1. What this course teaches (the three case-study agents)
2. How the chapter structure works (Topics → Workshop → Lab → Practice → Review → Quiz)
3. **Environment setup** (topic 1.5): Python 3.12+, uv, VS Code, Git, and an LLM (free tier or local Ollama)
4. A first lab: a provider-agnostic CLI (`hello_llm`) you'll reuse throughout the course

> The labs build sequentially — each one adds to the system you'll ship in the capstone. Do them in order.

---

## Before you start

**Prerequisites**
- **Python:** functions, classes, modules, virtual environments.  
  *Not there yet?* Start with [freeCodeCamp's Python curriculum (v9)](https://www.freecodecamp.org/learn/python-v9/) — free, interactive, and covers exactly what you need.
- Basic REST/HTTP.
- Basic Git.

**Setup:** Chapter 1, topic 1.5. You need:
- Python 3.12+, uv, VS Code and Git;
- access to at least one LLM: a free-tier API key or a local model via Ollama.

**Rules for using AI while you learn**
- Use AI assistants to *explain* and to *review*.
- Write the lab solutions yourself, and be able to explain every line.
- Note any AI help in your lab notes.

---

## Course materials

| Folder | Contents |
|---|---|
| [chapters/](./chapters/) | The six parts of the course |
| [notebooks/](./notebooks/README.md) | Short, runnable course workshops that support the chapters |
| [guides/](./guides/) | The self-assessment guide and the datasets guide |
| [assessments/](./assessments/README.md) | A quiz, coding word problems and book-inspired exercises for every chapter, **with answer keys at the end of each file** |
| [templates/](./templates/README.md) | Domain Analysis Canvas, lab templates, the peer-review form and the post-mortem template |
| [additional_notes_and_case_studies/](./additional_notes_and_case_studies/README.md) | 15 Case Notes and 15 Algorithm Notes from a real production system. They are anonymized and contain pseudocode and design decisions, not source code |
| [research/](./research/) | The surveys of existing courses and practice platforms that this course is built on |

Links to external resources were checked in December 2026. If one breaks, search for the title; most resources are widely mirrored.
