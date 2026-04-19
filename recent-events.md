# Recent Events and Decisions

## 2026-04-19

### Cross-Talk Fix Deployment
- Applied requireMention configuration to all 4 sibling bots (minimax, dev, gasskill, mgmt)
- Config structure: group-level requireMention:True, designated topic False, other topics True
- Restarted all 4 containers to apply config
- Auto-fix script implemented: monitors for cross-talk violations, cleans stale sessions, restarts offending containers

### Cross-Talk Violations Detected
- 2 violations where @minimax_gastown_publish_bot replied in topic 921 (mgmt) instead of topic 919 (minimax)
- Auto-fix applied: cleaned stale sessions and restarted minimax container

### nics-obsidian Deployment
- Created GitHub repo: https://github.com/gastown-publish/nics-obsidian
- Deployed gasclaw-obsidian container on port 18799
- Gateway working internally at 172.19.0.3:18799
- External access via 10.91.141.1:18799 blocked - infrastructure issue
- Token auth: 3d2ddea89068e11c7e6ad52715533f00e44a7268ed85887ea3f59f12f8f7dad2

### User Instructions
- nic (owner) instructed: "make all your own decision and complete all the tasks list use beads to track do not ask me for any input"
- nic instructed: "do not ask me questions i expect thing to be done with you making your own decision"
- nic instructed: "do not ask again i want all agents to put all knowledge in that obsidian by the time im back"

### nics-obsidian Instance Creation
- Created instance directory at /opt/gasclaw-lxc/instances/obsidian/
- Created docker-compose.yml and .env files
- Created Docker volumes: obsidian-openclaw, obsidian-dolt, obsidian-state, obsidian-claude, obsidian-kimi, obsidian-workspace

### Memory Store Fix
- LanceDB 64-dim vector dimension error spontaneously resolved
- Memory store now working for all bots

## Key Decisions

### Cross-Talk Prevention
- Topic-to-bot mapping: topic 918 -> dev, 919 -> minimax, 920 -> gasskill, 921 -> mgmt, 1425 -> context
- requireMention strategy: group True + designated topic False minimizes but doesn't eliminate cross-talk
- This is a known Telegram limitation - requireMention still allows response when @mentioned in wrong topic

### Monitoring Stack
- vmagent -> VictoriaMetrics (90-day retention) -> Grafana
- VictoriaMetrics retention is 90 days (not 30 - user corrected this multiple times)