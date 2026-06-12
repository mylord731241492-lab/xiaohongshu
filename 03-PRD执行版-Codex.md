---
tags: [项目, 日化, 小红书, AI内容, PRD, 执行版, Codex]
created: 2026-06-12
status: PRD-执行版-v1
relates: [01-PRD开发文档.md, 00-框架设计方案-v2.md, 02-竞品调研与MVP增补.md]
supersedes_for_dev: 01-PRD开发文档.md
---

# 日化内容Agent — PRD 执行版（Codex 开工蓝本）

> **本文档定位：** 这是给 Codex / 开发者**直接照着写代码**的唯一执行蓝本。已折叠
> 第二轮审查（见《01-PRD开发文档.md》§13）的全部修正，可执行、无已知硬伤。
> 设计动机/取舍历史见 v2 框架方案与竞品调研，本文不重复。
>
> **每个模块都给齐：** 职责边界 / 输入输出 / 接口契约 / 数据结构 / 护栏 / 验收。
> **全局护栏见 §0，开发顺序见 §11，维护准则见 §12。严格按 §11 顺序、一步一 commit。**

---

## 0. 文档约定与全局护栏

| 标记 | 含义 |
|------|------|
| `[P0-core]` | 最小可用闭环，第一个可交付里程碑（产品库+文案） |
| `[P0-plus]` | P0 收尾（选题+卡片+静态页），紧接 core |
| `[P1]`~`[P3]` | 后续阶段 |
| 🚧 护栏 | 不可逾越的硬约束，违反即返工 |
| 🔒 | 合规/风控相关 |

**技术栈基线（P0）：** Python 3.11 / FastAPI / SQLite / SQLAlchemy 2.0 /
Pydantic v2 / pydantic-settings / httpx / playwright(P0-plus) / pytest。
LLM 走多模型工厂（Opus 中转站 + DeepSeek）。
> ⚠️ **P0 不引入 APScheduler**（定时器与"不自动扫"的风控立场冲突），P2 真要定时
> 拉自家数据再加。

**🚧 全局护栏（任何阶段都不得违反）：**
1. ❌ 不做自动发布（无开放 API，自动发=封号）——只生成，人工复制粘贴发布
2. ❌ 不做全自动爬虫/定时扫描——数据采集 P2 才有，且半自动、人在环里
3. ❌ 不做用户/权限系统、支付——单机单人内部工具
4. ❌ 不提前创建后续阶段的文件（空 import = 调试地狱）
5. ✅ 所有 key 走 .env（pydantic-settings 读取），禁止硬编码
6. ✅ 分层铁律：路由只做校验+调用，业务全在 service，DB 操作全在 db 层
7. ✅ LLM 调用全部 mock 测试，不打真实 API
8. ✅ 一个模块一个 commit，message 用 `feat(模块): ...`

---

## 0.1 外部依赖：MCP 与 Skill 的正确用法 ★澄清

> ⚠️ **关键区分（审查 T3/T14）：** "MCP/Skill" 有两种使用语境，别混淆：
> - **开发期**：Hermes/Codex 在 IDE 里通过 config.yaml 用 MCP、用 guizang skill 辅助写代码。
> - **运行期**：部署后的 FastAPI 服务**不能"调用 skill"**。skill 里的逻辑（如 guizang 的
>   卡片 HTML/CSS 模板）必须**落成项目内的代码**才能在服务里跑。

### 生图（P0-plus / P3）
| 路线 | 阶段 | 实现 |
|------|------|------|
| 文字卡片（主路线） | P0-plus | 把 guizang 卡片模板逻辑**落成 `card_service` 内的 HTML 模板** + playwright 截图，**不是运行时调 skill** |
| 产品场景图 img2img | P3 | 走中转站图像编辑接口 `POST /v1/images/edits`（multipart）|

> 🚧 护栏（T13）：**模型名 `gpt-image-2` 不存在**。现役为 `gpt-image-1` / `gpt-image-1.5`
> / `gpt-image-1-mini`。P3 开工前必须先 curl 实测：①中转站是否代理 `images/edits` 端点；
> ②该站实际提供哪个图像模型名。确认后再写进 .env，禁止假设模型名。

