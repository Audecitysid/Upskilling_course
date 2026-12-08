# Course Notebooks

Short, runnable workshops that support the chapters. They are **guided builds**, not labs: every notebook explains the algorithm, implements it step by step, and leaves the lab-sized work to the chapter.

| # | Notebook | Chapter | Public data | Time | Status |
|---|---|---|---|---|---|
| 01 | [The Domain Analysis Canvas for Text-to-SQL](./01_text_to_sql_canvas_walkthrough.ipynb) | [13](../chapters/part_C_domain_analysis.md#chapter-13-analysing-your-target-domain) | BIRD Mini-Dev | ≈ 1 h | Available |
| 02 | Column Mapper in Three Tiers | [15](../chapters/part_D_production_pipelines.md#chapter-15-deterministic-first-llm-second-design) | Abt-Buy | ≈ 1.5 h | Planned |
| 03 | Replay from Stage N | [16](../chapters/part_D_production_pipelines.md#chapter-16-staged-pipelines-and-intermediate-artifacts) | mini-forge artifacts | ≈ 1 h | Planned |
| 04 | Repair Loop with Guards | [17](../chapters/part_D_production_pipelines.md#chapter-17-generation-and-verification-loops) | generated Python | ≈ 2 h | Planned |
| 05 | HTML → Canonical Element Graph | [18](../chapters/part_D_production_pipelines.md#chapter-18-reference-architecture-1--evidence-to-code-generator) | Sauce Demo | ≈ 1.5 h | Planned |
| 06 | Grounding with Scores | [20](../chapters/part_D_production_pipelines.md#chapter-20-reference-architecture-3--never-fail-document-to-artifact-pipeline) | Automation Exercise / Restful-Booker | ≈ 1.5 h | Planned |

> Build order: the notebooks follow the course order, but you can do them independently. Each one is a workshop, not a prerequisite for the lab.

## How to run

The notebooks use the Python standard library where possible. Install Jupyter once in the environment you use for the course:

```bash
uv pip install jupyterlab
# or, with pip:
python -m pip install jupyterlab
```

Then start Jupyter from this folder and open a notebook:

```bash
jupyter lab
```

Each notebook downloads its public data into `data/` on first run and reuses it afterwards. `data/` is git-ignored; do not commit datasets.

## Conventions

- The notebooks are **offline-friendly**: download cells fail with a clear message and the manual URL, and any model call is optional.
- Every notebook ends with a short **Your turn** section and a **model answer** you open only after doing the work.
- They use the same public datasets as the labs. See the [Datasets Guide](../guides/datasets.md) for licences, download commands and alternatives.
- If a notebook and a chapter disagree, the chapter is authoritative; please open an issue or note it in `SELF_REVIEW.md`.
