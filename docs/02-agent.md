# 2. Agent on macOS

## Goal
Install the Wazuh agent on the Mac and see it as "Active" in the dashboard.

## Steps

1. Download the signed package for Apple Silicon (same version as the manager, 4.14.11) and check the signature:

```bash
curl -so /tmp/wazuh-agent.pkg https://packages.wazuh.com/4.x/macos/wazuh-agent-4.14.11-1.arm64.pkg
pkgutil --check-signature /tmp/wazuh-agent.pkg
```

The package is signed by "Wazuh Inc" and notarized by Apple.

2. Tell the installer where the manager is, then install and start the agent:

```bash
echo "WAZUH_MANAGER='127.0.0.1' && WAZUH_AGENT_NAME='mac-lab'" > /tmp/wazuh_envs
sudo installer -pkg /tmp/wazuh-agent.pkg -target /
sudo /Library/Ossec/bin/wazuh-control start
```

The manager ports are published on `127.0.0.1`, so the agent on the same Mac reaches it through localhost.

## Check
- [x] Agent registered with the manager (ID 001, name `mac-lab`).
- [x] Agent status is Active (checked through the manager API).
- [x] Screenshot of the Agents page in the dashboard.

## Problems and fixes
| Problem | Cause | Fix |
|---|---|---|
| Disk reached 100% and the Docker CLI hung | Wazuh data plus almost no free space | Freed disk space, then restarted Docker Desktop |
| Manager API returned "Internal Error" and the agent stayed `pending` | Manager was unhealthy after the disk filled | After Docker restarted, the agent connected by itself and became Active |
| Docker Desktop would not reopen | Old `com.docker.backend` processes stayed alive | Quit the stuck processes, then opened Docker Desktop again |

Lesson: keep at least 10 GB free before you run a SIEM in Docker.

## Evidence
- [Active agent in dashboard](../evidence/02-agent-active.png)
