# Self-Assessment Guide: Reviewing Your Own Lab Code with an LLM

This course is self-paced, so no instructor grades your labs. Instead you grade yourself in two layers:

1. **Deterministic checks**: tests, linters, and the lab's acceptance-criteria checklist. *These decide whether your lab is correct.*
2. **An LLM rubric review**: a strict reviewer model checks quality, edge cases, design and security against a rubric. *This finds what tests miss. It is advice, not a grade.*

The protocol follows current evidence on LLM-based grading. Studies of LLM auto-grading for programming courses found that unit-testing first, then using a specific rubric with measurable criteria, works best ([arXiv 2511.14798](https://arxiv.org/abs/2511.14798)). Evaluation research recommends **binary pass/fail criteria with written evidence** instead of 1–10 scores ([Hamel Husain, *Using LLM-as-a-Judge*](https://hamel.dev/blog/posts/llm-judge/index.html)). It also recommends **sampling more than once** and keeping only stable findings ([arXiv 2506.13639](https://arxiv.org/abs/2506.13639)).

---

## 1. Choose your reviewer models (free options)

> Free tiers change often. Check the provider page before relying on a limit. *Last checked: Dec 2026.*

| Option | Cost | Good for | Notes |
|---|---|---|---|
| **ChatGPT** (chatgpt.com) | Free tier | Pasting one or two files | Limited file uploads per day on the free tier |
| **Claude** (claude.ai) | Free tier | Careful line-by-line review | Usage resets in rolling windows |
| **Gemini** (gemini.google.com) / **Google AI Studio API** | Free tier, no card | A second opinion; scripted reviews via the API | Free API tiers may use your data for product improvement. Read the terms. Limits: https://ai.google.dev/gemini-api/docs/rate-limits |
| **Groq API** | Free tier, no card | Fast reviews with open models (e.g., `gpt-oss-20b/120b`) | Limits: https://console.groq.com/docs/rate-limits |
| **OpenRouter `:free` models** | Free, low daily quota | Trying different open models | Limits: https://openrouter.ai/docs/api-reference/limits |
| **Ollama (local)** | Free, runs on your machine | Private review; no data leaves your laptop | Rough guide: 16 GB RAM/VRAM → `gpt-oss:20b`; 24 GB+ → a Qwen coder model. See https://ollama.com/library |

**Not available:** GitHub Models was retired in July 2026 (https://docs.github.com/en/github-models).

**Recommended pairing:** use **two different vendors**, e.g., ChatGPT plus a local Ollama model, or Claude plus Gemini. Two independent reviewers disagree on the noise and agree on the real problems.

Optional tooling for learners who use GitHub:
- **Push to a public repo and open a pull request against yourself.** A free AI reviewer for public repositories (e.g., CodeRabbit) can then comment on it.
- **Fully local review inside VS Code:** run the Continue extension with Ollama.

---

## 2. The protocol (do these steps in order)

| Step | What you do | Why |
|---|---|---|
| **1. Run the tests** | Run the lab's provided tests, your own tests, and a linter (`ruff check .`). Record pass/fail and copy any failure output. **Fix failing tests before you ask an LLM anything.** | Tests are the authority on correctness. An LLM can't replace them. |
| **2. Tick the acceptance checklist** | Go through the lab's *Acceptance criteria* yourself. Mark each item ✅ or ❌ with a one-line note. | It forces you to compare what you built with what was asked. |
| **3. Prepare the input** | Remove secrets (API keys, `.env` content, tokens, internal URLs, personal data). Paste only the files the rubric needs. | Never send credentials to a third party. Free tiers may log your inputs. |
| **4. Review with model A** | Open a **fresh chat** and use the prompt template below, with the lab-specific criteria filled in. | Rubric plus evidence plus no praise keeps the review honest. |
| **5. Demand evidence** | Every finding must quote the line(s) it refers to. **Discard any finding without a quote.** | This filters out hallucinated bugs. |
| **6. Cross-check with model B** | Run the same prompt with a different vendor, or in a second fresh chat with model A. Keep the findings both runs agree on, and investigate the disagreements yourself. | One run is noisy. Agreement between runs is a signal. |
| **7. Verify before fixing** | Reproduce each finding with a test, an assertion or a print statement. Only then change the code. | Models can be confidently wrong. |
| **8. Fix once and re-run** | Apply your fixes, then re-run step 1 and the review once more. | It confirms you didn't break something else. |
| **9. Write a reflection** | Add `SELF_REVIEW.md` to your lab folder, using the [template](../templates/SELF_REVIEW.md): the test results, the checklist, the findings you accepted and rejected (and why), and what you learned. | Reflection is where the learning sticks. It is also your evidence of the work. |

---

## 3. Reviewer prompt template

Copy this, fill in the `<…>` parts and paste your code at the bottom. Each lab provides its own **lab-specific rubric lines**.

```text
You are a strict senior code reviewer assessing a student's lab submission.
Do not praise. Do not rewrite the code. Do not give a full solution.

LAB GOAL:
<one-paragraph goal from the lab>

TEST RESULTS:
<paste: N passed / M failed, plus any failing output>

RUBRIC — for EACH criterion answer PASS, FAIL or UNCLEAR.
For every PASS or FAIL, quote the exact line(s) of code as evidence and give a one-sentence reason.
General criteria:
G1. Meets every stated requirement of the lab goal.
G2. Handles edge cases and errors explicitly (no bare except, no silent failure).
G3. Clear names and structure; functions do one thing.
G4. No hard-coded secrets; untrusted input is validated.
G5. Has meaningful tests for the behaviour that matters.
Lab-specific criteria:
<paste the lab's L1, L2, ... lines>

RULES:
- Only report problems you can quote from the code. If unsure, answer UNCLEAR.
- After the rubric, list at most 5 improvements, ordered by impact, as hints (not code).
- End with: "Most important single fix: ..."

CODE:
<paste files, each preceded by its filename>
```

**Variant: "fix-then-grade".** It is better at finding logic bugs. Ask the model, *"Without showing me code, describe the minimal changes you would make so that every criterion passes, and why."* Then grade yourself from those changes.

---

## 4. Pitfalls to avoid

- **Flattery.** Models like to say "great job". The "do not praise" rule, binary criteria and quoted evidence counter it.
- **Hallucinated bugs or APIs.** Verify each finding by running something (step 7).
- **Trusting a single run.** Use two runs or two models (step 6).
- **Secrets and privacy.** Never paste keys or company data. Use a local model if in doubt.
- **Context limits.** Review one module at a time if the model truncates.
- **Outsourcing the lab.** Use the LLM to *review*, not to *write*. You must be able to explain every line you submit. Disclose AI use in `SELF_REVIEW.md`.

---

## 5. Self-grading scale (record it in `SELF_REVIEW.md`)

| Result | Meaning |
|---|---|
| **Complete** | All tests pass, every acceptance criterion is ✅, and no verified FAIL remains on G1–G5 or the lab-specific criteria |
| **Complete with notes** | All tests and acceptance criteria pass; some verified FAILs remain on G3/G5 or optional criteria, and you documented them |
| **Revise** | Any failing test, any ❌ acceptance criterion, or a verified FAIL on G1, G2 or G4 |

Move on only when a lab is **Complete** or **Complete with notes**.
