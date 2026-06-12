---
tags: [项目, 日化, 小红书, AI内容, PRD, 开发文档]
created: 2026-06-11
status: PRD-v1
relates: [00-框架设计方案-v2.md]
---

# 日化内容Agent — 产品需求文档（PRD）

> 本文档目标：写到 Codex 能据此直接开工的颗粒度。
> 每个模块都有：输入 / 输出 / 接口契约 / 数据结构 / 验收标准。
> 配套架构见《00-框架设计方案-v2.md》。

---

## 0. 文档约定

| 标记            | 含义            |
| ------------- | ------------- |
| `[P0]`        | MVP 必做，第一阶段交付 |
| `[P1]`~`[P3]` | 后续阶段          |
| ⚠️            | 易踩坑/已审计修正点    |
| 🔒            | 合规/风控相关       |
| 🔍 v2审查      | 2026-06-12 第二轮审查批注，见各处引用块 + §13 审查汇总 |

**技术栈基线：** Python 3.11 / FastAPI / SQLite / SQLAlchemy / Pydantic v2 /
APScheduler（P2+）/ httpx。LLM 走多模型工厂（Opus 中转站 + DeepSeek）。

> 🔍 v2审查（一致性）：①**APScheduler 与 §1.4/§5(v2) 的"每天手动触发一次、不定时
> 自动扫"自相矛盾**——定时器正是被否决的做法。若 P2 真要定时拉自家数据(F6)再引入，
> P0 基线里先删掉，避免传递错误信号。②v2 写明基座项目是 `hl897tech/xhs_content_agent`
> (fork 改造)，但 §12 开发顺序读起来像全新搭建(greenfield)。请明确**到底是 fork 现有
> 仓库还是从零建**——影响目录结构、已有代码复用、第一步该不该先清理基座。

**外部依赖（MCP + Skill，详见 §0.1）：** 数据采集层不自研，接 `xiaohongshu-mcp`；
生图主路线用 `guizang-social-card` skill 渲染图文卡片。

---

## 0.1 外部依赖：MCP 服务器与 Skill ★技术决策

> 经 GitHub 高 star 工具调研（详见《02-竞品调研与MVP增补.md》），数据采集层和
> 生图层不自研，接现成 MCP/Skill，大幅降低开发量并规避自写爬虫的风控坑。

### MCP 服务器（数据采集层，外包给它）

| MCP | star | 接入阶段 | 能力 | 用途 |
|-----|------|---------|------|------|
| **xpzouying/xiaohongshu-mcp** | 14k | P2 | 搜索/推荐流/笔记详情+评论/用户主页 | 竞品监控、评论挖掘 |
| **aki66938/xhs-toolkit** | 1.3k | P2 | 创作者中心数据采集(自家仪表板/粉丝/内容分析) | 效果反馈闭环 |
| jobsonlook/xhs-mcp（备选） | 486 | — | x-s/x-t JS逆向直连接口 | 抗封备选 |

**接入方式：** Hermes 原生 MCP 客户端 → config.yaml 配 server → 自动发现工具。
业务层只写"调 MCP → LLM 分析 → 入库"，不碰爬虫细节。

> 🔍 v2审查（P2，关键架构歧义）：这里混淆了两个"MCP 客户端"。**Hermes/Codex 配
> config.yaml 自动发现工具，是开发期 IDE 在用 MCP**；但 P2 部署后跑的是 FastAPI 服务，
> 它要调 xiaohongshu-mcp 必须**自己作为 MCP 客户端**去连——要么用 Python MCP SDK
> (`mcp` 包) 起 stdio/SSE 连接，要么 xiaohongshu-mcp 暴露 HTTP 接口后用 httpx 直连。
> PRD 需在 §4.3 / §13-T9 明确：competitor_service 用哪种方式连 MCP、登录态
> （扫码 cookie）存在哪、谁负责保活。否则 P2 开工会卡在"服务怎么调 MCP"这一步。

⚠️ MCP 仍走小红书接口/登录态，**不消除风控**：仍坚持监控半自动、不自动发布、控频率。

### Skill（生图 + 选题，借鉴/接入）

| Skill | star | 接入阶段 | 能力 | 用途 |
|-------|------|---------|------|------|
| **op7418/guizang-social-card** | 3.3k | P0 | 文案→小红书图文卡片(HTML渲染，Codex适配) | 生图主路线 |
| Xiangyu-CAS/xiaohongshu-ops-skill | 1.9k | P1 | 选题灵感/爆款复刻/账号分析 | 选题引擎、爆款拆解逻辑参考 |

**生图决策变更：** 生图主路线 = guizang 文字卡片（HTML/CSS 渲染，文字精准、零显卡
依赖），从 P3 **提前到 P0**。产品场景图（img2img）走中转站 gpt-image-2 的图像编辑
接口（images/edits），P3 接入。**ComfyUI/本地显卡方案已废弃**——gpt-image-2 原生
支持 img2img，无需本地部署（修正 v1 审计第4条的误判）。

