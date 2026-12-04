# SOC Lab with Wazuh on macOS

A small home lab where I run a SIEM (Wazuh), generate security events on my own machine, and investigate the alerts like a Tier 1 SOC analyst.

> Status: Finished.

## Goal

Show hands-on SIEM skills: deploy, collect logs, detect, triage, document, and map to MITRE ATT&CK.

## Architecture

```
[ macOS host (Apple Silicon) ]
   |-- Wazuh agent (monitored endpoint)
   |
   `-- Docker Desktop
        |-- Wazuh manager
        |-- Wazuh indexer
        `-- Wazuh dashboard  -> https://localhost
```

## Progress

- [x] 1. Environment: Wazuh stack running in Docker ([docs/01-environment.md](docs/01-environment.md))
- [x] 2. Agent: macOS agent connected ([docs/02-agent.md](docs/02-agent.md))
- [x] 3. Events: test events generated ([docs/03-generate-events.md](docs/03-generate-events.md))
- [x] 4. Investigations: 3 alerts triaged ([01 failed sudo](investigations/01-failed-sudo.md), [02 listening ports](investigations/02-listening-ports.md), [03 failed SSH](investigations/03-failed-ssh.md)), plus one test with no alert ([successful sudo](docs/06-lessons-learned.md))
- [x] 5. MITRE ATT&CK mapping ([docs/05-mitre-mapping.md](docs/05-mitre-mapping.md))
- [x] 6. Lessons learned ([docs/06-lessons-learned.md](docs/06-lessons-learned.md))

Note: Step 4 lives in `investigations/`, so `docs/` skips from `03` to `05`.

## What I learned

- I learned to read logs more carefully and to be more cautious about every piece of information that is presented to me.
- I should not assume things that are not there for me to see. Sometimes I wrote as if the adversary had broken into our system, but, in reality, they only tried and failed to access it over SSH.
- Details are important: for example, the alert `timestamp` is not the event time in `full_log`, and one failed login can create several log lines.

## Safety

All tests run only on my own machine. No real systems or third parties were targeted.
