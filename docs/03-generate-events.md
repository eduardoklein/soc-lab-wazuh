# 3. Generate test events

Run these only on your own Mac.

## What the agent collects (from `ossec.conf`)

| Source | Detail | Test idea |
|---|---|---|
| macOS unified log (`log_format macos`) | Query keeps `sudo`, `sshd`, `sshd-session`, `screensharingd` authentication, `tccd`, `securityd` sessions | Failed `sudo`, failed SSH login |
| `netstat` command | Lists listening ports every 360 s; Wazuh alerts when the list changes | Turn on Remote Login (SSH opens port 22) |
| File integrity (FIM) | Watches `/private/etc`, `/usr/bin`, `/usr/sbin`, `/bin`, `/sbin`. The scan runs every **43200 s (12 h)**, not in real time | Not used in this lab. A change would appear only after the next scan |

## Tests

| # | Test | How | Worked? | Alert seen (rule ID / description) |
|---|---|---|---|---|
| 1 | Failed sudo | Run `sudo -k`, then `sudo true`. Type a wrong password 3 times | Yes (2026-12-03) | 5404 (level 10): three failed sudo attempts; 5403 (level 4): first time user executed sudo. See [investigation 01](../investigations/01-failed-sudo.md) |
| 2 | Remote Login on (new listening port) | System Settings > General > Sharing > Remote Login: On. Wait up to 6 minutes | Partly | No 533 alert for port 22 on 2026-12-04. Remote Login was probably on for less than one `netstat` interval (360 s); not confirmed. Rule 533 (level 7) did fire for port 9200 after a Docker restart. See [investigation 02](../investigations/02-listening-ports.md) |
| 3 | Failed SSH login | `ssh wronguser@localhost` with wrong passwords | Yes (2026-12-04) | 5710 (level 5): login with a non-existent user; 5712 (level 10): SSH brute force; 5758 (level 8): maximum authentication attempts exceeded. See [investigation 03](../investigations/03-failed-ssh.md) |
| 4 | Successful sudo | `sudo true` with the right password (to compare with the failed one) | Yes (2026-12-04) | No alert. See [lessons learned](06-lessons-learned.md) |

When you finish, turn Remote Login off again and note that step here.

- 2026-12-04: Remote Login turned on for test 3 and turned off right after it.

## How to check
- Dashboard: Threat Hunting (Events), filter by agent `mac-lab`.
- Write down, for each alert, the rule ID, the level and the exact description.

## Evidence
Alert screenshots are stored in each investigation:
- [Investigation 01: Failed sudo](../investigations/01-failed-sudo.md)
- [Investigation 02: Listening ports](../investigations/02-listening-ports.md)
- [Investigation 03: Failed SSH](../investigations/03-failed-ssh.md)
