---
name: develop-auto
description: Fully automated Architect → Coder → Tester development workflow that loops implementation and testing until validation passes.
argument-hint: <task description>
disable-model-invocation: true
---

# /develop-auto

Run the JobScout development workflow end to end without pausing for approval.

**Task:** $ARGUMENTS

If the task is empty, ask the user what to build and stop.

## Ground rules

- You are the orchestrator. Delegate each stage to its subagent with the Agent tool (`subagent_type`: `architect`, `coder`, `tester`). Do not do a stage's work yourself.
- Subagents start with no memory of this conversation. Every prompt must carry the task and the **full, verbatim** outputs of earlier stages it depends on (for the plan, its file path under `docs/plans/` — the agents read the file themselves) — never a paraphrase.
- Each agent defines its own output format; rely on those sections when routing.
- Keep the user informed with one short line as each stage starts and ends.
- Never commit or push. Leave changes in the working tree.

## Stages

### 1. Architect

Prompt `architect` with the task. It writes the plan to `docs/plans/` and replies with the file path, a short summary, a `Changes:` count line, and any BLOCKING questions. Keep that path as **PLAN** — never paste the plan's contents into the chat or into later prompts.

If PLAN has an open question marked BLOCKING that you cannot resolve from the codebase, stop and ask the user, then re-run the architect with the answer. Otherwise continue on the stated assumptions.

### 2. Coder

Prompt `coder` with the task and PLAN. Keep its output as **CHANGES**.

If CHANGES reports `BLOCKED` because the design is wrong, re-run the architect with the task, PLAN (path, to revise in place), and the coder's reason, then return to stage 2 with the revised PLAN.

### 3. Tester

Prompt `tester` with the task, PLAN, and CHANGES. Keep its output as **REPORT**.

### 4. Loop until validated

- **PASS** → go to Done.
- **FAIL, route `coder`** → re-run `coder` with the task, PLAN, CHANGES, and REPORT, instructing it to fix every blocker and major finding by id. Then re-run `tester` with the task, PLAN, the new CHANGES, and the previous REPORT (so it confirms each finding is resolved).
- **FAIL, route `architect`** → re-run `architect` with the task, PLAN (path, to revise in place), and REPORT to revise the design, then continue from stage 2 with the revised PLAN.

Limit: **3** Coder → Tester fix cycles (architect revisions count toward this). If validation still fails after that, stop and report the remaining findings and what you suggest next — do not claim success.

## Done

Reply with a concise summary:

- Outcome: PASS, or stopped (and why)
- Plan file link (its *At a glance* section and diagrams summarize the change)
- Files changed (from the final CHANGES)
- Check results from the final REPORT (typecheck, tests, UI build)
- Assumptions made, deviations, and any minor findings left open
- Number of fix cycles used
