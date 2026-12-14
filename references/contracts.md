# Machine-Checkable Contracts

A contract is the definition of done that both maker and checker share.

## Template structure

```markdown
# Contract — [Task name]

## Goal (one sentence)
...

## Success criteria (all must pass)
- [ ] C1: ... — verify: `<command or check>`
- [ ] C2: ... — verify: `<command or check>`
- [ ] C3: ... — verify: `<command or check>`

## Out of scope
- ...

## Budgets
- Max maker iterations: N
- Max wall time: T
- Max tokens / cost: X (if known)

## Escalation
- If same criterion fails 3 times → stop and write ESCALATION.md
- Human required for: merge, deploy, secrets, production deletes
```

## Writing good criteria

| Weak | Strong |
|------|--------|
| Dashboard works | `npm run test:e2e -- filters` exits 0; revenue-by-channel chart series length ≥ 1 |
| Page is fast | Lighthouse performance ≥ 90 on `/dashboard` mobile preset |
| Copy is good | Rubric score ≥ 4/5 on clarity + no banned phrases (LLM judge) |
| Data is correct | Script `verify-metrics.ts` compares UI totals to SQL within 0.5% |

Each criterion needs a **verify:** line that a machine can run or a judge can score against a fixed rubric.

## Honesty test (before building the loop)

1. Can a script or test decide pass/fail without reading the agent's narrative?
2. If the agent lies and says "done," does the gate still fail?
3. Is the cost of one full cycle acceptable if it fails 5 times?
4. Is there a human path when the goal is unreachable?

If (1) or (2) is no, do not automate — improve the check first, or keep a human in the loop.
