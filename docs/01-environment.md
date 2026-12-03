# 1. Environment

## Goal
Run the Wazuh manager, indexer and dashboard in Docker on macOS (Apple Silicon).

## Setup used
- Host: macOS on Apple Silicon, Docker Desktop with about 7.7 GB of RAM
- Wazuh version: 4.14.11 (official `wazuh/wazuh-docker`, `single-node` deployment)
- Date: 2026-12-03

## Steps

1. Clone the official repository at the release tag (outside this repo):

```bash
git clone --depth 1 --branch v4.14.11 https://github.com/wazuh/wazuh-docker.git
cd wazuh-docker/single-node
```

2. Harden the default ports. The default `docker-compose.yml` publishes every port on all network interfaces and uses well-known default passwords. For a lab on a laptop I bound every port to `127.0.0.1` (for example `"127.0.0.1:9200:9200"`), so nothing is reachable from the network.

3. Generate the certificates and start the stack:

```bash
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```

4. Open https://localhost (the browser warns about the self-signed certificate; this is expected in a lab).

## Check
- [x] Three containers are up: manager, indexer, dashboard.
- [x] The dashboard answers on https://localhost (HTTP 302 to the login page).
- [ ] Log in and take a screenshot (`evidence/01-dashboard.png`).

## Notes
- The `vm.max_map_count` step in the official README is for Linux hosts. I did not need it on Docker Desktop.
- The certificate generator printed `find: command not found` inside its container. The certificates were still created.
- Disk use: the images took about 4 GB. Check free space before you start.
- The lab uses the default credentials from the official compose file. Never expose it to a network without changing them.

## Problems and fixes
| Problem | Cause | Fix |
|---|---|---|
| Default ports open to the whole network | Official compose file publishes on 0.0.0.0 | Bind ports to 127.0.0.1 |
