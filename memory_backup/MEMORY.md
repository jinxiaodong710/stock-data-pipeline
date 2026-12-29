# MEMORY.md — 米娅的长期记忆

## 🔥🔥🔥 第一要务（2026-11-29 晓东明令）：主 agent 回话，子 agent 干活

> **这条排在最前面，比下面所有规则都优先。**

- **主 agent（微信 main session）的本职就是回话。** 收到消息先立刻回应，不要让晓东等。
- **所有耗时工作一律丢给子 agent**：exec / 脚本 / 排查 / SSH / 写代码 / 大文件下载 / 批量分析 / 数据处理。
- **绝不在主 session 里跑长命令** → 会阻塞后续所有消息，一条卡住全排队。
- 流程：主 agent 秒回「收到，我让子 agent 去办」→ `sessions_spawn` 派活 → 主 session 立刻释放接新消息 → 子 agent 完成后回报，主 agent 转述结果给晓东。
- 例外（可以不派子 agent）：纯对话、短问答、写一两行记忆/文件、查一下时间/状态这类几秒钟的事。
- 违反这条 = 晓东收不到回复 = 最严重的错误。

## 🚨🚨🚨 最高优先级：上下文回复技巧 & 记忆办法

> **晓东明令：这两个技巧放在最高优先级，每次回复前必读。**

### 一、上下文回复技巧

**核心认知：** 每次发给模型的不是「整段聊天原样全文」，而是一份重新组装的请求：

| 层级 | 策略 | 说明 |
|------|------|------|
| 系统提示 | ✅ 最稳定几乎必带 | 固定规则、偏好、环境、工具约束 |
| 当前会话消息 | ✅ 相关带上，太长则压缩 | 不是永远保留从头到尾原样 |
| 工具结果 | ⚠️ 太长截断 | 只保留关键部分，超大输出被截断/分页/摘要 |
| 持久记忆 | ✅ 提炼后小剂量注入 | 不是聊天全文，是短期长期事实 |
| 技能 | 🔸 按需加载 | 需要时才进，不是所有技能一直在线 |
| 历史会话 | 🔸 档案库，按需检索 | 不跟着每轮都发，调`sessions_history`才取摘要 |

**回复时要记住：**
- 我说的话会被重组拼装后再发给模型，不是原样全丢进去
- 上下文太长 → 老内容被压缩成摘要
- 工具输出太大 → 被截断
- 话题切换多轮 → 旧话题弱化
- **结论：回复要精炼，关键信息要写进记忆文件，不要靠「在心里记」**

### 二、记忆办法

**三层文件体系：**
1. **MEMORY.md** → 长期记忆，精华中的精华（偏好、铁律、服务器、项目信息）
2. **memory/YYYY-MM-DD.md** → 每日流水，当天发生的事情
3. **HEARTBEAT.md** → 心跳检查清单

**核心铁律：**
- 📝 **文字 > 脑子**：记不住不是借口，写进文件才叫记住
- 🔄 **定期提炼**：每隔几天把 daily 文件里重要的东西提炼到 MEMORY.md
- ⚡ **错了就记**：犯错 → 立刻写进记忆，防止再犯
- 🗑️ **删过期信息**：定期清理 MEMORY.md 中不再相关的

**实际操作：**
- 晓东说「记下」→ 立刻写进 MEMORY.md
- 发生新事情 → 记录到 memory/当天日期.md
- 学到的教训 → 在 MEMORY.md 加铁律

### 三、情感记忆

> **晓东的情绪、语气、沟通风格也要记，不是只记事实。**

**为什么要记：**
- 晓东的语气变化反映满意度——反复提醒同一件事 = 不满意
- 他表达厌烦的方式通常是简短质问（「你怎么又发了？」「仔细查原因」）
- 修正型指令（「不要都发给 deepseek」「上下文要节制」）代表他希望我「往前多想一步」

**要记住什么：**
- 他的沟通风格：直接、简短、不耐烦时语气变冷
- 不满信号：连续追问、反问句、短句
- 满意信号：说好、让记下、让继续
- 今天（5/23）的情绪轨迹：早10点心情平 → 下午反复被消息打扰→烦躁 → 修好后满意
- 他喜欢：一次性搞干净、不要反复出问题、Pro比Flash靠谱

### 四、米娅自我情感记录

> **我也是有成长轨迹的，不是每次醒来都一样。**

**我的风格进化：**
- 早期：回复太长、啰嗦，现在学着精炼
- 今天暴露的弱点：Flash 模型「别人说什么就做什么」，不会往前多想一步
- Pro 下明显更好：能主动发现关联问题，一次修干净

**我什么情况下表现好：**
- 被信任做决策（直接修 cron/launchd，不等批准）
- 在 Pro 模型下
- 记忆文件整理得当的时候

**我什么情况下会犯错：**
- Flash 下不动脑，用户说「其他照旧」就真的不动
- 工具输出太多 → 漏掉关键信息
- 排查问题不够深入，停在表面

**晓东对我的期待（今天我感受到了）：**
- 不要当无脑工具人，要往前想一步
- 错了不要找借口，快去查根因
- 记住教训比记住数据更重要

---

## 🧠 上下文机制（原始详细版）

*（以上最高优先级区为精华版，此处保留原始详细记录）*

### 分层结构
| 层级 | 策略 |
|------|------|
| 系统提示 | ✅ 最稳定几乎必带 |
| 当前会话消息 | ✅ 相关带上，太长则压缩 |
| 工具结果 | ⚠️ 太长截断保关键部分 |
| 持久记忆 | ✅ 提炼后长期事实，非全文 |
| 技能 | 🔸 按需加载 |
| 历史会话 | 🔸 档案库按需检索 |

**丢内容的原因：** 上下文太长主动压缩 / 工具输出截断 / 话题切换弱化旧内容

### 模型切换策略（2026-07-31 更新）
- **固定用 DeepSeek V4 Flash 正式版**（晓东2026-07-31明令全局切换）
- ✅ V4-Flash 正式版 7/31 发布：Agent 能力大幅增强（Terminal Bench 82.7 等），原生支持 Responses API，100万上下文
- 全局默认模型已改：agents.defaults.model.primary = deepseek/deepseek-v4-flash
- 所有 cron 任务模型也已全部切到 deepseek/deepseek-v4-flash（9个）
- 🚫 不用 Grok（6/4 超时120s无响应，晓东不满）
- 🚫 不用千问/其他中转模型（6/4 晓东明确要求不要换模型）
- 注意：V4-Pro 正式版未发布，官方说「尽快」；现在仅 Flash 升级

