---
tags: [项目, 日化, 小红书, AI内容, 竞品调研, MCP, skill]
created: 2026-06-11
status: 调研
relates: [00-框架设计方案-v2.md, 01-PRD开发文档.md]
---

# 竞品调研 + MVP 增补 + 可复用 MCP/Skill

> GitHub 高 star 小红书工具横向扫描，提炼可补进 MVP 的功能 + 可直接接入的
> MCP 服务器和 Skill。配套《01-PRD开发文档.md》。

---

## 一、GitHub 高 star 工具全景（2026-06）

| 项目 | star | 类型 | 核心能力 |
|------|------|------|---------|
| NanmiCoder/MediaCrawler | 51k | 爬虫 | 多平台笔记+**评论**爬虫(Playwright) |
| **xpzouying/xiaohongshu-mcp** | 14k | **MCP** | 搜索/推荐流/详情+评论/发布/用户主页 |
| JoeanAmier/XHS-Downloader | 11.5k | 下载 | 链接提取/作品采集 |
| op7418/guizang-social-card | 3.3k | **Skill** | 文案→小红书图文卡片(Codex适配) |
| white0dew/XiaohongshuSkills | 3k | **Skill** | 自动发布/评论/检索(CDP) |
| xhs_ai_publisher | 2k | App | AI生成+**热榜数据**+营销模板 |
| Xiangyu-CAS/xiaohongshu-ops-skill | 1.9k | **Skill** | 推荐流分析/账号分析/**选题灵感**/爆款复刻/知识库 |
| aki66938/xhs-toolkit | 1.3k | **MCP** | MCP+**创作者中心数据采集**(自家账号仪表板/粉丝/内容分析) |
| iFurySt/RedNote-MCP | 1k | **MCP** | 访问 RedNote 内容 |
| jobsonlook/xhs-mcp | 486 | MCP | **x-s/x-t JS逆向**(直连接口,不靠浏览器) |
| zhjiang22/openclaw-xhs | 104 | MCP工具包 | 基于xhs-mcp，加趋势追踪+评论挖掘+记忆库 |
| **hl897tech/xhs_content_agent** | 219 | 基座 | 我方基座项目(采集→生成→发布全流程) |

---

## 二、可直接接入的 MCP 服务器 ★重点

### 2.1 首选：xpzouying/xiaohongshu-mcp（14k，生态中心）
- **标准 MCP 协议**，Hermes 原生 MCP 客户端可直接配 config.yaml 接入
- 能力：搜索笔记 / 首页推荐流 / 笔记详情+评论+互动数 / 发布 / 用户主页
- 持久化登录态（扫码一次，后续免验证）+ 接口访问，27 贡献者活跃维护
- **意义：把 PRD §5 纠结的"RSS不通/Playwright必封/手机抓包"整层外包掉**
  ```
  你的Agent ──(MCP)──> xiaohongshu-mcp ──> 小红书(搜索/详情/评论/推荐流)
  ```
  竞品监控(P2)整块可外包给它，你只写"调MCP + LLM分析"的业务层。

### 2.2 配套：xhs-toolkit（1.3k，做效果反馈用）
- MCP + **创作者中心数据采集**：自家账号仪表板/粉丝/内容分析/cron定时采集
- ★ 这个补 PRD 的"效果反馈闭环"——能拉到自家笔记真实数据(阅读/赞/藏)

### 2.3 备选
| MCP | 用途 |
|-----|------|
| jobsonlook/xhs-mcp | x-s/x-t JS逆向，直连接口不靠浏览器，抗封参考 |
| aicu-icu/xhs-mcp-server | 秒级调用，搜索+通知监控，轻量 |
| iFurySt/RedNote-MCP | 内容访问备选 |

> ⚠️ 风控提醒：所有 MCP 本质都在调小红书接口/浏览器，规模化用仍有风控风险。
> 仍坚持：监控半自动、不自动发布、控频率。MCP 降低开发成本，不消除风险。

---

## 三、可借鉴/接入的 Skill ★重点

### 3.1 首选：guizang-social-card-skill（3.3k）
- 文案 → **小红书图文卡片**(HTML/CSS渲染，文字精准、风格一致)
- 两套视觉系统：电子杂志风(Editorial) / 瑞士国际主义(Swiss)
- **Codex/Claude Code 适配** —— 你的开发环境直接能用
- ★★ 直接解决生图难题：日化卖点("72h留香""母婴可用")做成卡片，
  比 ComfyUI img2img 更可控、零显卡依赖、文字不糊。**把生图从P3提到P0**。

