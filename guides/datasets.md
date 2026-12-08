# Lab Datasets Guide

Every lab uses **public data** you can download in minutes. Nothing has to be built by the course team.

Where a lab needs a small amount of your own input (for example, 15 questions about a folder of documents), the lab gives you a template. That step takes 15–30 minutes and is part of the learning, because writing your own eval items is a core skill (Chapter 22).

> **Licences.** All sources below are publicly available for learning. Check each source's licence page before reusing the data outside the course. Never commit large datasets to git. Add `data/` to `.gitignore` and include a download script instead.

## Quick reference

| Lab | Dataset | Where | What you use |
|---|---|---|---|
| 4 Reliable Extractor | **Customer Support Tickets** (Tobi-Bueck) | https://huggingface.co/datasets/Tobi-Bueck/customer-support-tickets | 40 English tickets; labels: `queue`, `priority`, `type` |
| 5 Three Workflows | Same tickets dataset | (same) | 50 *different* English tickets; `type` is the category label |
| 6 Zero-Framework Agent | **Microsoft *Generative AI for Beginners*** lesson READMEs, plus the **Dirty Cafe Sales** CSV | https://github.com/microsoft/generative-ai-for-beginners · https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training | 8 lesson `README.md` files plus 1 CSV form your `workspace/`. You write 15 questions (template in the lab) |
| 7 Text-to-SQL | **BIRD Mini-Dev** (SQLite) | https://huggingface.co/datasets/birdsql/bird_mini_dev | One database plus 30 of its questions, with gold SQL. Use `difficulty = challenging` as "multi-step" |
| 10 Architecture Zoo | **RAG Mini Wikipedia** | https://huggingface.co/datasets/rag-datasets/rag-mini-wikipedia | The `text-corpus` passages as the offline collection; topics taken from the `question-answer` split |
| 11 MCP plus index | **TinyDB** (a small pure-Python library) | https://github.com/msiemens/tinydb | The library to index; its docs (https://tinydb.readthedocs.io/) are the "evidence" |
| 12 mini-forge | Dirty Cafe Sales (Example A); RAG Mini Wikipedia (Example B) | (links above) | 10,000 messy transactions; Q&A over passages |
| 13 Canvases | **Your own domain** | — | 10 examples you collect yourself |
| 15 Tiered Extractor and Matcher | **Abt-Buy** entity-resolution benchmark (Leipzig) | https://leutzsch.informatik.uni-leipzig.de/research/projects/benchmark-datasets-for-entity-resolution · mirror: https://huggingface.co/datasets/matchbench/Abt-Buy | 200 Abt products ("requests") matched against the Buy catalogue; the perfect-mapping file holds the labels |
| 17 Guarded Repair Loop | Track (b): **JSON Schema Store**. Track (c): **BIRD Mini-Dev** | https://www.schemastore.org/ · (BIRD link above) | Real-world JSON Schemas (e.g., a CI workflow schema) as verifiers; SQL track reuses Lab 7 |
| 18 Evidence-to-Code | **Sauce Demo** and **The Internet** practice sites | https://www.saucedemo.com/ · https://the-internet.herokuapp.com/ · https://demo.playwright.dev/todomvc | Capture 3 pages (login → inventory → cart) with Playwright |
| 19 Mini Supervisor | TinyDB (same as Lab 11) | (above) | You write 10 feature requests from a template |
| 20 Integration project | Choose a track (below) | — | Two "messy documents" plus labels |
| 21–23 | Your Lab 20 project | — | — |

## Preparing each dataset

### Customer Support Tickets (Labs 4–5)
```python
from datasets import load_dataset
ds = load_dataset("Tobi-Bueck/customer-support-tickets", split="train")
en = ds.filter(lambda r: r["language"] == "en").shuffle(seed=42)
lab4 = en.select(range(40))        # extraction + eval
lab5 = en.select(range(40, 90))    # workflows + eval
lab4.to_json("data/tickets_lab4.jsonl"); lab5.to_json("data/tickets_lab5.jsonl")
```
- Use `subject` plus `body` as the input text. The labels are `queue`, `priority` and `type`.
- **Make it messy (Lab 4):** for about a third of the rows, remove the subject, or append a forwarded-email footer. A 10-line script is enough.

