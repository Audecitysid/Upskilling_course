# Additional Notes and Case Studies

Course-authored material that **does not exist anywhere else**. It is drawn from a real production agentic platform and **anonymized**: no company, product, repository, endpoint, table or person names, no source code, and no secrets.

Two kinds of documents:
- **Case Notes (CN):** stories of design decisions, failures and trade-offs.
- **Algorithm Notes (ALG):** precise, reusable algorithms with pseudocode, thresholds and decision rules.

## The anonymized systems
| Alias | What it does | Shape |
|---|---|---|
| **PageGen** | Turns web-page evidence (HTML, recorded journeys, screenshots) into page-object code | Service pipeline with a verify/fix loop; a ReAct agent exists but isn't used on the main path |
| **ScriptSupervisor** | Turns spreadsheet test cases plus existing page objects into a compilable test project | LangGraph supervisor/router with a modern linear pipeline and a legacy repair graph |
| **ApiForge** | Turns a PDF API document plus a spreadsheet of test cases into a compilable API test project | 18-stage never-fail pipeline |

## Anonymization rules (for authors)
1. No real names of companies, teams, people, repos, hosts, URLs, tables or environment variables.
2. No source code copied. Pseudocode is written fresh.
3. Numbers (thresholds, limits) may be kept; they are engineering parameters, not secrets.
4. Gateway or environment path prefixes are generalized (e.g., "infrastructure prefix segments such as `api`, `ext`, `int`").
5. Incident data is either aggregated or synthetic. Where numbers are illustrative, this is stated.

## Index

### Case Notes
| # | Title | Chapters |
|---|---|---|
| [CN01](./CN01_why_test_automation.md) | Why our team built agents for test automation | 1 |
| [CN02](./CN02_trustworthy_llm_json.md) | Making LLM JSON trustworthy | 4, 12 |
| [CN03](./CN03_react_defined_pipeline_shipped.md) | We defined a ReAct agent but shipped a fixed tool pipeline | 6, 18 |
| [CN04](./CN04_one_platform_many_architectures.md) | One platform, many architectures | 10 |
| [CN05](./CN05_compiling_through_mcp.md) | Compiling through a remote build server (MCP) | 11, 17 |
| [CN06](./CN06_good_first_domain.md) | Why test automation was a good first domain | 13 |
| [CN07](./CN07_three_persistence_strategies.md) | Three agents, three persistence strategies | 14 |
| [CN08](./CN08_where_the_llm_is_called.md) | Where the LLM is (and isn't) called | 5, 15 |
| [CN09](./CN09_it_compiled_but_useless.md) | It compiled, but it was useless (post-mortem) | 12, 16, 23 |
| [CN10](./CN10_freeze_lists_and_rollbacks.md) | Freeze lists and rollbacks | 7, 17 |
| [CN11](./CN11_vision_as_second_opinion.md) | Vision as a second opinion | 18 |
| [CN12](./CN12_stop_reading_raw_source.md) | Why we stopped letting the LLM read raw source | 7, 19 |
| [CN13](./CN13_eighteen_stages_one_rule.md) | Eighteen stages, one rule | 20 |
| [CN14](./CN14_secrets_in_source_tree.md) | Secrets in the source tree (and other anti-patterns) | 2, 21 |
| [CN15](./CN15_cross_stage_inconsistencies.md) | Cross-stage inconsistencies we found while writing this course | 16, 22 |

### Algorithm Notes
| # | Algorithm | Used in chapters |
|---|---|---|
| [ALG01](./ALG01_layered_pdf_anchor_scanner.md) | Layered anchor scanner for API operations in PDFs | 15, 20 |
| [ALG02](./ALG02_tiered_column_mapper.md) | Tiered spreadsheet header detection and column mapping | 15 |
| [ALG03](./ALG03_contract_grounding_scoring.md) | Contract grounding: scoring, verdicts and the LLM tie-breaker | 15, 20 |
| [ALG04](./ALG04_payload_precedence_ladder.md) | Payload precedence ladder and deterministic JSON repair | 2, 15 |
| [ALG05](./ALG05_slot_resolution_taxonomy.md) | Slot resolution taxonomy and the quarantine route | 13, 15, 20 |
| [ALG06](./ALG06_safety_classification_policy.md) | Safety classification and the execution-policy lock | 10, 13, 21 |
| [ALG07](./ALG07_scenario_outline_clustering.md) | Clustering similar cases into parameterized scenarios | 15, 20 |
| [ALG08](./ALG08_step_binding_verifier.md) | Static step-binding verifier | 13b, 17 |
| [ALG09](./ALG09_signal_preservation_metric.md) | Signal-preservation audit and metric | 13, 16, 22, 23 |
| [ALG10](./ALG10_guarded_repair_loop.md) | Guarded compile-and-repair loop | 7, 17 |
| [ALG11](./ALG11_dom_aware_chunking_and_merge.md) | DOM-aware chunking, conditional planning and chunk merging | 4, 18 |
| [ALG12](./ALG12_three_pass_graph_correction.md) | Three-pass journey graph correction (deterministic → vision → harvest) | 18 |
| [ALG13](./ALG13_supervisor_router.md) | Supervisor router and error classification | 9, 17, 19 |
| [ALG14](./ALG14_index_grounded_planning.md) | Index-grounded planning, augmentation and binding audits | 11, 19 |
| [ALG15](./ALG15_never_fail_pipeline_runtime.md) | Never-fail pipeline runtime: shields, envelopes, timers and packaging decisions | 2, 12, 16 |
