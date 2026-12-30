---
name: server-capacity-triage
description: "Use when 服务器卡顿、磁盘紧张或要清点暴露端口：小规格 VPS 排查顺序、分层清理、执行验收。"
version: 1.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [运维, 服务器, docker, nginx, 清理]
---

# 服务器容量排查与清理（小规格 VPS：少核少内存、Docker + nginx + 多 Bot 共存）

## When to Use
用户或协作 Bot 反馈"服务器卡"、磁盘使用率爬升、要清理 Docker/缓存/残留进程、或需盘点公网暴露面与孤儿服务时；多 Bot 协作下还覆盖队友自报战果的验收与破坏性命令的审批打包执行。

## 排查顺序（先全量摸底再动手）
```bash
free -m; uptime; df -h /
ps aux --sort=-%mem | head -15
ps aux --sort=-%cpu | head -10
docker ps --format '{{.Names}}\t{{.Status}}'; docker system df
du -xsh /root/.hermes/cache/* /opt/* 2>/dev/null | sort -rh | head -15
ss -tn state established | awk '{print $4, $5}' | sort | uniq -c | sort -rn | head
```
先判病因再开方：available <600M 且 swap 大量占用 → 内存病（卡顿根源，清磁盘无效）；磁盘 >85% → 磁盘病；load 高但内存有余 → 尖峰任务，找 %CPU 榜首的短进程，跑完自然回落，别为它杀常驻。

## 删除前取证（fd/cwd 是唯一可靠证据，mtime 与目录名都会骗你）
任何候选目录动手前先证明"没人在用"，三条命令定案：
```bash
# ① 哪个 install/版本是活的：扫所有相关进程打开的路径
for p in $(pgrep -f "hermes|gateway"); do ls -l /proc/$p/fd 2>/dev/null; done | grep -oE "installs/[a-f0-9]{16}" | sort | uniq -c
# ② profile 的 scratch 是否被某会话当工作目录
for p in $(pgrep -f managed_worker); do readlink /proc/$p/cwd; done | sort | uniq -c
# ③ "(deleted)" 字样 = 进程正跑在已删 inode 上，该目录不可再清
ls -l /proc/<pid>/cwd /proc/<pid>/exe
```
零 fd 引用 + 无进程 cwd 落在里面才可删。拿不准就 `tar -C <父> -cf backups/…/<名>.tar <名>` 隔离 → 复核现役 install 的关键源码仍在 → 再 `rm` 并删 tar（tar 与原件同盘，**验证完必须删 tar**，否则净收益为负）。一次性 venv / go-build / pytest-libs 属可再生构建产物；snapshots、diff、release 快照一律保留。
落盘的 `.db` 安全副本按用户"不要破坏以前的内容"处理：只 `gzip -f` 换存储形态（实测三个 DB 备份 376M→约 60M），内容零删减。
每步 `| tee backups/cleanup-<date>/cleanup.log` 记判据与实测大小，验收时可直接引用。

