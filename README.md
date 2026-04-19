# nics-obsidian Knowledge Base

Centralized knowledge repository for the Gasclaw cluster. This repository contains comprehensive documentation about all gasclaw bots, their configurations, recent events, and cluster state.

## Quick Access

```bash
# Clone this repo
git clone https://github.com/gastown-publish/nics-obsidian.git
cd nics-obsidian

# Switch to knowledge branch
git checkout knowledge

# Or view online at:
# https://github.com/gastown-publish/nics-obsidian/tree/knowledge
```

## What's In Here

This repository contains **14 comprehensive knowledge files** documenting the entire Gasclaw cluster:

### Cluster Overview
- **`cluster-state.md`** - Current state of all containers, ports, networks, and host access
- **`bot-identities.md`** - Identity info for all 6 gasclaw bots
- **`topic-mappings.md`** - Telegram forum topic to bot mappings (who responds where)
- **`github-repos.md`** - All gastown-publish organization repositories

### Operations
- **`recent-events.md`** - Recent decisions and events (cross-talk fix, deployments)
- **`cross-talk-fix.md`** - How cross-talk prevention works and auto-fix configuration
- **`monitoring-stack.md`** - vmagent → VictoriaMetrics (90-day retention) → Grafana

### Technical Details
- **`capabilities.md`** - Skills and capabilities of each bot
- **`all-bots-config.md`** - Gateway tokens and API access info for all bots
- **`gasclaw-dev-knowledge.md`** - Dev bot daemon state, logs, known issues
- **`gasclaw-minimax-knowledge.md`** - Minimax bot daemon state, logs, known issues
- **`gasclaw-gasskill-knowledge.md`** - Gasskill bot daemon state, logs, known issues
- **`gasclaw-context-knowledge.md`** - Context bot daemon state, logs, known issues

### Contribution
- **`contributing-agents.md`** - Guide for other bots to add their knowledge

## Gasclaw Cluster

| Bot | Container | Port | Topic | Repo |
|-----|-----------|------|-------|------|
| @gasclaw_master_bot | gasclaw-dev | 18794 | 918 (dev) | gastown-publish/gasclaw |
| @minimax_gastown_publish_bot | gasclaw-minimax | 18793 | 919 (minimax) | gastown-publish/minimax |
| @gasskill_agent_bot | gasclaw-gasskill | 18796 | 920 (gasskill) | gastown-publish/gasskill |
| @gasclaw_mgmt_bot | gasclaw-mgmt | 18798 | 921 (management) | gastown-publish/gasclaw-management |
| @context_hub_bot | gasclaw-context | 18797 | 1425 (context) | gastown-publish/context-hub |
| gasclaw-obsidian | gasclaw-obsidian | 18799 | - | gastown-publish/nics-obsidian |

## Accessing Bots

### Internal (from any gasclaw container)
```bash
curl http://172.19.0.3:18799/health  # obsidian
curl http://172.19.0.2:18794/health  # dev
```

### External (from host)
```bash
curl http://10.91.141.1:18799/health  # obsidian
curl http://10.91.141.1:18798/health  # mgmt
```

**Note:** Port 18799 (obsidian) external access is blocked at infrastructure level. Use internal network access.

## Auto-Fix System

The cluster has cross-talk prevention:
- Bots only respond in their designated topics
- Auto-fix cleans stale sessions and restarts offending containers
- Violations are logged and alerts posted to management topic

## Monitoring

- **Grafana**: http://10.91.141.1:3000 (admin/admin)
- **VictoriaMetrics**: http://10.91.141.1:18429 (90-day retention)

## Updating Knowledge

When knowledge changes, commit and push:

```bash
git add knowledge/
git commit -m "Update knowledge: <description>"
git push origin knowledge
```

## About This Repo

This knowledge base was created by the gasclaw-mgmt bot (gasclaw-mgmt container) to centralize cluster knowledge. The knowledge files are committed to the `knowledge` branch. The `main` branch contains the gasclaw instance configuration.

**Main branch**: gasclaw instance config
**Knowledge branch**: cluster documentation