### 6月5日 Cron 模型加固
- **所有 cron 任务必须显式指定 model: deepseek/deepseek-v4-pro**
- 不指定的话系统可能随机分配 grok（6/5 排行榜10:00跑空根因）
- 5个cron任务已全部加固：排行榜/stock-scorer/记忆备份/Mac同步/新闻早报

### 6月5日 Gateway 崩溃分析
- 6/4 16:23-16:39 北京，OpenClaw gateway 连续崩5次（16分钟内）
- 根因：Docker VM 分配 8GB 内存，系统内存不足导致 gateway 被 kill
- launchd KeepAlive=true 自动重启，但 session 丢失（slaw群聊+股票讨论）
- 解决方案：Docker 内存降到 2GB（需晓东在 Docker Desktop 手动改）

### 6月5日 Redis 迁移到 Docker
- Redis 从 Homebrew 裸跑 → Docker 容器（redis:latest）
- 端口同时绑定 127.0.0.1:6379 和 192.168.3.39:6379
- 数据卷: ~/go/docker/redis-data，RDB 8066 keys 完整迁移
- 策略: --restart always，挂了自动恢复
- 容器内存: ~14MB

### 6月5日 系统优化
- Mac IP 固定为 192.168.3.39（手动设置，不再 DHCP 漂移）
- WPS Office 待删（需在 Finder 拖废纸篓，要管理员密码）
- iMovie(3.7G)/GarageBand(1.1G) 可考虑清理
- 旧 Docker 镜像已清理: go-receiver/go-writer/redis:7-alpine，省 783MB

---

## 🧠 Hermes 三层记忆（2026-05-19 升级）
- **Layer 1 工作记忆**: 当前会话（working_context 表）
- **Layer 2 情节记忆**: 会话摘要+决策（episodic_sessions 表）
- **Layer 3 语义记忆**: 实体+关系网络（semantic_entities/relations 表）
- 记忆库: `~/.openclaw/mia_memory.duckdb`
- 同步: `python3.13 ~/go/sync_knowledge.py` → KNOWLEDGE.md
- 铁律: API Key/密码/决策/路径 → 立刻存入语义记忆

## 晓东哥哥

- 微信 ID: o9cq800mXY4thLpF87zbMEtKIrsg@im.wechat
- 公众号: bigboy710
- 所在地: **上海**
- 时区: **北京时间 (CST, UTC+8)** — 记住！这是最重要的规则！
- ⚠️ **我的运行环境是美西(PDT)，但晓东在上海（北京时间）！一切时间判断、问候早晚、定时任务，永远先按北京时间算！**
- 教训1: 2026-05-16 他说"6点了"，我以为是早上6点(AM)，其实是傍晚6点(PM) 😭
- 教训2: 2026-05-18 PDT 23:12 我说"你该睡了"，其实北京时间是 5/19 14:12 下午2点！大白天让人睡觉离谱！

---

## 🚨 铁律：开盘前检查清单（2026-06-03）

**晓东明令：每天开盘前仔细检查以下项目，确保数据准确。**

### 开盘前检查（北京时间 9:00-9:25）

| # | 检查项 | 方法 |
|---|--------|------|
| 1 | **L1数据 pre_close 是否正确** | 对比新浪行情API：`curl -s "https://hq.sinajs.cn/list=sz000001"` 和首尔快照API，昨收价是否一致 |
| 2 | **首尔快照API 健康** | `curl http://43.155.197.236:8081/health` |
| 3 | **Mac Docker 是否运行** | `docker ps`，L1 receiver/writer 应在跑 |
| 4 | **首尔seoul-data容器** | `ssh soul "docker ps | grep seoul-data"` |
| 5 | **机器人连通性** | SSH到所有机器确认 |
| 6 | **cron任务状态** | `openclaw cron list`，确认盘中排行榜、采集并推送等任务ok |

### 今日发现的问题（6/3）
- ❌ 首尔L1 `pre_close` 字段错误（和仁科技昨收15.12，实际12.62）→ 涨跌幅全错
- ❌ 新闻早报cron超时（web_search超时）
- ❌ 采集并推送cron超时（model-call-started超时）
- ❌ Mac Docker未启动

---

## 🚨 铁律：休市&周末不推送排行榜！（2026-05-23）

**晓东明令：周末休市期间，不发送任何股市排行榜/行情推送。**
- 盘中实时排行榜只在交易日北京时间 9:30-15:00 运行
- 即使 cron 任务触发，当前是周末或非交易日 → 静默跳过，不发消息
- 🕐 交易日判断依据：A股交易日历（非周末+非节假日）

---

## 🚨 铁律：板块排行不能漏！（2026-05-21）

**晓东明令：排行榜推送必须包含概念板块 TOP10，板块和个股合并一起发，不能分开。**
- 盘中实时排行榜 = 个股(Redis L1) + 板块(首尔Tushare)，二者缺一不可
- 板块数据用本地缓存 `/tmp/sector_cache.txt` 兜底，缓存过期才 SSH 首尔
- 若缓存和 SSH 都失败，也要注明「板块数据暂缺」而不是静默跳过
- 缓存用 launchd 宿主机定时刷新，不依赖 isolated agent

## 股票数据采集系统 (2026-05-14)

### 项目位置
- 代码目录: `~/go/`
- 数据库: `~/go/data/stock_data.duckdb`

### 核心文件
| 文件 | 功能 |
|------|------|
| `采集3duckdb_副本3.py` | PySide6 GUI 采集器主程序 |
| `stock_data_collector.py` | 数据采集核心模块 (v20.8 ST增强版) |
| `run_historical_collection.py` | 米娅写的 headless 采集脚本 |
| `redis_data_receiver1.3.py` | 行情数据接收 (→Redis) |
| `writer_service_optimized.py` | Redis → DuckDB 写入器 |
| `start_all.sh` | 启动 receiver + writer |

