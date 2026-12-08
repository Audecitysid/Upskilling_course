# Agentic-AI course survey (checked Dec 2026)

Every URL below was fetched or appeared in a fetched page or search result. HF course pages returned 403 to the fetcher, so I used HF's raw GitHub README and `_toctree.yml` instead. Anything I couldn't confirm is marked **[unverified]**.

---

## 1. DeepLearning.AI: "Agentic AI" (Andrew Ng)
- **URL:** https://www.deeplearning.ai/courses/agentic-ai/ (lessons are hosted at learn.deeplearning.ai/courses/agentic-ai)
- **Provider:** DeepLearning.AI. The page says "Updated Oct 30, 2026".
- **Cost:** Free to audit (videos and forum only). The graded assignments and certificate need Pro, at $25/mo billed annually or $30/mo billed monthly.
- **Length:** 9h55m, with 31 video lessons, 7 code examples and 8 graded assignments.
- **Level and prerequisites:** Intermediate. Needs intermediate Python and a basic understanding of LLMs and APIs.
- **Modules, in order:**
  1. **Intro to Agentic Workflows:**
     - What is agentic AI?
     - Degrees of autonomy
     - Benefits
     - Applications
     - Task decomposition
     - Evaluating agentic AI (evals)
     - Agentic design patterns
     - Lab: research agent (1h)
  2. **Reflection:**
     - Reflection to improve outputs
     - Why not just direct generation?
     - Chart-generation workflow
     - Evaluating the impact of reflection
     - External feedback
     - Labs: chart generation, SQL generation
     - Graded lab
  3. **Tool use:**
     - What are tools?
     - Creating a tool
     - Tool syntax
     - Code execution
     - MCP
     - Labs: functions into tools, email assistant
     - Graded lab
  4. **Practical tips:**
     - Evals
     - Error analysis and prioritising next steps
     - Component-level evals
     - Fixing problems
     - Latency and cost optimisation
     - Development process summary
  5. **Highly autonomous agents:**
     - Planning workflows
     - Creating and executing LLM plans
     - Planning with code execution
     - Multi-agentic workflows
     - Communication patterns
     - Labs: customer-service agent, market-research team
     - Graded assignment
- **Hands-on:** Ungraded Jupyter code examples (about 15 min each), a quiz per module, graded code assignments (Pro), and a certificate (Pro).
- **LLM → agent bridge:**
  1. Define "agentic" as a spectrum of autonomy and show that workflows beat one-shot prompts.
  2. Teach task decomposition.
  3. Teach four patterns built from scratch in Python: reflection → tool use → planning → multi-agent. The description says it builds each from first principles before frameworks.
  4. Put evals first (Module 1), then error analysis in Module 4.
