# CN05: Compiling Through a Remote Build Server (MCP)

**Chapters:** 11, 17 · **Type:** Integration design

## Situation
Both ScriptSupervisor and ApiForge need to compile generated Java projects. Earlier versions ran Maven locally, and that path was later removed in favor of a remote build service. The team moved away from local builds because of:
- a heavy JDK and Maven toolchain in the Python service image;
- long CPU-bound builds blocking the service's resources;
- dependency downloads requiring network access from the service;
- running build plugins next to the API (a security exposure).

## Decision
Move compilation behind a **remote build server exposed as an MCP tool**. The local Maven path was removed.

## Flow

```
1. upload the project tree to object storage (per file; stop after N consecutive failures)
2. MCP call: compile(project_ref, goals="clean test-compile") → job id
3. poll status every 15 s
     transient error → back off (up to 60 s); give up after 6 consecutive transient errors
     overall per-compile timeout: 300–600 s depending on agent
4. on finish: fetch logs → parse diagnostics:
     "file:[line,col] message" and "file:line: message" → dedupe by (file, line, message)
5. on success: download the compiled tree (optional)
6. on transport failure with no diagnostics → stop; DO NOT start an LLM repair
```

## Lessons
- **A verifier is a tool.** Wrapping it in MCP makes it reusable by any agent and any framework.
- **Separate infrastructure errors from code errors.** Only code errors go into repair ([ALG10](./ALG10_guarded_repair_loop.md)).
- **Async job + polling + backoff** is the standard shape for long-running tools.

## Anti-pattern found
The client shipped with a **default bearer token and a default development URL in code**, used whenever configuration was missing. This is a classic "works on my machine" convenience that becomes a leaked secret. See [CN14](./CN14_secrets_in_source_tree.md).

## Exercises
- Ch 11 lab: build a `run_verifier` MCP server. Add authentication from the environment, which **fails closed** if missing.
