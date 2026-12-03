# SOC Lab with Wazuh on macOS

A small home lab where I run a SIEM (Wazuh), generate security events on my own machine, and investigate the alerts like a Tier 1 SOC analyst.

> Status: in progress. Update this line and the checklist below as you finish each step.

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

Add a diagram or screenshot here (`evidence/architecture.png`).

## Progress

- [x] 1. Environment: Wazuh stack running in Docker ([docs/01-environment.md](docs/01-environment.md))
- [x] 2. Agent: macOS agent connected ([docs/02-agent.md](docs/02-agent.md))
- [ ] 3. Events: test events generated ([docs/03-generate-events.md](docs/03-generate-events.md))
- [ ] 4. Investigations: 3 alerts triaged, 2 of 3 done ([01 failed sudo](investigations/01-failed-sudo.md), [02 listening ports](investigations/02-listening-ports.md))
- [ ] 5. MITRE ATT&CK mapping ([docs/05-mitre-mapping.md](docs/05-mitre-mapping.md))
- [ ] 6. Lessons learned ([docs/06-lessons-learned.md](docs/06-lessons-learned.md))

## What I learned

Fill this at the end (3 to 5 bullets, in your own words).

## Safety

All tests run only on my own machine. No real systems or third parties were targeted.