- **Why it matters:** It is the closest match to your audience and arc. It is framework-free and eval-centric.
- **Other DLAI agent courses:** The catalog lists 48 "Agents" topic items and a new "Agent Harness Engineering" course (https://www.deeplearning.ai/courses/agent-harness-engineering). I did not fetch individual short courses, so check titles before citing them.

## 2. Hugging Face Agents Course
- **URL:** https://huggingface.co/learn/agents-course (README at https://github.com/huggingface/agents-course)
- **Provider and cost:** Hugging Face. Free, with certificates and a leaderboard.
- **Length:** Not stated on the pages I could read **[unverified]**.
- **Prerequisites:** Basic Python and basic knowledge of LLMs (README).
- **Modules (from `_toctree.yml`):**
  - **Unit 0:** Welcome, onboarding, Discord.
  - **Unit 1, Intro to Agents:**
    - What is an Agent?
    - Quick Quiz 1
    - What are LLMs?
    - Messages and special tokens
    - What are Tools?
    - Quick Quiz 2
    - Thought-Action-Observation cycle
    - Thought / ReAct
    - Actions
    - Observations
    - Dummy Agent Library
    - First agent with smolagents
    - Final quiz
  - **Bonus 1:** Fine-tuning an LLM for function-calling.
  - **Unit 2, Frameworks:**
    - 2.1 smolagents: why smolagents, code agents, tool-calling agents (code vs JSON actions), tools, retrieval agents, multi-agent, vision/browser agents.
    - 2.2 LlamaIndex: components, tools, agents, workflows.
    - 2.3 LangGraph: building blocks, first graph, document-analysis graph.
  - **Bonus 2:** Observability and evaluation.
  - **Unit 3:** Agentic RAG. The use case is a "Gala agent".
  - **Unit 4:** Final project on the GAIA benchmark, with automated evaluation, a leaderboard and a "Certificate of Excellence".
  - **Bonus 3:** Agents in games (Pokémon).
- **Hands-on:** Quick quizzes, a notebook-style tutorial in every unit, and a GAIA final assignment.
- **LLM → agent bridge:** The sequence is the best for newcomers:
  1. What is an agent?
  2. What an LLM is, including chat templates and special tokens.
  3. Tools.
  4. The Thought→Action→Observation loop (ReAct).
  5. A "dummy" hand-rolled agent library.
  6. A real framework.
- **Why it matters:** It is the cleanest "from raw LLM messages to the loop" sequence. It also compares three frameworks side by side.

## 3. Microsoft "AI Agents for Beginners"
- **URL:** https://github.com/microsoft/ai-agents-for-beginners. Short link: aka.ms/ai-agents-beginners. It had about 82k stars at the time of fetching.
- **Provider and cost:** Microsoft. Free under the MIT licence.
- **Length:** 18 lessons. The README gives no hours.
- **Prerequisites:** None formal. The README points first-time GenAI builders to "Generative AI for Beginners" (21 lessons). Code samples use Microsoft Agent Framework and Foundry Agent Service V2, which need an Azure account. Some samples support OpenAI-compatible alternatives.
- **Lessons:**
  - 01 Intro to AI Agents and use cases
  - 02 Exploring agentic frameworks
  - 03 Agentic design patterns
  - 04 Tool use
  - 05 Agentic RAG
  - 06 Building trustworthy agents
  - 07 Planning design
  - 08 Multi-agent
  - 09 Metacognition
  - 10 AI agents in production
  - 11 Agentic protocols (MCP, A2A, NLWeb)
  - 12 Context engineering
  - 13 Agent memory
  - 14 Microsoft Agent Framework
  - 15 Computer-use / browser agents
  - 16 Deploying scalable agents
  - 17 Local AI agents
  - 18 Securing AI agents
- **Hands-on:** Each lesson has a README, a short video (videos exist for lessons 1–13) and Python samples in `code_samples`, plus extra links. There are no graded quizzes or certificate in what I read.
- **LLM → agent bridge:** Concepts and use cases first, then framework survey, then design patterns, then tool use. RAG, trust, planning and multi-agent follow, then protocols, context and memory, and finally production and security.
- **Why it matters:** It has the broadest topic list and closely matches your arc. It is also Azure-flavoured, so lesson content needs adapting.

## 4. Kaggle × Google: "5-Day AI Agents Intensive" (self-paced)
- **URL:** https://www.kaggle.com/learn-guide/5-day-agents
- **Provider and cost:** Google and Kaggle. Free. It ran live Nov 10–14, 2025 and is now a self-paced learn guide.
- **Length:** Five "days", each with a whitepaper, a podcast and codelabs.
- **Prerequisites:** Third-party summary: working Python, a Kaggle account and a Google AI Studio API key. Day 1 needs no code.
- **Days:**
  1. Introduction to Agents.
  2. Agent Tools & Interoperability with MCP.
  3. Context Engineering: Sessions & Memory.
  4. Agent Quality. Covers observability, logs/traces/metrics, LLM-as-a-judge and human-in-the-loop evaluation. Two codelabs: "implement observability" and "evaluate your agents".
  5. Prototype to Production. Covers A2A multi-agent and deploying to Vertex AI Agent Engine.
- **Hands-on:** Kaggle notebooks/codelabs (Gemini + Agent Development Kit), whitepapers and a capstone project.
- **LLM → agent bridge:** It frames agents against "traditional LLM applications", then moves tools → memory/context → quality → production.
- **Newer 2026 edition:** "5-Day AI Agents: Intensive Vibe Coding Course" (June 15–19, 2026), https://www.kaggle.com/learn-guide/5-day-agents-vibecoding. Days:
  1. Intro to Agents & Vibe Coding
  2. Tools & Interoperability
  3. Agent Skills
  4. Security and Evaluation
  5. Spec-Driven Production

  It covers MCP, A2A, A2UI, AP2, UCP, sandboxing and OpenTelemetry trajectory evaluation. It uses Antigravity, ADK and Agents CLI, and the capstone is an expense-approval agent.
- **Earlier course:** The 5-Day Gen AI Intensive (https://www.kaggle.com/learn-guide/5-day-genai) is a good LLM prelude. Its days are foundational models and prompting, embeddings and vector stores, agents, domain LLMs, and MLOps.

## 5. UC Berkeley RDI courses
- **Provider and cost:** UC Berkeley. Slides and recordings are free. The in-person course needs enrollment.
- **Agentic AI (Fall 2025):** http://rdi.berkeley.edu/agentic-ai/f25
  - Instructor: Dawn Song.
  - Format: weekly 2-hour guest lectures on Mondays.
  - Prerequisites: "strongly encouraged" ML/DL background (CS182/188/189), so it is not beginner-friendly.
  - Lectures:
    - Intro
    - LLM agents overview (Yann Dubois, OpenAI)
    - System design evolution (Yangqing Jia, NVIDIA)
    - Post-training verifiable agents (Jiantao Jiao, NVIDIA)
    - Agent evaluation & project overview
    - Training agentic models (Weizhu Chen, Microsoft)
    - Multi-agent AI (Noam Brown, OpenAI)
    - Predictable noise in LLM evals (Sida Wang, Meta)
    - Agents for scientific discovery (James Zou, Stanford)
    - Real-world deployment lessons (Clay Bavor, Sierra)
    - Multi-agent systems (Oriol Vinyals, DeepMind)
    - Embodied agents (Peter Stone)
    - Agentic AI safety & security (Dawn Song)
  - Hands-on: A course project and the AgentX–AgentBeats competition (https://rdi.berkeley.edu/agentx-agentbeats), plus readings.
- **LLM Agents (Fall 2024, the original MOOC):** https://rdi.berkeley.edu/llm-agents/f24. The page links the MOOC at llmagents-learning.org/f24.
  - Topics: LLM foundations, reasoning, planning and tool use, agent infrastructure, RAG, code generation, multimodal and robotics agents, evaluation, privacy/safety/ethics, human-agent interaction, multi-agent collaboration.
- **Advanced LLM Agents (Spring 2025):** https://rdi.berkeley.edu/adv-llm-agents/sp25
  - Topics: inference-time reasoning, post-training, search and planning, agentic workflow and function calling, code generation and verification, math, theorem proving.
- **Use for you:** As a source of reading lists and safety/eval lectures, not as a spine. The MOOCs are research-flavoured lectures with no beginner labs.

## 6. LangChain Academy
- **URL:** https://academy.langchain.com/ (Build collection: https://academy.langchain.com/collections/build)
- **Cost:** The FAQ says course content is always free. The paid item is the LangChain Certified Agent Engineer exam. A LangSmith account is optional.
- **Courses:**
  - Introduction to LangChain – Python
  - Introduction to LangGraph – Python (https://academy.langchain.com/courses/intro-to-langgraph)
  - Introduction to Deep Agents
  - Project: Ambient Agents with LangGraph (email assistant)
  - Quickstart: LangSmith Essentials
  - Building and Deploying Managed Agents
  - dcode Essentials
- **Intro to LangChain – Python:** https://academy.langchain.com/courses/foundation-introduction-to-langchain-python. Free, 30 lessons, 1.5h of video.
  - **Module 1:** Foundational models → Tools → Short-term memory → Multimodal messages → *Personal Chef* project.
  - **Module 2:** MCP → Context and state → Multi-agent systems → *Wedding Planner* project.
  - **Module 3:** Middleware → Managing long conversations → Human-in-the-loop → Dynamic agents → *Email Assistant* project, plus an Agent Chat UI bonus.
- **Framework layering explained in the FAQ:** LangGraph is the runtime, LangChain the framework and Deep Agents the harness. This is a useful way to teach framework choice.
- **Bridge:** Starts at the model, adds tools and memory, then MCP, state and multi-agent, then production controls (middleware, human-in-the-loop). Each module ends with a project.

## 7. Anthropic Academy
- **URL:** https://academy.claude.com/courses (Skilljar front page at https://anthropic.skilljar.com/). All the courses I saw were free, with completion badges, but I did not see an explicit "free" label **[unverified]**.
- **Most relevant courses:**
  - **Building with the Claude API** (https://academy.claude.com/courses/building-with-the-claude-api). 67 lessons, 8 quizzes, 9h, badge.
    - Prerequisites: proficient Python, basic JSON, and an API key.
    - Sections: Accessing the API (9), Prompt engineering and evals (6), Tool use (13), RAG and agentic search (7), MCP (11), Claude Code and computer use (4), Agents and workflows (8).
    - The agents section covers parallelisation, chaining and routing, plus debugging.
  - **Tool use with the Messages API:** https://academy.claude.com/courses/tool-use-with-the-messages-api. 9 lessons, 1.5h. It is explicitly *not* introductory and assumes you have hand-written the tool loop. It covers tool descriptions, strict tool use, parallel tool calls, streaming, the code-execution and web-search tools, computer use, and prompt caching.
  - **Claude Platform 101:** https://academy.claude.com/courses/claude-platform-101. 13 lessons, 1.5h. Named by the tool-use course as the place to learn the tool loop first. I did not fetch its outline.
  - **Introduction to MCP:** 10 lessons, 1h.
  - **MCP: Advanced topics:** 11 lessons, 1.5h.
  - **Introduction to subagents:** 4 lessons, 45 min.
  - **Introduction to agent skills:** 6 lessons, 1h.
  - **Introduction to evals:** 4 lessons, 1h.
  - **Building effective human-agent teams (beta):** 5 lessons, 45 min.
- **Bridge:** API basics → prompting and evals → tool use → RAG → MCP → workflows vs agents.
- **Why it matters:** It treats evals as a separate skill, and "workflows (chain, route, parallelise) vs. agents" is a clear framing.

## 8. OpenAI resources
- **Agents SDK (Python):** https://github.com/openai/openai-agents-python. A lightweight multi-agent workflow framework, MIT licence, with docs at openai.github.io/openai-agents-python/ and an `examples` folder.
- It is a framework and docs, not a structured course. I did not verify the OpenAI Cookbook agent content or "A practical guide to building agents", so I'm not citing them.
- Use it for the Agents SDK segment of the framework section. Ed Donner's course below builds on it.

## 9. Coursera
- **IBM RAG and Agentic AI Professional Certificate:** https://www.coursera.org/professional-certificates/ibm-rag-and-agentic-ai
  - Paid (Coursera Plus). Advanced level, 10 courses, about "8 weeks at 3 hours a week" as listed. 127k enrolled.
  - Needs Python experience.
  - Courses 1–6, with hours:
    1. Develop Generative AI Applications: Get Started (10h)
    2. Build RAG Applications: Get Started (7h)
    3. Vector Databases for RAG (9h)
    4. Advanced RAG with Vector Databases and Retrievers (8h)
    5. Build Multimodal Generative AI Applications (9h)
    6. Fundamentals of Building AI Agents
    - The remaining four were truncated and I didn't read them.
  - Tools: LangChain, LangGraph, CrewAI, AG2, BeeAI, MCP, Chroma, Gradio.
  - Hands-on: Labs, portfolio projects and a capstone project.
  - Bridge: GenAI app → RAG → vector DBs → function calling → agents. It is RAG-first, the reverse of the others.
- **IBM Building and Managing Agentic Teams Professional Certificate:** https://www.coursera.org/professional-certificates/ibm-building-and-managing-agentic-teams
  - A manager-level course on watsonx Orchestrate with 5 courses of about 23–25h each. It is not developer-focused, but its governance and oversight modules are useful.
- **Vanderbilt:** Search results list Vanderbilt's "Generative AI Software Engineering" and "Generative AI Strategic Leader". I did not verify its agent content.
- The Coursera search page (https://www.coursera.org/courses?query=agentic%20ai) also mentions an "Agentic AI and AI Agents for Leaders" specialization.

## 10. Udemy: Ed Donner "AI Engineer Agentic Track: The Complete Agent & MCP Course"
- **URL:** https://www.udemy.com/course/the-complete-agentic-ai-engineering-course/
- **Provider and cost:** Ed Donner and Ligency. Paid (price not shown). Rating 4.7 from 53k ratings, 436k students, last updated 9/2026.
- **Length:** 6 sections (weeks), 132 lectures, 20h52m.
- **Prerequisites:** Python. The course says it also suits beginners with a steeper climb.
- **Setup:** UV package manager, Cursor, GitHub repo `ed-donner/agents` with guides and Jupyter labs. Free model options (Gemini free tier, OpenRouter, DeepSeek, Ollama) are documented so no API spend is needed.
- **Weeks:**
  1. **Foundations.** Opens with a no-code n8n agent demo and defines an agent as "an LLM calling tools in a loop to achieve a goal". Ends with a deployed "Career Digital Twin".
  2. **OpenAI Agents SDK.** Builds an SDR sales agent and a Deep Research team.
  3. **CrewAI.** Stock picker and a 4-agent engineering team in Docker.
  4. **LangGraph.** "Sidekick", a browser-operating agent.
  5. **Frameworks tour.** AutoGen (Agent Creator), Google ADK, AWS Strands.
  6. **MCP.** Capstone trading floor with 4 agents, 6 MCP servers and 44 tools.
- **Hands-on:** 8 projects, labs and a final capstone. I didn't see a certificate or graded quizzes.
- **Bridge:** "Show first, define second." The demo comes before any theory, and the course then repeats the one-line definition in every framework.

## 11. Stanford
- **Stanford Online "Agentic AI" program:** https://online.stanford.edu/programs/agentic-ai
  - Paid professional program. Needs Python, basic LLM/API familiarity and ML foundations.
  - Covers test-time scaling, self-improvement (verifiers, RL, search), tool use, retrieval and long-term memory, planning and evaluation.
  - Includes an exercise building a self-improving method, a deep research agent and a small-scale agent.
  - I did not read the full syllabus.
- **CS 224V Agentic AI (Fall 2026, Monica Lam):** I did not fetch a Stanford page. A third-party summary (https://www.beri.net/learning/stanford-cs224v-agentic-ai-fall-2026) says slides are public and the course is advanced. Do not cite it as primary.

## 12. freeCodeCamp
- **"Agentic AI using LangGraph – Build AI Agents & Automate Workflows":** https://www.freecodecamp.org/news/agentic-ai-using-langgraph-build-ai-agents-automate-workflows
  - Free, 24h YouTube course. Page dated July 2026.
  - Chapters in the video index: "Evolution from LLMs to Agentic AI" (00:08:33), "Agentic AI: Core Characteristics & Components" (00:41:26), "Asynchronous Programming for AI Agents" (01:33:18).
  - Covers LangChain/LangGraph, Pydantic, sequential/parallel/conditional workflows, memory, RAG, human-in-the-loop, streaming, and Docker/GitHub Actions deployment to AWS and Render.
  - Projects include a custom ChatGPT, a trip planner and an auto-content agent.
  - It is beginner-oriented but the quality is unverified.

---

# Synthesis

## (a) Common concept order for teaching what an agent is
Across HF, Microsoft, DLAI, Kaggle, Ed Donner and LangChain, the order is consistent:
1. **LLM limits.** An LLM is a text predictor with no actions, a knowledge cutoff and no memory. Messages, roles and chat templates come here (HF, Anthropic).
2. **Agent definition as a spectrum.** "LLM + tools + loop + goal" (Ed Donner), degrees of autonomy (DLAI), and agent vs workflow (Anthropic).
3. **Tools / function calling.** Functions become JSON schemas, the model emits a call and your code executes it. The tool loop is hand-written once.
4. **The loop.** Thought → Action → Observation, which is ReAct (HF), plus stop conditions.
5. **Design patterns.** Reflection, tool use, planning, multi-agent (DLAI, Microsoft).
6. **Frameworks, only after hand-built loops.** HF, DLAI and Ed Donner all build a "from scratch" version before introducing any framework.
7. **Memory, context, RAG, MCP and protocols.** The trio of sessions, memory and context engineering is a top-level unit in Kaggle and Microsoft.
8. **Quality and trust.** Evals, observability, guardrails and security.
9. **Production and capstone.**

Your arc matches this order. The differences are that most courses put evals and error analysis early, not late (DLAI), and that several add a concrete demo before the definition (Ed Donner).

## (b) Concepts others cover that your arc misses
- **Evals as a first-class thread.** DLAI introduces evals in Module 1 and covers error analysis, component-level evals and LLM-as-a-judge. Kaggle Day 4 and Anthropic's separate evals course do the same. Your arc puts evals late.
- **Workflows vs agents.** Chaining, routing and parallelisation come before autonomy (Anthropic, DLAI).
- **Reflection** and **planning** as named patterns (DLAI, Microsoft).
- **Structured outputs, prompt engineering and tokens.** These are the real LLM prerequisites (Anthropic, HF special tokens).
- **Human-in-the-loop** and **middleware** (LangChain, Kaggle).
- **Agent-to-agent protocols:** A2A, plus emerging payments and UI protocols (Kaggle, Microsoft).
- **Computer-use / browser agents** (Microsoft, Anthropic).
- **Code-as-action agents** (HF smolagents code agents, DLAI planning with code execution).
- **Cost and latency optimisation, and prompt caching** (DLAI, Anthropic).
- **Cost control and local or free models** (Ed Donner, Microsoft local agents).
- **Agent skills and subagents** (Anthropic, Kaggle 2026).
- **Benchmarks** such as GAIA (HF, Berkeley).
- **Governance and human oversight** (Microsoft trust lesson, IBM teams).
- **Sandboxing and trust boundaries** (Kaggle 2026, Microsoft security).
- **Context engineering** (Microsoft lesson 12, Kaggle Day 3).
- **Spec-driven development / vibe coding** (Kaggle 2026 edition).

## (c) Best three courses as a workshop spine
1. **DeepLearning.AI "Agentic AI".** It is framework-light and teaches the patterns in Python. It front-loads evals and error analysis. It is intermediate-level and its structure is closest to your arc. Borrow the five-module structure and the labs. Note that graded labs sit behind Pro.
2. **Hugging Face Agents Course, Unit 1 plus Bonus 2 (observability and evaluation).** It is the best on-ramp from raw LLM messages to the ReAct loop, with quizzes at each step and a hand-rolled dummy agent. Use Unit 1 as the LLM → agent bridge. Its three-framework Unit 2 also helps with the framework segment. It is fully free.
3. **Microsoft "AI Agents for Beginners"** for breadth: protocols, context engineering, memory, production and security lessons that fill your later modules. It is free and forkable, but needs Azure by default, so port the samples to your stack.

**Honourable mentions as supporting material:**
- **Kaggle 5-Day** for the tools → context → quality → production day structure, and for its whitepaper-plus-codelab format and observability material.
- **LangChain Academy** for project-per-module structure.
- **Anthropic Academy** for prompting, tool use and evals depth.
- **Ed Donner's Udemy** for project-driven motivation.

## Gaps and caveats
- HF course pages and the DeepLearning.AI short-course catalogue details weren't fetched directly, so HF duration is unknown and I could not list DLAI short courses by name.
- Not verified: the OpenAI Cookbook courses, individual Vanderbilt course contents, IBM courses 7–10, Claude Platform 101's outline, and Stanford CS 224V from a Stanford URL.
- The Berkeley MOOC link at llmagents-learning.org/f24 appears in the Spring 2025 page text but I did not fetch it.
