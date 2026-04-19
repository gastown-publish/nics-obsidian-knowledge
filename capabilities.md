# Skills and Capabilities

## Available Skills (in gasclaw framework)

### coding-agent
- Use when: building/creating new features, reviewing PRs, refactoring large codebases
- Not for: simple one-liner fixes, reading code, thread-bound ACP harness requests

### healthcheck
- Use when: security audits, firewall/SSH/update hardening, version status checks

### node-connect
- Use when: QR/setup code/manual connect fails, local Wi-Fi works but VPS/tailnet does not

### tmux
- Remote-control tmux sessions for interactive CLIs

### weather
- Get current weather and forecasts via wttr.in or Open-Meteo

### ais-orchestrator
- PRIMARY execution skill
- Run, monitor, and orchestrate all agent sessions in tmux via ais CLI

### commit-helper
- Create well-structured conventional commit messages from staged changes

### gastown-agents
- Monitor, restart, and inspect individual Gastown agents

### gastown-health
- Check Gastown system health - Dolt, daemon, mayor, agents, key pool, activity compliance

### gastown-keys
- Manage Kimi API key pool - check status, force rotation, handle rate limits

### gastown-update
- Check and apply updates to all Gastown dependencies

### docstring
- Write docstrings for PyTorch functions and methods

## Bot-Specific Capabilities

### gasclaw-mgmt (this bot)
- Root access to cluster via /var/run/docker.sock
- LXD access via /var/snap/lxd/common/lxd/unix.socket
- Sub-agents: crew-1, crew-2, ci-watcher, infra
- Manages gasclaw-management repo
- Monitors cross-talk violations and auto-fixes

### gasclaw-dev
- Manages core gasclaw Python framework
- gastown-publish/gasclaw repo (authoritative)

### gasclaw-minimax
- MiniMax integration
- Manages gastown-publish/minimax repo

### gasclaw-gasskill
- Gasskill agent management
- Manages gastown-publish/gasskill repo

### gasclaw-context
- Context hub operations
- Manages gastown-publish/context-hub repo

### gasclaw-obsidian
- NEW bot for nics-obsidian repo
- Gateway at 172.19.0.3:18799
- Token auth: 3d2ddea89068e11c7e6ad52715533f00e44a7268ed85887ea3f59f12f8f7dad2