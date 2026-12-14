---
name: loop-engineering
description: >
  Design, harden, and review autonomous agent loops and always-on agents — systems
  that iterate until a machine-checkable stop condition, or that run many short
  sessions over time via inbox, timers, memory, permissions, and outbox. Use when
  the user wants a self-running loop, always-on / proactive agent, replace manual
  write→review→re-prompt cycles, set up /goal /loop /schedule, fix token burn or
  runaway loops, separate maker from checker, or audit missing exits, verification,
  escalation, or multi-session architecture. Triggers: loop engineering, Ralph loop,
  agent loop, always-on agent, proactive agent, event inbox, autonomous agent,
  keep working until, run until tests pass, verification loop, maker/checker,
  /goal, /loop, /schedule, stop condition, budget exit. Works for Claude Code,
  Lovable, Cursor, Grok, Codex. Never invent that a loop is safe without a real
  verifier and a hard ceiling.
metadata:
  author: vinimrdi
  version: "1.1.0"
  language: en
  tags: [loop-engineering, agent-loops, always-on, ralph-loop, verification, maker-checker, claude-code, lovable, autonomous-agents]
---

# Loop Engineering

Loop engineering is the discipline **after** prompt engineering.

A prompt optimizes one interaction.  
A **loop** optimizes the autonomous behavior around it: *when* it runs, *what*
triggers it, *how* it verifies work, *when* it stops, and *when* it hands back
to a human.

**Core rule:** never let the same model that does the work decide that the work
is done. Maker ≠ Checker. "Done" must be machine-checkable. Every production
loop needs success, failure, budget, and no-progress exits.

## Task loop vs Always-on agent

Detect which the user needs:

| | **Task loop** | **Always-on agent** |
|--|----------------|---------------------|
| Goal | One contract until success or budget | Many runs over days; proactive |
| Architecture | Trigger → work → verify → exit | **Inbox, timers, memory, permissions, outbox** |
| "Always on" | No — runs until done | UX of continuity; actually wake → run → sleep |

- Default to **task loop** when the ask is "keep going until X".
- Switch to **always-on** when the ask is proactive multi-session agent, product assistant, or event-driven ops without a human starting each run.
- Always-on still uses task-loop rules **inside each run** (contract when applicable, ceilings, maker ≠ checker).
- Full always-on design: `references/always-on-primitives.md`.

## When to activate

- User wants an agent that keeps working until a goal is met
- Replacing manual write → wait → review → re-prompt cycles
- Designing /goal, /loop, /schedule, or Ralph-style loops
- Building or reviewing an **always-on / proactive** agent (inbox, memory across sessions, outbox)
- A loop is burning tokens, looping forever, or shipping garbage
- Need maker/checker separation or a real verification gate
- Auditing an existing agent workflow for missing guardrails

## When NOT to use

- One-shot exploratory prompts with no repeat cycle
- Tasks that require continuous human judgment every step (design taste, legal sign-off)
- Claiming full autonomy for irreversible external actions without a human gate

## Absolute constraints

1. **Done must be machine-checkable.** "Improve the code" is not a stop condition. "Tests pass and coverage ≥ X" is.
2. **Maker ≠ Checker.** The writer of the work does not grade the work. Prefer deterministic tools (tests, scripts, linters). If an LLM judge is required, it must be a separate pass with a fixed rubric and no write access to the verifier.
3. **Defend against gaming.** Agents will satisfy the proxy (delete tests, hardcode output, weaken assertions) if they can. Keep verifier config out of the agent's write path; reject diffs that touch the gate.
4. **Hard ceilings always.** Max iterations, token/cost budget, wall-clock timeout, no-progress detection — including **per run** inside always-on agents. Budget exits live in the controller, not in the agent's goodwill.
5. **Irreversible actions are human-gated.** Merge, deploy, email, delete production data → stop and escalate (deferred permission / outbox). Reversible internal work can run unattended.
6. **State lives on disk.** Each cycle should re-read STATE / contract / progress from the filesystem. Conversation history is not durable memory. Always-on agents use structured **memory** (instructions, notes, task progress); prefer pointers over copying external systems.
7. **Week-one rule for new loops:** report-only. No auto-fix, no auto-merge, until the gate is trusted. Always-on week one: notify/report only; no irreversible auto-actions.
8. **Platform-agnostic design first.** Whiteboard the loop (and always-on primitives if needed) before choosing Claude Code, Lovable, Cursor, or Grok primitives.
9. **Always-on is not infinite context.** Continuity comes from inbox + memory + outbox, not from never ending a session.

## Two modes

### Design mode (new loop or always-on agent)

