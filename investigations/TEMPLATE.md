# Investigation NN: <short title>

| Field | Value |
|---|---|
| Date | |
| Analyst | |
| Alert / rule ID | <main alert>, <related alerts> |
| Host / agent | |
| Severity (my assessment) | Low / Medium / High / Critical |
| Verdict | True positive (malicious) / True positive (benign) / False positive |
| Status | Closed / Escalated to Tier 2 |

## Summary
Two or three sentences a manager can read alone: what happened, the verdict and the decision. Mark what is an inference and what is confirmed.

## Timeline
Use the time from `full_log` (the event), not the alert `timestamp` (when the manager processed it).

| Time (-0300) | Event | Source (rule ID / log) |
|---|---|---|
| | | |

## Observables (IOCs)
| Type | Value | Note |
|---|---|---|
| Source IP | | |
| User | | |
| Host | | |
| Process / port / file | | |

## Evidence
Raw log of alert <rule ID> (`full_log`):

```
<paste full_log here>
```

Screenshots:
- [Alerts list](../evidence/inv-NN-alerts-list.png)
- [Rule <ID> details](../evidence/inv-NN-rule-<ID>.png)

## Analysis (5 Ws)
| W | Answer |
|---|---|
| Who | Source user / target user, source IP |
| What | |
| When | |
| Where | Host, agent ID, log source |
| Why | |

- Is it expected? Why?
- Impact if real:
- Severity reason: why this severity, and what would make it higher.

## Response
What I checked, and what I would do in a real case.

1. Investigate:
2. Contain (if needed):
3. Escalate or close: the decision and the reason.

## MITRE ATT&CK
| Tactic | Technique |
|---|---|
| | <ID>, <name> |

## Open questions
What I did not check or could not confirm.
