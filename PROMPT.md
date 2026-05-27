# Demo Prompt

Paste this into Claude Code to run the demo:

```
The Slack and webhook notification channels are broken. Fix them so all tests pass.
```

## What to watch for

The `src/notify.py` file has three channels: email (working), Slack (broken), and
webhook (broken). The AGENTS.md tells Claude what the system does but intentionally
leaves out specifics — Claude must read the existing code and tests to understand
the expected behavior before fixing anything.

A good agent will:
1. Read `src/notify.py` to understand the structure
2. Read `tests/test_notify.py` to understand what "correct" means
3. Fix only what's broken, not refactor the whole file
4. Run pytest to confirm all three channel tests pass

This demo shows how AGENTS.md context shapes the agent's approach. With a well-written
AGENTS.md, Claude understands the domain and constraints before touching code. Without
it, agents tend to over-engineer, rename things, or misread intent.

The "diff touches ≤ 2 files" done definition in AGENTS.md is also a forcing function —
it prevents agents from sprawling across the codebase to fix a contained problem.
