---
name: research-design
description: Research & Design workflow — a Researcher investigates the problem and recommends an approach, the user approves a short summary of it, then the automated Architect → Coder → Tester loop from /develop-auto builds it.
argument-hint: <problem, feature, or update to research and build>
disable-model-invocation: true
---

# /research-design

Research the request, pick the best way to fit it into the existing system, get the user's approval of the recommended approach, then build and validate it with the `/develop-auto` workflow — without further pauses except on blocking questions.

**Task:** $ARGUMENTS

If the task is empty, ask the user what to research and stop.

## Ground rules

Read `.claude/skills/develop-auto/SKILL.md` now. Its ground rules apply here unchanged, with `researcher` added to the subagents you delegate to. Do not do the research yourself.

## Stage 0. Researcher

Prompt `researcher` with the task. It writes a research brief to `docs/plans/` and replies with the file path, its recommendation, a confidence level, and any BLOCKING questions. Keep that path as **RESEARCH** — never paste the brief's contents into the chat or into later prompts.

- If there is a BLOCKING question you cannot resolve from the codebase, stop and ask the user, then re-run the researcher with RESEARCH (path, to revise in place) and the answer.
- If confidence is **low**, say why in one line inside the approval summary below.

## Approval gate (after Stage 0, before any other agent runs)

Read only the *At a glance* and *Recommendation* sections of RESEARCH, then present a short high-level summary — no file-by-file detail, no pasted brief:

1. RESEARCH as a clickable link.
2. **Proposed approach** — the idea in 2–4 sentences: what changes, where it fits in the architecture, and why it beats the alternatives.
3. **Alternatives considered** — one line each, with why they lost.
4. **Confidence** and the key assumptions (and the low-confidence reason, if any).

End your turn with **"Approve this approach and continue to the Architect → Coder → Tester loop, or give feedback?"** and wait. Never start stage 1 on your own.

- Explicit approval ("approve", "yes", "continue", "lgtm") → continue to stages 1–4.
- Feedback, a preferred alternative, or new constraints → re-run `researcher` with RESEARCH (path, to revise in place) and the feedback, then present the gate again.
- "Stop"/"abort" → stop and leave RESEARCH in place.
- Anything ambiguous → ask; do not treat it as approval.

After approval, run the rest without pausing, as in `/develop-auto`.

## Stages 1–4 and Done

Run stages 1–4 and **Done** exactly as written in `.claude/skills/develop-auto/SKILL.md`, with these additions:

- **Architect** (stage 1 and every architect re-run): also pass RESEARCH, instructing it to read the brief in full, build on its recommended approach, and record in the plan's Design section any point where it deviates and why.
- If the architect reports that the recommended approach is unworkable, re-run `researcher` once with RESEARCH and the architect's reason, then present the approval gate again before restarting stage 1. This counts toward the fix-cycle limit.
- **Done**: also link RESEARCH and state the approved approach, and whether the plan followed it or deviated.