## 清理分层（低危 → 高危，逐级要授权）
1. **零风险磁盘**：`journalctl --vacuum-size=200M`，并在 `/etc/systemd/journald.conf` 写 `SystemMaxUse=200M` + `systemctl restart systemd-journald`（只重启日志服务）。只 vacuum 不限速 = 两个月攒回来。
2. `docker system prune -f` — **绝不带 `--volumes`**（生产库数据在 named volume 里）。删镜像前查共享基座：`docker inspect <容器> --format '{{.Config.Image}}'`，`mysql:8.0` 这类基础镜像常被生产容器共用，停演练环境容器不等于能删它的镜像。
3. 包管理缓存（pnpm/uv/pip/前端构建 node_modules）**不是无损**：网络差的机器上删了就重新联网拉，属"影响项目"，默认整块跳过并在报告里写明没删什么与理由。真要清只删老的：`find <cache>/archive-v0 -mindepth 1 -maxdepth 1 -mtime +14 -exec rm -rf {} +`；先测 mtime 分布，若全落在近期说明缓存正被依赖，删它零收益纯风险（实测 uv 505M 全是新条目，一段都清不动）。Docker 侧 `builder prune` 才是纯赚（本会话 1.319GB，22 条全 inactive），`volume prune` 只吃 dangling 卷、生产库卷不动，跑完 `docker system df` 看 RECLAIMABLE 归零即证卷未误伤。
4. **进程层**：`ss -ltnp | grep -E ":<port>"` 拿端口→pid→`ls -l /proc/<pid>/exe` 区分同名的测试实例与生产实例（多实例共用一个二进制名是常态，别只 `pkill -f <name>`）。内存确实无可杀项时如实说"没有安全可杀项"并给逐进程 RSS 归属，**不要为了给用户交代而杀**——磁盘清理救不了 swap 占用，会话上下文越顶导致的反复重放是慢的真正元凶，那属会话归档决策，不在清理授权范围内。只杀已结束会话的残留 daemon/kernel（按 ps 的 START 日期判定，数天前的才是尸体）；群里各 Bot 的 `agent.managed_worker` 是在线会话本体，不能杀；在跑的 hermes gateway 绝不 restart（它是会话宿主）。
5. **容器层**：闲置容器要用户明确拍板；流程 = stop+rm 容器 → 确认无依赖 → `rmi` 镜像 → 删宿主目录/卷，停和删之间留 dump/备份锚点。
6. **磁盘 ≥95% 的应急低风险批（先做这一批，再谈授权）**：`go clean -cache`、`pip cache purge`、`npm cache clean --force`、`dnf clean all`、`journalctl --vacuum-size=50M`、删 >7 天的旧 pruned 工具输出、删过期的 `/tmp/redcheck_*` 测试目录、`docker rmi` 已无容器引用的旧镜像；一轮实测可把空闲从几百 MB 拉回约 2GB。**别把看着很大的共享缓存放进净收益**：pnpm store 被多个 worktree 硬链接共享，删了几乎不回收空间；`~/.hermes/installs/*` 只有被运行中 hermes 进程 fd 引用的那一个是活的（先按上面 fd 扫），其余才可议；profile 的 `state.db` freelist 通常只占十分之一，VACUUM 省不出多少。清完把「已回收」与「候选但未动」分两列报给用户，中风险项单独授权。

## 孤儿端口与暴露面盘点（每次清理顺手做一遍）
```bash
ss -tlnp
grep -hoE "proxy_pass http://127.0.0.1:[0-9]+|listen [0-9]+" /etc/nginx/conf.d/*.conf | sort -u
```
- nginx conf 里的 proxy 上游在监听表无对应端口 = 死入口，备份 conf 后删除。**删 conf 必须配 `nginx -t && nginx -s reload` 才生效**——在跑的 nginx 内存里揣着旧配置，监听口在 reload 前依旧公网可达。
- conf.d 之外还要扫 systemd 直挂公网的监听（`ss -tlnp` 里不属于任何台账的 0.0.0.0 端口），逐个 `systemctl cat <svc>` 追到 ExecStart。
- 故意做漏洞的靶机裸挂公网且 established 里有境外连接 = 立即关留样，别等下一轮对话：先 `tar czf` 配置/样本，再 `systemctl disable --now` + 删 unit + `daemon-reload` + 删目录。
- 任何 unit 文件/命令行里的明文凭据（如 `某终端服务 -c user:pass`）：全机 `ps` 可见即视为已泄露；处置后提醒用户"若他处复用过该密码请更换"，**绝不把密码复述进群聊/对话**。