### 数据采集 MCP（P2）
| MCP | 用途 | 接入方式（运行期） |
|-----|------|---------|
| xpzouying/xiaohongshu-mcp | 竞品搜索/详情/评论 | FastAPI 服务**作为 MCP 客户端**用 Python `mcp` SDK 起连接，或 MCP 暴露 HTTP 后 httpx 直连 |
| aki66938/xhs-toolkit | 自家创作者数据(F6) | 同上 |

> 🚧 护栏（T14）：P2 开工前必须定义清楚：服务用哪种方式连 MCP、登录态（扫码 cookie）
> 存哪、谁负责保活。MCP 降低开发量但**不消除风控**——仍坚持半自动、控频率、不自动发布。

---

## 1. 产品定位与成功指标

**一句话定位：** 洗衣液·日化亲民路线的小红书内容生产 Agent：产品库 → 选题 → 亲民
文案 → 文字卡片 → 人工发布，把美工 1 人的内容产能放大 5-10 倍。单机单人内部工具。

**目标用户：** 日化品牌内容运营（1 人），每天产出 3-5 篇小红书种草/测评文案 + 配图。

| 成功指标（MVP） | 目标 | 度量方式 |
|------|------|---------|
| 单篇文案生成耗时 | < 30 秒 | 接口计时 |
| 文案可用率（小改即发） | ≥ 60% | 人工抽样统计 |
| 违禁词漏检率 🔒 | < 5% | **对 §9 标注的测试句集回归**（T6） |
| 一天产出能力 | ≥ 10 篇 | 批量(P1)后度量 |

**非目标（明确不做）：** 见 §0 全局护栏 1-3。多平台分发也不做，只做小红书。

---

## 2. 系统架构与模块边界

### 2.1 分层与职责（铁律见 §0 护栏 6）

```
┌─────────────────────────────────────────────────────┐
│  静态管理页 static/  (产品库│文案│选题│历史│卡片)        │
└──────────────────────────┬──────────────────────────┘
                           │ HTTP/JSON
┌──────────────────────────▼──────────────────────────┐
│  API 路由层 app/api/   —— 只做参数校验 + 调 service     │
│  routes_product │ routes_content │ routes_topic │     │
│  routes_card │ (routes_competitor P2) │ (routes_image P3)│
└──────────────────────────┬──────────────────────────┘
┌──────────────────────────▼──────────────────────────┐
│  服务层 app/services/  —— 全部业务逻辑                  │
│  product_service │ content_service │ topic_service │   │
│  card_service │ (competitor_service P2) │ (image_service P3)│
└────────┬─────────────────────────────┬───────────────┘
         │                             │
┌────────▼────────┐          ┌─────────▼──────────┐
│ DB层 app/db/    │          │ 核心 app/core/      │
│ database/models │          │ config / llm_factory│
│ (ORM, 全部SQL)  │          │ compliance          │
└─────────────────┘          └────────────────────┘
```

**模块职责一句话边界（避免越界）：**

| 模块 | 阶段 | 唯一职责 | 不该做 |
|------|------|---------|--------|
| `core/config.py` | P0-core | pydantic-settings 读 .env，提供全局配置 | 任何业务逻辑 |
| `core/llm_factory.py` | P0-core | 屏蔽 Opus/DeepSeek 差异，统一 `chat()` | 不解析业务输出 |
| `core/compliance.py` | P0-core | 违禁词规则匹配，返回 warnings | 不改写文案、不拦截 |
| `db/database.py` | P0-core | 连接/session/建表 | — |
| `db/models.py` | P0-core | ORM 模型（4 张表） | 不写查询逻辑 |
| `services/product_service.py` | P0-core | 产品 CRUD + extra JSON 读写封装 | 不碰 LLM |
| `services/content_service.py` | P0-core | 选题注入→LLM→解析→合规→落库 | 不直接写路由 |
| `services/topic_service.py` | P0-plus | 选题库 CRUD + 按时令/角度推送 | 不调 LLM |
| `services/card_service.py` | P0-plus | 文案→HTML 模板→playwright 截图→outputs/ | 不调 LLM |
| `services/competitor_service.py` | P2 | 作为 MCP 客户端拉竞品+评论→分析→入库 | 不自动发布 |
| `services/image_service.py` | P3 | img2img 走中转站 images/edits | — |