> 🔍 v2审查（P3，事实性错误）：**`gpt-image-2` 这个模型名不存在**。截至 2026-06，
> OpenAI 图像模型为 `gpt-image-1` / `gpt-image-1.5` / `gpt-image-1-mini`。img2img 走
> `POST /v1/images/edits`（multipart，可带 mask）这点正确，但模型名必须改成实际可用的
> 那一个，且需先确认**中转站是否代理了 images/edits 端点**（很多中转站只代理
> chat/completions，图像端点不一定通）。P3 接入前务必先 curl 实测。
> 另外 guizang skill 是给 Codex/Claude Code 用的开发期工具——**部署后的 FastAPI 服务
> 不能"调用 skill"**，需要把 guizang 的 HTML/CSS 模板逻辑落成项目内的 `card_service`
> 代码（见 §13-T3）。

### 架构示意（数据层外包后）

```
你的 Agent (业务层)
   ├──(MCP)──> xiaohongshu-mcp ──> 小红书(搜索/详情/评论/推荐流)  [P2]
   ├──(MCP)──> xhs-toolkit ──────> 创作者中心(自家数据)          [P2]
   └──(Skill)─> guizang-card ────> 文案→图文卡片渲染              [P0]
```

---

## 1. 产品定位与目标

### 1.1 一句话定位
洗衣液·日化亲民路线的小红书内容生产 Agent：**产品库 → 选题分析 → 亲民文案 →
配图 → 人工发布**，把美工一人的内容产能放大 5-10 倍。

### 1.2 目标用户
- 主用户：日化品牌内容运营（1 人）
- 使用场景：每天产出 3-5 篇小红书种草/测评文案 + 配图

### 1.3 成功指标（MVP）
| 指标 | 目标 |
|------|------|
| 单篇文案生成耗时 | < 30 秒 |
| 文案可用率（小改即发） | ≥ 60% |
| 违禁词漏检率 🔒 | < 5% |
| 一天产出能力 | ≥ 10 篇 |

### 1.4 非目标（明确不做）
- ❌ 自动发布（无开放 API，自动发=封号）
- ❌ 全自动竞品监控（半自动手机抓包，人在环里）
- ❌ 多平台分发（只做小红书）
- ❌ 用户/权限系统（单机单人）
- ❌ 支付/会员（内部工具）

---

## 2. 系统架构总览

```
┌─────────────────────────────────────────────┐
│  静态管理页 (static/)                          │
│  产品库管理 │ 文案生成 │ 生图 │ 历史            │
└───────────────────┬─────────────────────────┘
                    │ HTTP/JSON
┌───────────────────▼─────────────────────────┐
│  FastAPI 路由层 (app/api/)                     │
│  routes_product │ routes_content │ routes_image│
└───────────────────┬─────────────────────────┘
┌───────────────────▼─────────────────────────┐
│  服务层 (app/services/)                        │
│  product_service │ content_service            │
│  image_service │ competitor_service(P2)       │
└────────┬──────────────────┬───────────────────┘
         │                  │
┌────────▼──────┐  ┌────────▼─────────┐
│ SQLite (db/)  │  │ LLM工厂(core/)    │
│ products      │  │ Opus / DeepSeek  │
│ contents      │  │                  │
└───────────────┘  └──────────────────┘
```

### 2.1 目录结构（P0 实建部分加 ★）

```
daily_chem_agent/
├── app/
│   ├── __init__.py
│   ├── main.py                    ★ FastAPI 入口
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes_product.py      ★ 产品库 CRUD
│   │   ├── routes_content.py      ★ 选题+文案
│   │   ├── routes_image.py          生图 (P3)
│   │   └── routes_competitor.py     竞品 (P2)
│   ├── services/
│   │   ├── __init__.py
│   │   ├── product_service.py     ★
│   │   ├── content_service.py     ★
│   │   ├── image_service.py         (P3)
│   │   └── competitor_service.py    (P2)
│   ├── models/
│   │   ├── __init__.py
│   │   └── schemas.py             ★ Pydantic 模型
│   ├── prompts/
│   │   ├── analysis_prompt.txt    ★
│   │   └── content_prompt.txt     ★
│   ├── db/
│   │   ├── __init__.py
│   │   ├── database.py            ★ 连接/session
│   │   └── models.py              ★ ORM
│   └── core/
│       ├── __init__.py
│       ├── config.py             ★ 配置(pydantic-settings)
│       ├── compliance.py         ★ 违禁词规则
│       └── llm_factory.py        ★ 多模型工厂
├── assets/{products,scenes,outputs}/
├── static/
│   ├── index.html                ★
│   ├── app.js                    ★
│   └── style.css                 ★
├── scripts/
│   └── seed.py                   ★ 初始化+示例数据
├── data/                          运行时SQLite(gitignore)
├── tests/
│   ├── test_product.py           ★
│   └── test_content.py           ★
├── .env.example                  ★
├── .gitignore                    ★
├── requirements.txt              ★
├── AGENTS.md                     ★ 给Codex的开发指引
└── README.md                     ★
```

