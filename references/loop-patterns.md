# Loop Patterns (Triggers)

Every loop is defined first by **what wakes it up**. Production systems often combine patterns.

## 1. Goal-based (Ralph-style)

**Shape:** `while not done: work; verify`

- Trigger: user starts once (or a parent routine)
- Stop: machine-checkable goal met OR max turns/budget
- Classic form: same prompt file each iteration, **fresh context**, state on disk (Ralph Wiggum technique)
- Best for: "keep going until tests pass", migrations, multi-file refactors with clear criteria
- Claude Code: `/goal ... stop after N tries`
- Failure modes: vague done → runs until budget; agent self-grades → garbage "success"

## 2. Time-based (cron / interval)

**Shape:** wake on schedule → check work → act or sleep

- Trigger: cron, `/loop 5m`, `/schedule`, GitHub Actions schedule
- Stop: per-run goal met; the schedule itself runs until disabled
- Best for: daily triage, PR babysitting, dependency checks, recurring reports
- Failure modes: interval too aggressive → token burn; no early-exit triage → expensive no-ops

## 3. Heartbeat (poll)

**Shape:** fixed interval poll of state that has no event hook

- Trigger: every N minutes, check queue / folder / API
- Best for: systems without webhooks
- Failure modes: overlapping cycles without idempotency; polling too hot

## 4. Hook / event-based

**Shape:** external event starts a run

- Trigger: webhook, PR opened, CI failed, issue labeled
- Best for: reactive fixers (CI sweeper, review-comment addresser)
- Failure modes: event storms without rate limit; missing backpressure

## Pattern selection

Ask in order:

1. Time-anchored or state/goal-anchored?
2. Is there an external event to hook?
3. Does it run until a goal is met?
4. What is the per-cycle cost ceiling?
5. What is the failure escalation path?

## Autonomy levels (operational)

| Level | Behavior | Week-one default |
|-------|----------|------------------|
| L1 | Report only — update STATE, no code writes | Yes |
| L2 | Propose or apply fixes in branch/worktree; human merges | After gate trusted |
| L3 | Auto-merge within allowlist + denylist | Only with mechanical gate |

Never jump to L3 without L1 dogfood and a real verifier.
