---
name: secret-leak-scrub
version: 1.0.0
author: Hermes Agent
license: MIT
description: Use when 口令/DSN/token 字面值经自己的输出或命令通道流出，或日志里需要清洗、轮换凭据。
metadata:
  hermes:
    tags: [security, credentials, logs, ops]
---

# 凭据自泄的清洗与轮换

## When to Use
- 自己的取证/打印脚本把口令、DSN、token 字面值打进了输出（会话日志会原样记录 stdout）。
- 发现日志里有明文凭据脚本喷入，需清洗并定轮换时点。
- 需向 DB/服务传凭据而不进 argv、不回显时。

多 agent 共享主机时，会话日志（`~/.hermes/logs/*.log`、各 `profiles/*/logs/*.log`）会原样记录工具的 stdout——自己的一次“打印脱敏值”同样是一次泄密通道。口令一经输出即按“复现前视同暴露”处理。

## 用户把凭据直接贴进对话时
- 立即按已暴露处理：聊天消息会落盘到 session DB 与日志，发出去就收不回，不能当作安全通道。不要在回复、卡评论、wiki、commit 里复述；引用处写 `[REDACTED]`。
- 若用户明确要求把新凭据装上并继续手上的任务：用 Python 把值拆段拼装（或从源文件读入）后原子写入目标凭据文件（`chmod 0600`、`os.replace`），不要用 echo/heredoc/argv 让值进入 shell history 或被工具层脱敏后落盘；装完只验证身份与 scopes（`gh auth status`、只读 API 状态码），绝不回显值。只用于该次授权操作，完成或发现权限仍不够就停。
- 事后必须提醒用户撤销/换新该凭据，并说明原因：它已经出现在对话历史与日志里。不要在回复里评价“没事/安全”。

## 预防：脱敏打印的正确姿势
- 打印凭据的“脱敏形态”**禁止用猜格式的 regex**（如假设 DSN 是 `//user:pass@` 而实际是 `user:pass@tcp(...)`）——regex 不匹配时整串原样漏出。正确做法：先从源文件**解析出各字段**，只打印字段名/主机/端口等非敏感成分，值的存在性用布尔表达。
- 命令行/脚本参数含口令样字面量会被 Hermes 工具层脱敏成 `***` **且真实落盘**（write_file/heredoc 皆然）→ 测试与运维脚本一律用 env 注入（如 `MYSQL_PWD`）或拼串，落盘后 grep 验证再运行。
- 传凭据给客户端程序：写 0600 临时配置文件（如 my.cnf）或 `-e MYSQL_PWD`，用毕删除；不把口令放进 argv。

## 泄漏后处置序
1. **封口**：字面值到此为止——不复述、不再进任何摘要/台账/群消息（引用处写 [REDACTED]）。
2. **日志清洗**：写一段 Python，从源文件（env/unit，不回显）读出该秘密字面值，在所有可读日志里 replace 成占位符，只打印替换计数。活动写入的日志文件可就地重写（append-only 句柄不受影响）。活的 sqlite 会话库（state.db 等）**不要直接改**——gateway 在用，风险大于收益，靠轮换作废残留副本。
3. **轮换取决于侧效应**：轮换=配置变更，若服务需 restart 才有新凭据（内存会话类服务 restart=全员掉线），**别顺手做**——绑进下一个计划内 restart/发布窗一并执行（ALTER USER + 服务 env 文件同步 + 随窗重启，零额外停机），轮换后冒烟复验。
   轮换步骤序（一次 restart 全生效）：ALTER USER（池内已有连接不受影响）→ 新口令活连测试 → 亲测旧口令被拒 → 原子重写 env(chmod 0600) → **从盘上重读 env、解析、再活连一次** → 随计划窗 restart。
   - **生成口令字母表必须排除解析分隔符**（DSN/URL 里禁 `@ : / " 空格`）——含 `@` 的口令写进 `user:pass@tcp(...)` 会让 naive split 解析错位，env 同步即坏：旧口令已死+新口令读不出=下次 restart 必挂，这是自己造的故障。
   - **失手损坏 env 后的恢复**：ALTER USER 幂等——拿 root 通道（如 `docker exec <容器> printenv MYSQL_ROOT_PASSWORD` 喂 `MYSQL_PWD`）重放到最终口令再整体重写 env；不要试图反向解析坏 DSN。
   - 验服务在用的 DB 连接存活：`ss -tnp | grep "pid=$MAINPID"` 计数。`/proc/<pid>/fd` grep 端口**恒为 0**——TCP socket fd 只显示 `socket:[inode]` 不显示 addr:port，别把测量法失败读成服务掉线。
4. **记账**：泄漏通道（谁、哪个会话、哪条命令）、清洗范围、轮换时点三件套写进安全台账；同类脚本喷凭据进日志的，列入该脚本作者的整改账。

## 环境旁路
- DB 在 docker 且宿主无 client：`docker exec -e MYSQL_PWD <container> mysql -N -B -u <user>`，口令从 env 文件读入 subprocess env，全程不经 argv 与 stdout。
- `ss` 查不到监听口不等于服务不在跑——容器映射端口（如 127.0.0.1:3307→容器 3306）与 DSN 里的 `tcp(host:port)` 才是要按的口径。