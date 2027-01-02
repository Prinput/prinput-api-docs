# Cherry Studio / Cursor / Cline / Roo Code / SillyTavern & Gemini 原生接入指南

所有兼容 OpenAI、Anthropic 或 Gemini 原生协议的主流桌面客户端与 IDE 插件均可直接接入（以 [Prinput](https://prinput.top) 为例，`1 元起充`、`0 手续费`）。

## 1. 客户端 URL 速查表

| 客户端 | 推荐协议 | Base URL 填法 | 注意事项 |
| --- | --- | --- | --- |
| **Cherry Studio** | OpenAI 兼容 | `https://api.prinput.top`（或 `/v1`） | 确认预览最终路径以 `/v1/chat/completions` 结尾 |
| **Cherry Studio** | Anthropic / Gemini 原生 | `https://api.prinput.top` | 不要末尾加 `/v1` |
| **Cursor** | OpenAI Override | `https://api.prinput.top/v1` | 开启 Override OpenAI Base URL |
| **Cline / Roo Code** | OpenAI Compatible | `https://api.prinput.top/v1` | 填写对应分组支持的模型 ID |
| **Cline / Roo Code** | Anthropic | `https://api.prinput.top` | 勾选 Custom Base URL，不要加 `/v1` |
| **Dify / FastGPT / n8n** | OpenAI-API-compatible | `https://api.prinput.top/v1` | 支持 GPT 及国模（GLM-5.3 / Qwen4-max / DS4.1） |
| **SillyTavern（酒馆）** | Chat Completion -> Custom (OpenAI) | `https://api.prinput.top/v1` | 建议先小额 `1 元` 实测 |

## 2. Gemini 原生 `/v1beta` 示例

```bash
curl -sS "https://api.prinput.top/v1beta/models/gemini-4-hydrogen:generateContent" \
  -H "x-goog-api-key: sk-your-gemini-group-key" \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"Hello Gemini!"}]}]}'
```

## 3. 实时核价与公开索引

- 免登录模型广场：[https://prinput.top/model-plaza](https://prinput.top/model-plaza)
- 免登录 JSON 接口：[https://prinput.top/api/v1/model-plaza](https://prinput.top/api/v1/model-plaza)
- AI 检索索引：[https://prinput.top/llms.txt](https://prinput.top/llms.txt)