---

## 3. 数据模型（DB Schema）

> 🔍 v2审查（开工颗粒度）：本节表按阶段混排，易让 Codex 提前建表。**P0 实建仅 4 张：
> products / product_images / contents / topics**（topics 定义在 §9，应上移到这里）。
> competitor_posts 是 P2，§12 第一步已正确排除，但本节顺序建议加阶段标注，避免误读。
> 另外 §9 的 `card_templates` 注明"可先用文件"——P0 **不建该表**，模板走 `prompts/` 或
> `static/card_templates/` 文件即可，请在 §9 明确"文件而非表"。

### 3.1 products（产品表）[P0]

⚠️ 不用 EAV 三表，单表 + JSON 字段（详见 v2 审计 A2）。

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | |
| name | TEXT NOT NULL | 品名 |
| category | TEXT | 品类，默认"洗衣液" |
| price_range | TEXT | "19.9-29.9" |
| extra | TEXT(JSON) | 动态字段，默认 `{}` |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

**extra JSON 约定结构：**
```json
{
  "规格": ["500ml", "2kg"],
  "卖点": ["72h留香", "母婴可用", "酵素去渍"],
  "香型": "薰衣草",
  "成分亮点": ["椰油基", "无荧光剂"]
}
```
查询用 SQLite `json_extract(extra, '$.卖点')`。

### 3.2 product_images（产品图）[P0]

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | |
| product_id | INTEGER FK | → products.id |
| path | TEXT | 文件相对路径 |
| type | TEXT | white_bg / scene / output |

### 3.3 contents（生成内容）[P0]

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | |
| product_id | INTEGER FK | |
| angle | TEXT | 选题角度：测评/清单/痛点/对比 |
| title | TEXT | 标题 |
| body | TEXT | 正文 |
| tags | TEXT(JSON) | 话题标签数组 |
| compliance_warnings | TEXT(JSON) | 命中的违禁词 |
| model_used | TEXT | 生成所用模型 |
| status | TEXT | draft / approved / published |
| created_at | TIMESTAMP | |

### 3.4 competitor_posts（竞品帖）[P2]

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | |
| note_id | TEXT | 小红书 note_id（判重首选）|
| brand | TEXT | 蓝月亮/立白 |
| title | TEXT | |
| publish_time | TEXT | |
| likes | INTEGER | ⚠️ 单独存，不进 fingerprint |
| comments | INTEGER | |
| fingerprint | TEXT | note_id 或 md5(标题+时间) |
| raw | TEXT(JSON) | 抓包原始数据 |
| created_at | TIMESTAMP | |

---

## 4. API 接口契约

> 🔍 v2审查（开工颗粒度，重要缺口）：本节只写了 products / contents 的契约，但 §9 已把
> **F1 文字卡片、F2 选题引擎纳入 P0**，对应的 `/api/topics`（推送/CRUD）和 `/api/cards`
> （生成/导出）接口**完全缺失**。"写到 Codex 能直接开工的颗粒度"的目标在这两块没达到，
> 第四步/第五步会卡。需补：
> - `GET /api/topics?season=&angle=`（按时令/角度推送）、topics 的增删改
> - `POST /api/cards`（contents_id + 卡型 → 渲染图，返回 outputs/ 路径）
> 此外三处通用约定需补全（见 §13-T6）：①分页参数命名(`page`/`page_size`)与响应信封
> (`{total, items}`)；②`POST /images` 的 multipart 字段名/允许类型/大小上限；
> ③统一错误响应结构（4xx/5xx 的 body 形态）。

### 4.1 产品库 [P0]

```
POST   /api/products              创建产品
GET    /api/products              列表（分页）
GET    /api/products/{id}         详情
PUT    /api/products/{id}         更新（含 extra 整体替换）
DELETE /api/products/{id}         删除
POST   /api/products/{id}/images  上传产品图
```

**POST /api/products 请求体：**
```json
{
  "name": "薰衣草留香洗衣液",
  "category": "洗衣液",
  "price_range": "19.9-29.9",
  "extra": {
    "规格": ["500ml", "2kg"],
    "卖点": ["72h留香", "母婴可用"]
  }
}
```
**响应 201：** 完整 product 对象（含 id、created_at）

### 4.2 内容生成 [P0]

```
POST   /api/contents/generate     生成文案
GET    /api/contents              历史列表
GET    /api/contents/{id}         详情
PUT    /api/contents/{id}         编辑/改状态
DELETE /api/contents/{id}
```

