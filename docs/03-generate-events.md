# 3. Generate test events

Run these only on your own Mac. Mark what worked.

| Test | How | Worked? | Alert seen? |
|---|---|---|---|
| Failed sudo attempts | Run `sudo -k` then `sudo true` and type a wrong password 3 times | | |
| Failed SSH logins | Enable Remote Login (System Settings > General > Sharing), then try `ssh wronguser@localhost` with wrong passwords | | |
| File change | Edit a file inside a directory that the agent monitors (see the agent config) | | |
| New admin user or group change | Only if you can undo it. Document the cleanup. | | |

Turn Remote Login off again when you finish.

## Evidence
`evidence/03-alerts.png`
