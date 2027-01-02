# Codex CLI 国内配置指南（OpenAI Responses 协议）

本指南适用于 OpenAI 官方 **Codex CLI** 接入兼容 OpenAI `/v1/responses` 的高可用 API 网关（以 [Prinput](https://prinput.top) 为例）。

## 1. 配置文件写法（`~/.codex/config.toml`）

与 Claude Code 不同，Codex CLI 需要在 `base_url` 中显式填写 `/v1`，并且指定 `wire_api = "responses"`：

```toml
model_provider = "prinput"
model = "gpt-6.3-astra"
model_reasoning_effort = "medium"

[model_providers.prinput]
name = "Prinput"
base_url = "https://api.prinput.top/v1"
wire_api = "responses"
requires_openai_auth = true
```

在 `~/.codex/auth.json`（或环境变量 `OPENAI_API_KEY`）填入 API Key：

```json
{
  "OPENAI_API_KEY": "sk-your-prinput-key"
}
```

## 2. GPT 分组参考

实时报价以 [模型广场](https://prinput.top/model-plaza) 与 [`/api/v1/model-plaza`](https://prinput.top/api/v1/model-plaza) 为准：
- **GPT 主力线（高可用多节点容灾，`200–300+` 并发）**：正价 Plus `0.10x` · Pro/Plus 混合 `0.15x` · Pro 20x·50x `0.25x` · 企业极速 `0.45x`
- **GPT 特价线**：`0.05x` / `0.07x`
- **第三方公开实测**：[AIAPIPK](https://www.aiapipk.com/site/prinput.top/)（`gpt-6.3-astra` 社区公开实测 `100%` 通过）

## 3. 流式自检

> 部分高并发 GPT 线路为防蒸馏要求使用流式调用，自检请开启 `"stream": true`。

```bash
curl -N -sS "https://api.prinput.top/v1/responses" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-6.3-astra","input":"Reply with OK only.","stream":true}'
```