### 2.2 目录结构（阶段标注，★=P0实建）

```
daily_chem_agent/
├── app/
│   ├── main.py                    ★ FastAPI 入口，挂 static + /docs
│   ├── api/
│   │   ├── routes_product.py      ★ [P0-core]
│   │   ├── routes_content.py      ★ [P0-core]
│   │   ├── routes_topic.py        ★ [P0-plus]
│   │   ├── routes_card.py         ★ [P0-plus]
│   │   ├── routes_competitor.py     [P2] 勿提前建
│   │   └── routes_image.py          [P3] 勿提前建
│   ├── services/                    (同上各 service，阶段同 §2.1)
│   ├── models/schemas.py          ★ Pydantic 模型
│   ├── prompts/
│   │   ├── analysis_prompt.txt    ★ [P0-core]
│   │   └── content_prompt.txt     ★ [P0-core]
│   ├── card_templates/            ★ [P0-plus] HTML/CSS 卡片模板(文件,非DB表)
│   ├── db/{database.py,models.py} ★
│   └── core/{config.py,llm_factory.py,compliance.py} ★
├── assets/{products,scenes,outputs}/
├── static/{index.html,app.js,style.css} ★ [P0-plus]
├── scripts/seed.py                ★
├── tests/
│   ├── test_product.py            ★ [P0-core]
│   ├── test_content.py            ★ [P0-core]
│   ├── test_compliance.py         ★ [P0-core]  (命中+误杀反例)
│   └── test_topic.py              ★ [P0-plus]
├── data/                            运行时 SQLite (gitignore)
├── .env.example  .gitignore  requirements.txt
├── AGENTS.md     README.md
```

> 🚧 护栏：**只建上表带 ★ 的文件**。competitor/image 相关文件 P2/P3 用到再建。

---

## 3. 数据模型（按阶段分组）

> 🚧 护栏：**P0 只建本节"P0 表"4 张**（products / product_images / contents / topics）。
> competitor_posts 是 P2，勿提前建。卡片模板用文件不建表（T11）。

### 3.1 P0 表

**products（产品表）** — 单表 + JSON，不上 EAV。

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | |
| name | TEXT NOT NULL | 品名 |
| category | TEXT | 默认"洗衣液" |
| price_range | TEXT | "19.9-29.9" |
| extra | TEXT(JSON) | 动态字段，默认 `{}` |
| created_at / updated_at | TIMESTAMP | |

extra JSON 约定：`{"规格":["500ml","2kg"],"卖点":["72h留香","母婴可用"],"香型":"薰衣草","成分亮点":["椰油基","无荧光剂"]}`。查询用 `json_extract(extra,'$.卖点')`。

**product_images（产品图）**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | |
| product_id | INTEGER FK→products.id | |
| path | TEXT | 文件相对路径 |
| type | TEXT | white_bg / scene / output |

**contents（生成内容）**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | |
| product_id | INTEGER FK | |
| topic_id | INTEGER FK→topics.id, nullable | 关联选题(P0-plus) |
| angle | TEXT | 测评/清单/痛点/对比 |
| title / body | TEXT | |
| tags | TEXT(JSON) | 话题标签数组 |
| compliance_warnings | TEXT(JSON) | 命中的违禁词 |
| model_used | TEXT | 生成所用模型 |
| status | TEXT | draft / approved / published |
| created_at | TIMESTAMP | |

**topics（选题库，P0-plus）**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER PK | |
| scene | TEXT | 痛点场景：宝宝湿疹/衣服发黄/血渍奶渍/换季除螨 |
| angle | TEXT | 测评/清单/痛点/对比 |
| season | TEXT nullable | 换季/梅雨/年末 |
| keywords | TEXT(JSON) | 关联关键词 |
| used_count | INTEGER DEFAULT 0 | |

### 3.2 P2 表（勿提前建）

**competitor_posts**：note_id(判重首选) / brand / title / publish_time /
likes(单独存,不进 fingerprint) / comments / fingerprint(note_id 或
md5(标题+时间)) / raw(JSON) / created_at。

---

## 4. API 接口契约（完整）

### 4.0 通用约定（所有接口适用，T4）