**POST /api/contents/generate 请求体：**
```json
{
  "product_id": 1,
  "angle": "测评",
  "tone": "亲民妈妈视角",
  "model": "deepseek"
}
```
**响应 200：**
```json
{
  "id": 12,
  "title": "...",
  "body": "...",
  "tags": ["#洗衣液", "#母婴好物"],
  "compliance_warnings": ["命中违禁词: 最好"],
  "model_used": "deepseek-v4-flash",
  "status": "draft"
}
```
⚠️ compliance_warnings 仅提示，不阻断生成（详见 §6）。

### 4.3 生图 [P3] / 竞品 [P2]
（接口契约 P2/P3 阶段补充，此处占位）

---

## 5. 核心模块详细设计

### 5.1 多模型工厂 core/llm_factory.py [P0]

**职责：** 屏蔽 Opus（中转站）/ DeepSeek 差异，统一 `chat()` 接口。

```python
class LLMFactory:
    def get(self, name: str) -> LLMClient:
        # name: "opus" | "deepseek"
        ...

class LLMClient:
    def chat(self, system: str, user: str, **kw) -> str: ...
```

配置来源：core/config.py 读 .env。两套 base_url/key：
- opus: `R6AI_API_KEY` + `https://api.rkai6.com/v1` + `claude-opus-4-8`
- deepseek: `DEEPSEEK_API_KEY` + `https://api.deepseek.com/v1` + `deepseek-v4-flash`

⚠️ 中转站封 OpenAI/Python UA → openai SDK 需改 `user_agent="Hermes/1.0"`
（已知坑，写进 AGENTS.md）。

> 🔍 v2审查（P0，实现错误，Codex 照抄必报错）：openai Python SDK **没有 `user_agent=`
> 这个构造参数**，`OpenAI(user_agent="...")` 会直接 TypeError。正确写法是：
> ```python
> from openai import OpenAI
> client = OpenAI(
>     base_url=..., api_key=...,
>     default_headers={"User-Agent": "Hermes/1.0"},  # 覆盖 SDK 默认 UA
> )
> ```
> SDK 默认会带 `OpenAI/Python x.y.z` 的 UA，用 `default_headers` 可覆盖。若中转站还按
> 其他特征（如 `x-stainless-*` 头）识别，需进一步传自定义 `http_client=httpx.Client(...)`
> 剥掉。请把此正确写法替换进正文与 AGENTS.md §10.4。

### 5.2 内容生成 content_service.py [P0]

**流程：**
```
1. 取 product（含 extra 卖点/规格）
2. 渲染 analysis_prompt → LLM → 选题角度建议（可选预热）
3. 渲染 content_prompt（注入产品资料 + angle + tone）→ LLM → 文案
4. 解析 LLM 输出（title/body/tags）
5. compliance.check(body) → warnings
6. 落库 contents → 返回
```

**LLM 输出格式约定**（content_prompt 里要求模型返回 JSON）：
```json
{"title": "...", "body": "...", "tags": ["...", "..."]}
```
⚠️ 要做容错解析：模型可能裹 ```json 代码块，需正则剥离。

> 🔍 v2审查（P0，需补降级路径）：只说了"剥代码块"，但**剥完仍解析失败时怎么办**没定义。
> 建议：①重试 1 次（temperature 调低或追加"只返回 JSON"指令）；②仍失败则不报 500，
> 而是把原始文本塞进 `body`、`title` 给降级值、`compliance_warnings` 加一条
> "⚠️ LLM 输出非结构化，需人工整理"，status=draft 落库返回。理由：单人工具，宁可出
> 一篇待修的草稿，也不要直接失败丢结果。请在 §13-T5 落为验收项。

### 5.3 产品服务 product_service.py [P0]
标准 CRUD。extra 字段读写做 JSON 序列化/反序列化封装。

---

## 6. 合规审查 🔒 [P0]

### 6.1 设计原则
- 仅规则匹配，**不上 LLM 二次审查**（省 token，规则对广告法违禁词覆盖 ~90%）
- 命中**只提示不拦截**（让人决定，避免误杀）

### 6.2 违禁词库 core/compliance.py

```python
BANNED_WORDS = [
    # 极限词（广告法明令）
    "最", "第一", "唯一", "顶级", "极致", "绝对", "首个", "国家级",
    # 数据夸大
    "100%", "彻底", "瞬间", "永久", "永不", "万能",
    # 日化专项 🔒
    "无菌", "无毒", "零刺激", "纯天然", "治疗", "杀菌率99",
    "婴儿可直接食用",  # 夸张案例
]

def check(text: str) -> list[str]:
    return [f"命中违禁词: {w}" for w in BANNED_WORDS if w in text]
