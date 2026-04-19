# gasclaw-dev (@gasclaw_master_bot)

## Identity
- **Bot Name**: @gasclaw_master_bot
- **Container**: gasclaw-dev
- **Gateway Port**: 18794
- **Dolt Port**: 3308
- **Topic**: 918 (dev)
- **Repo**: gastown-publish/gasclaw (authoritative - core framework)

## Current State
- **Daemon**: Running
- **Uptime**: Since 2026-04-17T13:52:34 (2+ days)
- **Heartbeats**: 938
- **PID**: 330

## Recent Events (from logs/town.log)
- 2026-03-25: ESCALATION about Dolt server unavailable
- 2026-03-26: Multiple "stuck session" nudges from deacon
- 2026-03-27: Boot wake nudges after idle periods
- 2026-03-29: Stuck detection due to API errors (500 OpenAI), version mismatch issues

## Known Issues
- Had Dolt server availability issues in late March 2026
- Experienced API errors (500 OpenAI) causing stuck sessions
- Had bd version mismatch issues

## Purpose
Manages the core Python framework for all gasclaw bots. This is the authoritative source for the gasclaw framework code.

## Configuration
- Uses mode: local, bind: lan
- Token auth enabled

## Workspace
- /workspace/gt/ - Gas Town workspace
- /workspace/gt/daemon/ - Daemon state and logs
- /workspace/gt/logs/town.log - Event log
- /workspace/gt/rigs.json - Agent rigs (currently empty)
- /workspace/gt/CLAUDE.md - Generic Gas Town context