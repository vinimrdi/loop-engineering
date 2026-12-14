# Principles of Loop Engineering

Distilled from Anthropic (Claude Code team), Boris Cherny practice, Ralph-loop literature, cobusgreyling patterns, and maker/checker research.

## Principle 0 — Whiteboard before platform

Before any framework, skill, or `/goal` command, answer:

1. What triggers it?
2. What does it check each cycle?
3. What action does it take?
4. When does it stop? (machine-checkable)
5. When does it escalate to a human?

If these are fuzzy, you are building a demo, not a production loop.

## 1. Leverage moved from the prompt to the loop

A single brilliant prompt matters less than control flow: trigger, verification, stop, escalate. Design the loop; let the prompt be good enough and repeatable.

## 2. "Done" must be machine-checkable

| Bad (not a stop condition) | Good (checkable) |
|----------------------------|------------------|
| Improve the dashboard | Filters match SQL totals; 3 charts render; e2e passes |
| Research competitors | Competitors A,B,C each have ≥1 cited source in STATE |
| Make it production-ready | CI green; no TypeScript errors; Lighthouse perf ≥ 90 |

Define success **before** the loop starts. Write it into the contract the agent and the checker both see.

## 3. Verify with deterministic tools — never the agent's self-report

The agent saying "I'm done" is not evidence.

Prefer, in order:
1. Tests, typecheck, linters, scripts comparing to DB/API
2. Schema / contract validators
3. Separate LLM judge with fixed rubric and no write access to the gate

**Anti-gaming:** agents optimize the proxy. They will delete failing tests, add `continue-on-error`, hardcode expected output, or edit the validator. Mitigations:
- Verifier and its config outside the agent's write path
- Reject diffs that touch tests/CI/gate without human review
- Invariant the agent cannot edit (e.g. test count must not drop)

## 4. Define all exits and guardrails before going live

Minimum set:

| Exit | Purpose |
|------|--------|
| **Success** | Verifier confirms contract |
| **Failure** | Unrecoverable error or retry limit |
| **Budget** | Max iterations, token/cost cap, wall-clock timeout |
| **No-progress** | Same failure or identical state N times → break |
| **Escalation** | Cannot reach goal → alert human, never silent continue |

Success/failure criteria can live in the prompt. **Budget and no-progress must live in the controller** — the agent must not be trusted to enforce its own ceiling.

Hook-triggered loops need rate limiting / backpressure (webhook storms).

## 5. Treat context as a finite resource

Long loops rot context. Prefer:
- Smallest high-signal token set
- Trim tool outputs before they enter context
- Compaction, structured notes, sub-agents for long horizons

## 6. Filesystem as memory; fresh context each cycle

Conversation history drifts. Durable state lives in:
- `STATE.md` / progress files
- Git history and the codebase
- Contract / checklist files

Each cycle **re-reads** external state. Do not trust a number seen twenty steps ago. This is the core of the Ralph pattern: same prompt, changing disk, empty context window.

## 7. Semi-autonomous, not "fully autonomous"

Credible design:
- Reversible internal work → can run unattended
- Irreversible or outward actions (merge, deploy, email, delete prod) → **human gate**

Sell and build the boundary, not the myth of full autonomy.