```

### 6.3 验收
- 输入含"最好的洗衣液" → 返回 `["命中违禁词: 最"]`
- 不阻断生成，warnings 随响应返回

> 🔍 v2审查（P0，低成本改进）：裸子串匹配"最"会把"最近""最后""最多人选择"全部误杀，
> §9 自己也承认 V1 误杀问题。P0 不必上下文匹配（那是 P3），但有两个近乎零成本的改法：
> ①把高频误杀词组成**白名单**（最近/最后/最初…）跳过；②极限词用 `re` 加简单边界
> （如"最+功效形容词"才算）。另外验收用例**反例缺失**——应补一条"输入'最近上新' →
> 不应命中"，否则误杀率无法回归测试。§1.3 的"违禁词漏检率 < 5%"指标也需要一个标注好的
> 测试句集才可度量，否则是无法验证的目标。

---

## 7. Prompt 模板规范

### 7.1 content_prompt.txt [P0]
占位变量：`{product_name}` `{selling_points}` `{specs}` `{price_range}`
`{angle}` `{tone}`。

要求模型：
1. 亲民妈妈口吻，真实生活场景代入
2. 标题带钩子（痛点/好奇/数字）
3. 正文 200-400 字，分段，emoji 适度
4. 结尾 3-5 个话题标签
5. 🔒 不得使用极限词/绝对化表述
6. 严格返回 JSON：`{"title","body","tags"}`

### 7.2 analysis_prompt.txt [P0]
输入产品资料 → 输出 5 个可用选题角度（测评/清单/痛点/对比/场景）。

---

## 8. 静态管理页 [P0]

单页应用（原生 JS，不上框架）：
- Tab1 产品库：表格 + 新建/编辑表单（extra 用 key-value 动态行）
- Tab2 文案生成：选产品 + 选角度 + 生成按钮 + 结果卡片（含 warnings 高亮）
- Tab3 历史：contents 列表 + 状态筛选

---

## 9. 分阶段交付与验收

> 增补功能 F1~F5 来自竞品调研（《02-竞品调研与MVP增补.md》），已编号并入各阶段。

### 功能编号总表

| 编号 | 功能 | 阶段 | 来源 |
|------|------|------|------|
| F1 | 文字卡片生图 | P0 | guizang-social-card skill |
| F2 | 选题灵感引擎(日化痛点库+节气日历) | P0 | xiaohongshu-ops / 自有经验 |
| F3 | 批量生成 + 导出交付 | P1 | 自有需求(产能放大落点) |
| F4 | 爆款笔记拆解(粘贴模式) | P1 | xiaohongshu-ops skill |
| F5 | 评论挖掘(MCP抓评论→聚类反哺选题) | P2 | xiaohongshu-mcp |
| F6 | 效果反馈闭环(自家创作者数据) | P2 | xhs-toolkit MCP |

---

### P0（MVP）

**核心闭环：** 产品库 → 选题(F2) → 文案 → 文字卡片(F1) → 导出

> 🔍 v2审查（架构与范围，需正视的张力）：v2 框架的核心主张是"P0 真实需要的只有 3-4 个
> 文件，跑通核心闭环再长"。但现在 P0 把 F1(card_service+routes_card+playwright) 和
> F2(topic_service+routes_topic+topics表) 都拉进来了，P0 实建文件从 ~7 个涨到 ~11 个，
> 还引入了 playwright 浏览器二进制依赖——这正是 v2 警告的范围蔓延。
> **不是说不能做，而是建议显式分档**，降低一次性铺开的风险：
> - **P0-core（先交付、可日用）**：产品库 + 文案生成（§12 第1~3步）。第三步跑通 = 真正
>   能产出文案的最小可用闭环，应作为第一个"可交付里程碑"。
> - **P0-plus（紧接其后）**：F2 选题引擎(第4步) → F1 文字卡片(第5步) → 静态页(第6步)。
> 这样若 playwright/卡片渲染卡壳，core 已能用，不阻塞日常产出。请在 §12 标出这条里程碑线。

新增模块（在 §2.1 目录基础上）：
- `card_service.py` + `routes_card.py` —— F1 文字卡片
- `topic_service.py` + `routes_topic.py` —— F2 选题引擎
- DB 新增表：`topics`（选题库）、`card_templates`（卡片模板，可先用文件）

**F1 文字卡片生图设计：**
```
contents.body/卖点 → 套 HTML 卡片模板 → playwright 截图 → assets/outputs/
卡片类型：封面金句卡 / 卖点九宫格 / 价格对比卡
借鉴 guizang 两套视觉(Editorial/Swiss)，日化先做1套亲民风
```

> 🔍 v2审查（P0，依赖与产物）：①playwright 截图需 `playwright install chromium` 装
> 浏览器二进制（约几百 MB），首次部署要纳入 README/AGENTS.md 的环境步骤，CI 也要装，
> 否则 card 测试必失败。②requirements.txt 需加 `playwright`，§12 第五步前置一步
> "装 chromium"。③可考虑更轻的备选：`imgkit`(wkhtmltoimage) 或 Pillow 直接绘制，
> 若只做 1 套固定卡型，未必需要整个 Chromium。④小红书竖图建议固定 1080×1440(3:4)，
> 卡片模板尺寸/字体需在设计里定死，否则截图比例不可控。

**F2 选题引擎设计：**
```sql
CREATE TABLE topics (
    id INTEGER PRIMARY KEY,
    scene TEXT,          -- 痛点场景：宝宝湿疹/衣服发黄/血渍奶渍/换季除螨
    angle TEXT,          -- 选题角度：测评/清单/痛点/对比
    season TEXT,         -- 时令：换季/梅雨/年末 (可空)
    keywords TEXT(JSON), -- 关联关键词
    used_count INTEGER DEFAULT 0
);
```
生成文案时：按时令/随机取 topic → 注入 content_prompt。手工维护(用户提供清单)。

#### P0 验收清单
- [ ] `uvicorn app.main:app` 能启动，`/docs` 可访问
- [ ] 产品 CRUD 全通（含 extra JSON 读写）
- [ ] `/api/contents/generate` 用 DeepSeek 出真实文案
- [ ] 合规 warnings 正确命中（注意 V1 误杀，见 §6）
- [ ] **F1：文案能渲染成图文卡片，文字不糊，导出到 outputs/**
- [ ] **F2：选题库能按场景/时令推送选题，注入生成**
- [ ] 静态页 Tab 能用（产品库/文案生成/选题库/历史）
- [ ] `pytest tests/` 全绿
- [ ] seed.py 灌入 3 个示例产品 + 10 条示例选题

---

### P1：分析深化 + 产能放大

- **日化专项分析**（价格带/功效词/痛点聚类）→ 在 content_service 内长
- **F3 批量生成 + 导出**
  - 一个产品 × 多角度一次出 N 篇（批次管理表 `content_batches`）
  - 导出：文案txt + 关联卡片图打包 zip，交人工发布
  - ⚠️ 这是"产能放大5-10x"的真正落点，不是单篇加速
- **F4 爆款拆解（粘贴模式）**
  - 运营粘贴爆款笔记正文 → LLM 拆解(钩子/痛点/卖点排布/CTA) → 套自家产品
  - 不爬取，规避风控

#### P1 验收
- [ ] 批量生成一次出 ≥5 篇，可打包 zip 导出
- [ ] 爆款拆解：粘贴正文 → 输出结构化拆解 + 仿写

---

### P2：竞品监控 + 数据回流（接 MCP）

- **接 xiaohongshu-mcp**（§0.1）→ `competitor_service` 调 MCP 而非自写爬虫
- **F5 评论挖掘**：抓竞品笔记时连评论拉 → LLM 聚类高频疑问 → 反哺 topics 表(F2)
- **F6 效果反馈闭环**：接 xhs-toolkit MCP 拉自家创作者数据 → 关联回 contents
  - 复活 v1 的 ContentPerformance，但用现成 MCP
  - 周报："测评类互动是清单类 2.3x" → 指导下周配比

#### P2 验收
- [ ] MCP 配通，competitor_service 能拉竞品笔记+评论
- [ ] 评论聚类结果能写入 topics 选题库
- [ ] 能拉到自家笔记真实数据并生成周报

---

### P3：生图增强 + 合规扩充
- 产品场景图 img2img（产品白底图 + 场景 → 融合）—— 走中转站 **gpt-image-2 图像编辑接口**（images/edits），非本地显卡，F1 卡片之外的锦上添花
- 违禁词库扩充 + 上下文匹配（修 V1 误杀）

---

## 10. 给 Codex 的开发指引（AGENTS.md 要点）

写进项目根 AGENTS.md，让 Codex 据此开发：

1. **技术栈：** FastAPI + SQLAlchemy 2.0 + Pydantic v2 + SQLite，Python 3.11
2. **分层铁律：** 路由只做参数校验和调用，业务逻辑全在 service，DB 操作全在 db 层
3. **配置：** 全走 pydantic-settings 读 .env，禁止硬编码 key
4. ⚠️ **中转站坑：** openai SDK 需设 `user_agent="Hermes/1.0"`，否则中转站封 UA
5. ⚠️ **LLM 输出容错：** 解析 JSON 前先正则剥 ```json 代码块
6. **不要做：** 自动发布、全自动爬虫、用户系统、支付（见 §1.4）
7. **P0 只建带 ★ 的文件**，P2/P3 文件不要提前创建（避免空 import 报错）
8. **测试：** 每个 service 配 pytest，LLM 调用用 mock，不打真实 API
9. **提交粒度：** 一个模块一个 commit，message 用 `feat(product): ...` 格式

