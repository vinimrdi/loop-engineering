# Anti-Patterns

| Anti-pattern | Why it fails | Fix |
|--------------|--------------|-----|
| Agent self-grades "done" | Always passes | Separate checker + mechanical gate |
| No max iterations | Token burn / infinite loop | Hard ceiling in controller |
| Vague goal ("make it better") | No convergence | Rewrite contract with verify lines |
| Verifier editable by maker | Gaming (delete tests, hardcode) | Read-only gate; reject gate diffs |
| Silent continue on failure | Ships garbage | Escalation path + alert |
| Full autonomy on merge/deploy | Irreversible damage | Human gate list |
| State only in chat | Context rot, lost progress | STATE.md / files on disk |
| Hot poll with no work filter | Cost explosion | Early-exit triage; longer interval |
| Jump to L3 week one | Untrusted gate | Report-only until dogfooded |
| One mega-prompt instead of loop design | Brittle, not repeatable | Whiteboard Five + contract |
