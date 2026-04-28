# multi-agent-comm 📡

Multi-agent communication skill for [OpenClaw](https://github.com/openclaw/openclaw).

Send messages between agents, receive replies, broadcast notifications, and build collaboration chains using the `openclaw agent` CLI.

## Features

- 📨 **Direct messaging** — Send a message to any agent and get a reply
- 📢 **Broadcast** — Notify all agents at once
- 🔗 **Collaboration chains** — Chain agent calls (A → B → C)
- 📱 **Channel delivery** — Forward agent replies to Feishu, Slack, Telegram, etc.
- 🔄 **Session persistence** — Continue conversations with `--session-id`

## Quick Start

```bash
# Send a message to an agent and get a reply
openclaw agent --agent <agent_id> -m "Your message" --json

# Send and deliver to a channel (e.g., Feishu)
openclaw agent --agent <agent_id> -m "Your message" --channel feishu --deliver

# With custom timeout
openclaw agent --agent <agent_id> -m "Your message" --json --timeout 60
```

## Usage Examples

### Task Delegation
```bash
# Ask the legal agent to review a contract
openclaw agent --agent law -m "Review this contract for risks" --json --timeout 120
```

### Status Query
```bash
# Check trading strategy results
openclaw agent --agent future -m "How did today's backtest go?" --json --timeout 60
```

### Broadcast to All Agents
```bash
for agent in main dev future secretary finance law trade design; do
  openclaw agent --agent "$agent" -m "Team announcement: ..." --json --timeout 30
done
```

### Collaboration Chain (A → B → C)
```bash
# Dev writes code → Legal reviews compliance → Finance estimates cost
code=$(openclaw agent --agent dev -m "Write an API endpoint" --json)
review=$(openclaw agent --agent law -m "Review compliance: $code" --json)
cost=$(openclaw agent --agent finance -m "Estimate deployment cost: $code" --json)
```

## Parse Replies

### Using jq
```bash
result=$(openclaw agent --agent main -m "Hello" --json --timeout 60)
reply=$(echo "$result" | jq -r '.result.payloads[0].text')
echo "$reply"
```

### Using Python
```bash
reply=$(openclaw agent --agent main -m "Hello" --json --timeout 60 | python3 -c "
import sys, json
d = json.load(sys.stdin)
print(d['result']['payloads'][0]['text'])
")
```

## Notes

- Default timeout is 600s; set shorter for simple queries (30-60s)
- Send sequentially to avoid Gateway pressure; avoid parallel blasting
- Don't send messages to yourself (causes loops)
- Use `--session-id` to maintain conversation context across calls
- `--deliver` only forwards to the channel; it doesn't wait for a reply

## Requirements

- [OpenClaw](https://github.com/openclaw/openclaw) with Gateway running
- At least 2 configured agents

## License

MIT