**分页**：列表接口统一 query 参数 `page`（默认 1）、`page_size`（默认 20，上限 100）。
响应统一信封：
```json
{ "total": 123, "page": 1, "page_size": 20, "items": [ ... ] }
```

**统一错误响应**（4xx/5xx）：
```json
{ "error": { "code": "NOT_FOUND", "message": "product 99 not found" } }
```
FastAPI 用全局 exception handler 统一包装。校验错误(422)沿用 FastAPI 默认即可。

**时间格式**：ISO 8601 字符串（`2026-06-12T10:30:00`）。

### 4.1 产品库 [P0-core]

```
POST   /api/products              创建 → 201 返回完整 product
GET    /api/products              列表（分页信封）
GET    /api/products/{id}         详情 → 200 / 404
PUT    /api/products/{id}         更新（extra 整体替换）
DELETE /api/products/{id}         删除 → 204
POST   /api/products/{id}/images  上传产品图
```

POST 请求体：`{"name","category","price_range","extra":{...}}` → 201 含 id/created_at。

**图片上传契约**：`multipart/form-data`，字段名 `file`（单文件）+ form 字段 `type`
（white_bg/scene/output，默认 white_bg）。允许 `image/png|jpeg|webp`，上限 **10MB**。
存到 `assets/products/{product_id}/`，落 product_images 表，返回该记录。

### 4.2 内容生成 [P0-core]

```
POST   /api/contents/generate     生成文案 → 200
GET    /api/contents              历史列表（分页，支持 ?status= 筛选）
GET    /api/contents/{id}         详情
PUT    /api/contents/{id}         编辑/改状态
DELETE /api/contents/{id}
```

POST /generate 请求体：
```json
{ "product_id": 1, "angle": "测评", "tone": "亲民妈妈视角",
  "model": "deepseek", "topic_id": null }
```
响应 200：
```json
{ "id":12, "title":"...", "body":"...", "tags":["#洗衣液","#母婴好物"],
  "compliance_warnings":["命中违禁词: 最"], "model_used":"deepseek-v4-flash",
  "status":"draft" }
```
> 🔒 compliance_warnings 仅提示，不阻断生成（§6）。LLM 解析失败降级行为见 §5.2。

### 4.3 选题库 [P0-plus]（T2 新增）

```
GET    /api/topics                列表（分页，支持 ?season= &angle= 筛选）
POST   /api/topics                新建选题
PUT    /api/topics/{id}           编辑
DELETE /api/topics/{id}
GET    /api/topics/suggest        ★按时令/随机推送 1 条 → 注入文案生成
```
`GET /suggest?season=梅雨` → 返回 1 条 topic（无 season 参数则按当前月份+随机）。
被选中后 `used_count += 1`。

### 4.4 卡片生图 [P0-plus]（T2 新增）

```
POST   /api/cards                 由文案渲染卡片图
```
请求体：`{"content_id": 12, "card_type": "cover"}`（card_type: cover 封面金句卡，
P0-plus 先只做这 1 种）。响应 200：`{"image_path":"assets/outputs/card_12_cover.png"}`。
> 🚧 卡片尺寸固定 **1080×1440 (3:4 小红书竖图)**，模板尺寸/字体在 card_templates 里定死。

### 4.5 竞品 [P2] / 生图 [P3]
接口契约 P2/P3 开工前补，此处占位。**勿提前建路由文件。**

---

## 5. 核心模块详细设计

### 5.1 多模型工厂 core/llm_factory.py [P0-core]

**职责：** 屏蔽 Opus（中转站）/ DeepSeek 差异，统一 `chat()`。

```python
class LLMFactory:
    def get(self, name: str) -> "LLMClient":  # name: "opus" | "deepseek"
        ...

class LLMClient:
    def chat(self, system: str, user: str, **kw) -> str: ...
```

配置来源 core/config.py 读 .env，两套 base_url/key：
- opus: `R6AI_API_KEY` + `https://api.rkai6.com/v1` + 模型 `claude-opus-4-8`
- deepseek: `DEEPSEEK_API_KEY` + `https://api.deepseek.com/v1` + 模型 `deepseek-v4-flash`

> ✅ 已核实：`deepseek-v4-flash` 真实存在（V4 2026-04 发布，flash/pro 双档）。
> 中转站模型名 `claude-opus-4-8` 与 base_url **以实测为准**（见 §15 待确认）。

