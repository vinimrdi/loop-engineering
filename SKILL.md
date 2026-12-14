---
name: loop-engineering
description: >
  Design, harden, and review autonomous or semi-autonomous agent loops — systems
  where an agent iterates toward a goal until a machine-checkable stop condition
  is met, without a human prompting every step. Use when the user wants to build
  a self-running loop, replace manual write→review→re-prompt cycles, set up
  /goal or /loop or scheduled routines, fix a loop that burns tokens or never
  stops, separate maker from checker, or audit an existing agent workflow for
  missing exits, verification, or escalation. Triggers: loop engineering, Ralph
  loop, agent loop, autonomous agent, keep working until, run until tests pass,
  verification loop, maker/checker, /goal, /loop, /schedule, self-running agent,
  stop condition, budget exit. Works for Claude Code, Lovable, Cursor, Grok, Codex.
  Never invent that a loop is "safe" without a real verifier and a hard ceiling.
metadata:
  author: vinimrdi
  version: "1.0.0"
  language: en
  tags: [loop-engineering, agent-loops, ralph-loop, verification, maker-checker, claude-code, lovable, autonomous-agents]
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

## When to activate

- User wants an agent that keeps working until a goal is met
- Replacing manual write → wait → review → re-prompt cycles
- Designing /goal, /loop, /schedule, or Ralph-style loops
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
4. **Hard ceilings always.** Max iterations, token/cost budget, wall-clock timeout, no-progress detection. Budget exits live in the controller, not in the agent's goodwill.
5. **Irreversible actions are human-gated.** Merge, deploy, email, delete production data → stop and escalate. Reversible internal work can run unattended.
6. **State lives on disk.** Each cycle should re-read STATE / contract / progress from the filesystem. Conversation history is not durable memory.
7. **Week-one rule for new loops:** report-only. No auto-fix, no auto-merge, until the gate is trusted.
8. **Platform-agnostic design first.** Whiteboard the loop before choosing Claude Code, Lovable, Cursor, or Grok primitives.

## Two modes

### Design mode (new loop)

1. Run the **Whiteboard Five** (see below).
2. Write the **machine-checkable contract** (`references/contracts.md`).
3. Choose **trigger pattern** (`references/loop-patterns.md`).
4. Specify **verification gate** (`references/verification-gates.md`).
5. Define **all exits** (success, failure, budget, no-progress, escalation).
6. Map to **platform primitives** (`references/platforms.md`) — Claude Code, Lovable, Cursor, Grok.
7. Deliver a concrete design: contract + control flow + STATE schema + first-run command. Week one = report-only.

### Review mode (existing loop)

1. Load the loop script, skill, workflow, or config.
2. Score each principle: present / partial / missing (`references/review-checklist.md`).
3. Lead with missing guardrails (budget exit, escalation, gaming paths).
4. Output a findings report with severity-ordered fixes.

## Whiteboard Five (mandatory before any implementation)

Answer on paper (or in the design doc) before opening a platform:

1. **What triggers it?** Time (cron), interval (heartbeat), event (hook), or goal until met?
2. **What does it check each cycle?** The single observation that decides if there is work.
3. **What action does it take?** Prefer one well-scoped action per cycle.
4. **When does it stop?** Machine-checkable success condition + numeric ceilings.
5. **When does it escalate?** Path out when the goal cannot be met — never silent continue.

If any answer is vague, the loop is not ready to build.

## Deliverable contract

When designing a loop, the skill output must include:

```markdown
# Loop Design — [Name]

## Whiteboard
- Trigger: ...
- Per-cycle check: ...
- Action: ...
- Stop (success): ...
- Escalate when: ...

## Contract (machine-checkable)
- [ ] Criterion 1 (how verified)
- [ ] Criterion 2 (how verified)
...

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

## Progressive disclosure

- `references/principles.md` — seven principles + Principle 0 in full
- `references/loop-patterns.md` — heartbeat, cron, hook, goal (Ralph); failure modes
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
- Never recommend full autonomy for merge/deploy/email without an explicit human gate.
- Always name the actual verification command or rubric — "the agent will check" is not a gate.
- Always set numeric ceilings before first unattended run.
- Encode recurring human corrections into the gate or a skill so the system improves, not just the single run.
