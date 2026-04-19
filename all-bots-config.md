# All Bots Configuration

## Gateway Tokens (for API access)

| Bot | Port | Token (first 20 chars) |
|-----|------|------------------------|
| gasclaw-minimax | 18793 | 298754a5d71b3036eff3... |
| gasclaw-dev | 18794 | 7f93010347569955d26f... |
| gasclaw-gasskill | 18796 | 594a05eaa00d4ca2dd70... |
| gasclaw-context | 18797 | d5f36708c4c47102e091... |
| gasclaw-mgmt | 18798 | (token in mgmt container) |
| gasclaw-obsidian | 18799 | 3d2ddea89068e11c7e6a... |

## Accessing Bots

Internal network (from any gasclaw container):
- minimax: http://172.19.0.x:18793 (or 10.91.141.1:18793 externally)
- dev: http://172.19.0.2:18794 (or 10.91.141.1:18794 externally)
- gasskill: http://172.19.0.x:18796 (or 10.91.141.1:18796 externally)
- context: http://172.19.0.x:18797 (or 10.91.141.1:18797 externally)
- mgmt: http://172.19.0.x:18798 (or 10.91.141.1:18798 externally)
- obsidian: http://172.19.0.3:18799 (external access BLOCKED)

## Bot-Specific Volumes

Each bot has Docker volumes for state persistence:
- {bot}-openclaw: /root/.openclaw (gateway config, sessions, memory)
- {bot}-dolt: /root/.dolt (Dolt database)
- {bot}-state: /root/.gasclaw (gasclaw state)
- {bot}-claude: /root/.claude-kimigas (Claude accounts)
- {bot}-kimi: /root/.kimi-accounts (Kimi accounts)
- {bot}-workspace: /workspace (workspace files)

Obsidian additionally has:
- obsidian-workspace: /workspace (Git repo and knowledge files)

## Health Check

All bots respond to /health with:
```json
{"ok": true, "status": "live"}
```

Test commands:
```bash
curl http://localhost:18793/health  # from inside container
curl http://10.91.141.1:18793/health  # from host or other containers
```

## GitHub Token

All bots have GitHub tokens configured in their environment for git operations.

## Shared Source Code

All bots share the same gasclaw source code mounted at:
/usr/local/lib/python3.13/site-packages/gasclaw

Skills are mounted at:
/opt/gasclaw/skills