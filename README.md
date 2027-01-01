# AI 备忘录

把实践里反复验证过、确实好用的智能体技能（skills）整理成公开备忘录，方便复用、抄作业和改造成自己的版本。

> 这些是 Hermes Agent 风格的 `SKILL.md`（带 YAML frontmatter 的 Markdown），每个技能目录可含补充的 `references/`、`templates/`、`scripts/`。把某个目录整个拷进你的 `~/.hermes/skills/` 即可被加载。

## Hermes Agent 上手教程

[![Hermes Agent](https://img.shields.io/badge/Hermes-Agent-1f6feb)](https://hermesagent.com/docs)

Hermes Agent 是 Nous Research 开源的自托管智能体：一个常驻 Gateway 管着会话、工具、技能、记忆和定时任务，你可以从**桌面端、浏览器（WebApp）、终端、聊天软件**或 **HTTP API** 进入同一个工作区。

![Hermes Agent 的入口与核心](docs/images/surfaces.png)

*图 1 · 五个入口共用同一个 Gateway 与 Agent 核心*

### 1. 安装与首次配置

**桌面端安装包**（macOS 13+ Apple Silicon / Windows 11 22H2+ / Linux）：到 [hermesagent.com/desktop](https://hermesagent.com/desktop) 下载对应安装包。macOS 不支持 Intel 机型，旧系统请走下面的命令行安装。

**命令行安装**（之后也能用 `hermes desktop` 打开桌面版）：

```bash
# Linux / macOS / WSL2
curl -fsSL https://hermesagent.com/install.sh | bash
```

```powershell
# Windows 原生 PowerShell
iex (irm https://hermesagent.com/install.ps1)
```

装完在新终端里跑一次配置向导：

```bash
hermes setup          # 全量向导：模型、工具、消息平台一次配好
hermes setup --portal # 用 Nous Portal：一个订阅覆盖模型 + 搜索/图片/TTS/浏览器等工具
hermes model          # 只想换模型供应商时单独跑
hermes                # 启动终端对话，确认模型通了
```

密钥类配置写在 `~/.hermes/.env`（不要写进 `config.yaml`，更不要提交到 git）。`hermes config get/set` 可以逐项查看和修改配置。

### 2. 桌面端使用

```bash
hermes desktop
```

- **首次启动**是设置向导：选外观 → 检查模型连接（可用免费模型或自己的供应商）→ 完成后进入普通对话草稿，发第一条消息才会真正创建会话。
- **同一个数据目录**：`~/.hermes/` 下的配置、密钥、会话、技能在桌面端、WebApp、CLI 之间共享，桌面里聊到一半可以在终端继续。

![桌面端 / WebApp 工作台导览](docs/images/workspace.png)

*图 2 · 界面结构示意：左侧导航（对话 / 智能体 / 能力 / 库 / 例行 / 设置）+ 会话列表 + 对话区*

常用能力都在对话里直接触发：

| 想做的事 | 怎么做 |
|---|---|
| 让它改代码 / 跑命令 | 直接在对话里说；工具调用过程显示在回复上方，点开可看命令和输出 |
| 给它看文件 / 截图 | 把文件或图片拖进对话区，或直接粘贴图片 |
| 看网页 / 预览产物 | 右侧预览栏会显示网页、Markdown、图表、HTML；还会打开内置浏览器让智能体操作页面 |
| 开终端 | 界面里有终端面板，工作目录和智能体看到的一致 |
| 并行子任务 | 让它"派子智能体"即可，时间线里会显示每个子智能体进度 |
| 定时任务 | 用自然语言说"每个工作日 9 点帮我…"，或到 Routines 页面管理（底层是 `hermes cron`） |
| 多项目并行 | 打开多个会话标签页；窗口可拆分为多栏 |
| 切换模型/推理强度 | 输入框上方的模型选择器；设置里可配默认模型与回退链 |

工作目录可以用 `hermes desktop --cwd /path/to/project` 指定（或环境变量 `HERMES_DESKTOP_CWD`）。

### 3. WebApp：在浏览器里用同一个工作台

```bash
hermes webapp
```

它会开启 `webapp.enabled`、必要时构建前端、启动或重启 Gateway，然后在 `http://127.0.0.1:9120` 打开一个**一次性登录链接（60 秒内有效、只能用一次）**。登录后该浏览器标签会保持会话；直接打开裸地址或新开标签页会要求你重新跑 `hermes webapp`。

```bash
hermes webapp --no-open     # 无桌面环境 / SSH：只打印一次性链接，自己复制到浏览器
hermes webapp --status      # 查看 WebApp 是否在提供、地址是什么
hermes webapp --sign-out    # 注销所有浏览器登录
```

**从另一台电脑或手机访问**：不要直接把 9120 端口映射到公网。推荐让隧道/反向代理 terminating HTTPS：

```bash
hermes auth add nous                                   # 先配置登录方式（OAuth 等）
hermes webapp register --public-url https://你的域名      # 记录公网地址并开启登录门
hermes webapp --host 127.0.0.1 --port 9120 --no-open   # 网关留在本机回环，由隧道/反代转发
# 仅局域网：hermes webapp register --lan && hermes webapp --host 0.0.0.0
```

绑定到非回环地址后 Gateway 会强制开启登录门，未配置登录方式时拒绝提供服务。纯 HTTP 的非 localhost 页面浏览器会禁用麦克风、剪贴板、通知等能力，所以远程请走 HTTPS 或 SSH 隧道到 `127.0.0.1`。

### 4. 用 API 调用 Hermes

API Server 暴露的不是"裸模型"，而是**带完整工具、技能、记忆的智能体**——它在内部完成工具调用循环，再把最终回复按 OpenAI 格式返回；流式响应里还会夹带工具进度事件。如果你只想要模型的原始推理而不带工具，用 `hermes proxy`。

![用 API 把 Hermes 当后端](docs/images/api.png)

*图 3 · API 调用路径与最小可用配置*

**第一步：开启 API Server**。编辑 `~/.hermes/.env`：

```bash
API_SERVER_ENABLED=true
API_SERVER_KEY=change-me-local-dev          # 换成你自己的强随机串
# 可选：允许浏览器跨域直连
# API_SERVER_CORS_ORIGINS=http://localhost:3000
```

**第二步：启动网关**：

```bash
hermes gateway
# 日志出现：[API Server] API server listening on http://127.0.0.1:8642
```

**第三步：像调用 OpenAI 一样调用它**。Base URL 填 `http://localhost:8642/v1`，API Key 填 `API_SERVER_KEY`：

```bash
curl http://localhost:8642/v1/chat/completions \
  -H "Authorization: Bearer $API_SERVER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "hermes-agent",
    "messages": [{"role": "user", "content": "看看这台机器的磁盘占用，找出最大的三个目录"}],
    "stream": false
  }'
```

Python（官方 `openai` SDK 直接可用）：

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8642/v1", api_key="change-me-local-dev")
resp = client.chat.completions.create(
    model="hermes-agent",
    messages=[{"role": "user", "content": "帮我把项目里的 TODO 列出来"}],
)
print(resp.choices[0].message.content)
```

在 Open WebUI / LobeChat / ChatBox 等前端里新建 "OpenAI Compatible" 供应商，填同一个 Base URL 和 Key 即可。

**常用端点**

| 方法与路径 | 作用 |
|---|---|
| `POST /v1/chat/completions` | OpenAI Chat Completions 兼容；`stream: true` 走 SSE，含 `hermes.tool.progress` 工具进度事件 |
| `POST /v1/responses` | OpenAI Responses 风格（`response.created`、`response.output_text.delta` … 事件） |
| `GET /v1/responses/{id}` / `DELETE /v1/responses/{id}` | 回放 / 删除一次响应 |
| `POST /v1/runs` | 长任务：提交后拿 `run_id`，再查状态、订阅事件、取消、审批/澄清 |
| `GET /v1/runs/{run_id}` · `GET /v1/runs/{run_id}/events` | 查询结果与事件流（SSE，10 秒无事件发 `: keepalive` 注释行） |
| `POST /v1/runs/{run_id}/approval` · `/clarify` · `/stop` · `/cancel` | 处理需要人工确认的工具、回答问题、停止任务 |
| `GET /v1/models` | 列出智能体名称（多数前端做模型发现用） |
| `GET /api/model/options` | 需要鉴权：当前可用的供应商 / 模型 / 价格与能力提示 |
| `GET /v1/capabilities` | 功能探测（流式、推理输出、工具进度等） |
| `GET /health` · `GET /health/detailed` | 健康检查 |
| `GET/POST/DELETE /api/jobs...` | 管理定时任务（列出、创建、暂停、恢复、立即运行） |

**几个要点**

- **选模型**：请求里传 `"model"`（`hermes-agent` 是默认智能体名），可选值来自 `GET /api/model/options`；不传就用默认模型。
- **续聊同一会话**：请求头带 `X-Hermes-Session-Id: <session-id>`，不带头时 Chat Completions 会按请求内容派生会话。
- **幂等重试**：`POST /v1/chat/completions` 与 `/v1/responses` 支持 `Idempotency-Key` 头，网络重试不会重复执行工具；`/v1/runs` 有自己 24 小时保留的幂等台账。
- **流式兼容**：严格的 OpenAI 客户端如果被命名 SSE 事件卡住，可在配置里把 `gateway.platforms.api_server.tool_progress_events` 设为 `false`（只影响 Chat Completions 的进度事件）。
- **安全**：默认只监听 `127.0.0.1:8642`。要远程访问就放到 HTTPS 隧道/反向代理之后，并设置足够强的 `API_SERVER_KEY`；不要直接暴露到公网。

### 5. 技能、记忆与多智能体

- **技能（Skills）**：`~/.hermes/skills/` 下的 Markdown 文件，带触发条件与操作步骤。新会话按需加载，本仓库 `skills/` 里的目录直接拷贝过去即可用。
- **记忆（Memory）**：用户画像和长期笔记跨会话保留，可在对话里让它记住/更新。
- **Profile（多智能体）**：`hermes profile create <name>` 建一个隔离的智能体（自己的配置、密钥、技能和历史），再分别接入不同聊天或 API。
- **消息平台**：`hermes gateway setup` 里接 Telegram / Discord / 微信等，同一个智能体在聊天软件里也能用。

### 6. 数据与排错

- 所有数据在本机 `~/.hermes/`：`config.yaml`（配置）、`.env`（密钥）、`sessions/`（会话）、`skills/`、`memory/`、`cron/`、`gateway.log`。
- 实时日志：`hermes gateway --verbose` 或看 `~/.hermes/logs/`；WebApp 状态：`hermes webapp --status`。
- 备份/迁移：`hermes backup` / `hermes import`（完整备份含凭据），或 `hermes profile export/import`（单个智能体，不含凭据）。
- 完整文档：[hermesagent.com/docs](https://hermesagent.com/docs) · API Server 专页：[docs/user-guide/features/api-server](https://hermesagent.com/docs/user-guide/features/api-server) · 桌面端专页：[docs/user-guide/desktop](https://hermesagent.com/docs/user-guide/desktop)。

---

## 技能清单

| 分类 | 技能 | 说明 |
|---|---|---|
| Apple 生态 | [apple-notes](skills/apple/apple-notes/SKILL.md) | Manage Apple Notes via memo CLI: create, search, edit. |
| Apple 生态 | [apple-reminders](skills/apple/apple-reminders/SKILL.md) | Apple Reminders via remindctl: add, list, complete. |
| Apple 生态 | [findmy](skills/apple/findmy/SKILL.md) | Track Apple devices/AirTags via FindMy.app on macOS. |
| Apple 生态 | [imessage](skills/apple/imessage/SKILL.md) | Send and receive iMessages/SMS via the imsg CLI on macOS. |
| 智能体协作 | [codex](skills/autonomous-ai-agents/codex/SKILL.md) | Delegate coding to OpenAI Codex CLI (features, PRs). |
| 创作/可视化 | [architecture-diagram](skills/creative/architecture-diagram/SKILL.md) | Dark-themed SVG architecture/cloud/infra diagrams as HTML. |
| 创作/可视化 | [humanizer](skills/creative/humanizer/SKILL.md) | Humanize text: strip AI-isms and add real voice. |
| 创作/可视化 | [manim-video](skills/creative/manim-video/SKILL.md) | Manim CE animations: 3Blue1Brown math/algo videos. |
| 创作/可视化 | [songwriting-and-ai-music](skills/creative/songwriting-and-ai-music/SKILL.md) | Songwriting craft and Suno AI music prompts. |
| 创作/可视化 | [ui-self-check](skills/creative/ui-self-check/SKILL.md) | Use when 做界面/可视化设计；交付前跑老板定的 17 条设计自查。 |
| 邮件 | [email-inbox-triage](skills/email/email-inbox-triage/SKILL.md) | Triage an inbox: prioritize threads, draft replies safely. |
| 媒体 | [youtube-content](skills/media/youtube-content/SKILL.md) | YouTube transcripts to summaries, threads, blogs. |
| 笔记 | [obsidian](skills/note-taking/obsidian/SKILL.md) | Read, search, create, and edit notes in the Obsidian vault. |
| 效率 | [document-to-action-items](skills/productivity/document-to-action-items/SKILL.md) | Extract cited obligations, deadlines, tasks from documents. |
| 效率 | [grill-me](skills/productivity/grill-me/SKILL.md) | Grill the user frontier by frontier until the plan is clear. |
| 效率 | [maps](skills/productivity/maps/SKILL.md) | Geocode, POIs, routes, timezones via OpenStreetMap/OSRM. |
| 效率 | [meeting-action-items](skills/productivity/meeting-action-items/SKILL.md) | Turn meeting notes into cited decisions, owners, tickets. |
| 效率 | [pdf](skills/productivity/pdf/SKILL.md) | PDF files: create, read, merge, fill, OCR, edit text. |
| 效率 | [product-price-monitor](skills/productivity/product-price-monitor/SKILL.md) | Watch product, flight, or listing prices; alert on target. |
| 效率 | [weekly-review-planning](skills/productivity/weekly-review-planning/SKILL.md) | Weekly reset: commitments, stalled work, next-week plan. |
| 效率 | [writing-for-agents](skills/productivity/writing-for-agents/SKILL.md) | Write skills and agent docs with sharp pointers, less prose. |
| 研究/检索 | [arxiv](skills/research/arxiv/SKILL.md) | Search arXiv papers by keyword, author, category, or ID. |
| 研究/检索 | [competitor-news-monitor](skills/research/competitor-news-monitor/SKILL.md) | Watch named companies for material news; cited digests. |
| 研究/检索 | [grounded-citations](skills/research/grounded-citations/SKILL.md) | Ground answers and documents in cited, verifiable sources. |
| 安全 | [secret-leak-scrub](skills/secret-leak-scrub/SKILL.md) | Use when 口令/DSN/token 字面值经自己的输出或命令通道流出，或日志里需要清洗、轮换凭据。 |
| 运维 | [server-capacity-triage](skills/server-capacity-triage/SKILL.md) | Use when 服务器卡顿、磁盘紧张或要清点暴露端口：小规格 VPS 排查顺序、分层清理、执行验收。 |
| 软件工程 | [codebase-design](skills/software-development/codebase-design/SKILL.md) | Design deep modules with small interfaces and clean seams. |
| 软件工程 | [codebase-inspection](skills/software-development/codebase-inspection/SKILL.md) | Inspect codebases w/ pygount: LOC, languages, ratios. |
| 软件工程 | [dogfood](skills/software-development/dogfood/SKILL.md) | Exploratory QA of web apps: find bugs, evidence, reports. |
| 软件工程 | [domain-modeling](skills/software-development/domain-modeling/SKILL.md) | Sharpen domain terms, glossary entries, and ADR decisions. |
| 软件工程 | [hermes-session-bloat-recovery](skills/software-development/hermes-session-bloat-recovery/SKILL.md) | Use when a session exceeds context cap; compression stalls. |
| 软件工程 | [improve-codebase-architecture](skills/software-development/improve-codebase-architecture/SKILL.md) | Scan for deep-module refactors and grill the chosen one. |
| 软件工程 | [mysql-pk-only-row-locks](skills/software-development/mysql-pk-only-row-locks/SKILL.md) | Use when 表有唯一二级索引且事务按名 FOR UPDATE 或改名，遇/防 1213 死锁。 |
| 软件工程 | [public-https-tunnel](skills/software-development/public-https-tunnel/SKILL.md) | Use when a local service needs public HTTPS with no domain. |
| 软件工程 | [test-driven-development](skills/software-development/test-driven-development/SKILL.md) | TDD: enforce RED-GREEN-REFACTOR, tests before code. |
| 软件工程 | [two-axis-code-review](skills/software-development/two-axis-code-review/SKILL.md) | Review diffs on separate Standards and Spec axes. |
| 网页抓取 | [blocked-page-recovery](skills/web/blocked-page-recovery/SKILL.md) | Use when a fetch fails: 403/429, paywall, WAF, bot wall. |

## 使用方式

```bash
git clone https://github.com/jlyIntaHvlS/ai-memo.git
cp -r ai-memo/skills/<分类>/<技能> ~/.hermes/skills/<分类>/
```

也可以直接当 Markdown 读——核心是里面的检查清单、命令配方和踩过的坑。

## 说明

- 内容来自日常开发/运维/研究工作中的真实使用与复盘，已做去敏（移除私有信息、凭据与内部项目名）。

- 欢迎提交 Issue / PR 补充你踩过的坑。

- License: MIT（见 [LICENSE](LICENSE)）。


在实际的开发中，需要对ai生成的系统或者平台去AI味，核心两点：
01 Let the layout do the explaining. 让布局自己说话。
02 Make it visual. 能用画面讲清楚的，别用文字解释。

以下是一份自查清单👇
01｜删掉多余说明
02｜删掉标题上的小标签
03｜让布局表达关系
04｜能用图就别用字
05｜把选择变成可视化操作
06｜每一屏只突出一个重点
07｜标签只给特别的信息
08｜别框套框
09｜别让卡片一样大
10｜让设计呼应产品
11｜去掉没用的阴影
12｜文案写出用户的处境
13｜去掉渐变和发光
14｜删掉装饰用的 Emoji
15｜删掉编造的数字
16｜圆角别太圆
17｜别让间距都一样