### 3.2 xiaohongshu-ops-skill（1.9k）
- 选题灵感 / 账号分析 / 爆款复刻 / 知识库(markdown沉淀)
- 借鉴：选题灵感引擎 + 爆款拆解逻辑(但爬取部分换成"粘贴模式"规避风控)

### 3.3 其他
| Skill | 借鉴点 |
|-------|--------|
| white0dew/XiaohongshuSkills | 发布流程DOM适配(2026新版页面)，若日后做半自动发布参考 |
| autoclaw-cc/xiaohongshu-skills | 接 xiaohongshu-mcp 的开箱即用胶水 |

---

## 四、对 MVP 的功能增补（从竞品提炼）

### ★1 文字卡片生图 [提到 P0]
- 来源：guizang-social-card / RedInk
- 小红书图文不必 AI 画图，**HTML 模板渲染文字卡片**即可(封面金句卡/卖点九宫格/价格对比卡)
- 新增 `card_service`，HTML 模板 + playwright 截图渲染
- ComfyUI img2img 降级到 P3 锦上添花
- → 补 PRD §5，新增模块；改 §1.3 指标"图文一体产出"

### ★2 选题灵感引擎 [P0，轻量版]
- 来源：xiaohongshu-ops / xhs_ai_publisher(热榜)
- **务实版：不爬热榜(会封)**，建日化痛点场景库 + 节气营销日历
  (宝宝湿疹/衣服发黄/血渍奶渍/换季除螨/梅雨防潮…)
- 一张表手工维护，生成时按时令/随机推送选题
- → 这是10年电商经验的护城河，补 PRD F4 空白

### ★3 爆款笔记拆解 [P1，粘贴模式]
- 来源：xiaohongshu-ops 爆款复刻
- **务实版：不自动爬，运营手动粘贴爆款正文** → LLM 拆解结构
  (钩子/痛点/卖点排布/CTA) → 套用自家产品
- 规避风控，核心价值保留

### ★4 评论挖掘 [P2]
- 来源：MediaCrawler / HotCommentsCrawler / openclaw-xhs
- 用 xiaohongshu-mcp 抓笔记时**连评论一起拉** → LLM 聚类高频疑问
  ("宝宝能用吗""会不会伤手") → 反哺选题库(★2)
- 用户原声驱动选题

### ★5 效果反馈闭环 [P2，复活]
- 来源：xhs-toolkit 创作者中心采集
- 用 xhs-toolkit MCP 拉自家笔记真实数据 → 关联回 contents 表
- 复活 v1 被砍的 ContentPerformance，但用现成 MCP 而非自己写

---

## 五、明确不抄（避免过度设计/范围爆炸）

| 不抄 | 原因 |
|------|------|
| AiToEarn 多平台分发 | 只做小红书，多平台范围爆炸 |
| 自动发布(多个项目都有) | 已明确砍，封号风险 |
| 推荐流分析(ops-skill) | 要登录态爬首页，风控高ROI低 |
| Docker化/多语言README | 内部单人工具不需要 |

---

## 六、架构决策更新

**原 PRD §5 自研抓包 → 改为接 xiaohongshu-mcp**
- 竞品监控/搜索/评论 这层不自己写，调 MCP 工具
- 业务层只做"调MCP + LLM分析 + 入库"
- Hermes config.yaml 配 MCP server，自动发现工具
- 自研代码量大幅下降，P2 从"写爬虫"变成"写分析逻辑"

**定位升级**：PRD 现在是"文案生成器" → 补 ★1★2 后变成
"**选题→图文一体产出**的内容工厂"，匹配"产能放大5-10x"定位。

---

## 七、待决策（并进 PRD 前确认）

- [ ] xiaohongshu-mcp 是否本地部署测试？(需扫码登录态)
- [ ] 生图主路线：文字卡片(★1) vs ComfyUI img2img —— 建议卡片为主
- [ ] 选题库(★2)：用户提供日化痛点场景清单
- [ ] 是否接 xhs-toolkit 做效果反馈(★5)，还是 P2 再说
- [ ] 评论挖掘(★4)放 P2 还是更后
