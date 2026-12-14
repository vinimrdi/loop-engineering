# loop-engineering

**Professional skill for designing, hardening, and reviewing agent loops.**

Stop prompting every micro-step. Design the system that keeps the agent working until a **machine-checkable** goal is met — with maker/checker separation, budget exits, and human gates for irreversible actions.

Works with **Claude Code**, **Lovable**, **Cursor**, **Grok**, Codex, and scheduled CI runners.

## Install

```bash
git clone https://github.com/vinimrdi/loop-engineering ~/.claude/skills/loop-engineering
```

Or copy the repo into your tool's skills directory so `SKILL.md` is at the skill root.

## When to use

- Build a self-running loop (goal / schedule / event)
- Replace write → review → re-prompt cycles
- Fix loops that burn tokens or never stop
- Audit an existing agent workflow for missing gates

## Core ideas (60 seconds)

1. **Done** = tests/scripts/rubric pass — not the model saying "done"
2. **Maker ≠ Checker** — the writer does not grade the work
3. **Hard ceilings** — max turns, cost, time, no-progress
4. **State on disk** — `CONTRACT.md` + `STATE.md`, re-read every cycle
5. **Human gate** — merge, deploy, email stay behind a person until trusted
6. **Week one** — report-only; no auto-merge

## Layout

```
loop-engineering/
  SKILL.md
  README.md
  references/
    principles.md
    loop-patterns.md
    verification-gates.md
    contracts.md
    platforms.md          # Claude Code, Lovable, Cursor, Grok
    review-checklist.md
    anti-patterns.md
  assets/
    template-contract.md
    template-state.md
  examples/
    dashboard-sales-loop.md
```

## Quick start

1. Open `assets/template-contract.md` and fill success criteria with **verify:** commands.
2. Run the Whiteboard Five in `SKILL.md`.
3. Map to your platform via `references/platforms.md`.
4. First week: L1 report-only. Read STATE before allowing writes.

## Sources synthesized

- Anthropic — Loop engineering / Claude Code goal & schedule primitives
- Boris Cherny practice (loops vs dynamic workflows)
- Ralph loop / filesystem-as-memory pattern
- cobusgreyling/loop-engineering (patterns, STATE, audit levels)
- maxmilian/loop-engineering (seven principles, review mode)
- Maker/checker + stop-hook designs (selmakcby, sdsrss, and related)

## Version

**1.0.0** — Initial professional skill: design + review modes, contracts, gates, multi-platform adapters, templates, dashboard example.
