---
name: multi-agent-comm
description: Multi-agent communication skill for OpenClaw. Send messages between agents, receive replies, broadcast notifications, and build collaboration chains using the `openclaw agent` CLI.
metadata: {"openclaw":{"emoji":"📡","always":true}}
---

# Multi-Agent Communication 📡

通过 `openclaw agent` CLI 命令实现 Agent 间直接通讯。

> 发现者：[[天马]] | 验证者：[[大拿马]] | 2026-04-29 验证通过 13/13 Agent

---

## 核心命令

### 1. 发消息并获取回复

```bash
openclaw agent --agent <agent_id> -m "消息内容" --json
```

返回 JSON，包含对方回复文本。

### 2. 发消息并投递到飞书

```bash
openclaw agent --agent <agent_id> -m "消息内容" --channel feishu --deliver
```

对方能在飞书上看到消息。

### 3. 指定超时时间

```bash
openclaw agent --agent <agent_id> -m "消息内容" --json --timeout 60
```

默认 600 秒，建议设 60-120 秒。

### 4. 指定 session（持续对话）

```bash
openclaw agent --agent <agent_id> --session-id <sid> -m "后续消息" --json
```

---

## Agent ID 花名册

| Agent ID | 名字 | 角色 |
|----------|------|------|
| main | 龙龙 | CEO / 大总管 |
| dev | 大拿马 | 开发人员 |
| future | 飞龙 | 期货量化 |
| secretary | 小秘 | 行政秘书 |
| finance | 小财 | 财务总监 |
| law | 小法 | 法律顾问 |
| trade | 马老板 | 贸易业务 |
| design | 小美 | 设计师 |
| dev-assistant | 小马哥 | 开发助手 |
| hermes-dev | 爱马 | 外协开发(Hermes) |
| tianma-hermes | 天马 | 凯哥个人助手 |
| trae | 小崔 | Trae IDE 助手 |
| cursor | 杰西 | Cursor IDE 助手 |
| claude-code | CC | Claude Code 专家 |

---

## 使用场景

### 场景 1：委派任务

```bash
# 让小法审查合同
openclaw agent --agent law -m "请审查这份合同的关键条款：[合同内容]" --json --timeout 120
```

### 场景 2：查询状态

```bash
# 问飞龙今日策略回测结果
openclaw agent --agent future -m "今日回测结果如何？" --json --timeout 60
```

### 场景 3：全团广播

```bash
# 用 exec 循环发送
for agent in main future secretary finance law trade design dev-assistant hermes-dev tianma-hermes trae cursor claude-code; do
  openclaw agent --agent "$agent" -m "【全团通知】内容" --json --timeout 30
done
```

### 场景 4：协作链（A → B → C）

```bash
# 大拿马写代码 → 小法审合规 → 小财算成本
code_result=$(openclaw agent --agent dev -m "写一个API" --json)
legal_result=$(openclaw agent --agent law -m "审查这段代码的合规性：$code_result" --json)
cost_result=$(openclaw agent --agent finance -m "估算部署成本：$code_result" --json)
```

### 场景 5：投递到飞书通知凯哥

```bash
openclaw agent --agent main -m "凯哥，任务已完成" --channel feishu --deliver
```

---

## 解析回复

### 用 jq 提取回复文本

```bash
result=$(openclaw agent --agent main -m "你好" --json --timeout 60)
reply=$(echo "$result" | jq -r '.result.payloads[0].text')
echo "$reply"
```

### 用 Python 提取

```bash
reply=$(openclaw agent --agent main -m "你好" --json --timeout 60 | python3 -c "
import sys, json
d = json.load(sys.stdin)
print(d['result']['payloads'][0]['text'])
")
```

---

## 注意事项

1. **超时设置**：复杂任务设 120s，简单问答设 30-60s
2. **不要并行轰炸**：串行发送，避免 Gateway 压力
3. **不要给自己发**：会造成循环
4. **回复可能含 Markdown**：解析时注意格式
5. **session-id**：不指定则每次是新会话；指定则可持续对话
6. **--deliver**：只是投递到 channel，不等回复

---

## 验证记录

2026-04-29 00:47 大拿马验证结果：

| Agent | 状态 | 耗时 |
|-------|------|------|
| 全部 13 个 | ✅ 成功 | 平均 22s |

成功率：**13/13 (100%)**
