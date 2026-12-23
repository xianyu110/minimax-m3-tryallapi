# MiniMax M3 API 调用教程：用 TryAllAPI 做 OpenAI 兼容对话接入

> **MiniMax M3**（TryAllAPI 模型 ID：`MiniMax-M3`）是 Minimax 的对话模型。价格接口标签为「对话 / 工具」。广场描述称其为 M 系最新语言模型，适合 Agent 推理、工具调用、编码与长上下文任务。本文记录如何通过聚合站 **[TryAllAPI](https://tryallapi.com/)**，从模型广场 / 价格页选型、读基价与分组倍率，到 `POST /v1/chat/completions` 的完整接入流程。价格与分组倍率取数 **2026-10-26（北京）**，**以页面实时为准**；示例仅为请求形态说明，未跑通真实长任务计费。

> 📊 **实测汇总**：本文模型 `MiniMax-M3` 的实时价格、分组倍率与模型广场实操截图核验见 [tryallapi-hub 专页](https://xianyu110.github.io/tryallapi-hub/models/MiniMax-M3.html)；全部 278 个在架模型目录见 [全模型实测汇总](https://xianyu110.github.io/tryallapi-hub/)。

**Keywords:** MiniMax M3 · MiniMax-M3 · TryAllAPI · OpenAI 兼容 · `/v1/chat/completions`

---

## 目录

- [一、为什么用聚合站调 MiniMax](#一为什么用聚合站调-minimax)
- [二、在价格页 / 模型广场找到 MiniMax M3](#二在价格页-模型广场找到-minimax-m3)
- [三、模型怎么选：与相邻档对照](#三模型怎么选与相邻档对照)
- [四、价格怎么读](#四价格怎么读)
- [五、调用流程：Key → Base URL → chat/completions](#五调用流程key-base-url-chatcompletions)
- [六、curl / SDK 最小示例](#六curl-sdk-最小示例)
- [七、常见注意](#七常见注意)
- [FAQ](#faq)
- [八、小结与试用入口](#八小结与试用入口)

---

## 一、为什么用聚合站调 MiniMax

只用 MiniMax、能走 MiniMax 开放平台 充值开票时，直连往往最干净；如果项目里还要同时调 GPT、Claude、Gemini、国内模型，为每家维护一套 Key 和重试逻辑也比较散。

聚合站（如 [TryAllAPI](https://tryallapi.com/)）的常见价值：

1. **统一鉴权**：一个 Bearer Key，切换 `model` 字段即可试不同模型；
2. **OpenAI 兼容形态**：Base URL 固定为 `https://tryallapi.com/v1`，Cursor / Dify / 各类 SDK 改地址即可；
3. **模型广场可对照**：标签、分组倍率、端点类型一目了然。

代价是多一跳：延迟与可用性取决于分组上游，建议先用小流量探针。注册试用入口：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。

---

## 二、在价格页 / 模型广场找到 MiniMax M3

打开 [价格页](https://tryallapi.com/pricing) 或模型广场，按供应商 **Minimax**、类型 **对话**、关键词 `MiniMax-M3` / `M3` 筛选。详情卡截图如下：

![MiniMax M3 模型广场详情卡：模型 ID、API 与分组价格](docs/model-square.png)

详情卡要点（取自价格接口 2026-10-26 快照）：

| 字段 | 内容 |
| --- | --- |
| **模型 ID** | `MiniMax-M3` |
| **供应商** | Minimax |
| **标签** | 对话、工具 |
| **端点类型** | `openai`（`POST /v1/chat/completions`） |
| **可用分组** | Hailuo-3、Self-Deployed-2、Self-Deployed-3 |
| **计费** | 按量（token） |

文中 UI 品牌可能显示为模型广场 / 第三方壳，实际对接产品以 [TryAllAPI](https://tryallapi.com/) 控制台与价格页为准。

---

## 三、模型怎么选：与相邻档对照

只根据价格接口可见信息做对照，**不编造未出现的能力差异**。基价按价格接口 `model_ratio` / `completion_ratio` 换算（$/1M，未乘分组倍率）：

| 模型 ID（可见） | 标签 | 基价 输入 / 输出 | 怎么理解 |
| --- | --- | --- | --- |
| **`MiniMax-M3`** | 对话、工具 | $0.3 / $1.2 | 本文主线：M 系最新对话档；Agent / 工具 / 编码 / 长上下文 |
| `MiniMax-M3.1-Flash` | 对话、工具、识图 | $0.15 / $0.6 | 同系 Flash；原生多模态、更低基价 |
| `MiniMax-M2.7` | 对话、工具 | $0.3 / $1.2 | 上一代可见 ID；换档只改 model |
| `MiniMax-M2.5` | 对话 | $0.3 / $1.2 | 上一代可见 ID；换档只改 model |

实务上：经 TryAllAPI 调用统一写 `MiniMax-M3`；遇限流或分组无货，再在同厂商可见 ID 之间切换，而不是改 Base URL。

---

## 四、价格怎么读

对话模型常见公式：**≈ 基价 × 分组倍率**（以控制台为准）。取数快照：**2026-10-26（北京）**；**以页面实时为准**。

### 基价（每百万 tokens，由价格接口换算）

| 计费项 | 基价（$/1M，未乘分组） |
| --- | --- |
| 输入 | **$0.3** |
| 输出 | **$1.2** |
| 缓存读 | **$0.06** |

价格接口中 `MiniMax-M3` 为 `model_ratio=0.15`、`completion_ratio=4`、`cache_ratio=0.2`，换算基价输入 $0.3、输出 $1.2、缓存读 $0.06。公开接口按 **基价 × group_ratio** 估算即可；**实际扣费以控制台为准**。

### 分组价格估算（基价 × group_ratio，$/1M）

| 分组 | group_ratio | 输入估 | 缓存输入估 | 输出估 |
| --- | --- | --- | --- | --- |
| **Self-Deployed-2** | 1 | ≈ $0.3 | ≈ $0.06 | ≈ $1.2 |
| **Self-Deployed-3** | 1.5 | ≈ $0.45 | ≈ $0.09 | ≈ $1.8 |
| **Hailuo-3** | 2.2 | ≈ $0.66 | ≈ $0.132 | ≈ $2.64 |

**最终扣费以控制台流水为准**。

---

## 五、调用流程：Key → Base URL → chat/completions

```text
控制台创建 API Key（选本模型 enable_groups 中的分组）
  → Base URL = https://tryallapi.com/v1
  → POST /v1/chat/completions   （model=MiniMax-M3）
  → 读 choices[0].message.content（或流式 delta）
```

建议：

- **超时**：长输出 / 思考模式建议开流式并调高 timeout；
- **密钥**：只放环境变量（如 `TRYALLAPI_KEY`），勿提交仓库；
- 专页示例以 OpenAI 兼容为主。

---

## 六、curl / SDK 最小示例

占位 Key `sk-xxx`（**不要**填入真实 Key）。

### 1）OpenAI 兼容 chat/completions

```bash
curl -sS https://tryallapi.com/v1/chat/completions \
  -H 'Authorization: Bearer sk-xxx' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "MiniMax-M3",
    "messages": [
      {"role": "user", "content": "给这段伪代码补全错误处理与重试策略"}
    ]
  }'
```

### 2）Python（OpenAI SDK）

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-xxx",  # 建议改为读取环境变量
    base_url="https://tryallapi.com/v1",
    timeout=180,
)

r = client.chat.completions.create(
    model="MiniMax-M3",
    messages=[{"role": "user", "content": "把下面需求拆成 5 个可独立交付的子任务。"}],
)
print(r.choices[0].message.content)
```

Cursor：Settings → Models → OpenAI API Key + Override Base URL `https://tryallapi.com/v1` → 自定义模型 `MiniMax-M3`。Dify：OpenAI-API-compatible，endpoint 填 `https://tryallapi.com/v1`。

---

## 七、常见注意

1. **模型名**：请求体 `"model"` 必须写广场上的精确 ID `MiniMax-M3`（大小写敏感）；写混容易 404。
2. **基价 × 倍率**：估算用价格接口快照；峰谷 / 促销字段若页面另有说明，以控制台为准。
3. **分组**：403 多为分组无货，换 `enable_groups` 里其他分组；低倍率分组先抽检质量与延迟。
4. **报错速查**：401 查 Bearer / 令牌；404 确认模型名且 base_url 含 `/v1`；429 退避或换分组。
5. **合规**：第三方聚合不是 Minimax 官方服务，敏感代码先看条款。

---

## FAQ

### MiniMax M3 的模型 ID 是什么？

TryAllAPI 上是 **`MiniMax-M3`**。请求体 `"model"` 填该字符串。

### TryAllAPI 的对话 endpoint 是什么？

- Base URL：`https://tryallapi.com/v1`
- 对话：`POST /v1/chat/completions`

### 基价大概是多少？

按 2026-10-26 价格接口快照：输入约 $0.3 / 输出约 $1.2 / 缓存读约 $0.06（$/1M，未乘分组）。再 × `group_ratio` 得分组估价；**以页面实时为准**。

### 如何试用 TryAllAPI？

站点首页：[https://tryallapi.com/](https://tryallapi.com/)；注册试用入口：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。

---

## 八、小结与试用入口

把 MiniMax M3 接到业务里，核心是：**在价格页确认 model id 与 OpenAI 兼容 Base URL → 读懂基价 × 分组倍率 → 用 chat/completions 先跑通非流式 ping，再开流式 / 接工具调用**。

| 资源 | 链接 |
| --- | --- |
| TryAllAPI 首页 | [https://tryallapi.com/](https://tryallapi.com/) |
| 注册试用（aff） | [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A) |
| 实测汇总（本文模型） | [tryallapi-hub · MiniMax-M3](https://xianyu110.github.io/tryallapi-hub/models/MiniMax-M3.html) |
| 价格页 | [tryallapi.com/pricing](https://tryallapi.com/pricing) |

价格取数 2026-10-26（北京），以页面实时为准。

---

## License

本文档以个人接入笔记形式发布，示例代码可自由复用。截图与模型广场文案归原平台；价格以实时页面为准。TryAllAPI 为第三方聚合，非 Minimax 官方产品。
