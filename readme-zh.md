# hermes-health

[English](README.md) | **简体中文**

## 关于本 Fork

本仓库 fork 自 [tyleramberry/hermes-health](https://github.com/tyleramberry/hermes-health)
（MIT 许可，作者 Tyler Amberry），创建于 2026-12-06，维护地址为
[jaxwang/hermes-health](https://github.com/jaxwang/hermes-health)。
上游自 1.0.0 发布（2026-11-10，全史仅 2 个提交）后未再更新，因此本 fork
承载了一套个人 Apple Health 管道所需的功能改造：iPhone 快捷指令 → 家用 Mac
上的本服务 → SQLite → Hermes agent 工具。

从本 fork 安装：`hermes plugins install jaxwang/hermes-health`

### 改动 1 —— 平行列载荷格式（`<metric>_times` + `<metric>_values`）

**改了什么。** `/ingest` 端点现在对任意指标额外接受"两列平行文本"格式：
`heart_rate_times` 字段放全部样本的开始时间，`heart_rate_values` 字段放全部
数值，两列各自用换行分隔；服务端按位置把两列 zip 回逐样本记录。原有的
`开始时间 | 数值` 逐行格式完全不动——同一端点两种格式都认。

**为什么改。** 在 iOS 上，把健康样本变成文本行的唯一办法是快捷指令的
"重复每一项"循环，而这个循环慢得离谱：每转一圈都要重新调度整个循环体并
重建合并文本。稀疏指标还扛得住，密集指标直接崩：Apple Watch 在持续运动
状态下心率约每 5 秒采一个点，3 天窗口就有 1,000–3,700+ 个心率样本，循环
要跑 10 分钟以上——或者被 iOS 直接杀掉。（服务端从来不是瓶颈：1,451 行的
推送毫秒级入库。）平行列让快捷指令把"健康数据"变量插入两次——一次取全部
开始时间、一次取全部数值——**完全不跑循环**：整个同步从"几分钟或卡死"
降到几秒。

**使用场景。** 任何从快捷指令推送的高频指标（当下是心率；将来任何密集
样本类型）。低频指标——步数、睡眠、日量类——继续用原逐行格式。

**安全语义。** 两列行数不一致、或只出现其中一列，该指标整批拒绝并在回执
里记 error——不会落半截数据。空列 = 无操作。新增 4 个单元测试覆盖；全套
111 个测试全部通过。

---

# hermes-health

面向 AI agent 的 Apple Health 数据。手机负责推送；你的 agent 负责读取。

HealthKit 是设备本地数据：Mac、服务器或云端都不能直接拉取。因此唯一可行
的形态是 **手机 → 主机 → agent**，本项目就是这条链路的后一半——一个摄取
端点、一个写入时即完成聚合的存储、一套查询工具，以及一个看板。

仅用标准库。无需 pip 安装、无构建步骤、无云账号、无数据库服务器。直接跑
在 macOS 自带的系统 Python（3.9+）上。

```
iPhone ──Shortcuts 或 Health Auto Export──▶ 摄取端点 ──▶ SQLite ──▶ agent 工具
                                          （本仓库）      （本仓库）
```

## 你能得到什么

| 部件 | 作用 |
|---|---|
| `hermes-health serve` | 手机推送的摄取端点。同一 URL 同时接受**快捷指令** JSON 格式与 **Health Auto Export** REST v2 格式。 |
| `hermes-health import-export` | 几秒内流式回填 150 MB 的 `export.xml`。 |
| 存储 | SQLite：原始样本（去重）、小时聚合、日聚合、睡眠区间、运动记录。 |
| Hermes 插件 | 七个工具——`health_summary`、`health_query`、`health_sleep`、`health_workouts`、`health_metrics`、`health_status`、`health_dashboard`——外加 `/health` 命令与 `health-brief` 技能。 |
| `health_mcp.py` | 同样六个只读工具以 stdio MCP 暴露，供 Claude Code、Cursor 或任何会说 MCP 的客户端使用。 |
| `hermes-health widget` | 自包含 HTML 看板：活动圆环、静息心率与 HRV 趋势、睡眠分期、近期运动。 |

## 安装

**作为 Hermes 插件**（获得工具、斜杠命令与技能）：

```bash
hermes plugins install tyleramberry/hermes-health
hermes plugins enable hermes-health
```

**或者只用 CLI**，从 checkout：

```bash
git clone https://github.com/tyleramberry/hermes-health
cd hermes-health
./hermes-health status
```

**或者作为 MCP 服务器**给非 Hermes 客户端（`hermes-health mcp-config` 会打印
已填好路径的配置块）：

```json
{
  "mcpServers": {
    "health": {
      "command": "python3",
      "args": ["/path/to/hermes-health/health_mcp.py"],
      "env": {"HERMES_HEALTH_DB": "/home/you/.hermes-health/health.db"}
    }
  }
}
```

## 把数据送进来

### 最快：免费的快捷指令路径

无需 app、无需 Xcode、无签名、无过期问题。iOS 自带。

1. 在常开的主机上启动接收端：

   ```bash
   hermes-health serve --host 0.0.0.0 --port 8787
   ```

   该端口只放在 VPN 或局域网内——绝不暴露公网。走 Tailscale 时网络本身就是
   鉴权层；否则设置 `HERMES_HEALTH_TOKEN` 并以 `Authorization: Bearer ***
   发送。

2. 在快捷指令里搭一个自动化：读健康数据并 POST JSON：

   - **查找健康样本**——类型 = 步数（每种指标重复一次），按开始日期排序
   - **重复每一项** → 文本行：`开始日期 | 数值`
   - **合并文本**，用换行分隔
   - **获取 URL 内容** → POST `http://<host>:8787/ingest`，请求体 **JSON**，
     每种指标一个字段

   ```json
   {"steps": "2026-11-08T08:00:00-07:00 | 8123",
    "resting_heart_rate": "2026-11-08T06:00:00-07:00 | 52",
    "sleep": "2026-11-07T23:10:00-07:00 | 2026-11-08T06:35:00-07:00 | Core"}
   ```

3. 自动化：快捷指令 → 自动化 → 特定时间 → 每天 → **立即运行**。

端点会返回回执（`{"stored": 4, "duplicates": 0, ...}`），所以快捷指令的最后
一步可以把它显示出来，"同步了没有"在手机上就有答案。

**快捷指令唯一做不到的事：运动记录。** `查找健康样本` 只返回数量与类别
样本；运动记录是另一种 HealthKit 对象。那些请用下面的导出，或 Health Auto
Export 自动化。

### 完整方案：Health Auto Export

付费 app（买断或终身内购，且支持后台同步）。加一个 REST API 自动化指向
`http://<host>:8787/ingest`，用默认的 "REST v2" 载荷——本端点原样理解，
包括运动记录——路径里也不需要 `Heads` 这种 presence。这一侧零配置。

### 回填：你的健康导出

健康 app → 点你的头像 → 导出所有健康数据 → `export.xml`。

```bash
hermes-health import-export ~/Downloads/apple_health_export/apple_health_export/export.xml
```

在 M 系列 Mac 上 360,092 条约 11 秒，重复运行不产生任何变化。它还会从
`ActivitySummary` 读取你的**圆环目标**、从 `Me` 读取你的档案，所以看板对比
的是你的真实目标而不是猜测。

### 向手机要增量

`GET /cursor` 返回每种指标最新的时间戳。让快捷指令先读它，再把
`查找健康样本` 过滤到该时间之后的窗口。

## 查询

```bash
hermes-health status                       # 存储里有什么、有多新鲜
hermes-health brief --days 7               # 纯文本简报，不调用模型
hermes-health summary --days 7 --json
hermes-health query resting_heart_rate --days 30
hermes-health sleep --days 14
hermes-health workouts --days 30
hermes-health widget --out /tmp/health.html
```

指标名故意做得宽松：`steps`、`Steps`、`step_count` 和
`HKQuantityTypeIdentifierStepCount` 都解析到同一序列，所以无论是三种来源
里的哪一种填充了存储都不影响。

**聚合发生在写入时、按指标区分**，因为把心率求和是没有意义的：

| 规则 | 指标 | 日值 |
|---|---|---|
| `sum` | 步数、活动/静息能量、距离、锻炼/站立分钟、爬楼数 | 当日总和 |
| `avg` | 心率、静息心率、HRV、血氧、呼吸频率、腕温 | 当日样本均值 |
| `last` | 体重、VO₂ max、身高、步行稳定性 | 当日最后一次读数 |
| `max`/`min` | 水下深度 | 当日极值 |

拼写不精确或未知的指标不会被丢弃：无法识别的名字会得到一个 slug，并根据
单位猜一个聚合规则，所以 Apple 明年新增的指标照样能落库。

## 存储结构

```
samples_raw     每个不同样本一行；主键 (metric, ts, source)
                → 重复发送同一窗口不会二次入库
samples_hourly  按指标/来源/小时聚合，从原始数据重建
daily           按指标/来源/本地日聚合，从小时聚合重建
sleep           睡眠分析区间（开始、结束、分期）
workouts        时长、能量、距离、心率
ingest_log      每次推送一行："手机上次什么时候推的"查询
meta            schema 版本、时区、圆环目标、档案
```

原始行在 `raw_keep_days`（默认 120 天）后被清理；小时与日聚合保留全部
历史，所以一年的数据也只有几 MB，而近期的重发依然精确一次。到达某个已被
清理小时的样本会作为增量合并进去，而不是重建该小时——因此迟到的数据永远
不会抹掉聚合历史。

日归属使用手机发送的每个**样本自带的 UTC 偏移**（手机认为的那天是哪天），
缺省时用配置的时区（`HERMES_HEALTH_TZ`，否则主机时区）。

## 配置

全部是设置（插件配置）、环境变量或标志——按此优先级。

| 设置 | 环境变量 | 默认 |
|---|---|---|
| `db_path` | `HERMES_HEALTH_DB` | `~/.hermes-health/health.db` |
| `timezone` | `HERMES_HEALTH_TZ` | 主机时区 |
| `ingest_host` | `HERMES_HEALTH_HOST` | `127.0.0.1` |
| `ingest_port` | `HERMES_HEALTH_PORT` | `8787` |
| `ingest_token` | `HERMES_HEALTH_TOKEN` | 无（网络即鉴权层） |
| `raw_keep_days` | — | `120` |

## HTTP API

| 方法 | 路径 | 用途 |
|---|---|---|
| POST | `/ingest`（另有 `/ingest/shortcuts`、`/ingest/hae`） | 两种载荷格式；返回回执 |
| GET | `/health`、`/status` | 计数、数据范围、最近推送、新鲜度 |
| GET | `/cursor[?metrics=steps,hrv]` | 每种指标最新时间戳，用于增量发送 |
| GET | `/metrics` | 指标目录：单位与聚合规则 |
| GET | `/summary?days=7[&end=YYYY-MM-DD]` | 圆环、睡眠、心脏、运动、变化 |
| GET | `/query?metric=steps&days=30` | 单指标日序列与趋势 |
| GET | `/sleep?days=14`、`/workouts?days=30` | 睡眠夜、运动场次 |
| GET | `/dashboard?days=7` | HTML 看板 |

## 让它常驻运行

把接收端作为后台服务运行，注销与重启都不掉：

```bash
hermes-health serve --host 100.x.y.z --port 8787   # 绑定 VPN 地址
```

模板见 `deploy/launchd.plist`（macOS）与 `deploy/hermes-health.service`
（systemd）。两者都调用 `healthd.py`，它只需要系统 Python。

## 测试

```bash
python3 -m unittest discover -v
```

107 个测试，无测试依赖，包含真实 HTTP 往返、子进程里真实的 stdio MCP 握手，
以及端到端解析一份合成健康导出。

## 需要知道的限制

- **运动记录需要导出或 Health Auto Export。** 快捷指令读不到。
- **快捷指令路径要求手机解锁。** 它不是后台同步；挑你真正在用设备的时间段。
- **`查找健康样本` 在超大时间范围可能超时。** 尽量按天分组。
- **睡眠分期名是本地化的。** 解析器按子串匹配，所以非英文手机也能用，但
  全新措辞需要在 `metrics.sleep_stage` 里加一个 token。
- **没有运动路由、没有逐秒原始序列。** 两者都是有意为之：这个存储回答的是
  "我的趋势如何"，不是"重放我的周二"。

## 许可

MIT —— 见 `LICENSE`。
