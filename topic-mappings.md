# Topic Mappings

## Telegram Forum Topics

| Topic ID | Topic Name | Bot | Purpose |
|----------|------------|-----|---------|
| 918 | dev | @gasclaw_master_bot | Core framework development |
| 919 | minimax | @minimax_gastown_publish_bot | MiniMax integration |
| 920 | gasskill | @gasskill_agent_bot | Gasskill management |
| 921 | management | @gasclaw_mgmt_bot | Oversight and coordination |
| 1425 | context | @context_hub_bot | Context hub operations |

## Cross-Talk Fix Configuration

Each bot has requireMention configured as:
- Group-level: True (bots only respond when @mentioned in non-designated topics)
- Designated topic: False (bots respond to all messages in their designated topic)
- Other topics: True (bots only respond when @mentioned)

This prevents bots from responding to random messages in other topics spaces.

## Topic Assignment Rule
A bot should ONLY respond in its designated topic unless @mentioned in another topic where requireMention is True.