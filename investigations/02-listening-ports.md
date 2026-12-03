# Investigation 02: Listening ports changed (netstat) on mac-lab

- Date: 2026-12-03
- Alert / rule ID: 533, "Listened ports status (netstat) changed (new port opened or closed)". Three alerts, all level 7
- Severity (my assessment): Low. The changes match a restart of Docker Desktop and the Wazuh stack. The new port that matters (9200) listens on `127.0.0.1` only, so it is not reachable from the network. The cause of the other closed ports is not confirmed.
- Status: True positive (benign). The ports really changed. The main cause is confirmed (see Analysis). One part is not confirmed.

## What happened
Rule 533 compares the current output of `netstat` (listening ports) with the previous output. The agent runs `netstat` every 360 seconds. Each alert shows both outputs (`full_log` and `previous_log`).

| Alert | Time (-0300) | Event id | What changed |
|---|---|---|---|
| 1 | 15:35:05.031 | 1796322905.704538 | Opened: `udp4 *.50204`. Closed: 26 entries, mostly high local TCP ports (`127.0.0.1.5xxxx` and `6xxxx`), `tcp4 *.47490`, `tcp6 *.33205`, `udp4 *.41641`, `udp4 *.59429`, `udp6 *.41641` |
| 2 | 15:35:05.033 | 1796322905.707265 | Opened: `tcp4 127.0.0.1.9200` |
| 3 | 15:41:30.526 | 1796323290.710041 | Closed: `udp46 *.58016` |

Alert 2 compares against the output of alert 1, and alert 3 against alert 2. I checked this by comparing the logs. Alerts 1 and 2 came 2 ms apart, right after the agent connected at 15:35:00. This suggests that two `netstat` outputs reached the manager almost together. This is a hypothesis. I did not prove why.

## Evidence
Difference between `previous_log` and `full_log` of alert 2 (the only port that changed):

```
+ tcp4 127.0.0.1.9200 *.*
```

Port 9200 owner on my Mac, checked after the alerts:

```
$ lsof -nP -iTCP:9200 -sTCP:LISTEN
COMMAND     PID         USER   NAME
com.docke   48695  eduardoklein  TCP 127.0.0.1:9200 (LISTEN)

$ docker ps
single-node-wazuh.indexer-1   127.0.0.1:9200->9200/tcp
```

Screenshots:
- [Alerts list](../evidence/inv-02-alerts-list.png)
- Alert 1: [part 1](../evidence/inv-02-event1-a.png), [part 2](../evidence/inv-02-event1-b.png)
- Alert 2: [part 1](../evidence/inv-02-event2-a.png), [part 2](../evidence/inv-02-event2-b.png)

## Analysis (5 Ws)
| W | Answer |
|---|---|
| Who | No user. `netstat` does not show which process owns a port. For port 9200, `lsof` shows the Docker Desktop process (`com.docker`), which forwards the port to the Wazuh indexer container |
| What | Listening ports changed between two `netstat` runs: port 9200 opened, and a group of high local ports closed |
| When | 2026-12-03, 15:35:05 (two alerts) and 15:41:30 (-0300) |
| Where | Host `mac-lab` (agent 001), log source `netstat listening ports` |
| Why | Docker Desktop and the Wazuh containers were restarted minutes before. Port 9200 belongs to the Wazuh indexer, which stores the alerts. The cause of the other closed ports is not confirmed |

- Is it expected? Port 9200 is expected: I started the Wazuh stack, and its indexer listens there. The closed high ports I cannot explain yet.
- Impact if real: A new listening port can mean a new service or a backdoor. Here, 9200 listens only on `127.0.0.1`, so other machines cannot reach it, and I know the owner. If the new port were on all interfaces (`*`) and the owner were unknown, the risk would be higher.

## Action I would take
1. Find the owner of each new port with `lsof` (done for 9200: Docker, expected).
2. Check the owners of the other changed ports. If unknown, treat as suspicious and escalate.
3. Write the expected ports as a baseline (Wazuh: 1514, 1515, 55000, 443, 9200, 514/udp).
4. Reduce noise: high temporary ports change all the time. Consider a rule that ignores them, but keep alerts for new ports on `*`.

## MITRE ATT&CK
None. Rule 533 has no MITRE mapping.

## Open questions
- What closed the 26 high local ports in alert 1 (for example `127.0.0.1.56971`)? Not confirmed.
- Two more 533 alerts came later (16:47 and 17:05). I did not investigate them.
