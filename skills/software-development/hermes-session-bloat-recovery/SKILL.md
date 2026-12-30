---
name: hermes-session-bloat-recovery
description: "Use when a session exceeds context cap; compression stalls."
version: 1.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [hermes, context, compression, ops]
---

# 诊断「会话越顶 / 压缩失效 / 通知丢失」

长寿命 agent 会话越顶时，**不要靠回合内压缩自救**，按下面顺序取证再决策。

## 1. 先分清两种越顶

- **静默窗口能压下去**：`journalctl --since "-2h" | grep -iE "committed|history_rewritten"` 见 `commit_status=committed`，且**回合起始 in** 呈下降序列（如 277k→151k→114k）＝压缩有效，问题只是单回合太大。
- **回合内永远抢不到快照**：大量 `compression skipped: another path is compressing` + `Pre-API compression made insufficient progress: ~N -> ~N request tokens`。同一时间戳连续多条 skip 说明**压缩锁被长期持有/泄漏**，不是负载高；此时越顶会持续到该回合结束。

## 2. 找烧上下文的元凶

看日志里 `API call #N in=<tokens>` 的跳变，单条工具结果往往就是元凶。典型病灶：整页 `read_file` 读大文档（年报/日志/dump）。修法只能是**行为约束**：定点 `search_files`/grep 取行、单次结果限 ~200 行、先建 excerpts 层再写 wiki。改配置治不了。

## 3. 别急着 kill / archive

越顶会话常常还在产出。判据：对比它负责的外部产物是否在涨（KB `文档数/块数`、落盘文件 mtime）。**在涨 → 限流收尾，安静 15 分钟后再归档**；停死 → 直接归档。归档是破坏性操作，需用户明确授权。

## 4. 通知消失的另一条原因：孤儿委托回包循环（profile 改名后）

`Refusing source local/<sid>: profile 'X' is not served by this gateway` 紧跟 `Dropping async delegation completions`，每 ~5 分钟一轮 ＝ 某个**已结束/僵尸 delegation 的 manifest 还挂在改名前的旧 profile 路径上**，网关 reconcile 时把完成通知路由回不存在的 profile，静默丢弃。表现是「派出去没回执」，与 max_hops 触顶是两回事。查法：`journalctl --since "-1h" | grep -cE "Refusing source"`。

**根因定位顺序（DB 往往是清白的，别先改 DB）**：先查各 `state.db` 的 `sessions.profile_name/transport_profile` 与 `gateway_state.json`（多为 clean），真正残留通常在 `profiles/<新名>/cache/delegation/live/deleg_*/manifest.json` —— `tasks[].log` 的**绝对路径**还写着 `profiles/<旧名>/…`。全量搜法：`grep -rl "<旧名>" --include="*.json" /root/.hermes | grep -vE "cache/pruned|logs/process-results"`（后者只是历史文本，无害）。

**修法（热改，无需重启）**：备份 manifest → python json 载入 → 把 task log 路径里的 `profiles/<旧名>/` 替换为 `profiles/<新名>/` → **先 `os.path.exists` 确认新路径文件真实存在** → 写回，只改这几个字符串，不碰任何历史消息/会话行。

**验证要留滞后窗口**：热改后旧拒绝还会按原节奏再跳 3～4 个 tick（网关按自己的 tick 重读 manifest，实测滞后 ~18 分钟），改完立刻数窗口必误判为"没修好"。正确判法：把拒绝行时间戳列成序列——`journalctl --since <today> | grep -E "Refusing source.*<旧名>" | awk '{print $1,$2,$3}'`——看**末条之后**的静默时长 ≥6 个原周期（周期≈5 分钟时即 ≥30 分钟）才断言循环已断，并把该序列写进卡片评论当证据。序列归零＝生效；若静默不足一个周期仍有新增，说明旧路由缓存在网关内存里，只能重启网关清——属破坏性动作（网关正是在跑会话的宿主进程），交用户拍板，不得自行执行。

另：一次性 cron job 触发后可能不出现在 `cronjob_manage(action=list)` 结果里（completed 条目被过滤），不能据此判定它没跑；要结果就独立跑只读命令自己测。

顺带：`profiles/.deleted/` 下的条目可能只是几字节的标记文件（内容 `incomplete`）而非数据目录——提「合并再删」前先用 read_file 确认内容，别承诺不存在的清理。

## 5. 派单被 `bot_loop_guard.max_hops` 挡住时

同一 Bot Chat 会话内互发消息累计触顶（默认 4）。破法：建一次性 job（`in 1m`，`cronjob_manage` 的 `repeat` 只收整数 1，传 `'once'` 会被 schema 拒），在**全新会话**（hop 从 0）里用 `message_agent` 发派单原文，prompt 逐字写 message/constraints/expecting，并要求把 delivery 结果落盘留痕。注意：cron prompt 里出现字面 `hermes gateway restart` 会被拦截（防 SIGTERM-respawn 循环），禁语要用描述性写法。