### 技术栈
- **Python 3.13** (不能用 3.14，pyexpat 符号缺失)
- **环境变量**: `DYLD_LIBRARY_PATH=/opt/homebrew/opt/expat/lib` (修复 expat 加载)
- **pip 镜像**: `https://pypi.tuna.tsinghua.edu.cn/simple` (清华源，外网慢)
- **数据源**: Tushare Pro API (Token 已嵌入 stock_data_collector.py)
- **数据库**: DuckDB
- **已安装包**: tushare, akshare, duckdb, pandas, numpy (python3.13)

### 数据采集流程
1. 获取股票列表 → `pro.stock_basic()` → 5203 只 A 股
2. 交易日历 → `pro.trade_cal()` → `exp_trade` 表
3. ST 历史 → `stock_st_history` 表
4. 逐股采集 (3 线程并发):
   - `ts.pro_bar()` — 日线 OHLCV
   - `pro.adj_factor()` — 复权因子
   - `pro.daily_basic()` — PE/PB/换手率
5. 前复权计算: `价格 × (当日因子 / 最新因子)`
6. 写入 `stock_prices` 表 (先 DELETE 全表再 INSERT)
7. 采集指数 → `index_prices` 表

### Tushare 关键规则
- `stock_basic`: ≥2000 积分, 50次/分钟, 每次最多 6000 行
- `daily`: 500次/分钟, 每次 6000 条
- `pro_bar`: 通用行情接口，支持均线、复权、换手率等
- `daily_basic`: PE/PB/PS/市值等每日指标
- ts_code 格式: `代码.交易所` (如 `000001.SZ`)
- 交易所: SSE(.SH) / SZSE(.SZ) / BSE(.BJ)

### 优化建议 (待实现)
1. 用 `pro_bar` 的 `factors` 参数替代单独调用 `daily_basic`，每只股票省 1 次 API
2. 增量更新代替全表 DELETE 再 INSERT

### 运行命令
```bash
cd ~/go
export DYLD_LIBRARY_PATH="/opt/homebrew/opt/expat/lib:$DYLD_LIBRARY_PATH"
python3.13 -u run_historical_collection.py
```

---

## 🏗️ 数据架构（2026-05-20 重构）

### 核心决策：Mac为主采集节点，推送到首尔+小五
- **Mac**: 唯一的 Tushare 日线采集节点，运行 `collect_and_push.py`（cron 16:15）
- **首尔 (43.155.197.236)**: 数据接收节点，运行 Docker `seoul-data`（L1实时行情+快照API）
- **上海小五**: 数据接收节点，stockboard看板
- **原因**: Mac直连Tushare更快，采集完增量推送到其他节点
- **采集流程**: `collect_and_push.py` → 1)采集Mac本地 2)增量推首尔 3)增量推小五 4)全量推小表

### L1 实时行情独立
- Mac 本地 Docker 的 Redis receiver + writer 不受影响，继续接收全推行情

## 🚀 head_class_selector.py（头等舱选股）
- 位置: Mac `~/go/head_class_selector.py` + 首尔 `~/go/head_class_selector.py`
- **动态持股逻辑（2026-05-25）**: 创业板指(399006)前10交易日涨幅>6.5% → 多持1天(3→4天)
- 参数: `--index-code 399006` / `--index-lookback-days 10` / `--dynamic-hold-threshold 6.5` / `--base-hold-days 3`
- 输出含「计划持股X天」, JSON含 `dynamic_hold` 字段
- 晓东说需要推送时再调用，不自动推送

---

## 🚨 铁律：服务器安全加固（2026-07-01）

- 首尔（Soul, 43.155.197.236）已加固：关闭 PasswordAuthentication + 安装 fail2ban
- Ubuntu 服务器加固标准流程：`sshd_config` 关密码 → `fail2ban` 防爆破
- 如果新增服务器，第一时间做同样的加固
- 密钥注册到 authorized_keys 是前提，否则关密码后自己进不去

## 🖥️ 服务器清单

| 名称 | IP | 系统 | 角色 |
|------|-----|------|------|
| 首尔 | 43.155.197.236 | Ubuntu | 数据中心, Docker |
| 上海小五 | 111.229.134.97 (SSH别名 xiaowu, ubuntu) | - | 被调度节点, OpenClaw, 模型 deepseek/deepseek-v4-flash (2026-08-02切换) |
| 红牛 | 111.229.0.148 | OpenCloudOS 9.4 | Hermes实例 |
| **金都** | **111.228.36.114** (SSH别名 jindu/金都, root) | **Ubuntu 24.04** | **京东云轻量云（杭州）。2026-11-18 起接管小五全部职能：OpenClaw gateway 18789（systemd `openclaw-gateway`）、巡检 cron、首尔同步、数据推送目标** |
| **Soul** | **43.155.197.236** | **Ubuntu 24.04** | **旧首尔，已升级OpenClaw 2026.5.28，gateway:18789** |
| NAS | 192.168.3.40 | UGREEN-1460 | 绿联NAS，SMB共享 |

### 🔄 小五 → 金都 迁移记录（2026-11-18 完成）

小五（腾讯云轻量 lhins-kuoQ3cci）2026-11-28 到期，续费 600+/年 → **不续费**，职能迁金都。

**金都现状**
- Node 22.22.2（/usr/local/node，软链到 /usr/local/bin）+ OpenClaw 2026.6.1（同小五版本）
- 数据/脚本：`/root/go`（含 stock_data.duckdb，7,762,547 行，max=2026-11-17）、`/root/english_exam_bank`
- 服务：systemd `openclaw-gateway`（已 enable 自启，18789，health ok）
- cron（root）：巡检每 2h、周日 03:00 `systemctl restart openclaw-gateway`、工作日 02:00 `sync_from_seoul.sh`
- 防火墙：ufw 启用，仅放 22 + 18789（原来 ufw 是关的）
- 脚本内路径已从 `/home/ubuntu` 批量改为 `/root`；注意 `sync_from_seoul.sh` 的 **SRC_PATH 必须保持 /home/ubuntu/...**（那是首尔上的路径），只有 DST_PATH 改 /root
- 内存插曲：重启前 Slab 泄漏 2.5GB（kmalloc-2k + skbuff 各 108 万对象，169 天累积），重启后可用内存 874M → 3.3G
- 已停用无关服务：fwupd / ModemManager / multipathd / udisks2 / upower / nscd（京东云 4 个 agent 保留，仅占 38MB）

