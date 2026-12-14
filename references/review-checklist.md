# Review Checklist (existing loops)

Score each item: **Present / Partial / Missing**. Lead the report with Missing high-severity items.

## Severity order

1. No budget / iteration ceiling  
2. No escalation path  
3. Maker grades own work  
4. Verifier can be edited by maker  
5. Irreversible actions without human gate  
6. Vague success criteria  
7. State only in conversation  
8. No no-progress detection  
9. Event-triggered without rate limit  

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

## Report format

```markdown
# Loop Review — [name]

## Critical gaps
- ...

## Principle scores
| # | Principle | Status | Fix |
|---|-----------|--------|-----|
| ... |

## Recommended next actions (ordered)
1. ...
```