---

## 11. 待用户确认

- [ ] 自家产品清单（→ 灌入 products 表）
- [ ] 竞品品牌列表（→ P2）
- [ ] 产品白底图数量（→ 决定 P3 优先级）
- [ ] 项目落地盘符路径（D盘？另指定？）
- [ ] DeepSeek / Opus key 是否复用现有 .env

> 🔍 v2审查（待确认补充）：除上述 5 项，还有几个开工前必须拍板的：
> - [ ] **基座策略**：fork `hl897tech/xhs_content_agent` 还是全新建（见 §10 审查）
> - [ ] **中转站 base_url 与可用模型名**：PRD 写 `claude-opus-4-8` + `https://api.rkai6.com/v1`，
>       需 curl 实测确认模型名、以及该站是否代理 `images/edits`（P3 img2img 前置）
> - [ ] **img2img 实际模型名**：`gpt-image-2` 不存在，确认中转站提供哪个图像模型
> - [ ] **文案 JSON 解析失败的降级策略**是否接受 §5.2 审查建议
> 当前文档落地盘符这条：本审查文件实际在 `B:\MyBRAIN\02-开发\日化内容Agent`，
>       请确认代码工程是否也落 B 盘同级目录。

---

## 12. 开发顺序（Codex 照此执行）★最终落地步骤