### Workspace for Lab 6
1. Copy the `README.md` of 8 lessons from *Generative AI for Beginners* into `workspace/docs/`.
2. Put `dirty_cafe_sales.csv` (download from Kaggle) into `workspace/data/`.
3. Write `questions.jsonl` with 15 items:
   - 5 lookups ("Which lesson covers function calling?");
   - 5 calculations on the CSV ("Total spent on Coffee paid by cash?");
   - 5 cross-file questions.

   Record the expected answer for each item. You compute the CSV answers with pandas, so they are ground truth.

### BIRD Mini-Dev (Labs 7 and 17)
```python
from datasets import load_dataset
q = load_dataset("birdsql/bird_mini_dev")["mini_dev_sqlite"]
```
- The SQLite database files come in the **complete Mini-Dev package**; the download link is on the dataset card.
- Pick **one** database, e.g. `california_schools`, and up to 30 of its questions.
- The expected rows are whatever the gold `SQL` returns when you run it.
- Each database ships `database_description/*.csv` with column descriptions. These are also useful in Lab 20's SQL track.

### RAG Mini Wikipedia (Labs 10 and 12)
```python
from datasets import load_dataset
passages = load_dataset("rag-datasets/rag-mini-wikipedia", "text-corpus")["passages"]
qa = load_dataset("rag-datasets/rag-mini-wikipedia", "question-answer")["test"]
```
- Use passage IDs as citation IDs.
- Lab 10: take 10 topics from the entities that appear in the `qa` questions.

### Abt-Buy (Lab 15)
- Download the zip from the Leipzig page. It holds `Abt.csv`, `Buy.csv` and the `abt_buy_perfectMapping.csv` labels.
- Sample 200 Abt rows as the "requests" and use all of Buy as the "catalogue".
- **Header-mapping exercise:** rename the Abt columns, e.g. `name` → `Product Title` and `description` → `Desc.`. Add two junk title rows above the header, so that header detection has something to do.

### Practice websites (Lab 18)
- **Sauce Demo:** test users are listed on the login page. Elements carry `data-test` attributes, which are ideal for practising stable-locator scoring.
- **The Internet:** single-problem pages such as dynamic IDs and frames. Useful for brittle-locator edge cases.

### TinyDB (Labs 11 and 19)
```bash
git clone https://github.com/msiemens/tinydb data/tinydb
```
- Index the `tinydb/` package.
- Lab 19: write 10 feature requests (template in the lab), e.g. "count documents matching a field value".
- The docs serve as the augmenter's evidence that a capability exists.

### Lab 20 tracks (choose one)
| Track | Document 1 (messy spec) | Document 2 (messy records) | Labels or verifier |
|---|---|---|---|
| **API tests** | Print the **Restful-Booker** API docs to PDF: https://restful-booker.herokuapp.com/apidoc/ | Copy the 14 practice APIs from **Automation Exercise** (https://automationexercise.com/api_list) into a spreadsheet with inconsistent headers | The expected status codes listed on that page; a compiler or schema check for your generated tests |
| **Invoices** | **Invoices (Donut)** dataset, with images saved as PDFs: https://huggingface.co/datasets/katanaml-org/invoices-donut-data-v1 | A vendor master spreadsheet you derive from the `seller` fields, with deliberate typos | The ground-truth JSON (`gt_parse`) in the dataset; an arithmetic check (net + VAT = gross) |
| **Text-to-SQL** | A BIRD database's `database_description/*.csv` files, printed to PDF | BIRD Mini-Dev questions for that database, exported to a spreadsheet | The gold SQL results; SQLite `EXPLAIN` |
| **Your own domain** | Any public document collection relevant to your capstone | Any public table relevant to your capstone | You define them; they must satisfy the Ch 13 canvas |

### Workshop extras (Ch 13 and 13b)
- **Text-to-SQL canvas walkthrough (Ch 13):** use BIRD as the worked example.
- **Test-automation samples (Ch 13b):** read the test cases at https://automationexercise.com/test_cases and the Gherkin examples in the Cucumber reference. Then look at the page-object example in the Selenium docs.
