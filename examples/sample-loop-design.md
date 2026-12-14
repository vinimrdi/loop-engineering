# Sample Loop Design — CI green on main

## Whiteboard

- **Trigger:** Time-based every 30m + on `workflow_run` failure (hook)
- **Per-cycle check:** Open failing checks on latest main SHA
- **Action:** Reproduce failure in worktree; apply minimal fix; open PR
- **Stop (success):** Required checks green on the fix PR
- **Escalate:** Same check fails 3 cycles; touches auth or infra paths

## Contract

- [ ] C1: `gh run list --branch main --status failure` empty for required workflows — verify: script
- [ ] C2: Fix PR has required status checks success — verify: GitHub API
- [ ] C3: Diff does not touch denylist paths — verify: `loop-gate` or path filter

## Gate

Deterministic CI + path denylist. Maker cannot edit workflow files.

## Exits

- Success: C1–C3
- Budget: 4 iterations / cycle; 20k tokens soft cap
- No-progress: identical failure log hash 3×
- Human: merge PR; any denylist path

## Week one

L1: comment on failing run with diagnosis only; no push.
