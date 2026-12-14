# Platform Adapters

Design the loop on the whiteboard first. Then map to primitives.

## Claude Code

| Need | Primitive |
|------|-----------|
| Goal until checkable done | `/goal <criteria>, stop after N tries` |
| Interval re-run on local machine | `/loop <interval> <prompt>` |
| Cloud schedule | `/schedule` routines |
| Encode verification | Skill (`SKILL.md`) + tools that *see* the result |
| Force continue while contract unmet | Stop hook / closed-loop plugins |
| Multi-agent explore | Dynamic workflows + worktrees; separate review agent |

**First-run example (goal):**
```text
/goal Filters on /dashboard match SQL totals within 0.5%; e2e filters pass; stop after 6 tries.
```

**Week one:** prefer skills that verify + report; do not auto-merge.

## Lovable

Lovable is product-building oriented (UI + full-stack generation). Loop engineering maps as:

| Loop element | Lovable practice |
|--------------|------------------|
| Contract | Explicit acceptance criteria in the prompt / project brief (checkable behaviors, not "make it nice") |
| Maker | Lovable agent implementing screens and logic |
| Checker | Preview + human or scripted checks: run app, click flows, compare API responses; automated tests if project has them |
| Cycle | "Fix until criteria hold" messages with the same contract pasted; avoid changing the goal mid-loop |
| State | Keep a `CONTRACT.md` or checklist in the repo the agent must re-read |
| Ceiling | Cap iterations manually (e.g. max 5 fix rounds) before human redesign |

**Practical pattern:**  
1) Write `CONTRACT.md` in the project.  
2) Implement.  
3) In preview, execute each criterion.  
4) Feed **only failures** back with the contract unchanged.  
5) Stop at success or iteration cap — then human decides scope change.

Lovable does not replace a deterministic test runner; when the stack supports tests, add them and treat green tests as the gate.

## Cursor

- Skills + rules for verification steps
- Automations / background agents for scheduled work where available
- Keep `STATE.md` + contract in repo; each run starts by reading them
- Composer/agent: paste contract; require test command before "done"

## Grok / Codex / OpenCode

- Prefer explicit loop or automation features when present (`/loop`, scheduled tasks)
- Otherwise: shell outer loop or CI schedule invoking the agent headlessly
- Always pass contract path + verify command in the invocation

## GitHub Actions

- Schedule or `workflow_dispatch` as trigger
- Job runs agent or scripts; uploads STATE artifact
- L1: comment or file only; L2+: PR from branch with required checks

## Universal minimum for any platform

1. Contract file on disk  
2. Verify command or rubric  
3. Numeric max iterations  
4. STATE or progress file updated each cycle  
5. Human gate list for irreversible actions  
