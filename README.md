# loop-engineering

**Professional skill for designing, hardening, and reviewing agent loops and always-on agents.**

Stop prompting every micro-step. Design the system that keeps the agent working until a **machine-checkable** goal is met — with maker/checker separation, budget exits, and human gates for irreversible actions.

For **always-on / proactive** agents, also design the surrounding architecture: **event inbox, timers, memory, permissions, outbox** (wake → run → sleep, not infinite context).

Works with **Claude Code**, **Lovable**, **Cursor**, **Grok**, Codex, and scheduled CI runners.

## Install

```bash
git clone https://github.com/vinimrdi/loop-engineering ~/.claude/skills/loop-engineering
```

Or copy the repo into your tool's skills directory so `SKILL.md` is at the skill root.

## When to use

- Build a self-running **task loop** (goal / schedule / event until done)
- Design an **always-on** agent (multi-session, proactive, product-style)
- Replace write → review → re-prompt cycles
- Fix loops that burn tokens or never stop
- Audit an existing agent workflow for missing gates or always-on primitives

## Core ideas (60 seconds)

1. **Done** = tests/scripts/rubric pass — not the model saying "done"
2. **Maker ≠ Checker** — the writer does not grade the work
3. **Hard ceilings** — max turns, cost, time, no-progress (per run if always-on)
4. **State on disk** — `CONTRACT.md` + `STATE.md`, re-read every cycle
5. **Human gate** — merge, deploy, email stay behind a person until trusted
6. **Week one** — report-only; no auto-merge
7. **Always-on** = inbox + timers + memory + permissions + outbox (not "never sleep")

## Layout

```
loop-engineering/
  SKILL.md
  README.md
  references/
    principles.md
    loop-patterns.md
    always-on-primitives.md   # inbox, timers, memory, permissions, outbox
    verification-gates.md
    contracts.md
    platforms.md
    review-checklist.md
    anti-patterns.md
  assets/
    template-contract.md
    template-state.md
  examples/
    dashboard-sales-loop.md
    sample-loop-design.md
```

## Quick start

1. Decide: **task loop** or **always-on agent** (`SKILL.md`).
2. Open `assets/template-contract.md` and fill success criteria with **verify:** commands.
3. Run the Whiteboard Five in `SKILL.md`.
4. If always-on, complete the checklist in `references/always-on-primitives.md`.
5. Map to your platform via `references/platforms.md`.
6. First week: L1 report-only / notify-only.

## Sources synthesized

- Anthropic — Loop engineering; Building always-on agents (inbox, timers, memory, permissions, outbox)
- Boris Cherny practice (loops vs dynamic workflows)
- Ralph loop / filesystem-as-memory pattern
- cobusgreyling/loop-engineering (patterns, STATE, audit levels)
- maxmilian/loop-engineering (seven principles, review mode)
- Maker/checker + stop-hook designs (selmakcby, sdsrss, and related)

## Version

**1.1.0** — Always-on primitives; Task loop vs Always-on agent; per-run budgets; outbox/memory/permissions in design contract.

**1.0.0** — Initial skill: design + review modes, contracts, gates, multi-platform adapters, templates, examples.
