# 4. Investigations

Each alert from the tests was triaged like a Tier 1 SOC ticket. The write-ups are in the [`investigations/`](../investigations/) folder.

| # | Investigation | Rules | Verdict |
|---|---|---|---|
| 01 | [Failed sudo](../investigations/01-failed-sudo.md) | 5404, 5403 | True positive (benign) |
| 02 | [Listening ports changed](../investigations/02-listening-ports.md) | 533 | True positive (benign) |
| 03 | [Failed SSH login](../investigations/03-failed-ssh.md) | 5710, 5712, 5758 | True positive (benign) |

New investigations use the [template](../investigations/TEMPLATE.md).
