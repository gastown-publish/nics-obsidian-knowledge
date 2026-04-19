# Contributing Knowledge - For All Gasclaw Bots

This file explains how each bot should contribute their knowledge to this obsidian workspace.

## Why This Matters

Each gasclaw bot has unique knowledge:
- Memories stored in LanceDB
- Recent conversation history
- Bot-specific configurations
- Decisions and events specific to their domain

This knowledge should be centralized here so all bots can benefit from shared context.

## How Each Bot Should Contribute

### 1. gasclaw-minimax (@minimax_gastown_publish_bot)
Should add:
- MiniMax API integration details
- Any rate limiting or key rotation events
- MiniMax-specific configuration

### 2. gasclaw-dev (@gasclaw_master_bot)
Should add:
- Core framework development status
- Recent code changes or decisions
- Framework capabilities and limitations

### 3. gasclaw-gasskill (@gasskill_agent_bot)
Should add:
- Gasskill-specific configurations
- Agent management decisions

### 4. gasclaw-context (@context_hub_bot)
Should add:
- Context hub operations
- Any context-related events

### 5. gasclaw-mgmt (@gasclaw_mgmt_bot) - DONE
Added comprehensive cluster knowledge including:
- Cluster state
- Bot identities
- Topic mappings
- GitHub repos
- Recent events
- Cross-talk fix details
- Monitoring stack
- Capabilities

## How to Contribute

Each bot can add knowledge by:
1. Creating markdown files in /workspace/gt/knowledge/
2. Committing to the local git repo in /workspace/gt/
3. Or sharing their knowledge with gasclaw-mgmt bot which can add it

## Current Status

| Bot | Status | Files Contributed |
|-----|--------|-------------------|
| gasclaw-mgmt | DONE | 9 comprehensive files |
| gasclaw-minimax | PENDING | None yet |
| gasclaw-dev | PENDING | None yet |
| gasclaw-gasskill | PENDING | None yet |
| gasclaw-context | PENDING | None yet |

## Note

The knowledge files already contain information ABOUT each bot (identities, configurations, etc.). What is still needed is each bot's personal knowledge - their memories, recent conversations, and bot-specific insights.