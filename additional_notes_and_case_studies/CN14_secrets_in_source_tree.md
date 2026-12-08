# CN14: Secrets in the Source Tree (and Other Anti-Patterns)

**Chapters:** 2, 21 · **Type:** Anonymized security review

Every finding below was observed in the real platform. Each one comes with how it typically happens and how to prevent it.

| # | Finding | How it happens | Impact | Prevention |
|---|---|---|---|---|
| 1 | **Default bearer token and development URL hardcoded** in a build-server client, used when configuration is missing | "Just make it work locally"; the default is never removed | Anyone with repo access can call the build server; the token can't be rotated without a code change | No defaults for secrets; **fail closed**; secret scanning (gitleaks) in CI; Key Vault / managed identity |
| 2 | **Tenant, client and endpoint identifiers hardcoded** in the LLM configuration helper | Copied from a quickstart | Environment coupling; makes reconnaissance easier; mistakes across environments | All identifiers in config; per-environment settings |
| 3 | **CORS allows all origins (`*`)** on the whole API | A fix for a local front-end error | Any website can call the API from a user's browser | An explicit origin allow-list per environment |
| 4 | **Authentication only in the front end.** Users sign in through enterprise SSO in the web UI, but the backend task endpoints don't validate any token; they only record usage in database tables | "The front end already logged the user in" | Anyone who can reach the backend directly (bypassing the UI) can upload and download tasks, and the usage records can be spoofed | Defense in depth: the backend validates the SSO token (JWT signature, audience, expiry) on every request and checks per-user task ownership |
| 5 | **Database helpers swallow exceptions** after rollback and only `print` them | A "don't crash the request" mindset | Silent data loss; the status table goes stale | Raise typed errors; log with context; alert |
| 6 | **ZIP extraction** checks path traversal and a 100 MiB per-file limit, but has **no total-size or entry-count cap** | Only the obvious case was considered | Decompression-bomb DoS | Total size, entry count and compression-ratio limits |
| 7 | **Uploaded documents go straight into prompts** | No threat model for indirect prompt injection | A malicious spreadsheet cell or PDF text could steer LLM stages | Treat inputs as data: delimit them; the LLM may only choose from options or enrich, while deterministic code keeps authority (it largely does, see [CN08](./CN08_where_the_llm_is_called.md)) |
| 8 | **Logging at DEBUG level** in the app entry point | A development setting shipped | Prompts and PII in the logs | Level per environment; redaction |

## What was done well
- A **generate-only** execution policy ([ALG06](./ALG06_safety_classification_policy.md)): generated tests are never run against real systems.
- **Freeze lists and inside-project checks** in the repair loops ([ALG10](./ALG10_guarded_repair_loop.md)).
- **Git branch-name validation** before publishing. Segments may use only letters, digits, `_`, `-`, `.` and `/`; no `..` segments; no leading or trailing `/`.
- Generated auth values are **blank placeholders**, never real credentials ([CN13](./CN13_eighteen_stages_one_rule.md)).
- Deterministic code keeps the authority over identity fields, which limits the blast radius of prompt injection.

## Exercise
Ch 21 lab: run gitleaks, Bandit and pip-audit on your project. Then write a 1-page review in this table format.