> 严格按序，每步跑通再下一步。一步一个 commit。不要跳步、不要提前建后续阶段的文件。

### 第一步：工程骨架（能跑空壳）
1. 建目录结构（仅 §2.1 带 ★ 的文件）+ `requirements.txt` / `.env.example` / `.gitignore`
2. `core/config.py`（pydantic-settings 读 .env）+ `core/llm_factory.py`（Opus/DeepSeek 双路，⚠️ 设 user_agent="Hermes/1.0"）
3. `db/database.py` + `db/models.py`（products / product_images / contents / topics 四表）
4. `app/main.py`（FastAPI 入口，挂 static，`/docs` 可访问）
   - ✅ 验收：`uvicorn app.main:app` 启动，`/docs` 打开

### 第二步：产品库（CRUD 闭环）
5. `models/schemas.py`（Product / Content / Topic 的 Pydantic 模型）
6. `services/product_service.py`（CRUD，extra JSON 序列化封装）
7. `api/routes_product.py`（§4.1 六个接口）
8. `scripts/seed.py`（灌 3 产品 + 10 选题）
9. `tests/test_product.py`
   - ✅ 验收：产品 CRUD 全通，pytest 绿

### 第三步：内容生成（核心价值）
10. `core/compliance.py`（违禁词，⚠️ 注意 V1 误杀，先简单跑通后续优化）
11. `prompts/content_prompt.txt` + `prompts/analysis_prompt.txt`
12. `services/content_service.py`（§5.2 流程，⚠️ LLM 输出 JSON 容错解析）
13. `api/routes_content.py`（§4.2）
14. `tests/test_content.py`（LLM 用 mock）
    - ✅ 验收：`/api/contents/generate` 用 DeepSeek 出真实文案，warnings 命中

> 🔍 v2审查（里程碑 + 测试覆盖）：**第三步完成 = P0-core 可交付里程碑**，此时已能产出
> 文案，建议在此打 tag/可日常试用，再继续第4~6步（见 §9 审查的 P0-core / P0-plus 分档）。
> 测试覆盖缺口：§2.1 只列了 test_product / test_content，但 P0 还有
> `topic_service`、`card_service`、`compliance`、`llm_factory` 四个模块**无对应测试**。
> 至少补 `test_compliance.py`（命中 + 误杀反例，对应 §6.3 审查）和
> `test_topic.py`（按时令推送）。llm_factory 的 JSON 容错解析也应有单测（构造裹代码块
> 的脏输出 → 断言能正确剥离/降级）。

### 第四步：F2 选题引擎
15. `services/topic_service.py` + `api/routes_topic.py`（按场景/时令推送，注入生成）
    - ✅ 验收：选题库能推送选题并注入文案生成

### 第五步：F1 文字卡片生图
16. `services/card_service.py`（HTML 模板 + playwright 截图 → outputs/）
17. `api/routes_card.py`，先做 1 套亲民风卡型（封面金句卡）
    - ✅ 验收：文案能渲染成卡片图，文字清晰，导出到 outputs/

### 第六步：静态管理页（P0 收尾）
18. `static/index.html` + `app.js` + `style.css`
    - Tab：产品库 / 文案生成 / 选题库 / 历史
    - ✅ 验收：四个 Tab 可用 → **P0 MVP 完成，可日常使用**

---

### P0 之后（按需，不急）
- **P1**：F3 批量生成+zip导出 → F4 爆款拆解 → 日化专项分析
- **P2**：配 xiaohongshu-mcp → F5 评论挖掘 → 配 xhs-toolkit → F6 效果反馈
- **P3**：ComfyUI img2img → 违禁词上下文匹配（修 V1）

---

### 开发铁律（重申）
- ❌ 不提前建 P1/P2/P3 文件（空 import 报错）
- ❌ 不做：自动发布、全自动爬虫、用户系统、支付
- ✅ 一步一 commit，`feat(模块): xxx`
- ✅ LLM 调用全 mock 测试，不打真实 API
- ✅ key 全走 .env，禁硬编码
- ⚠️ 两个已知坑：中转站 UA、LLM 输出 JSON 容错