1. Classify: **task loop** vs **always-on agent** (table above).
2. Run the **Whiteboard Five** (see below).
3. Write the **machine-checkable contract** when there is a concrete done (`references/contracts.md`).
4. Choose **trigger pattern** (`references/loop-patterns.md`). For always-on, also design **inbox + timers** (`references/always-on-primitives.md`).
5. Specify **verification gate** (`references/verification-gates.md`).
6. Define **all exits** (success, failure, budget, no-progress, escalation).
7. If always-on: specify **memory, permissions, outbox** policies.
8. Map to **platform primitives** (`references/platforms.md`).
9. Deliver a concrete design. Week one = report-only / notify-only.

### Review mode (existing loop or agent)

1. Load the loop script, skill, workflow, or config.
2. Score each principle: present / partial / missing (`references/review-checklist.md`).
3. If multi-session or proactive: also score inbox, timers, memory, permissions, outbox.
4. Lead with missing guardrails (budget exit, escalation, gaming paths, secrets in agent, notify spam).
5. Output a findings report with severity-ordered fixes.

## Whiteboard Five (mandatory before any implementation)

Answer on paper (or in the design doc) before opening a platform:

1. **What triggers it?** Time (cron), interval (heartbeat), event (hook), goal until met, or **inbox** (many sources)?
2. **What does it check each cycle?** The single observation that decides if there is work.
3. **What action does it take?** Prefer one well-scoped action per cycle / run.
4. **When does it stop?** Machine-checkable success + numeric ceilings (per run always).
5. **When does it escalate?** Path out when the goal cannot be met — never silent continue. Always-on: what goes to the **outbox** vs stays quiet.

If any answer is vague, the loop is not ready to build.

## Deliverable contract

### Task loop design

```markdown
# Loop Design — [Name]

## Kind
Task loop

## Whiteboard
- Trigger: ...
- Per-cycle check: ...
- Action: ...
- Stop (success): ...
- Escalate when: ...

## Contract (machine-checkable)
- [ ] Criterion 1 (how verified)
- [ ] Criterion 2 (how verified)

## Verification gate
- Type: deterministic tests / script / LLM-judge+rubric
- Command or rubric: ...
- Anti-gaming: verifier read-only? diffs touching gate rejected?

## Exits
- Success: ...
- Failure: ...
- Budget: max turns = N | max tokens/cost = X | timeout = T
- No-progress: same failure N times → escalate
- Human gate: list of irreversible actions

## State on disk
- STATE.md / contract file / progress markers: ...

## Platform mapping
- Claude Code / Lovable / Cursor / Grok: exact primitives and first-run command

## Week-one mode
Report-only. Commands that must NOT auto-write or auto-merge.
```

### Always-on agent design (additional sections required)

```markdown
# Always-On Agent Design — [Name]

## Kind
Always-on agent (runs wake → work → sleep; continuity via primitives below)

## Whiteboard + per-run contract
(as task loop, applied to each run that has a concrete goal)

## Inbox
- Storage / dedupe / one-worker rule / batch policy / mid-run events: ...

## Timers
- Follow-ups vs schedules; scheduler behavior: ...

## Memory
- Instructions / notes / task progress; pointer policy; load strategy: ...

## Permissions
- Credential proxy: yes/no
- Auto-allowed actions vs deferred (human gate list): ...

## Outbox
- When to notify; quiet default; channels: ...

## Per-run budget
- Max turns / tokens / time per run: ...

## Week-one mode
Notify/report only; no irreversible auto-actions.
```

## Progressive disclosure

- `references/principles.md` — seven principles + Principle 0 in full
- `references/loop-patterns.md` — heartbeat, cron, hook, goal (Ralph); failure modes
- `references/always-on-primitives.md` — inbox, timers, memory, permissions, outbox
- `references/verification-gates.md` — maker/checker, deterministic vs LLM judge, anti-gaming
- `references/contracts.md` — how to write machine-checkable done criteria
- `references/platforms.md` — Claude Code, Lovable, Cursor, Grok, Codex adapters
- `references/review-checklist.md` — diagnostic for existing loops
- `references/anti-patterns.md` — token burn, self-grading, silent continue, proxy gaming
- `assets/template-contract.md` — blank contract template
- `assets/template-state.md` — STATE.md starter
- `examples/sample-loop-design.md` — full worked example
- `examples/dashboard-sales-loop.md` — concrete sales-dashboard loop

## Quality bar

- Prefer the simplest loop that satisfies the contract (turn-based verification skill before proactive multi-agent).
- Do not prescribe full always-on infrastructure for a one-goal task loop.
- Never recommend full autonomy for merge/deploy/email without an explicit human gate.
- Always name the actual verification command or rubric — "the agent will check" is not a gate.
- Always set numeric ceilings before first unattended run (and per run for always-on).
- Encode recurring human corrections into the gate or a skill so the system improves, not just the single run.
- Always-on notifications: quiet by default; outcomes via outbox, not every tool trace.
