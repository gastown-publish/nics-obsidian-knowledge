# Cluster State

## All Gasclaw Containers

| Container | Status | Port | Network | Purpose |
|-----------|--------|------|---------|---------|
| gasclaw-minimax | Up 2 hours | 18793 | gasclaw-dev_default | minimax bot |
| gasclaw-dev | Up 47 hours | 18794 | gasclaw-dev_default | dev/authoritative bot |
| gasclaw-gasskill | Up 47 hours | 18796 | gasclaw-dev_default | gasskill bot |
| gasclaw-context | Up 47 hours | 18797 | gasclaw-dev_default | context-hub bot |
| gasclaw-mgmt | Up 2 hours | 18798 | gasclaw-dev_default | management/oversight bot |
| gasclaw-maintainer | Up 2 days | no external port | gasclaw-dev_default | maintenance loop |
| gasclaw-obsidian | Up ~1 hour | 18799 | gasclaw-dev_default | nics-obsidian bot |

## Gateway Configuration
All bots use mode: local, bind: lan, token-based auth.

## Docker Network
All containers on gasclaw-dev_default network. obsidian IP: 172.19.0.3

## Host Access
- Docker socket: /var/run/docker.sock
- LXD socket: /var/snap/lxd/common/lxd/unix.socket
- Host IP: 10.91.141.1

## Shared Filesystem
/opt/gasclaw-lxc/ contains repo/, instances/{bot}/, patch_openclaw.sh