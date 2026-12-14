# Example — Sales dashboard loop

## Whiteboard

| Question | Answer |
|----------|--------|
| Trigger | Goal-based (user starts once) |
| Per-cycle check | Contract criteria not all green |
| Action | Implement/fix dashboard UI + queries |
| Stop (success) | All criteria pass via scripts/tests |
| Escalate | 3 fails on same criterion or budget hit |

## Contract

**Goal:** Dashboard lets the team see which acquisition channels sell more, with trustworthy numbers.

**Success criteria:**

- [ ] C1: Filter by channel updates all widgets — verify: `npm run test:e2e -- --grep channel-filter`
- [ ] C2: Revenue totals match warehouse SQL within 0.5% — verify: `npx tsx scripts/verify-metrics.ts`
- [ ] C3: Three charts present (revenue by channel, conversion, 30d trend) — verify: e2e selectors exist
- [ ] C4: Mobile layout usable — verify: Playwright mobile project passes for `/dashboard`

**Budgets:** max 6 maker iterations; 45 minutes wall time.

**Human gate:** merge to main, production deploy.

## Verification gate

Deterministic: e2e + `verify-metrics.ts`. Maker must not edit those files; changes to tests require human review.

## Control flow (pseudocode)

```
read CONTRACT.md and STATE.md
while iteration < 6:
  maker implements against failing criteria only
  checker runs verify commands
  if all pass → write success to STATE; exit success
  append checker stderr to STATE failures
  if same criterion failed 3 times → exit escalate
  iteration++
exit budget
```

## Platform mapping

**Claude Code:**
```text
/goal Dashboard: e2e channel-filter pass; verify-metrics.ts pass; three chart selectors present; mobile e2e pass. Stop after 6 tries. Do not edit scripts/verify-metrics.ts or e2e gate specs.
```

**Lovable:**  
Keep `CONTRACT.md` in project. After each generation, run preview checks / tests if available. Reply with **only** failing criteria text + contract link. Cap at 5 rounds then human redesign.

## Week one

L1: agent proposes code in a branch and posts checker log; human merges.