> 🚧 护栏（T1，中转站封 UA 的正确写法）：openai SDK **没有 `user_agent=` 构造参数**，
> `OpenAI(user_agent=...)` 会 TypeError。正确做法：
> ```python
> from openai import OpenAI
> client = OpenAI(
>     base_url=settings.opus_base_url,
>     api_key=settings.opus_api_key,
>     default_headers={"User-Agent": "Hermes/1.0"},  # 覆盖 SDK 默认 UA
> )
> ```
> 若中转站还按 `x-stainless-*` 等指纹头识别，再传自定义
> `http_client=httpx.Client(headers=...)` 剥掉。

### 5.2 内容生成 content_service.py [P0-core]

**流程：**
```
1. 取 product（含 extra 卖点/规格）；若传 topic_id 取 topic 注入(P0-plus)
2. 渲染 content_prompt（注入产品资料 + angle + tone [+ topic]）→ LLM → 文案
3. 解析 LLM 输出（剥 ```json 代码块 → json.loads）
4. compliance.check(body) → warnings
5. 落库 contents → 返回
```

LLM 输出约定：`{"title":"...","body":"...","tags":["..."]}`。

> 🚧 护栏（T5，解析失败的降级路径，必须实现）：
> 1. 第一次解析失败 → **重试 1 次**（temperature 调低 + 追加"只返回 JSON，无多余文字"）
> 2. 仍失败 → **不报 500**，降级落库：`body`=原始文本，`title`=`"[待整理] {angle}"`，
>    `compliance_warnings` 追加 `"⚠️ LLM 输出非结构化，需人工整理"`，status=draft，返回 200。
> 理由：单人工具宁可出一篇待修草稿，也不要丢结果。
> llm_factory 的解析容错需有单测（构造裹代码块的脏输出 → 断言能剥离/降级）。

### 5.3 产品服务 product_service.py [P0-core]
标准 CRUD。extra 字段读写做 JSON 序列化/反序列化封装（存 str，出 dict）。

### 5.4 选题服务 topic_service.py [P0-plus]
topics CRUD + `suggest()`：按 season 过滤（无则按当前月份映射时令）→ 在候选里
按 `used_count` 升序 + 随机取 1 条，命中后 `used_count += 1`。**不调 LLM。**

### 5.5 卡片服务 card_service.py [P0-plus]
`render(content, card_type)`：选 `card_templates/{card_type}.html` → 注入文案
（Jinja2 或字符串替换）→ playwright 截图 1080×1440 → 存 `assets/outputs/`。
> 🚧 需先 `playwright install chromium`（见 §12 第五步前置）。若只做 1 套卡型，
> 可评估更轻的 `imgkit`(wkhtmltoimage) 替代，避免拉整个 Chromium。

---

## 6. 合规审查 🔒 core/compliance.py [P0-core]

**原则：** 仅规则匹配，不上 LLM 二次审查（省 token，覆盖广告法违禁词 ~90%）；
命中**只提示不拦截**（让人决定，避免误杀）。

```python
BANNED_WORDS = [
    # 极限词（广告法明令）
    "最", "第一", "唯一", "顶级", "极致", "绝对", "首个", "国家级",
    # 数据夸大
    "100%", "彻底", "瞬间", "永久", "永不", "万能",
    # 日化专项 🔒
    "无菌", "无毒", "零刺激", "纯天然", "治疗", "杀菌率99", "婴儿可直接食用",
]

# 🚧 T6: 高频误杀白名单 —— 命中后若属于这些词组则跳过
WHITELIST = ["最近", "最后", "最初", "最多人选择", "最爱"]

def check(text: str) -> list[str]:
    hits = []
    for w in BANNED_WORDS:
        if w in text and not _in_whitelist(text, w):
            hits.append(f"命中违禁词: {w}")
    return hits
