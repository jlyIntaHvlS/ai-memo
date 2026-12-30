# AI 备忘录

把实践里反复验证过、确实好用的智能体技能（skills）整理成公开备忘录，方便复用、抄作业和改造成自己的版本。

> 这些是 Hermes Agent 风格的 `SKILL.md`（带 YAML frontmatter 的 Markdown），每个技能目录可含补充的 `references/`、`templates/`、`scripts/`。把某个目录整个拷进你的 `~/.hermes/skills/` 即可被加载。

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
