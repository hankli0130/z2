---
name: deepen
description: Rewrite a rough task request into an expert-level prompt before executing. Use when the user invokes /deepen or asks to "deepen", "level up", or "make this more ambitious" a task.
disable-model-invocation: true
---

# Deepen a task

Do NOT execute the task. Produce an improved prompt for it.

## Step 1 — Analyze the request as a top practitioner would
Answer briefly, specific to this codebase/domain:
1. **Missing scope**: What would a top professional in this field do that the request didn't ask for?
2. **Rawest inputs**: What primary data would they start from? (logs, crash reports, pcaps, git history, metrics — not summaries)
3. **Methods & tools**: Which concrete tools/techniques would they use? Prefer real instruments (profilers, benchmarks, property tests, packet captures) over prose analysis.
4. **External verification**: What — other than the model or the user — will prove the result is correct? Must be runnable (test, benchmark, reproduction script, real-device check).
5. **Altitude**: What's the goal behind the goal? Can this become a durable outcome instead of a one-off fix?

## Step 2 — Rewrite the prompt
Output a single rewritten prompt that:
- States the outcome, not just the task
- Names the raw inputs to read first
- Specifies methods and tools
- Defines a verification step and success criteria
- Lists explicit non-goals to prevent scope creep

## Step 3 — Stop
Show the analysis (short) and the rewritten prompt. Wait for the user to approve or edit before doing anything.