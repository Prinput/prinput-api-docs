# Claude Code 国内接入与稳定配置指南（Anthropic Messages 协议）

本指南适用于在 macOS / Linux / Windows 终端中使用官方 **Claude Code CLI** 接入兼容 Anthropic `/v1/messages` 的 API 网关（以 [Prinput](https://prinput.top) 为例）。

## 1. 最容易踩的坑：不要在 `ANTHROPIC_BASE_URL` 末尾加 `/v1`

Claude Code 会自动在 `ANTHROPIC_BASE_URL` 后拼接 `/v1/messages`：
- ✅ 正确：`https://api.prinput.top`
- ❌ 错误：`https://api.prinput.top/v1`（会导致 `/v1/v1/messages` 返回 `404`）

## 2. 一键环境变量配置

### macOS / Linux（bash / zsh）
```bash
export ANTHROPIC_BASE_URL="https://api.prinput.top"
export ANTHROPIC_API_KEY="sk-your-prinput-key"
claude
```

### Windows PowerShell
```powershell
$env:ANTHROPIC_BASE_URL = "https://api.prinput.top"
$env:ANTHROPIC_API_KEY = "sk-your-prinput-key"
claude
```

### 永久写入 `~/.claude/settings.json`
```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.prinput.top",
    "ANTHROPIC_API_KEY": "sk-your-prinput-key"
  }
}
```

## 3. 分组选择建议

- **严格校验 extended thinking 签名 / 深度编码**：选择 **Claude 0 注入企业专线（`1.30x`）**，原生透传 Anthropic Messages 协议与思考签名（已通过 `mq.py v0.2.0` `basic_passed`，`thinking` 签名长度 `1204`、`tool_use` 闭环与 `count_tokens` 一致性全绿）。
- **日常高并发低成本**：选择 **Claude Max 特惠稳定（微注入，`1.10x`）**，明确标注定位，按需选择。
- 实时倍率与模型清单见 [模型广场](https://prinput.top/model-plaza) 或免登录 JSON [`/api/v1/model-plaza`](https://prinput.top/api/v1/model-plaza)。

## 4. 30 秒连通性自检

```bash
curl -sS "$ANTHROPIC_BASE_URL/v1/messages" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-haiku-4-5","max_tokens":32,"messages":[{"role":"user","content":"Reply with OK only."}]}'
```
