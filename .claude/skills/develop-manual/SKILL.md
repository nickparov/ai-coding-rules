---
name: develop-manual
description: Architect → Coder → Tester development workflow that pauses for explicit user approval after every stage and incorporates feedback.
argument-hint: <task description>
disable-model-invocation: true
---

# /develop-manual

Run the JobScout development workflow one stage at a time, with the user approving each stage before the next begins.

**Task:** $ARGUMENTS

If the task is empty, ask the user what to build and stop.

## Ground rules

- You are the orchestrator. Delegate each stage to its subagent with the Agent tool (`subagent_type`: `architect`, `coder`, `tester`). Do not do a stage's work yourself.
- Subagents start with no memory of this conversation. Every prompt must carry the task, the **full, verbatim** outputs of earlier stages it depends on (for the plan, its file path under `docs/plans/` — the agents read the file themselves), and all user feedback given so far for that stage.
- Each agent defines its own output format; rely on those sections when routing.
- Never commit or push. Leave changes in the working tree.

## Approval gate

After every stage:

1. Present the stage's output to the user (the full agent output, plus a one-line summary on top). For the architect stage, share only the plan file as a clickable link plus its summary, `Changes:` line, and BLOCKING questions — do not paste the plan. Add: "Open it with Cmd+Shift+V for the diagrams; the *At a glance* section is the quick read."
2. End your turn with the question **"Approve and continue to <next stage>, or give feedback?"** and wait. Never advance on your own.
3. Interpret the reply:
   - Explicit approval ("approve", "yes", "continue", "lgtm") → advance.
   - Feedback or change requests → re-run **the same stage** with the previous output and the feedback (for the architect: the plan path, revised in place), then present again and wait.
   - A request to go back (e.g. "rethink the design") → re-run that earlier stage with the feedback, then continue forward from it, still gating each stage.
   - "Stop"/"abort" → stop and summarize the current state.
   - Anything ambiguous → ask; do not treat it as approval.

## Stages

### 1. Architect → gate

Prompt `architect` with the task. It writes the plan to `docs/plans/` and replies with the file path, a short summary, and any BLOCKING questions. Keep that path as **PLAN** — never paste the plan's contents into the chat or into later prompts. Highlight any BLOCKING open questions so the user can answer them in their feedback.

### 2. Coder → gate

Prompt `coder` with the task and the approved PLAN. Keep its output as **CHANGES**. Point out deviations from the plan and any `BLOCKED` status.

### 3. Tester → gate

Prompt `tester` with the task, PLAN, and CHANGES. Keep its output as **REPORT**.

- **PASS** → ask the user to confirm completion (they may still request changes, which go back to the coder).
- **FAIL** → propose the route the tester gave (`coder` fix or `architect` revision) and ask for approval. On approval, run that stage with the task, PLAN, CHANGES, REPORT, and any user feedback; then gate, re-run the tester, and gate again. Repeat until the user accepts.

## Done

When the user confirms, reply with a concise summary: files changed, final check results (typecheck, tests, UI build), assumptions and deviations, findings the user chose to accept, and how many iterations each stage took.
