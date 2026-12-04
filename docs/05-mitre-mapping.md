# 5. MITRE ATT&CK mapping

The Tactic and Technique columns come from the `rule.mitre` fields that Wazuh added to each alert.

| Alert (rule id) | What happened | Tactic | Technique (ID) | Investigation |
|---|---|---|---|---|
| 5403 | `sudo` ran for the first time for my user (the log line is an internal macOS lookup; linked to my test by time only) | Privilege Escalation, Defense Evasion | Sudo and Sudo Caching (T1548.003) | [01](../investigations/01-failed-sudo.md) |
| 5404 | Three wrong passwords when running `sudo` as my user | Privilege Escalation, Defense Evasion | Sudo and Sudo Caching (T1548.003) | [01](../investigations/01-failed-sudo.md) |
| 533 | Port 9200 (Wazuh indexer) opened after I restarted Docker Desktop | Not mapped by Wazuh | Not mapped by Wazuh | [02](../investigations/02-listening-ports.md) |
| 5710 | SSH login attempts to localhost with the non-existent user `wronguser` | Credential Access, Lateral Movement | Password Guessing (T1110.001), SSH (T1021.004) | [03](../investigations/03-failed-ssh.md) |
| 5712 | Repeated failed SSH logins with `wronguser`, correlated by Wazuh as brute force | Credential Access | Brute Force (T1110) | [03](../investigations/03-failed-ssh.md) |
| 5758 | `sshd` closed the connection after too many failed authentication attempts | Credential Access | Brute Force (T1110) | [03](../investigations/03-failed-ssh.md) |

Source: https://attack.mitre.org/ (check each ID there before you write it).
