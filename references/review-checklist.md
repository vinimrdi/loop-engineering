# Review Checklist (existing loops)

Score each item: **Present / Partial / Missing**. Lead the report with Missing high-severity items.

## Severity order

1. No budget / iteration ceiling (including per-run if always-on)  
2. No escalation path  
3. Maker grades own work  
4. Verifier can be edited by maker  
5. Irreversible actions without human gate  
6. Secrets visible to the agent (no credential proxy) when always-on  
7. Vague success criteria  
8. State only in conversation  
9. No no-progress detection  
10. Event-triggered without rate limit / no durable inbox under load  
11. Notification spam (no outbox policy)  

## Per-principle pass

| Principle | Question | Evidence to cite |
|-----------|----------|------------------|
| 0 Whiteboard | Are trigger, check, action, stop, escalate explicit? | Design doc / LOOP.md |
| 1 Loop > prompt | Is control flow documented or only a long prompt? | |
| 2 Machine-checkable done | Is there a command or rubric that fails when work is incomplete? | |
| 3 External verify | Does a non-maker process run the gate? | CI job, script, second agent |
| 4 Exits | Success, failure, budget, no-progress, escalate all defined with numbers? | |
| 5 Context | Are tool outputs trimmed; is there compaction strategy? | |
| 6 Disk state | Does each cycle re-read STATE/contract from disk? | |
| 7 Human gate | Are merge/deploy/email blocked pending human? | gate.yaml / policy |

## Always-on primitives (if multi-session / proactive)

| Primitive | Question | Status |
|-----------|----------|--------|
| Inbox | Durable queue, dedupe, one worker, fast ack? | |
| Timers | Follow-ups vs schedules; fire into inbox? | |
| Memory | Instructions/notes/progress; pointers not full CRM copy? | |
| Permissions | Proxy for secrets; deferred high-risk tools? | |
| Outbox | Outcomes only; quiet default? | |
| Per-run budget | Ceiling on every wake? | |

## Report format

```markdown
# Loop Review — [name]

## Critical gaps
- ...

## Principle scores
| # | Principle | Status | Fix |
|---|-----------|--------|-----|
| ... |

## Always-on scores (if applicable)
| Primitive | Status | Fix |
|-----------|--------|-----|
| ... |

## Recommended next actions (ordered)
1. ...
```