```

> 🚧 护栏（T6）：裸子串"最"会误杀"最近/最后"等正常词，P0 用白名单兜住高频误杀即可
> （上下文匹配是 P3）。**验收必须含反例**：输入"最近上新" → **不命中**。
> §1.3 的"漏检率<5%"指标依赖 `tests/fixtures/compliance_cases.json` 这个标注句集
> （正例命中 + 反例放过各若干条），test_compliance.py 对它回归。

### 6.1 验收（test_compliance.py）
- "最好的洗衣液" → `["命中违禁词: 最"]`（正例命中）
- "最近上新的薰衣草款" → `[]`（反例放过，白名单生效）
- 不阻断生成，warnings 随响应返回

---

## 7. Prompt 模板规范

### 7.1 content_prompt.txt [P0-core]
占位变量：`{product_name}` `{selling_points}` `{specs}` `{price_range}` `{angle}`
`{tone}` `{topic_scene}`(P0-plus,可空)。要求模型：
1. 亲民妈妈口吻，真实生活场景代入
2. 标题带钩子（痛点/好奇/数字）
3. 正文 200-400 字，分段，emoji 适度
4. 结尾 3-5 个话题标签
5. 🔒 不得使用极限词/绝对化表述
6. **严格返回 JSON**：`{"title","body","tags"}`，不要任何额外文字或代码块标记

### 7.2 analysis_prompt.txt [P0-core]
输入产品资料 → 输出 5 个可用选题角度（测评/清单/痛点/对比/场景）。

---

## 8. 静态管理页 static/ [P0-plus]

单页应用（原生 JS，不上框架）：
- Tab1 产品库：表格 + 新建/编辑表单（extra 用 key-value 动态行）
- Tab2 文案生成：选产品 + 选角度（可选选题）+ 生成按钮 + 结果卡片（warnings 高亮）
- Tab3 选题库：topics 列表 + 新建/编辑 + suggest 预览
- Tab4 历史：contents 列表 + 状态筛选 + 触发卡片生成

---

## 9. 功能编号总表

| 编号 | 功能 | 阶段 | 来源 |
|------|------|------|------|
| F1 | 文字卡片生图 | P0-plus | guizang 模板逻辑落成代码 |
| F2 | 选题灵感引擎（日化痛点库+节气日历） | P0-plus | 自有经验 |
| F3 | 批量生成 + 导出交付（zip） | P1 | 产能放大真正落点 |
| F4 | 爆款笔记拆解（粘贴模式，不爬） | P1 | xiaohongshu-ops 逻辑 |
| F5 | 评论挖掘（MCP抓评论→聚类反哺选题） | P2 | xiaohongshu-mcp |
| F6 | 效果反馈闭环（自家创作者数据） | P2 | xhs-toolkit MCP |

---

## 10. 分阶段交付与验收

### 🎯 P0-core（最小可用闭环，第一个交付里程碑）
**闭环：产品库 → 文案生成。跑通 = 真正能产出文案，可日常试用。**

验收清单：
- [ ] `uvicorn app.main:app` 启动，`/docs` 可访问
- [ ] 产品 CRUD 全通（含 extra JSON 读写、图片上传 multipart）
- [ ] `/api/contents/generate` 用 DeepSeek 出真实文案
- [ ] LLM 输出 JSON 容错解析 + 失败降级（§5.2）有单测覆盖
- [ ] 合规 warnings 正确命中，且误杀反例放过（§6.1）
- [ ] `pytest tests/`（product/content/compliance）全绿
- [ ] seed.py 灌入 3 个示例产品
- [ ] ✅ **打 tag `v0.1-core`，可日常试用**

### P0-plus（P0 收尾）
**在 core 之上加：F2 选题 → F1 卡片 → 静态页。**

验收清单：
- [ ] F2：选题库 CRUD + suggest 按时令/随机推送，注入文案生成
- [ ] F1：文案渲染成卡片图（封面金句卡），文字不糊，1080×1440，导出 outputs/
- [ ] seed.py 补灌 10 条示例选题
- [ ] 静态页 4 个 Tab 可用
- [ ] test_topic.py 绿
- [ ] ✅ **P0 MVP 完成**

### P1：分析深化 + 产能放大
- 日化专项分析（价格带/功效词/痛点聚类）在 content_service 内长
- F3 批量生成（一产品×多角度出 N 篇，批次表 content_batches）+ zip 导出
- F4 爆款拆解（粘贴正文 → LLM 拆解钩子/痛点/CTA → 套自家产品）
- 验收：批量一次≥5篇可打包；粘贴爆款→结构化拆解+仿写

### P2：竞品监控 + 数据回流（接 MCP）
- 接 xiaohongshu-mcp（competitor_service 作 MCP 客户端，见 §0.1 护栏）
- F5 评论挖掘 → 聚类反哺 topics；F6 接 xhs-toolkit 拉自家数据 → 周报
- 验收：MCP 配通能拉竞品笔记+评论；评论聚类写入 topics；自家数据出周报

### P3：生图增强 + 合规扩充
- img2img 走中转站 images/edits（**先实测模型名+端点**，T13）
- 违禁词上下文匹配（修 P0 的白名单粗放方案）

---

## 11. 开发顺序（Codex 严格按序执行）

> 一步一 commit，每步跑通再下一步。不跳步、不提前建后续阶段文件。

### 第一步：工程骨架（能跑空壳）[P0-core]
1. 建 §2.2 带 ★ 的目录 + `requirements.txt` / `.env.example` / `.gitignore`
   - .gitignore 必含：`data/`、`assets/outputs/`、`.env`、`__pycache__/`、`*.db`
2. `core/config.py`（pydantic-settings 读 .env）+ `core/llm_factory.py`
   （Opus/DeepSeek 双路，🚧 用 `default_headers` 设 UA，见 §5.1）
3. `db/database.py` + `db/models.py`（products/product_images/contents/topics 四表）
4. `app/main.py`（FastAPI 入口，挂 static，全局错误 handler，`/docs` 可访问）
   - ✅ `uvicorn app.main:app` 启动，`/docs` 打开

### 第二步：产品库（CRUD 闭环）[P0-core]
5. `models/schemas.py`（Product/Content/Topic 的 Pydantic 模型 + 分页信封）
6. `services/product_service.py`（CRUD，extra JSON 封装）
7. `api/routes_product.py`（§4.1 六接口，含图片上传 multipart）
8. `tests/test_product.py`
   - ✅ 产品 CRUD 全通，pytest 绿

### 第三步：内容生成（核心价值）[P0-core]
9. `core/compliance.py`（违禁词 + 白名单，§6）+ `tests/fixtures/compliance_cases.json`
10. `prompts/content_prompt.txt` + `prompts/analysis_prompt.txt`
11. `services/content_service.py`（§5.2 流程，🚧 JSON 容错 + 失败降级）
12. `api/routes_content.py`（§4.2）
13. `scripts/seed.py`（灌 3 产品）
14. `tests/test_content.py`（LLM mock）+ `tests/test_compliance.py`（命中+反例）
    - ✅ `/api/contents/generate` 出真实文案，warnings 命中且反例放过
    - 🎯 **里程碑：打 tag `v0.1-core`，P0-core 完成，可日常试用**

### 第四步：F2 选题引擎 [P0-plus]
15. `services/topic_service.py` + `api/routes_topic.py`（§4.3）+ `tests/test_topic.py`
16. seed.py 补灌 10 条示例选题
    - ✅ 选题库 CRUD + suggest 推送并注入生成

### 第五步：F1 文字卡片 [P0-plus]
- 前置：`playwright install chromium`（写进 README/AGENTS.md）
17. `card_templates/cover.html`（封面金句卡，1080×1440）
18. `services/card_service.py` + `api/routes_card.py`（§4.4）
    - ✅ 文案渲染成卡片图，文字清晰，导出 outputs/

### 第六步：静态页（P0 收尾）[P0-plus]
19. `static/index.html` + `app.js` + `style.css`（4 Tab，§8）
    - ✅ 四 Tab 可用 → **P0 MVP 完成**

---

## 12. 后续开发与维护准则

> 这一节是项目活下去的规则。新增功能、改 bug、接新阶段都按这里来。

### 12.1 加新功能的决策顺序
1. **先问：是不是 P0 护栏禁止的？**（自动发布/全自动爬虫/用户系统/支付）→ 是则不做。
2. **属于哪个阶段？** 按 §9 编号归位，不把 P2/P3 的东西塞进 P0。
3. **改哪一层？** 严守 §2.1 分层：路由薄、service 厚、db 只管 SQL、core 无业务。
4. **要不要新表？** 优先 extra JSON / 现有表加列，规模小不上新表（参考 products 单表决策）。

### 12.2 改动时的护栏自查（提交前过一遍）
- [ ] key 没硬编码，全走 .env
- [ ] 新接口有分页信封/错误结构（§4.0），列表别裸返数组
- [ ] LLM 调用在测试里 mock 了，没打真实 API
- [ ] 新 service 有对应 test_*.py
- [ ] 没提前建后续阶段的空文件
- [ ] commit message 是 `feat(模块):` / `fix(模块):` 格式

### 12.3 两个永远要小心的坑（回归测试盯死）
1. **中转站 UA**：换 SDK 版本 / 换中转站后，先验证 `default_headers` 还能覆盖 UA，
   被封了先查 UA 和 `x-stainless-*` 指纹头（§5.1）。
2. **LLM 输出 JSON 容错**：换模型/改 prompt 后，脏输出形态会变，
   test_content 的容错用例要跟着补脏样本。

### 12.4 阶段推进前置检查
- **进 P0-plus 前**：core 的 tag 已打、pytest 全绿。
- **进 P2 前**：先回答 §0.1 护栏的 MCP 接入三问（连接方式/登录态/保活），
  并确认 MCP 本地能扫码登录跑通，再写 competitor_service。
- **进 P3 前**：先 curl 实测中转站 images/edits 端点 + 真实图像模型名（T13）。

### 12.5 依赖与版本
- requirements.txt **锁版本**（`==`），别用开区间，避免 SDK 升级把 UA/接口改崩。
- 升级 openai / playwright 前先在分支跑全量测试。

---

## 13. AGENTS.md 要点（放仓库根，给 Codex）

写进项目根 `AGENTS.md`：
1. **技术栈**：FastAPI + SQLAlchemy 2.0 + Pydantic v2 + SQLite，Python 3.11
2. **分层铁律**：路由只校验+调用；业务全在 service；DB 操作全在 db 层；core 无业务
3. **配置**：全走 pydantic-settings 读 .env，禁硬编码 key
4. 🚧 **中转站坑**：openai SDK 用 `default_headers={"User-Agent":"Hermes/1.0"}`，
   **不是 `user_agent=` 参数**（那个不存在，会 TypeError）
5. 🚧 **LLM 输出容错**：解析前正则剥 ```json；失败重试 1 次；仍失败降级落草稿不报 500
6. **不要做**：自动发布、全自动爬虫、用户系统、支付
7. **P0 只建带 ★ 的文件**，P2/P3 文件勿提前创建
8. **测试**：每个 service 配 pytest，LLM 全 mock，不打真实 API；compliance 含误杀反例
9. **提交粒度**：一模块一 commit，`feat(模块): ...`
10. **生图**：guizang 是开发期 skill，运行时不能"调 skill"，模板逻辑要落成 card_service 代码
11. **模型名**：`deepseek-v4-flash` ✅；图像模型 `gpt-image-2` ❌不存在，P3 实测后再定

