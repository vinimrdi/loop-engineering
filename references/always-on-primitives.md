# Always-On Agent Primitives

Aligned with Anthropic’s *Building always-on agents* architecture.

**Important:** “Always-on” is a **user experience**, not a process that never sleeps. The agent runs in short **runs**, then sleeps. Continuity comes from durable infrastructure, not from an infinite context window.

Use this reference when the user needs a **multi-session, proactive agent** (many triggers over days), not only a single task loop until done.

---

## Task loop vs Always-on agent

| | **Task loop** | **Always-on agent** |
|--|----------------|---------------------|
| Horizon | One goal until success/budget | Indefinite; many runs |
| Trigger | User start, or one schedule | Inbox: webhooks, schedules, user replies, follow-ups |
| Memory | CONTRACT + STATE for that goal | Instructions, user notes, task progress across sessions |
| Delivery | Checker log / PR / STATE | **Outbox**: outcomes to the user, not full traces |
| Stop | Goal met or ceiling | Each run stops; the *system* keeps accepting events |

Design a **task loop** first (contract + gate + ceilings). Only add always-on primitives when work must continue across sessions without the user prompting each time.

---

## The five primitives

### 1. Event inbox

Durable queue every event source writes to. A **single worker** per inbox starts runs — no competing runs, no lost events.

**Minimal shape:**
- Durable list (e.g. DB table): event id, source, payload, status, dedupe key
- Handler (HTTP etc.): **ack fast**, append only; deep checks happen in the run
- Worker: pull pending → start/resume session → mark done

**Rules:**
- Inbox is source of truth (retry after crash by re-reading pending)
- One active worker per inbox
- Batch related pending events when possible (e.g. several user messages → one run)
- Mid-run new events: queue for next run, fold in, or interrupt+restart — pick one policy and document it

**Anti-patterns:** each webhook calls the model directly; multiple workers on the same inbox; slow handler causing provider retries/duplicates.

### 2. Timers

Proactivity without stuffing the inbox with future work.

| Kind | Meaning |
|------|--------|
| **Follow-up** | Agent sets “check again at T” (e.g. wait for reply) — one-shot, mark done when fired |
| **Schedule** | Recurring cadence (daily triage) — advance next due time when fired |

Timers live in their **own store**. A scheduler polls due timers → writes an **event into the inbox** → wakes the worker. Timers do not run the agent themselves.

### 3. Memory

What must survive between runs. Prefer a **directory of files** (or DB/object store mapped like files). Load lean context every run; pull detail on demand.

| Type | What to store | Load strategy |
|------|----------------|---------------|
| **User instructions** | Standing rules for the agent | Full file every run |
| **User notes** | Role, preferences, corrections | Index every run; files JIT |
| **Past messages to user** | What was already said (avoid repeats) | Recent slice or summary file |
| **Task progress** | Done / left for each open task | Index + per-task file JIT |

**Rule of thumb:** store only what the agent **cannot look up again**. If it lives in an issue tracker or CRM, save a **pointer**, not a full copy.

Optional **dreaming**: offline pass over past sessions to curate notes and drop stale entries.

Context window: system prompt + tools + memory overhead every run → keep overhead small; use prompt caching when available. Long sessions → compact or new session; anything that must survive must already be in memory.

### 4. Permissions

Highest risk surface: the run holds user access and often runs unattended.

| Mechanism | Role |
|-----------|------|
| **Credential proxy** | Agent never sees raw secrets; proxy injects credentials on the way out |
| **Auto mode / classifiers** | Allow low-risk actions; block or escalate dangerous ones |
| **Deferred tool calls** | High-stakes action pauses the run; user answers via inbox event; session resumes |
| **Human gate list** | Merge, deploy, email, prod delete, secret changes — always deferred or blocked in week one |

While a call is deferred, the worker can process **other** inbox events (agent is not globally stuck).

### 5. Outbox

Always-on work happens in the background. The user should get the **outcome**, not a live stream of every tool call.

A run ends by:
1. Sending a message to the outbox, or
2. Deciding nothing needs to be sent, or
3. Deferring a tool call (permission / clarification)

**Policy:** start **quiet**; earn more notifications over time. Too many messages → noise; too few → missed risk. Prefer evals on notification quality when building a product.

A formal outbox (queue + dispatcher) matters when you need pacing, retries, or multi-channel delivery. A simple “send” tool can be enough for early versions.

---

## How a cycle fits together

```
event sources → inbox → worker → agent run (session)
                              ↓
                    memory read/write
                              ↓
              outbox and/or deferred permission
                              ↓
                         sleep until next event

timers store → scheduler → inbox (as events)
```

Each **run** should still obey task-loop rules when it has a concrete goal: machine-checkable done where applicable, maker ≠ checker, per-run budget, no silent continue on failure.

---

## Design checklist (always-on)

When the deliverable is an always-on agent, the design doc must add:

- [ ] **Inbox:** storage, dedupe keys, one-worker rule, batch policy, mid-run event policy
- [ ] **Timers:** follow-up vs schedule; who writes them; scheduler interval
- [ ] **Memory:** files/tables for instructions, notes, progress; pointer policy; what is loaded every run
- [ ] **Permissions:** credential proxy; auto vs deferred list; human gate list
- [ ] **Outbox:** when to notify; quiet default; channels
- [ ] **Per-run budget:** max turns/tokens even inside always-on
- [ ] **Week-one:** report/notify only; no irreversible auto-actions

---

## Mapping to common tools (lightweight)

| Primitive | Claude Code / similar | Minimal DIY |
|-----------|----------------------|-------------|
| Inbox | Routines + hooks + user messages as events | Queue table + worker |
| Timers | `/schedule`, `/loop`, agent-set reminders | `timers` table + cron |
| Memory | Auto memory / files in repo or memory tool | `memory/` directory in durable store |
| Permissions | Hooks, auto mode, approval prompts | Allowlist tools + human approve API |
| Outbox | Final message / notification channel | `outbox` table + dispatcher |

Lovable and single-session builders: implement **memory files + contract + iteration cap** first; full inbox/outbox only when shipping a multi-day product agent.

---

## Anti-patterns (always-on specific)

| Anti-pattern | Fix |
|--------------|-----|
| Always-on without per-run ceiling | Same budget rules as task loops |
| Notifying on every tool call | Outbox outcomes only |
| Duplicating CRM/issues into memory | Pointers |
| Webhook → model with no inbox | Durable inbox + worker |
| Secrets in the agent prompt/env visible to tools | Credential proxy |
| Blocking the whole agent on one approval | Deferred call; process other events |