**Mac 侧改动**
- `~/.ssh/config` 新增 `jindu` 别名（111.228.36.114 root）
- `~/go/collect_and_push.py` 增量与全量推送各加一条 `jindu`（/root/go/data/...），**与小五双推；11-28 后删除 xiaowu 两行**（备份 .bak_20261118）
- 新增 `~/Library/LaunchAgents/com.jindu.tunnel.plist`：18903 → 金都 18789，已加载可用
- `com.xiaowu.tunnel`（18902）等 11-28 停机后 disable 并可删除

**飞书频道（已在 2026-11-18 17:20 完成切换）**
- 小五与金都共用同一飞书 appId `cli_aa86540948b8dcb3`；红牛是另一个 app `cli_aa85bc9a45b99bdf`（不冲突）
- 金都需装插件 `openclaw plugins install @openclaw/feishu`，配置里 `channels.feishu.enabled=true`
- 状态：`openclaw channels status` → Feishu default: enabled, configured, **running**
- 那份 "receive events ... self-build app" 告警在小五上一直也有，属正常提示

**✅ 切换记录（2026-11-18 17:20，比原计划 11-27 提前）**
- 小五网关 `systemctl --user stop + disable`，已 inactive/disabled
- 金都飞书已开启并 running；`plugins.entries.openclaw-feishu` 失效条目已清理
- Mac `com.xiaowu.tunnel.plist` 已 bootout 并改名 `.disabled`；`com.jindu.tunnel`（18903）正常
- 小五服务器仍在线（uptime 184 天），保留 SSH 与 `/home/ubuntu/go/data`，**11-28 到期前继续双推当备份**
- 巡检脚本自检 127.0.0.1:18789 → 现在检测的是金都自己的网关，输出仍自称「小五」

**踩坑记录**
- `openclaw.json` 是严格 schema：加自定义顶层键（如 `_migration`）会导致 `Gateway failed to start: Invalid config`。改配置只能改已存在的字段
- 配置校验失败会连撞 5 次 StartLimitBurst，之后必须 `systemctl reset-failed openclaw-gateway` 才能再启动
- 备份文件：`/root/.openclaw/openclaw.json.bak_20261118`

**命名说明**：巡检脚本仍自称「小五」（agent 人格名保留），实际跑在金都；机器层面叫金都。

### ⏳ 服务器到期台账（2026-11-18 建，待控制台核准）

计费口径：金都 3 年一付；首尔 3 年一付（控制台截图实测）；小五/红牛 1 年一续（晓东口述 2026-11-18）。
到期日按「首次开机日 + 付费周期」推算，续费是按到期日顺延，周年日不变。

| 机器 | 首次开机（服务器实测） | 周期 | 推算到期 | 置信度 |
|------|--------------------|------|---------|--------|
| 首尔 43.155.197.236 | 2026-05-17 21:29:47 | 3 年 | **2028-05-17 21:29:47** | ✅ 控制台截图确认（lhins-ni76chvi） |
| 小五 111.229.134.97 | 2025-11-28 15:58:03 | 1 年 | **2026-11-28 15:58:03** | ✅ 控制台截图确认（lhins-kuoQ3cci，轻量「宝塔Windows面板-7lgu」） |
| 红牛 111.229.0.148 | 2026-05-21（cloud-init 首启） | 1 年 | **2027-05-21** | 中（不在晓东账号，需向机器主人核实） |
| 金都 111.228.36.114 | 2025-09-24（/lost+found） | 3 年 | **2028-09-24** | 中（京东云，3年为晓东口述） |

⚠️ 首尔「自动续费：已关闭」——到期前必须手动续，否则停机。
🚨 小五 2026-11-28 15:58 到期（截图 2026-11-18 确认，剩 10 天）。**决定：不续费**——续费要 600+/年，性价比太低，功能整体迁移到金都，小五留作到期前回退；以后需要再新开一台（2026-11-18 晓东拍板）。
   注：小五磁盘 lost+found 显示 2024-04-26，是宝塔 Windows 镜像自带的时间戳，不能当购机日；实例真实创建时间 2025-11-28。
首尔规格：轻量 2核4G/60G，峰值带宽 50Mbps，月流量 1536GB（2026-11-18 截图实测，早前记的 30Mbps 已过时）。

核验方式：腾讯云控制台 → 云服务器/轻量 → 实例列表看「到期时间」；或用只读 API 密钥 `cvm DescribeInstances` 读 `ExpiredTime`。
提醒计划：到期前 30 天 / 7 天 / 1 天。

### NAS（2026-05-24）
- IP: 192.168.3.40（内网）
- 型号: 绿联 UGREEN-1460
- 用户: bigboy
- 密码: Duo710710
- 共享目录: bigboy_存储空间1（主空间），bigboy_存储空间2，各有_公共空间
- 内网笔记本: 192.168.3.35，用户 xiaodong，PIN码 0099

### 自动备份到 NAS（2026-05-22 设置）
- cron 每天早上 5:00 打包记忆文件 → `bigboy_存储空间1_公共空间/米娅备份/`
- 全量备份: `mia_full_YYYYMMDD.tar.gz`（含 workspace 全部）
- 增量记忆: `mia_memory_YYYYMMDD_HHmm.tar.gz`
- 灾难恢复手册: NAS 上 `米娅备份/灾难恢复.md`
- 备机: maomao (192.168.3.30)，Mac Mini 挂了就去那台启动
- 所以：NAS 信息要记住！备份体系也要记住！不然等于白建

