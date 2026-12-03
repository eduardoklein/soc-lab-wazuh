# Investigation 01: Three failed sudo attempts on macOS

- Date: 2026-12-03
- Alert / rule ID: 5404 (main alert), 5403 (related alert)
- Severity (my assessment): Medium. Wazuh gave rule 5404 level 10. There were three failed attempts in a row, from the same user and terminal. No alert showed a successful sudo after them.
- Status: True positive (benign). The event really happened. It was an authorized test that I ran on my own Mac.

## What happened
At 15:47:01, the agent `mac-lab` reported rule 5404: the user `eduardoklein` typed a wrong password three times while running `sudo /usr/bin/true` as `root`, from terminal `ttys003`.

At 15:44:48, rule 5403 ("First time user executed sudo") fired on a log line from the process `sudo[51213]`. That log line is an internal macOS user lookup. It does not name the user. I connect it to my test because of the time (about 2 minutes before 5404), but this is an inference. The process IDs are different (51213 and 51720), so these were two separate `sudo` runs.

## Evidence
Raw log of alert 5404 (`full_log`):

```
2026-12-03 15:47:01.203362-0300 localhost sudo[51720]: eduardoklein : 3 incorrect password attempts ; TTY=ttys003 ; PWD=/Users/eduardoklein ; USER=root ; COMMAND=/usr/bin/true
```

Raw log of alert 5403 (`full_log`):

```
2026-12-03 15:44:48.676287-0300 localhost sudo[51213]: (libsystem_info.dylib) Created Activity ID: 0x2812a90, Description: Retrieve User by ID
```

Screenshots:
- [Alerts list](../evidence/inv-01-alerts-list.png)
- [Rule 5403 details](../evidence/inv-01-rule-5403.png)
- [Rule 5404 details, part 1](../evidence/inv-01-rule-5404-a.png) and [part 2](../evidence/inv-01-rule-5404-b.png)

## Analysis (5 Ws)
| W | Answer |
|---|---|
| Who | Source user `eduardoklein`, target user `root` |
| What | Three incorrect password attempts when running `/usr/bin/true` with `sudo` |
| When | 2026-12-03, 15:47:01 (-0300) |
| Where | Host `mac-lab` (agent 001), log source: macOS unified log, terminal `ttys003`, directory `/Users/eduardoklein` |
| Why | Authorized lab test. I typed the wrong password on purpose |

- Is it expected? Yes, because this was my own test. If it were real, it would be unexpected.
- Impact if real: Someone with access to this account tried to guess the password to run a command as `root`. If it had worked, the person could escalate privileges and do almost anything on the machine. In this case I saw no alert for a successful sudo after 15:47:01. This is not proof of failure, because a normal successful sudo may not generate an alert. I would confirm in the raw logs.

## Action I would take
1. Search all events from `mac-lab` and this user around the same time (other sudo events, SSH logins, new listening ports).
2. Check the raw log for a successful `sudo` after 15:47:01.
3. Contact the user through a different channel (not on the system) and ask if it was them.
4. If it was not them: lock the account, reset the password and escalate to Tier 2 with this evidence.
5. If it was them (like in this case): close the alert as benign and write down the reason.

## MITRE ATT&CK
- Technique: T1548.003, Sudo and Sudo Caching
- Tactics: Privilege Escalation, Defense Evasion

## Open question
Rule 5403 had already fired once at 15:35:05, before my test (`rule.firedtimes` was 2 on the second alert). I did not investigate what caused it.