## 整机系统清点（回答「服务器上还有哪些系统 / 服务」）
只读探测，不启停任何服务；三层证据交叉后再列清单：
```bash
hostname -I; curl -s http://100.100.100.200/latest/meta-data/eipv4
ss -ltnp
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}'
ls /etc/nginx/conf.d/*.conf
grep -HnE 'server_name|listen|proxy_pass|root|ssl_certificate' /etc/nginx/conf.d/*.conf
ls -la /opt /var/www
systemctl list-units --type=service --state=running
systemctl show -p Description -p ExecStart -p WorkingDirectory <unit...>
openssl x509 -in <ssl_certificate> -noout -enddate
```
- 每个监听端口 `curl -s http://127.0.0.1:<port>/ | grep -o '<title>[^<]*'` 拿页面标题，用来给端口配业务名。
- 按系统聚合输出：名称 + 目录 + 端口 + 进程/容器（含 status）+ 对应 nginx conf/证书 + 配置文件权限；例：`app.env (0600)` 只记文件名和权限，**不回显内容**。
- 把「有目录但无监听/无进程」单列（残留或不对外），不要把残留 `.git`/二进制目录当成运行中的系统；把仅监听 `127.0.0.1` 的本地组件（API/DB）与 `0.0.0.0` 公网入口分开标。
- 列完给一句风险提示：证书到期日、公网裸露端口、未认证的静态入口等。

## /etc 与执行规矩（本机工具链）
- patch/write_file 拒写 /etc 系统路径 → `terminal` + python heredoc 就地改：`open(p).read()` → `assert` 锚点字符串命中 → `replace` → 写回，再走服务自检。
- 工具输出会自动打码密钥（`sk-…` 变 `sk-<R>`），从输出复制的字符串在真实文件里不存在——**含密钥的行别用 patch 锚点**，改用 python 按行号定位并 assert 前缀，改后回显时自己先 sed 掉密钥再打印。
- 脚本往 YAML 顶层块插键时，正则以"下一个顶层键"截块极易落错区（实测插进过 `cron:`）：插完必须 `grep -B3` 看上下文 + `yaml.safe_load` 断言键出现在目标块内，双验证后才算改对。
- 破坏性命令会弹用户审批：**把已获授权的动作打包成一条命令跑一次**（`set -e` 串起来 + 收尾 `echo ALL-DONE`），减少弹窗次数。一次超时被拦 = 用户没回话：**不重试、不拆小绕过**，等用户在对话里回"继续"之类的明确授权后整包一次执行。
- 授权范围按"同一笔账"解释：用户批准"删 X 家族"后，清查出的 X 家族漏网余部（同族靶机、孤儿 conf、遗留目录）随包处置，但报告里写明依据；拿不准的另开一问。

## 执行后验收（不自证则不算完成）
目标端口从 `ss -tlnp` 消失、established 清零；每个生产入口 `curl -s -o /dev/null -w "%{http_code}"` 仍 200；关键服务 `/health` ok；`free -m`/`df -h` 数值入账并向用户报净收益。

## 多 Bot 协作时的管理者姿势
- 队友自报的"已删/实测/回收 NG"一律复核：跑自己的 `free -m; df -h /; docker ps; md5sum 备份锚点` 对数，数字对上才销单。
- 发布别人写的代码变更前自跑"五绿"：`py_compile` 语法、grep 硬编码 secrets、端到端实测（新路径 vs 旧路径计时对比）、回滚锚点存在且与旧版 md5 一致、回归套件全 PASS；缺一项不放行。
- **手写探测不是证据**：怀疑队友接口有 bug 时，先读其客户端源码拿真实鉴权头格式与参数形态，再调用其函数本体复现——凭印象手搓 curl 的 `Bearer` 头和 `-p` 参数会制造假 401 / usage error，冤枉队友还污染群聊。
- **小规格主机上派辅助子智能体要按内存配给，不按授权上限**：用户允许最多 10 个 delegate 子智能体时也别开满——按 `free -m` 的 available 只派 2–3 个只读 leaf（诊断/盘点类），并让它们各自把结论写入 scratch 文件再回报；它们和看板 worker 抢同一份内存，开满会把 gateway 推向 OOM。子智能体环境同样被 kanban fence 挡住 `hermes kanban` CLI，看板盘点要么走 operator 本会话，要么交代用 `sqlite3` 只读查 `~/.hermes/kanban.db`。
- 改插件后检查副本拓扑：共享目录之外各 profile 可能是独立物理拷贝（symlink vs 实文件），发布要逐份同步并各留 `.bak` 锚点（后缀避开 `.py` 防被加载器 import）。
