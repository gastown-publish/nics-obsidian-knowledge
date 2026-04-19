# gasclaw-context (@context_hub_bot)

## Identity
- **Bot Name**: @context_hub_bot
- **Container**: gasclaw-context
- **Gateway Port**: 18797
- **Topic**: 1425 (context)
- **Repo**: gastown-publish/context-hub

## Current State
- **Daemon**: Running
- **Uptime**: Since 2026-04-17T13:52:37 (2+ days)
- **Heartbeats**: 927
- **PID**: 329

## Recent Events (from logs/town.log)
- 2026-03-29: Boot wake after idle >15 min
- 2026-03-29: Heartbeat stale (33m+)
- 2026-03-29: Idle 32m with API connection error
- 2026-03-29: Routine cycle handoff
- 2026-03-29: Appears stuck on bd version

## Recent Events (from .events.jsonl)
- 2026-04-17: Multiple mayor session starts
- Session IDs: 92b1c0f5-3d84-4427-91b6-33c05e675a71, 96c742a7-d95c-4605-bb6a-d1397f1142e1, 842fde45-174c-487e-983a-b2af3a68e5b0, 49b0aab5-545a-4c74-91c4-a1dced82a533, 11b4defd-29ff-4045-844b-95751afa9cb4

## Workspace
- /workspace/gt/ - Gas Town workspace
- /workspace/gt/daemon/ - Daemon state and logs
- /workspace/gt/logs/town.log - Event log
- /workspace/gt/rigs.json - Agent rigs (currently empty)
- /workspace/gt/CLAUDE.md - Generic Gas Town context (includes bd/beads integration)
- /workspace/gt/.dolt-data/ - Dolt database
- /workspace/gt/.git/ - Git repo

## Purpose
Handles context hub operations. Manages the gastown-publish/context-hub repo.

## Configuration
- Uses mode: local, bind: lan
- Token auth enabled: d5f36708c4c47102e091...

## Known Issues
- API connection errors causing idle periods
- Heartbeat staleness (33m+)
- bd version mismatch issues