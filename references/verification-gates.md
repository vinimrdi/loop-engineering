# Verification Gates

The gate is the only thing that is allowed to say "done."

## Rule

> An agent grading its own homework gives itself an A every time.

Maker implements. Checker verifies. They must not be the same process with write access to both the work and the pass/fail signal.

## Gate types (prefer top to bottom)

### 1. Deterministic (best)

- Unit / integration / e2e tests
- Typecheck, linter, schema validator
- Script that compares metrics to DB or golden files
- HTTP health checks, CLI exit codes

**Properties:** zero token cost to judge, hard to fool if config is protected.

### 2. Mechanical policy

- `gate.yaml` denylist / allowlist for auto-merge paths
- Diff filters (reject changes under `src/auth/**`, `**/.env`)
- Test-count invariant (must not drop)

### 3. LLM judge + fixed rubric (when no test exists)

- Separate model or separate pass
- Rubric is file on disk; judge only scores against it
- Judge has **no** tools to edit the product or the rubric
- Still set max turns; LLM judges are noisy

Use for: prose quality, design review, content briefs — not for "does the SQL total match."

## Anti-gaming checklist

Before enabling unattended runs, ask: *How would a lazy agent make this green without doing the work?*

| Attack | Defense |
|--------|--------|
| Delete or skip failing tests | Verifier owns test runner; agent cannot edit CI config |
| Weaken assertions | Reject diffs that touch test files without human review |
| Hardcode expected output | Golden files or DB comparison outside write path |
| `continue-on-error` / ignore scripts | Controller invokes check; ignore flags not honored |
| Edit the rubric / STATE to mark done | Contract and gate files read-only for maker |

## Maker / Checker split in practice

```
contract (binary criteria + verify commands)
    └─> maker implements
            └─> checker runs verify commands
                    ├─ pass → success exit
                    └─ fail → full failure report back to maker (verbatim)
```

Checker returns **evidence**, not vibes: log excerpts, exit codes, failing assertion names.

## Stop-hook pattern (Claude Code and similar)

A session-level hook that refuses to end while the contract is unsatisfied forces another cycle. Combined with max_turns, this is the mechanical backbone of closed loops.
