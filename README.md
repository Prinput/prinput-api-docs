# Prinput API 接入文档与快速示例

**官网**：[https://prinput.top](https://prinput.top) · **API Base URL**：`https://api.prinput.top` · **公开模型广场**：[https://prinput.top/model-plaza](https://prinput.top/model-plaza) · **在线文档**：[https://prinput.top/docs](https://prinput.top/docs)

> 高可用多节点容灾 AI API 聚合网关 · `1 元起充` · `1 元 = 1 额度` · `0 手续费` · 视觉生图/生视频失败零扣费。
> 第三方实测档案：[AIAPIPK](https://www.aiapipk.com/site/prinput.top/)（`✅ 网友实测通过 6/6（100% 通过 9/9）`）· [MQ v0.2.0 协议验证（`basic_passed`）](https://github.com/cfrs2005/awesome-claude-code-relay/pull/57)。

---

## 客户端专题配置指南

| 专题指南 | 适用场景 | 文档链接 |
| --- | --- | --- |
| **Claude Code 国内配置** | Anthropic `/v1/messages`、0 注入签名校验、`ANTHROPIC_BASE_URL` 避坑 | [`guides/claude-code.md`](guides/claude-code.md) |
| **Codex CLI 国内配置** | OpenAI `/v1/responses`、`config.toml`、`wire_api` 与流式自检 | [`guides/codex-cli.md`](guides/codex-cli.md) |
| **AI 生图与生视频 API** | GPT-Image / Nano-Banana（OpenAI & Gemini 原生）/ Seedream / Seedance / Wan / H3 | [`guides/image-video-api.md`](guides/image-video-api.md) |
| **桌面客户端 & Gemini 原生** | Cherry Studio / Cursor / Cline / Roo Code / Dify / SillyTavern & `/v1beta` | [`guides/clients-and-gemini.md`](guides/clients-and-gemini.md) |

> AI 检索索引：[llms.txt](https://prinput.top/llms.txt) · [llms-full.txt](https://prinput.top/llms-full.txt)

---

## 1. Codex CLI 配置示例

编辑 `~/.codex/config.toml`：
```toml
model_provider = "prinput"
model = "gpt-6.2-sol"

[model_providers.prinput]
name = "Prinput"
base_url = "https://api.prinput.top/v1"
env_key = "PRINPUT_API_KEY"
wire_api = "responses"
```
设置环境变量后直接运行 `codex`：
```bash
export PRINPUT_API_KEY="sk-your-prinput-key"
codex
```

---

## 2. Claude Code 配置示例

```bash
export ANTHROPIC_BASE_URL="https://api.prinput.top"
export ANTHROPIC_API_KEY="sk-your-prinput-key"
claude
```
> 推荐分组：追求极致还原可选 **Claude 0 注入企业专线（`1.30x`，原生透传校验思考签名）**；日常高性价比可选特惠微注入（`1.10x`）。

---

## 3. Cursor / Cline / Roo Code 配置

- **API Provider**：`OpenAI Compatible`
- **Base URL**：`https://api.prinput.top/v1`
- **API Key**：你的 Prinput Key（`sk-...`）
- **推荐模型**：`gpt-6.2-sol`、`gpt-6.2-astra`、`gpt-6.3-astra`、`glm-5.3`、`qwen4-max`

---

## 4. Python（OpenAI SDK / 流式）

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.prinput.top/v1",
    api_key="sk-your-prinput-key",
)

stream = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[{"role": "user", "content": "写一段快速排序"}],
    stream=True,
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

---

## 5. Node.js / TypeScript

```ts
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.prinput.top/v1",
  apiKey: process.env.PRINPUT_API_KEY,
});

const resp = await client.responses.create({
  model: "gpt-6.2-sol",
  input: "Hello from Prinput!",
});
console.log(resp.output_text);
```

---

## 6. Gemini 原生协议（`/v1beta`）

```bash
curl "https://api.prinput.top/v1beta/models/gemini-4-hydrogen:generateContent" \
  -H "x-goog-api-key: sk-your-prinput-key" \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"你好"}]}]}'
```

---

## 7. AI 生图 & AI 生视频

### 生图（`GPT-Image` / `Nano-Banana` / `Seedream`）
```bash
curl "https://api.prinput.top/v1/images/generations" \
  -H "Authorization: Bearer sk-your-prinput-key" \
  -H "Content-Type: application/json" \
  -d '{"model":"seedream-5-lite","prompt":"简约海报，居中黑字：你好世界 2026","size":"1024x1024","n":1}'
```

### 生视频（`Seedance` / `Wan 3.0` / `MiniMax H3`，异步提交 + 轮询）
```bash
# 1. 提交任务（失败零扣费）
curl "https://api.prinput.top/v1/videos" \
  -H "Authorization: Bearer sk-your-prinput-key" \
  -H "Content-Type: application/json" \
  -d '{"model":"minimax-h3-ll","prompt":"红苹果在白桌上缓慢旋转","duration":5,"resolution":"768p"}'

# 2. 按返回的 request_id 轮询状态（status=done 后拉取 /content）
curl "https://api.prinput.top/v1/videos/<url_encoded_request_id>" \
  -H "Authorization: Bearer sk-your-prinput-key"
```

---

## 公开收录与核验

- **[AIAPIPK](https://www.aiapipk.com/site/prinput.top/)**：**`✅ 网友实测通过 6/6（100% 通过 9/9）`**，`16/16` 分组自动观测
- **[HowToken](https://howtok.net/station/prinput-top)**：已免费收录上线
- **[lowb.cc](https://lowb.cc/relays/01MB49QSRDB5C19TDVANZEB276)**：已上线（自动同步 `146` 模型，`521ms`）
- **[RelayMap](https://relaymap.cc/listing/prinput)**：已上线（`Domestic AI Relays`）
- **[silankfakentend/awesome-ai-relay](https://github.com/silankfakentend/awesome-ai-relay)**：已正式合并收录
- **[MQ v0.2.0 验证报告](https://github.com/cfrs2005/awesome-claude-code-relay/pull/57)**：Claude-0注入企业专线（`#55`）`basic_passed`（`222.5 TPS`，签名长 `1204`）

## 联系与交流
- **QQ 交流群**：`205137245`
- **站长联系**：QQ `1959903402` · `1959903402@qq.com`
