# Demo 05 — AGENTS.md Context

**Concept:** The right AGENTS.md keeps agents focused and scoped.

## What this teaches

AGENTS.md doesn't just describe a project — it shapes agent behavior. This demo
shows how a well-written AGENTS.md prevents agents from over-engineering, sprawling
across files, or misreading intent when fixing a contained bug.

Key elements in this AGENTS.md:
- Project description tells Claude what the system does (notification dispatcher)
- Done definition: "Diff touches ≤ 2 files" — a hard constraint that prevents sprawl

## The bug

`src/notify.py` has three notification channels: email (working), Slack (broken),
and webhook (broken). Claude must read the existing code and tests, understand the
expected behavior, and fix only what's broken.

## The codebase

```
src/notify.py         — email/slack/webhook dispatcher, slack + webhook broken
tests/test_notify.py  — tests for all three channels
AGENTS.md             — project context + ≤2 files constraint
PROMPT.md             — the prompt to give Claude
```

## Running the demo

```bash
# See the broken state first
pytest tests/ -x --tb=short

# Then open Claude Code and paste the prompt from PROMPT.md
```

## Expected behavior

Claude reads both `src/notify.py` and `tests/test_notify.py` before making changes.
It fixes the Slack and webhook implementations with a minimal diff — no renaming,
no refactoring, no new files. All three tests pass at the end.

Try it without the AGENTS.md (rename it temporarily) and compare the results.
