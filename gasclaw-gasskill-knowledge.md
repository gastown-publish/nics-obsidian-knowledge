# gasclaw-gasskill (@gasskill_agent_bot)

## Identity
- **Bot Name**: @gasskill_agent_bot
- **Container**: gasclaw-gasskill
- **Gateway Port**: 18796
- **Topic**: 920 (gasskill)
- **Repo**: gastown-publish/gasskill

## Current State
- **Daemon**: Running
- **Uptime**: Since 2026-04-17T13:52:37 (2+ days)
- **Heartbeats**: 928
- **PID**: 325

## Recent Events (from logs/town.log)
- 2026-03-27: Boot wake after idle >15 min
- 2026-03-27: 502 error stuck for 5+ min, suggest restart
- 2026-03-27: Version mismatch - bd 0.61.0

## Recent Events (from .events.jsonl)
- 2026-04-17: Multiple mayor session starts
- Session IDs: 8c6d2fd4-5e0a-4f7c-a6e9-e533a46549f7, 3930652f-59e2-4a42-b555-00cd202073e2, eb2d5b76-115c-4019-9805-b7c9068509e5, 51e2f914-40a2-4322-b820-ed9c01161a56, 6a6656b7-ad4e-4887-aa79-4fb67e4c6d2f

## Workspace
- /workspace/gt/ - Gas Town workspace
- /workspace/gt/daemon/ - Daemon state and logs
- /workspace/gt/logs/town.log - Event log
- /workspace/gt/rigs.json - Agent rigs (currently empty)
- /workspace/gt/CLAUDE.md - Generic Gas Town context
- /workspace/gt/.dolt-data/ - Dolt database
- /workspace/gt/.git/ - Git repo

## Purpose
Handles gasskill agent management. Manages the gastown-publish/gasskill repo.

## Configuration
- Uses mode: local, bind: lan
- Token auth enabled: 594a05eaa00d4ca2dd70...

## Known Issues
- 502 errors causing stuck sessions (2026-03-27)
- bd version mismatch (0.61.0) (2026-03-27)