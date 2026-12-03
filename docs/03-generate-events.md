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
| 1 | Failed sudo | Run `sudo -k`, then `sudo true`. Type a wrong password 3 times | | |
| 2 | Remote Login on (new listening port) | System Settings > General > Sharing > Remote Login: On. Wait up to 6 minutes | | |
| 3 | Failed SSH login | `ssh wronguser@localhost` with wrong passwords | | |
| 4 | Successful sudo | `sudo true` with the right password (to compare with the failed one) | | |

When you finish, turn Remote Login off again and note that step here.

## How to check
- Dashboard: Threat Hunting (Events), filter by agent `mac-lab`.
- Write down, for each alert, the rule ID, the level and the exact description.

## Evidence
`evidence/03-alerts.png`
