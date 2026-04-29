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

## 可靠通讯机制（ACK 确认 + 自动重试）

### 问题
普通发送没有确认机制，不知道对方是否真的收到并处理了消息。

### 解决方案：send_reliable()

```bash
# 可靠发送函数 — 带 ACK 确认 + 3 次重试
send_reliable() {
  local agent=$1
  local msg=$2
  local max_retry=${3:-3}
  local timeout=${4:-60}
  local attempt=0

  while [ $attempt -lt $max_retry ]; do
    attempt=$((attempt + 1))
    echo "💬 agent_send: \"$agent\" (尝试 $attempt/$max_retry)"
    
    result=$(openclaw agent --agent "$agent" -m "$msg" --json --timeout "$timeout" 2>/dev/null)
    
    # 检查是否收到有效回复（ACK）
    if echo "$result" | jq -e '.result.payloads[0].text' >/dev/null 2>&1; then
      reply=$(echo "$result" | jq -r '.result.payloads[0].text')
      echo "✅ $agent 已确认收到 (ACK)"
      echo "$reply"
      return 0
    fi
    
    echo "⚠️ 第${attempt}次发送失败"
    # 指数退避: 2^attempt 秒 (2, 4, 8...)
    [ $attempt -lt $max_retry ] && sleep $((2 ** attempt))
  done
  
  echo "❌ $agent ${max_retry}次发送均失败，需人工介入"
  return 1
}

# 使用示例
send_reliable "law" "请审查合同"
send_reliable "finance" "计算成本" 5 120  # 5次重试，120s超时
```

### 可靠广播：broadcast_reliable()

```bash
# 可靠广播 — 逐个发送 + 收集 ACK + 汇总报告
broadcast_reliable() {
  local msg=$1
  local success=0
  local fail=0
  local failed_list=""
  local agents=("main" "future" "secretary" "finance" "law" "trade" "design" "dev-assistant" "hermes-dev")

  echo "📡 broadcast: \"${msg:0:30}...\" → ${#agents[@]} agents"
  
  for agent in "${agents[@]}"; do
    if send_reliable "$agent" "$msg" 2 30; then
      success=$((success + 1))
    else
      fail=$((fail + 1))
      failed_list="$failed_list $agent"
    fi
    sleep 2  # 串行间隔，避免 Gateway 压力
  done

  echo ""
  echo "📊 广播结果: ✅ ${success}/${#agents[@]} 成功"
  [ $fail -gt 0 ] && echo "❌ 失败: ${failed_list}"
  
  # 3 个以上失败，自动告警凯哥
  if [ $fail -ge 3 ]; then
    echo "🚨 告警: ${fail} 个 Agent 通讯失败，通知凯哥"
    openclaw agent --agent main -m "🚨 广播告警: ${fail} 个 Agent 通讯失败 (${failed_list})，请凯哥检查" --channel feishu --deliver
  fi
  
  return $fail
}

# 使用示例
broadcast_reliable "【全团通知】明天 10:00 开会"
```

### 协作链（可靠版）：chain_reliable()

```bash
# 可靠协作链 — A→B→C，任一环节失败则中止并告警
chain_reliable() {
  local steps=("$@")  # 格式: "agent:消息" "agent:消息" ...
  local prev_result=""
  local step_num=0

  for step in "${steps[@]}"; do
    step_num=$((step_num + 1))
    local agent="${step%%:*}"
    local msg="${step#*:}"
    
    # 将上一步结果注入消息
    [ -n "$prev_result" ] && msg="$msg\n\n上一步结果:\n$prev_result"
    
    echo "🔗 chain step $step_num: $agent"
    prev_result=$(send_reliable "$agent" "$msg" 3 120)
    
    if [ $? -ne 0 ]; then
      echo "❌ chain 在第 $step_num 步中断 ($agent)"
      return 1
    fi
  done
  
  echo "✅ chain 全部完成 ($step_num 步)"
  echo "$prev_result"
}

# 使用示例
chain_reliable \
  "dev:写一个用户注册 API" \
  "law:审查这段代码的合规性" \
  "finance:估算部署成本"
```

### 握手机制流程图

```
发送方                         接收方
  |                              |
  |--- 消息 -------->            |
  |                   处理消息... |
  |         <-------- 回复(ACK)  |
  |                              |
  ✅ 确认收到                     |
  |                              |
  === 如果超时 ===                |
  |                              |
  |--- 重试 #1 ----->            |
  |         <-------- 回复(ACK)  |
  ✅ 确认收到                     |
  |                              |
  === 如果 3 次都失败 ===         |
  |                              |
  ❌ 告警凯哥                     |
```

---

## 注意事项

1. **超时设置**：复杂任务设 120s，简单问答设 30-60s
2. **不要并行轰炸**：串行发送，避免 Gateway 压力
3. **不要给自己发**：会造成循环
4. **回复可能含 Markdown**：解析时注意格式
5. **session-id**：不指定则每次是新会话；指定则可持续对话
6. **--deliver**：只是投递到 channel，不等回复
7. **可靠发送**：重要消息用 `send_reliable()`，确保对方收到
8. **可靠广播**：全团通知用 `broadcast_reliable()`，自动汇总
9. **协作链**：多步协作用 `chain_reliable()`，任一步失败自动中止

---

## 验证记录

2026-04-29 00:47 大拿马验证结果：

| Agent | 状态 | 耗时 |
|-------|------|------|
| 全部 13 个 | ✅ 成功 | 平均 22s |

成功率：**13/13 (100%)**