> 我可以直接帮你生成这份 `AGENTS.md` 文件，说一声即可。

---

## 14. 待用户确认（开工前拍板）

- [ ] **代码工程落地路径**（建议 B 盘与本文档同级 `daily_chem_agent/`，或另指定）
- [ ] **基座策略**：本执行版按**全新搭建(greenfield)** 写（P0 无爬虫层，绿地更干净）。
      若坚持 fork `hl897tech/xhs_content_agent`，第一步需改成"清理基座爬虫层"
- [ ] **中转站实测**：base_url `https://api.rkai6.com/v1`、模型名 `claude-opus-4-8`、
      以及是否代理 `images/edits`（P3 前置）
- [ ] **DeepSeek / Opus key** 是否复用现有 .env
- [ ] 自家产品清单（→ products 表）/ 竞品品牌（→ P2）/ 产品白底图数量（→ P3 优先级）
- [ ] 选题库（F2）的日化痛点场景清单（用户提供）

---

## 15. 与其他文档的关系
- 设计取舍/删减历史 → 《00-框架设计方案-v2.md》
- 竞品调研/MCP-Skill 选型 → 《02-竞品调研与MVP增补.md》
- 第二轮审查批注与原始问题清单 → 《01-PRD开发文档.md》§13
- **本文档 = 唯一开发执行蓝本**，与上述冲突时以本文档为准。
