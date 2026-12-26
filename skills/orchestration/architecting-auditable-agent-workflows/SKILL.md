---
name: architecting-auditable-agent-workflows
description: "Use when designing an agent harness with tool permissions, resumable work, approval or evidence requirements."
---

# Architecting Auditable Agent Workflows

Start with one agent, the host's existing tools and a verifiable user outcome. Ask about missing
information only when it changes authority, safety or the definition of done.

## Default path

1. State the outcome, allowed scope and a concrete observation that would prove success.
2. Let the model choose the method, tool, wait time and retries within host limits. Use an existing
   project skill only for missing domain knowledge. Do not preload a library or prescribe a role sequence.
3. Run the narrowest check through the real entry point. Report the outcome, evidence and remaining gap.
   A denied action or missing approval is a blocker. Never turn a model's own summary into authorization.

## Add controls only for an observed risk

| Trigger | Additional control |
|---|---|
| External write or irreversible step | Check authority at execution. Preview the exact target, ask for required approval and verify the result. |
| Durable job or retries | Persist a scoped checkpoint and operation identity. Test interruption, retry and stale state. |
| Untrusted inputs or tool output | Validate the schema, keep text separate from instructions and minimize retained data. |
| Long context | Keep a short, replaceable note with verified facts and unresolved work. Recheck task ownership on resume. |
| Repeated cost or quality issue | Compare matched tasks on the same model and budget. Measure success, failures, retries, elapsed time and available token counts. Mark missing data unknown. |

For a high-impact design, read the relevant sections of [durable workflow checks](references/reliability.md).
Choose the minimum artifact that makes the risk reviewable. Do not request a full architecture packet by default.

## Host integration

Keep stable constraints in one project instruction file. When supported, both hosts can use AGENTS.md.
Map optional procedures to skills and deterministic enforcement to the host's approved checks.
Use an isolated reviewer only where independent judgment changes the decision. Do not enable hooks,
modify trust, or install a background service just to make instructions discoverable.

## Boundaries

- Do not make a model authoritative for time, money, permissions, compliance, or hard constraints.
- Do not add multiple agents when one coordinator plus typed tools is easier to test and operate.
- Do not swallow validator errors, fabricate provider fields, or mutate accepted versions in place.
- Do not log credentials or unnecessary sensitive payloads.
- This skill designs the workflow; project-specific acceptance thresholds and deployment gates stay in the consumer.
