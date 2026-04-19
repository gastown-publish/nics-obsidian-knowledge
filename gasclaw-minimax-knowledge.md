# gasclaw-minimax (@minimax_gastown_publish_bot)

## Identity
- **Bot Name**: @minimax_gastown_publish_bot
- **Container**: gasclaw-minimax
- **Gateway Port**: 18793
- **Topic**: 919 (minimax)
- **Repo**: gastown-publish/minimax

## Current State
- **Gateway**: Responding (health check OK)
- **Cross-Talk Status**: Had 2 violations in topic 921 on 2026-04-19, auto-fixed

## Recent Events (from logs/town.log)
- 2026-04-07: Multiple witness cycle handoffs (Cycles 39, 15, 22)
- 2026-04-07: Patrol cycles for project and minimax
- 2026-04-07: Deacon patrol complete but hook system broken
- 2026-04-07: HEALTH_CHECK nudges from deacon
- 2026-04-07: Critical system failure reported (Cycle 22)
- 2026-04-09: 502 error causing session issues

## Workspace Structure
- /workspace/gt/ - Gas Town workspace
- /workspace/minimax/ - Additional minimax-specific files
- /workspace/gt/scripts/ - Various scripts (start-all, bump-version, health, test, download-model, etc.)
- /workspace/gt/admin/ - Admin scripts
- /workspace/gt/logs/town.log - Event log
- /workspace/gt/Dockerfile - Docker configuration
- /workspace/gt/litellm-config.example.yaml - LiteLLM configuration example

## Purpose
Handles MiniMax API integration. Manages the gastown-publish/minimax repo.

## Configuration
- Uses mode: local, bind: lan
- Token auth enabled: 298754a5d71b3036eff3...

## Known Issues
- Hook system broken in deacon patrol (2026-04-07)
- Critical system failure in witness cycle 22 (2026-04-09)
- 502 errors causing session issues