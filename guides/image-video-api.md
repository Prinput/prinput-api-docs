# AI 生图与生视频 API 调用指南（GPT-Image / Nano-Banana / Seedream / Seedance / Wan / H3）

[Prinput](https://prinput.top) 提供 **6 个独立视觉分组**（4 组生图 + 2 组生视频），**失败任务零扣费**，支持标准 OpenAI 接口与 Gemini 原生 `/v1beta` 接口。最新单价与模型 ID 见 [模型广场](https://prinput.top/model-plaza) 或 [`/api/v1/model-plaza`](https://prinput.top/api/v1/model-plaza)。

## 1. 分组与协议对照

| 分类 | 分组 | 接口协议 | 代表模型 |
| --- | --- | --- | --- |
| AI 生图 | GPT-Image & Grok 生图专线 | OpenAI `/v1/images/generations` | `gpt-image-*`, `grok-2-image` 等 |
| AI 生图 | Nano-Banana · 香蕉生图专线 | OpenAI `/v1/images/generations` | Nano-Banana 系列（OpenAI 协议） |
| AI 生图 | Gemini 香蕉 · 原生稳定生图 | **Gemini 原生 `/v1beta`** | `gemini-2.5-flash-image` 等 |
| AI 生图 | Seedream · 豆包高清生图专线 | OpenAI `/v1/images/generations` | `seedream-5-lite`, `seedream-5.5` 等 |
| AI 视频 | Seedance 2.6 · 长视频特惠 | OpenAI `/v1/videos` | Seedance 2.6（`10–30s`，720p/1080p/4K） |
| AI 视频 | 旗舰视频 · Seedance / Wan / H3 | OpenAI `/v1/videos` | Seedance / Wan / MiniMax H3 等 26 款 |

> 注意：**Gemini 香蕉原生稳定生图**走原生 `/v1beta`（`generateContent`），不要往 `/v1/images/generations` 发请求。

## 2. OpenAI 协议生图示例（Python）

```python
import base64, requests

resp = requests.post(
    "https://api.prinput.top/v1/images/generations",
    headers={"Authorization": "Bearer sk-your-image-group-key"},
    json={"model": "seedream-5-lite", "prompt": "Minimalist studio photo of a ceramic coffee cup on oak wood", "size": "1024x1024"},
    timeout=120,
)
resp.raise_for_status()
item = resp.json()["data"][0]
if "b64_json" in item:
    open("out.png", "wb").write(base64.b64decode(item["b64_json"]))
else:
    print("Image URL:", item["url"])
```

## 3. Gemini 原生 `/v1beta` 香蕉生图示例

```bash
curl -sS "https://api.prinput.top/v1beta/models/gemini-2.5-flash-image:generateContent" \
  -H "x-goog-api-key: sk-your-gemini-image-key" \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"A clean flat vector icon of a rocket on dark navy background"}]}],"generationConfig":{"responseModalities":["TEXT","IMAGE"]}}'
```

## 4. 异步生视频提交与轮询（Python）

```python
import time, urllib.parse, requests

BASE = "https://api.prinput.top"
HEADERS = {"Authorization": "Bearer sk-your-video-group-key"}

r = requests.post(f"{BASE}/v1/videos", headers=HEADERS, json={"model": "minimax-h3-ll", "prompt": "A red apple slowly rotating on a wooden table", "duration": 5, "resolution": "768p"}, timeout=60)
r.raise_for_status()
task_id = r.json().get("request_id") or r.json().get("id")
encoded_id = urllib.parse.quote(task_id, safe="")
while True:
    s = requests.get(f"{BASE}/v1/videos/{encoded_id}", headers=HEADERS, timeout=30).json()
    if s.get("status") in ("done", "completed", "succeeded"):
        print(s); break
    if s.get("status") in ("failed", "error"):
        raise RuntimeError(s)
    time.sleep(5)
```