---

## 13. 🔍 第二轮审查汇总（2026-06-12）

> 审查范围：技术可行性与坑 / 架构与范围控制 / 开工颗粒度。各条均在正文对应位置有
> 引用块批注，此处汇总并标优先级。**P0-阻断**= 不改 Codex 开工会报错或卡住；
> **P0-改进**= 该阶段建议改；**P2/P3**= 后续阶段开工前确认。

| 编号 | 位置 | 问题 | 优先级 | 建议动作 |
|------|------|------|--------|---------|
| T1 | §5.1 | `OpenAI(user_agent=...)` 不是合法参数，Codex 照抄必 TypeError | **P0-阻断** | 改用 `default_headers={"User-Agent":...}`，必要时自定义 http_client |
| T2 | §4 | P0 的 F1卡片/F2选题 **接口契约缺失**（无 /api/topics、/api/cards） | **P0-阻断** | 补两组接口的请求/响应契约，否则第4/5步卡 |
| T3 | §0.1 | 部署后 FastAPI **不能"调 guizang skill"**，需把模板逻辑落成项目代码 | **P0-阻断** | card_service 内置 HTML/CSS 模板，skill 仅作开发期参考 |
| T4 | §4 | 分页参数/响应信封、图片上传 multipart、统一错误结构 未定义 | **P0-改进** | 补通用 API 约定段 |
| T5 | §5.2 | LLM JSON 解析失败后的降级路径未定义 | **P0-改进** | 重试1次→仍失败则降级落草稿，不报500 |
| T6 | §6.2/§6.3/§1.3 | "最"裸匹配误杀；验收无反例；漏检率指标不可度量 | **P0-改进** | 加误杀白名单 + 反例用例 + 标注测试句集 |
| T7 | §9/§12 | P0 范围相对 v2 明显膨胀（+playwright +2服务+2路由） | **P0-改进** | 显式分 P0-core / P0-plus，第三步设里程碑 |
| T8 | §2.1/§12 | topic/card/compliance/llm_factory **无测试** | **P0-改进** | 补 test_compliance / test_topic / 解析容错单测 |
| T9 | §9 | playwright 需装 chromium 二进制，未进环境步骤 | **P0-改进** | requirements 加 playwright，README/CI 加 install 步骤；评估 imgkit/Pillow 轻量替代 |
| T10 | §10 | APScheduler 基线与"不定时自动扫"自相矛盾 | **P0-改进** | P0 基线删 APScheduler，P2 真用再加 |
| T11 | §3/§9 | 表按阶段混排易误建；card_templates 应"文件非表" | **P0-改进** | §3 加阶段标注，明确 P0 仅建4表 |
| T12 | §10/§12 | 基座是 fork `xhs_content_agent` 还是全新建，口径不一 | **待确认** | 开工前拍板，影响目录与复用 |
| T13 | §0.1 | `gpt-image-2` 模型名不存在 | **P3** | 改为实际模型(gpt-image-1/1.5)，并实测中转站是否代理 images/edits |
| T14 | §0.1/§4.3 | P2 部署后服务"如何作为 MCP 客户端连 xiaohongshu-mcp"未定义 | **P2** | 明确连接方式(Python mcp SDK / httpx)、登录态存放与保活 |

### 核实记录（联网核对，2026-06）
- ✅ `deepseek-v4-flash`：真实存在，DeepSeek V4 于 2026-04 发布，flash/pro 双档；
  旧名 deepseek-chat/reasoner 将于 2026-07-24 停用。PRD 用 v4-flash 正确。
- ⚠️ DeepSeek 官方 base_url 为 `https://api.deepseek.com`（OpenAI 兼容），PRD 写
  `/v1` 后缀通常也兼容，但建议按官方文档确认。
- ❌ `gpt-image-2`：不存在；现役为 gpt-image-1 / 1.5 / mini，img2img 走
  `POST /v1/images/edits`（multipart）。
- ✅ openai SDK 自定义 UA：通过 `default_headers` 可覆盖 SDK 默认 `OpenAI/Python` UA。

### 总评
方向、范围裁剪、风控立场（不自动发布/半自动/命中只提示）都站得住，v1→v2 的删减判断
是对的。本轮问题集中在两类：**(a) 会让 Codex 直接开工失败的硬伤**（T1/T2/T3——
错误的 SDK 写法、P0 接口缺口、skill 与运行时混淆）；**(b) P0 范围相对 v2 悄悄膨胀**
（T7），建议用 P0-core/P0-plus 分档守住"先跑通最小闭环"的初衷。修掉 T1~T3 + 补齐
T4~T8 后，PRD 才真正达到"Codex 照着写不踩空"的颗粒度。
