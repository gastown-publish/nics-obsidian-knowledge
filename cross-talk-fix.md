# Cross-Talk Fix

## Problem
Bots were responding in wrong Telegram forum topics, causing confusion. For example, minimax bot replying in management topic (921) instead of minimax topic (919).

## Solution
Implemented requireMention configuration per bot:

### Config Structure (in openclaw.json)
```json
{
  "requireMention": true,  // Default for group: only respond when @mentioned
  "chats": {
    "-1003810709807": {
      "topics": {
        "{bot_topic_id}": {
          "requireMention": false  // Bot's designated topic: respond to all
        }
      }
    }
  }
}
```

### Topic-to-Bot Mappings
| Topic | Bot | requireMention in Designated Topic |
|-------|-----|-------------------------------------|
| 918 | dev | false |
| 919 | minimax | false |
| 920 | gasskill | false |
| 921 | mgmt | false |
| 1425 | context | false |

## Auto-Fix Script

### What It Does
1. Monitors for cross-talk violations (bot responding in wrong topic)
2. Cleans stale sessions from offending container
3. Restarts the offending container gateway

### Implementation
- Script checks Telegram message metadata for topic_id vs bot designated topic
- When violation detected: docker exec to clean sessions and restart gateway
- Alerts posted to management topic (921)

### Violations Detected
- 2026-04-19: 2 violations from minimax in topic 921
- Auto-fix applied successfully, minimax restarted and healthy

## Limitations
- requireMention: true still allows response when @mentioned in wrong topic
- No per-mention-target filtering (can't distinguish which bot is being @mentioned)
- This is a Telegram limitation, not a gasclaw bug