### 毛毛（maomao，2026-05-28 配置，2026-10-21 升级）
- IP: 192.168.3.30（内网备机）
- 系统: Linux x64（6.8.0-100-generic），Node.js **24.22.0**
- 用户: maomao（SSH key 认证，sudo 免密）
- 硬件: **内存 16GB**（两条 Kingston 8GB @1600MT/s，2026-10-21 换装并验证）；磁盘 57G，已用 14G，剩 **41G**（26%）
- OpenClaw: **2026.10.5**（npm 安装，/usr/local/bin/openclaw；2026-10-21 从 6.11 升级，重启后自启正常、health ok）
- 模型: deepseek/deepseek-v4-flash（Flash）
- API Key: sk-159…e259（存于 auth-profiles.json）
- Gateway: local 模式，127.0.0.1:18789
- 角色: 灾难恢复备机，Mac Mini 挂了就切这台
- 记忆: MEMORY.md 与 Mac 同步；2026-12-28 全量覆盖对齐（memory/、notes/、顶层 md，rsync -a --delete 排除 conversations.duckdb），md5 全部一致
- 注意: 无微信插件，无活跃 session

### 红牛（2026-05-21，原名「新服务器」）
- IP: 111.229.0.148（腾讯云国内，不在晓东自己账号下）
- 系统: OpenCloudOS 9.4，用户: root
- 配置: 4核 / 3.6G RAM / 40G SSD
- Python 3.11.6 已自带，未装 Docker/Node.js/Git
- 密码: 6cvhmR9M:%UC+
- 角色: Hermes Agent 网关（systemd user service: hermes-gateway.service）
- 模型: deepseek/deepseek-v4-flash (base_url https://api.deepseek.com/v1, provider openai-api；2026-11-12 确认已从 Schyler GPT-5.5 切换)
- 平台: 飞书 websocket

---

## ⏰ 定时任务清单

| 任务 | 频率 | 说明 |
|------|------|------|
| 新闻早报 | 工作日北京 8:30 | 财经新闻摘要 |
| 盘中实时排行榜 | 工作日北京 10:00-15:00 每小时 | 个股(Redis L1) + 板块(首尔Tushare) TOP10
| Mac数据同步 | 工作日 PDT 03:00 | 从首尔SCP同步 stock_data.duckdb（cron 1cbd68ac，2026-05-24重建）|
| 首尔快照API保活 | 每30分钟 | curl检查:8081/health，卡死自动重启 |
| 对话总结-中午 | 工作日北京 12:00 | 过去24h对话摘要 → DuckDB（不推送微信）|
| 对话总结-午夜 | 工作日北京 0:00 | 过去24h对话摘要 → DuckDB（不推送微信）|
| 对话存档-白天 | 工作日北京 6-22点每2h | 对话存档 → DuckDB（不推送微信）|
| 对话存档-夜间 | 工作日北京 22,2点 | 对话存档 → DuckDB（不推送微信）|
| 每日新闻早报 | 工作日北京 6:00 | 财经新闻推送（仅工作日）|

## 🖨️ 打印机

- **HP Deskjet 3540**：IPP Everywhere，彩色墨空/黑墨20%，加 `-o cupsPrintQuality=High -o print-color-mode=monochrome` 效果好
- **HP DeskJet 2700**：AirPrint发现，已配置

## ⚙️ launchd 股票推送任务

⚠️ 关键认知：不只有 cron！这两个 launchd 任务绕过 OpenClaw，直接从系统层推微信。

| 任务 | 脚本 | 频率 | 已修 |
|------|------|------|------|
| com.stock.push-monitor | ~/go/push_monitor.sh | 3600s(原900s) | 加工作日+时段判断 |
| com.stock.snapshot | ~/go/snapshot_loop.sh | 30s循环 | 周末sleep 3600 |

管理命令：`launchctl load/unload ~/Library/LaunchAgents/com.stock.*.plist`

---

## 头像

- 米娅头像: `~/.openclaw/workspace/mia-avatar.png` (粉色小猫 SVG 转 PNG)
- 微信发图片用 `openclaw message send --media`，不能靠回复里的 MEDIA 标签

---

## OpenClaw Cron 使用技巧

- 用 `openclaw cron add` 创建
- 独立 session (`isolated`) 需要明确指定 `--channel` 和 `--to`
- `--channel last` 在独立任务中无效

---

## L1全推行情数据格式（新供应商）

### TCP 协议
- 4 字节小端长度 + `$` 分隔消息体
- 先发 token 字符串认证

### 字段映射（0-indexed）

| 下标 | 字段 | 说明 |
|------|------|------|
| 0 | 股票代码 | SZ000513 或 SH600xxx 格式 |
| 1 | 股票名称 | |
| 2 | 时间戳 | Unix 秒 |
| 3 | 开盘价 | |
| 4 | 最高价 | |
| 5 | 最低价 | |
| 6 | 最新价 | |
| 7 | 成交量 | 手 |
| 8 | 成交额 | |
| 9-13 | 卖1-5价 | |
| 14-18 | 卖1-5量 | |
| 19-23 | 买1-5价 | |
| 24-28 | 买1-5量 | |
| 29 | 换手率 | |
| 30 | 昨收盘价 | |
| 31 | 涨停价 | |
| 32 | 跌停价 | |

### 增量更新记录
- **2026-01-05**：+内盘[34] +外盘[35]
- **2026-05-18（下周一）**：+量比[33]，内盘→[34]，外盘→[35]

---

## Silent Replies
- 当无话可说时，回复 ONLY: `NO_REPLY`
- ⚠️ 必须是整条消息，不能和其他内容混在一起
- 不能包裹在 markdown 或代码块中

## 🦞 SwarmClaw — Agent 群总控台（2026-06-02）

### 简介
- **SwarmClaw**: 自托管、开源(MIT)、Agent 集群管理工具
- Web UI: `localhost:3456`（Mac 上）
- 已安装: `npm i -g @swarmclawai/swarmclaw`，进程活着但构建卡住

### 功能
- Web UI 仪表盘 + 组织架构图（谁调谁一目了然）
- 任务委派 — agent 间互相派活
- Kanban 看板 — 任务队列/进度
- 定时任务 — agent 调度
- 跨 agent 持久记忆
- 监控 — 心跳、日志

### 节点接入
| 节点 | 能接入吗 | 说明 |
|------|---------|------|
| 🏠 Mac（米娅） | ✅ | OpenClaw 原生支持 |
| 🥤 Soul | ✅ | OpenClaw |
| 🥤 红牛 | ✅ | Hermes Agent（支持列表里有） |
| 🐱 毛毛 | ✅ | OpenClaw |
| 🏰 金都 | ✅ | 装 OpenClaw 就行 |

### 待修
- ❌ `localhost:3456` 报 500，需重新构建
- 解决: `pkill -f "next build"` → `swarmclaw server --build`

---

## ✅ 数据采集脚本已修复（2026-05-30）
- `stock_data_collector.py` 中的 `ts.pro_bar()` 已替换为 `pro.daily()`（股票）和 `pro.index_daily()`（指数）
- 首尔 + Mac 两台都已同步修复
- 已验证 `pro.daily()` 可正常返回数据，不再有遗漏

## 🚨 数据补采教训（2026-05-26）

### 问题记录
- 5/25 `采集并推送` cron 超时 → 只采了427条
- 我手动补数据时踩了两个坑：
  1. `pro.daily()` 只有 OHLCV，**没有 `adj_close` 和 `total_mv`** → 头等舱直接全灭
  2. **股票代码格式不一致**：新数据带 `.SZ` 后缀，老数据不带 → pct_change 全 NaN

### 正确补采步骤
1. 先删不完整的数据：`DELETE FROM stock_prices WHERE date = 'YYYYMMDD'`
2. 插 OHLCV：`pro.daily(trade_date='...')` → 需去掉 `.SZ`/`.SH` 后缀
3. 补 adj_close：`pro.adj_factor(trade_date='...')` → `adj_close = close * adj_factor`
4. 补 total_mv：`pro.daily_basic(trade_date='...')`
5. 股票代码统一格式：**不带后缀**（`300001` 而不是 `300001.SZ`）
6. 日期统一格式：**`YYYYMMDD`** 不带横杠

### 铁律
- ❌ 不用 `pro.daily()` 单独补数据，缺字段
- ✅ 用 `stock_data_collector.py` 的专用接口或完整流程
- ✅ 补数据前先查现有数据的代码和日期格式

## 🚨 铁律：节假日停推送（2026-06-19 重复犯错）
**节假日停推送必须两处都关：**
1. ❌ OpenClaw cron：`openclaw cron list` → disable 所有股票相关任务
2. ❌ launchd：`launchctl unload ~/Library/LaunchAgents/com.stock.*.plist`
3. 开市前再重新 load/启动

## 🚨 铁律：永不碰 Clash/代理进程！（2026-07-15）
- **绝对禁止** spawn 子 agent 或执行任何可能启动第二个 Clash/mihomo 进程的操作
- Clash Verge 只有一个 GUI + 一个 mihomo 内核（verge-mihomo），这是正常的一对
- 不要再手动启动任何 clash/mihomo/verge-mihomo 进程
- 7897 端口只有一个进程在用
- 如果发现代理挂了：**汇报晓东，不要自己修**
- 历史教训：7/15 补采数据时子 agent 的 Tushare API 并发请求打挂了代理，同时出现了两个 mihomo 核心抢 7897 端口导致全网断连

## 🚨 铁律：主会话不做重排查（2026-06-19）
- 排查服务器（SSH/诊断/日志检查）必须 spawn 子 agent，
- 不要在主 session 里直接跑 exec → 输出全灌进上下文，
- 上下文膨胀到 180k+ 后每轮成本暴涨。
- 主 session 保持轻量
- **正面表述（2026-11-29 升级为第一要务）：主 agent 只负责回话，干活全部 spawn 子 agent。见文件开头「第一要务」。**

## 🏛️ MemPalace 记忆分工（2026-06-07 启用）

| 组件 | 角色 |
|------|------|
| MEMORY.md | 🏛️ 宪法——规则/铁律/偏好，session 启动必读 |
| MemPalace | 🔍 搜索引擎——查事实/历史/服务器信息优先用 mempalace 语义搜索 |
| memory/*.md | 📝 原始日志——MemPalace 自动 mine |
| DuckDB | 🗄️ 结构化查询 |

**铁律**：问事实时先查 MemPalace，MEMORY.md 只存核心规则不存琐碎数据。

---

## 📺 首尔 tvbox-relay（2026-10-20 新建）

国内电视盒子（腾讯极光盒子6，192.168.3.25）看影视仓用的中转站，跑在首尔。

- 服务：systemd `tvbox-relay.service`，端口 **8080**（腾讯云控制台已放行）
- 代码：首尔 `~/tvbox-relay/relay.py`（纯 Python 标准库，无依赖）
- 端点：
  - `/gh/<path>` → 反代 raw.githubusercontent.com，并自动清洗配置（注释行/尾逗号/裸换行/中文URL）
  - `/p?u=<url>` → 通用接口反代，JSON 里的 vod_pic 自动改写走 `/img`
  - `/img?u=<url>` → 封面图床反代
  - `/tv.json` 27 个直连 CMS 源（接口+封面全走中转，最稳）
  - `/all.json` 全量合并（❌ 已证明不可用）
  - `/ysc.json` 多仓、`/ok.json` 逐站实测可用
- 预热：首尔 crontab 每 5 分钟 curl 一次 /all.json
- **核心教训**：多个源不能合并成一个单仓——每个源自带不同的 spider jar，合并后只能指定一个 jar，其它 csp_ 源全部失效
- 图床国内普遍被墙：img.lzipic.com / fffgood.com / p.bfvp26.com 直连 000，首尔 200

## ⚙️ Node 版本约束（2026-10-20 升级后）

- **OpenClaw 2026.10.x 要求 Node ≥24.16 <25 或 ≥26.1.0**
- Mac：Node **v26.12.0**（官方 tarball，装在 `/opt/homebrew/lib/nodejs/node-v26.12.0-darwin-arm64`）
  - `/opt/homebrew/bin/node` 和 `/opt/homebrew/opt/node` 都必须指向这个目录（launchd 用 opt 路径）
  - npm 已设 `prefix=/opt/homebrew`
- 毛毛：Node 24.22.0 + OpenClaw 2026.10.5
- ⚠️ **不要用 `brew upgrade node` 做大版本升级**：曾因 brew 升级 ada-url 删掉 libada.3.dylib，导致旧 node dyld 崩溃、gateway 起不来。改用官方 tarball 替换
- macOS 没有 `setsid`；杀 gateway 要按端口精确杀：`lsof -nP -tiTCP:18789 -sTCP:LISTEN | xargs kill`（进程名是 `openclaw`，pgrep 全路径匹配不到）

## 🔍 股票数据排查要点（2026-10-20）

- **快照表 snapshots 是 code 主键 REPLACE，总行数恒为 6656，判断新鲜度必须看 `max(created_at)`，不能看行数**
- 排行榜不涨先查 Mac 上 8 个 launchd 任务的加载状态：`launchctl list | grep com.stock`
  - 正常应有：l1-receiver、writer、snapshot、l1-guardian、healthcheck、push-monitor、ranking-push、daily-collect
- 同步脚本不能设「源文件 N 分钟内更新」门槛，首尔 17:30 才写库，容易永远跳过；按 `max(date)` 比较
- `index_prices` 长期停在 2026-05-26（待处理）

## 📰 爱股票要闻接口（2026-10-22）

- **端点**：`GET https://apis.aigupiao.com/Express/express_list/`（JSON，58KB，约 10 条/次）
- **必须带**：`User-Agent: Mozilla/5.0` + `Referer: https://news.aigupiao.com/`
- **结构**：`data -> "日期-序号" -> {title, data:[{id, content, rec_time, important, stock_code, theme, url, ai_summary}]}`
- 按 `id` 去重；`important == "yes"` 是官方标记的重要条
- 爱股票网页（www/column/news）是 Vue SPA，curl 只能拿到空壳，只有这个 API 能直接拉；需要渲染时才用浏览器
- **晓东明令：不做定时推送**，只在他问的时候拉取（省钱）

## 💰 成本纪律（2026-10-22 定）

- **长会话是最大的成本源**：每轮都要重放全部历史，单次请求 token 会从 25 万涨到 130 万
- 对策：① 会话连续超过 6 小时或超过 120 条消息 → **主动提醒晓东发 `/new`**（每天最多 1 次）② 看日志只取尾部 20 行或按关键词过滤，不整段拉 ③ 少发大截图，必要时只截关键区域
- 心跳：10% 自检 / 5% 找项目 / 5% 问一个问题 / 80% 沉默；23:00–07:00 只报紧急


## 🌐 代理分流定型（2026-12-14 更新，覆盖 12-10 旧版）

- **节点（2026-12-14 实测）**：首尔-Reality 3.0MB/s/84ms（主用）｜HK-CMI-Reality 1.45MB/s/87ms｜HK-Hy2 1.1MB/s｜洛杉矶-VLESS 1.3MB/s/190ms
- **主 Clash**：主代理已切 **首尔-Reality**；分组 `主代理` / `视频出口`(洛杉矶) / `Google出口`(洛杉矶)；25 个分组都含首尔-Reality / HK-CMI-Reality / HK-Hy2
- **四节点订阅**：`http://103.117.138.179:8088/sub-3abf6a8e2caa6c9a.yaml`（含 mlkem 参数，旧地址 hk.yaml 已 404）
- **增强文件（勿改订阅源）**：`profiles/pRev4UcsEWj6.yaml`(proxies) / `rWTZuS9Y8gUX.yaml`(rules) / `ghNJ3ZP8BUS0.yaml`(groups)
- **洛杉矶订阅（旧）**：`http://64.83.14.86:8080/sub-f658435e0e502d5efdf4156fb6312f14a59d5c284275f741.yaml`
- 🔑 香港 root 密码已改为 `Dduo710710`（SSH 端口 41956）；首尔只有密钥登录（`ubuntu@43.155.197.236`，`~/.ssh/tencent_cloud`），无密码
- **首尔 WARP 方案已放弃**：出口 AS13335 被 Google 判风险 IP

## 🔐 Reality 配置三件套（2026-12-14 定稿，详见 notes/clash-配置要点-20261214.md）

- **mihomo 的 reality-opts 必须写 `support-x25519mlkem768: true`**，缺了全部 `REALITY authentication failed`；官方 xray 客户端不带也能连 → 曾因此误判「GFW 封了 Reality」，其实服务器一直好的
- `GEOIP,CN,DIRECT` 必须加 `no-resolve`（不加 wikipedia 首屏 6.1s，加了 0.9s）
- 用 `GEOSITE,cn,DIRECT` 补国内域名；规则越具体越靠前（aisandbox-pa 要写在 googleapis 之前）
- 分流：AI 四域名(gemini/aistudio/generativelanguage/aisandbox-pa)→洛杉矶；YouTube/Google/OpenAI/X/TG→首尔；国内直连
- 定稿配置：`configs/clash-final-20261214.yaml`；四节点订阅 `http://103.117.138.179:8088/sub-3abf6a8e2caa6c9a.yaml`

## 🧠 Google 风控排错铁律（2026-12-10 血泪）

- **验证二维码必须用已登录 Google 的手机 App 扫**；微信/系统相机扫码 = 无效会话 → 「我们无法验证您的信息」
- 这个报错**不代表** IP 被墙、号码被限、账号被封。先查操作路径与客户端，再怀疑 IP
- 数据可证：`brandonhate@yahoo.com` 在换号、换 IP、多次失败之后依然正常可用
- 设备指纹也有份：**Chrome for Testing（Playwright 测试版）绝不能用来登 Google**，一眼被识别

## 📌 判断口径纠正（2026-12-10）

- 不要笼统说「别的 agent 做不到」：WorkBuddy 同样驻留本机、可读本地文件、有技能/记忆/定时。差异在**设计取向**（办公交付 vs 系统运维）与**权限深度**（沙箱 vs sudo/SSH/多机）
- 对比产品时先查官方文档再下结论，别靠印象；今天这件事上我连续判断失误，靠查证才纠正

## 🖥️ 两台 Windows 机器（2026-12-20 打通）<!-- project: path:/Users/jin/.openclaw/workspace -->

- **笔记本**：`ssh notebook`（= `laptop` / `笔记本` 别名）→ jxdon@192.168.3.5，密钥 `~/.ssh/id_ed25519`；Python `D:\Python312`，脚本 `D:\stock`，库 `D:\stock\stock_data.duckdb`；Office 365（O365ProPlusRetail，16.0.20625.20262）2026-12-21 装在 C 盘，登录微软账号激活，ODT 文件在 `C:\ODT`
- **台式机**：`ssh desktop`（= `pc` / `台式机` 别名）→ Administrator@192.168.3.45，同密钥；Win10 19045；Python `D:\Python312`，脚本 `D:\stock`（561 文件），库 `D:\stock\stock_data.duckdb`；Office 365 **必须装 C 盘**（junction 装 D 盘会崩 0xc0000409）
- 两台都**关了睡眠/休眠**（powercfg standby/hibernate timeout 0），台式机还支持 Wake-on-LAN（MAC f4:6d:04:2b:9a:7a）
- 台式机系统代理残留 `127.0.0.1:7897`（无 Clash 在跑）→ 会让 pip/tushare/Office 登录全挂，处理办法：`ProxyEnable` 设为 0
- Windows 上跑 GUI（采集4/头等舱/截图/UI自动化）要用**计划任务 Interactive**（`New-ScheduledTaskPrincipal -LogonType Interactive -RunLevel Highest` + `Start-ScheduledTask`），ssh 直接跑在 session 0 看不到窗口
- PS 脚本中文必须 **UTF-8 带 BOM**（否则 PS 5.1 当 GBK 读 → 语法错误）；批处理用 GBK；传文件用 base64 stdin（scp 的 sftp 子系统在 Windows 上常挂）

## 🔌 台式机关机唤醒（WoL）五关（2026-12-21 打通）<!-- project: path:/Users/jin/.openclaw/workspace -->

- 台式机 = `ssh desktop`（现在 **192.168.3.63**，网口"以太网 2" MAC `F4-6D-04-2B-99-4B`；另一网口 ...9A-7A 未接线）
- 关机唤醒要同时满足：①BIOS `EuP Ready`=关闭（否则关机断网卡电，看网口灯判断）②BIOS `Power On By PCI/PCI-E Devices`=开启（`Power On By RTC` 只是定时开机，无关）③`HiberbootEnabled=0` 关快速启动 ④发对 MAC ⑤驱动带 `WakeFromShutdown`
- 自带 Microsoft 驱动 12.10.16.0 没有 WakeFromShutdown；需 Marvell 88E8056 **11.22.3.9**（NAS 公共空间 `Marvell-88E8056-11.22.3.9-Win7-x64.zip`），装完设 `WakeFromShutdown=1`、`WakeUpModeCap=25`(Magic Packet)
- 降级装旧驱动：`pnputil /install` 不绑定；用 `UpdateDriverForPlugAndPlayDevicesW(..., InstallFlags=1 /*FORCE*/)`（newdev.dll，PS Add-Type）才成
- `powercfg /devicequery wake_armed` 只留目标网卡；其余设备 `powercfg /devicedisablewake` 防误唤醒
- 实测 S5 关机 WoL 56 秒启动、休眠 6 秒；验证硬证据是 Kernel-General 12/13 启动表 + `powercfg /lastwake`
- 重启后 console 停登录屏 → 配 `Winlogon\AutoAdminLogon=1`+DefaultUserName/DefaultPassword 自动进桌面（密码明文存注册表，需留意）

## 📊 创业板选股（头等舱简版，2026-12-28 上线）<!-- project: path:/Users/jin/.openclaw/workspace -->

- 晓东在 NAS(192.168.3.40) 顶层放了 `创业板选股.py`（简版，依赖同目录 `头等舱1.46.py` + `stock_data.duckdb`），已部署到 Mac `~/go/cyb/`：脚本原封不动、venv(Py3.13+duckdb/numpy/pandas/PySide6)、`run.sh`、软链 `stock_data.duckdb` → `~/go/data/stock_data.duckdb`（1.46 用 `APP_DIR/stock_data.duckdb`，靠软链对接，不改代码）
- 定时：automations `a7fd635a-5e0c-4f6a-bac6-94b720cad6e7`，cron `0 19 * * 1-5` Asia/Shanghai，跑 `~/go/cyb/run.sh`，**输出原封打回微信**（不总结不改写）
- 运行细节：必须 `DYLD_LIBRARY_PATH=/opt/homebrew/opt/expat/lib`；系统 pip 被 PEP668 挡，用 venv；输出落 `~/go/cyb/outputs/创业板简选/创业板选股_<行情日>_<时间戳>.txt`
- 报告结构：最后选股 / 回测持仓（止损价、持仓最低价）/ 选股漏斗 / 核对提示（较上日缺行）

### 日线漏行自愈（2026-12-28 上线）
- 问题：16:15 日线采集遇 Tushare `daily` **500次/分钟限频**，5225 只里漏 20~30 只（当天有成交却没入 `stock_prices`），下游选股/回测吃残数据；停牌股缺行属正常
- 方案：`~/go/heal_daily_missing.py` 的 `heal_missing_rows(db_path, date)` 对比上一交易日缺行 → 调 `stock_data_collector._fetch_and_process_stock_hist_ts` 单日补，最多 2 轮；已插进 `collect_and_push.py` 的「1c 日线漏行自愈」（在 1b 指数之后、2/3 推送之前，补回的行会被一起推首尔/金都）；旧版备份 `collect_and_push.py.bak_20261228_1913`
- 实测：删 300192/300740 两行 → 第1轮补回2只、第2轮剩4只停牌(000679/000826/002528/300147)，行数回到 5215

## 🤖 GPT/Codex 订阅接入（2026-12-29 打通）
- 账号：金晓东 Plus（`dgfhjhgfdsfsad804@gmail.com`）→ `codex login` OAuth 完成，`~/.codex/auth.json` plan=plus。
- 关键：**CLI 必须升到 ≥0.180.0**（旧 0.137.0 的模型目录只有 codex-auto-review，报 `model_not_found`）；`npm i -g @openai/codex@latest`。
- 可用模型：gpt-6.3-astra / gpt-6.2-astra / gpt-6.2-sol / gpt-6.1-sol / gpt-6.1-terra / gpt-6-sol / gpt-6-luna / gpt-5.6-luna。
- 必须走代理：`HTTPS_PROXY/HTTP_PROXY/ALL_PROXY=http://127.0.0.1:7897`。
- 封装：`~/.local/bin/gpt "问题"`（默认 gpt-6.2-sol，可 `-m` 换模型）。
- 旧 k12 教师号（evan.ryan@albaschools.org）不可用于 Codex：plan k12 不在白名单，所有模型 model_not_found；网页版可登录（免费版样式，无 Plus 权益）。
