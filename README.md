# yunqiagent

> 整合 Hermes / Pi Agent / Cloud Code / OpenClaw / DSH 五家精华的 AI Agent，
> 通过 OneBot11 / QQ 官方机器人 / OpenAI 兼容 HTTP API 接入，日常在 TUI / REPL 使用。
> 完整规格见 [`SPEC.md`](./SPEC.md)，后续演进与接手指南见 [`docs/后续计划.md`](./docs/后续计划.md)。

## 三条硬性约束

1. **KV-cache 前缀字节级固定** —— 时间戳/UUID/随机数/记忆/工具状态禁入固定区，记忆只能追加。
2. **心跳非阻塞** —— 独立 tokio task + mpsc 投递回主循环，有消息在处理则排队不插队。
3. **备份后台慢速** —— 危险操作执行前入低优先级后台备份队列，6 小时窗口内完成即可。

## 实现进度

| 阶段 | 内容 | 状态 |
|---|---|---|
| 一 | workspace 骨架 + yq-db + yq-memory 读写 + yq-cli REPL | ✅ |
| 二 | yq-core 五工具 + yq-tui 流式 + KV-cache 前缀验证 | ✅ |
| 三 | yq-heartbeat + yq-onebot + yq-qq + 备份队列 | ✅ |
| 四 | yq-plugin（双轨）+ yq-llm（真实模型）+ RRF 混合检索 | ✅ |
| 五 | 可观测性 + 性能调优 | ✅ 内存监控 + `/metrics` + 三组微基准 |
| 追加 | **yq-qqofficial**（QQ 开放平台官方机器人接入） | ✅ |
| 追加 | **HTTP API（`serve-api`）**（OpenAI 兼容流式 SSE / 多 Key 鉴权 / 多轮 / 断连取消） | ✅ 协议补强（usage/tool_calls/长历史/错误码）已完成 |
| 追加 | **yq-mcp**（stdio / HTTP JSON-RPC，工具只注入动态区） | ✅ |
| 追加 | 记忆向量化与中文检索（`/v1/embeddings` + `chinese_zh` 迁移 + 回填命令） | ✅ |
| 追加 | 审计回滚 `yunqiagent rollback <op_id>` + 记忆冲突提醒 | ✅ |

**当前状态（2026-12-05 复核）：** 全 workspace（18 个 crate）编译通过；新增单测覆盖 OpenAI 协议补强、MCP 分帧/命名、记忆冲突判定、插件热重载与回滚脚本构造。`serve-api` 真实上游首帧仍依赖有效 API Key（mc99 当前 401），验收脚本见 `scripts/bench_api.py`。

## 环境要求

- Rust ≥ 1.85（edition 2024）
- PostgreSQL 16 + pgvector（推荐 `pgvector/pgvector:pg16` 镜像）
- 目标平台：aarch64（树莓派 4B / 4GB）

## 目录结构

```
yunqiagent/
├── Cargo.toml                 # workspace 根
├── .cargo/config.toml         # musl 链接器配置
├── docker-compose.yml         # PostgreSQL 16 + pgvector + 树莓派调优
├── systemd/
│   ├── yunqiagent.service     # QQ 服务单元（MemoryMax=150M）
│   └── yunqiagent-api.service # OpenAI 兼容 API 单元（独立 MemoryMax=150M）
├── scripts/
│   ├── bench_api.py           # 首帧延迟 / 并发压测（P0）
│   ├── stress_distributed.sh  # 分布式并发 / 长任务 / 崩溃恢复（P0-4）
│   └── perf_report.sh         # 微基准 + RSS 报告（P1-4）
├── docs/
│   └── 后续计划.md             # 项目现状、P0/P1/P2 清单、接手建议与两周里程碑
├── 修复说明.md                # 历史修复清单与验收证据
├── crates/
│   ├── yq-core/               # Agent 核心：五工具 + KV-cache 前缀组装 + persona + 备份队列
│   │   └── tests/cache_prefix_stability.rs
│   ├── yq-db/                 # sqlx 连接池 + 迁移（001~014）
│   ├── yq-memory/             # 分层记忆 + RRF 混合检索（search.rs）
│   ├── yq-llm/                # 模型层：OpenAI 兼容 + 流式 SSE + KV-cache 友好组装 + fallback
│   ├── yq-heartbeat/          # 非阻塞心跳调度
│   ├── yq-onebot/             # OneBot11 协议层（正向 + 反向 WS）
│   ├── yq-qqofficial/         # QQ 开放平台官方机器人（Access Token + WS 网关 + REST）
│   ├── yq-qq/                 # QQ 业务层（触发判定 / 路由 / 分片）
│   ├── yq-plugin/             # 插件宿主（WASM feature + 外部进程轨 + 热重载）
│   ├── yq-mcp/                # MCP 客户端（stdio / HTTP JSON-RPC，动态区注入）
│   ├── yq-tui/                # ratatui 全屏界面
│   ├── yq-distributed/        # 分布式任务/Worker/Provider 协议定义
│   ├── yq-master/             # 分布式 Master 控制面（Tailnet WS + 租约调度）
│   ├── yq-worker/             # 轻量级本地 Worker（执行器探测与任务拉取）
│   ├── yq-hub/                # Unified Agent Hub（本机直管外部执行器调度）
│   ├── yq-usage/              # Usage Center（用量流水、配额快照与采集）
│   ├── yq-life/               # Life Loop（心迹：定时唤醒探索与分享门禁）
│   └── yq-cli/                # 主二进制（migrate/repl/tui/serve/serve-official/serve-api/hub/life/usage/mem/config）
└── .env.example
```

## 快速开始

### 1. 启动数据库

```bash
docker compose up -d
docker exec yunqiagent-pg pg_isready -U yunqi -d yunqiagent
```

### 2. 生成配置（**配置与代码分离**）

配置与密钥住在 `~/.yunqiagent/config.toml`（权限 600），**绝不进项目目录**。

```bash
yunqiagent config --init     # 生成模板
yunqiagent config            # 查看当前生效配置（密钥遮蔽显示）
```

然后编辑该文件填入 `[llm].api_key`。

### 3. 构建

```bash
cargo build --workspace
# 树莓派系统盘紧张时，把目标目录放到大容量盘：
export CARGO_TARGET_DIR=/mnt/kingston-data/yunqiagent-target
```

### 4. 运行

```bash
yunqiagent migrate           # 数据库迁移
yunqiagent repl              # 交互式对话（真实模型）
yunqiagent tui               # 全屏 TUI
yunqiagent serve             # QQ 服务（OneBot11 + 心跳）
yunqiagent serve-official    # QQ 官方机器人服务
yunqiagent serve-api         # OpenAI 兼容流式 HTTP API（默认 127.0.0.1:18900）
yunqiagent mem list          # 记忆列表
yunqiagent config            # 查看生效配置（密钥遮蔽）
```

**KV-cache 诊断**：

```bash
yunqiagent --debug-cache-prefix repl
# [cache-prefix] 固定区字节长度: 5146
# [cache-prefix] SHA256=161522eb90f6fe64f4b79c4bb9bf22c91fe2fba06c491f5534f4b1ef4b4c904d
```

## 部署（systemd）

```bash
# 首次部署需要 sudo，请自行执行：
sudo install -m 755 target/release/yunqiagent /usr/local/bin/yunqiagent
sudo cp systemd/yunqiagent.service systemd/yunqiagent-api.service /etc/systemd/system/
sudo install -d -m 700 /etc/yunqiagent
sudo sh -c 'echo "YQ_API_TOKEN=<local-secret>" > /etc/yunqiagent/api.env'
sudo chmod 600 /etc/yunqiagent/api.env
sudo systemctl daemon-reload
sudo systemctl enable --now yunqiagent yunqiagent-api
journalctl -u yunqiagent -u yunqiagent-api -f
```

## 关键设计

### KV-cache 前缀固定（省钱核心）

OpenAI 兼容 provider 的 prompt 缓存以 **messages 数组的最长公共前缀**为复用单位。
因此组装遵循：

```text
messages[0]   = system(固定区全文)   ← 字节级固定 → 缓存必然命中
messages[1..] = 动态区（记忆 / 历史 / 当前消息）  ← 随便变，不影响缓存
```

实现纪律：

- 工具定义的 `input_schema` 用 `&'static str` 字面量，**绝不**经 `serde_json::Value` 序列化
- 进前缀的结构集合一律 `Vec` / `BTreeMap`，**禁 `HashMap`**（迭代顺序不确定）
- `prefix_sha256` **直接取用** `StaticPrefix` 存储值，绝不从拼接串反推
- 插件工具**不进固定区**（数量随插件变化），只在动态区注入

**实测数据**（2026-10-05）：

| 场景 | 固定区字节 | SHA256 |
|---|---|---|
| 第 1 轮对话 | 2731 | `659d77cb…a24d4` |
| 第 2 轮对话（不同内容） | 2731 | `659d77cb…a24d4` |
| 改 persona 后 | 2770 | `793ac003…483b451` |
| 恢复 persona 后 | 2731 | `659d77cb…a24d4` |

### 工具调用协议

模型按固定区声明的格式输出文本块：

```text
<tool_call>{"tool":"read","arguments":{"path":"/tmp/x"}}</tool_call>
```

工具结果以 **user 角色**文本回传（`[TOOL_RESULT ...]`），而非 `role=tool` ——
因为文本协议没有 OpenAI 的结构化 `tool_call_id` 配对，用 user 角色承载是通行做法，
且同样只进动态区。

**两种格式都认**：除上表的文本协议外，解析器还兼容 DeepSeek 原生的 DSML 格式
（模型偶尔会"说漏嘴"用它）—— 标记分隔符是全角竖线 U+FF5C 或半角 `|` 均支持。

**迭代预算**：单轮对话最多 **80 次**「调用模型 → 执行工具」循环，
用 `YQ_MAX_ITERATIONS` 环境变量可调。模型给出最终答复会提前结束，不会跑满。

### 解析容错（实战踩坑换来的）

- **JSON 裸换行**：模型写多行代码时会在 JSON 字符串里输出真实换行（非法 JSON）。
  解析器会自动把字符串内的裸控制字符转义后重试 —— 否则会表现为"小文件能写、大文件全废"。
- **失败即反馈**：检测到回复含 `<tool_call>` 标签但解析为空时，会把格式错误回灌给模型
  请其重试，而不是静默丢弃（静默丢弃会让模型误以为任务已完成）。

### 插件系统双轨

| 轨道 | 运行方式 | 安全等级 | 默认 |
|---|---|---|---|
| WASM 轨 | wasmtime + WASI 沙箱 | 高（能力校验 + 沙箱） | 关闭（`--features wasm`） |
| 外部进程轨 | stdio / JSON-RPC | 低（进程级权限） | **开启** |

> ⚠️ **安全警告**：外部进程轨的权限是**进程级**的。插件自身直接发起的 syscall
> **无法**被宿主 Rust 侧拦截 —— 能力校验只能约束宿主代为执行的操作。
> **只运行你信任的插件**；需要强隔离时用 WASM 轨。

启用了 WASM 轨时：

```bash
cargo build -p yq-plugin --features wasm
```

### QQ 接入：两条并列路径

| | OneBot11（`yq-onebot`） | **官方平台**（`yq-qqofficial`） |
|---|---|---|
| 对端 | 第三方客户端（NapCat 等） | 腾讯官方服务端 |
| 需要 QQ 客户端 | 是 | **否** |
| 鉴权 | Token / 无 | Access Token（2h，自动续期） |
| 启动命令 | `yunqiagent serve` | `yunqiagent serve-official` |

**官方机器人用法**：

```toml
# ~/.yunqiagent/config.toml
[qq_official]
app_id = "你的AppID"
client_secret = "你的ClientSecret"   # 不是已废弃的 Token
sandbox = false
```

```bash
yunqiagent serve-official --probe   # 只验连通性：token + 身份 + 网关地址
yunqiagent serve-official           # 正式服务
```

实现要点（踩坑换来的）：

- **Token 必须是 `QQBot {access_token}`** —— 不是 `Bearer`，也不是已废弃的 `Bot {appid}.{token}`
- **群聊 intent 是 `1 << 25`**（=`33554432`），不是频道用的那些位
- **`group_openid` 不是 QQ 群号** —— 只能从消息事件里拿，无法用群号反查
- **关闭码 4009 必须重新 Identify**，不能 Resume（会话已失效）
- **@ 判定用 `mentions[].bot`**，不要用 `<@` 字符串匹配（@ 普通用户也会产生 `<@xxx>`）
- ⚠️ **同一 AppID 只能有一个 WebSocket 连接** —— 与 Hermes 网关共用同一 bot 会互相抢事件

### HTTP API（`serve-api`）

面向 Hermes Chat 等本地前端暴露 **OpenAI 兼容流式 HTTP API**（实现位于 [`crates/yq-cli/src/api.rs`](./crates/yq-cli/src/api.rs)），复用 `yq-llm` + `Agent` 的完整流式管线、KV-cache 固定前缀与记忆注入能力。

**启动命令与默认监听**：

```bash
# 默认监听 127.0.0.1:18900（本地免密）
yunqiagent serve-api

# 指定监听地址与 Bearer 鉴权令牌（也支持环境变量 YQ_API_BIND / YQ_API_TOKEN）
yunqiagent serve-api --bind 127.0.0.1:18900 --token "your-local-token"

# 附带打印 KV-cache 固定区前缀 SHA256
yunqiagent --debug-cache-prefix serve-api
```

**端点与事件格式**：

| 端点 | 鉴权 | 说明 |
|---|---|---|
| `GET /health` | 无 | 健康检查，返回 `ok`、`service`、`model`、`db_connected` |
| `GET /v1/models` | Bearer（若配置） | 返回 OpenAI 模型列表，固定包含 `"yunqiagent"` 及当前主模型与 `fallback` 模型 |
| `POST /v1/chat/completions` | Bearer（若配置） | 支持 `stream: true`（SSE）与 `stream: false`（JSON）；`model` 别名 `yunqiagent`/`yunqi`/`default`/`auto`/`hermes-agent` 映射主模型 |
| `GET /metrics` | 无 | Prometheus 文本指标（请求数 / 活跃并发 / 首帧累计 / Token 用量，不含内容与密钥） |

- **SSE 流式事件（`stream: true`）**：
  - 响应头附带 `Cache-Control: no-cache, no-transform` 与 `X-Accel-Buffering: no`，每 15 秒发送一次 keep-alive 帧
  - 首帧含 `choices[0].delta.role = "assistant"`
  - 思考过程实时逐片透传为 `choices[0].delta.reasoning_content`（工具执行进度摘要同样通过 `delta.reasoning_content` 推送）
  - 正文实时逐片透传为 `choices[0].delta.content`
  - 结束帧含 `choices[0].finish_reason = "stop"`；仅当请求带 `stream_options.include_usage=true` 时，额外发送一帧 `choices: []` 的 `usage`，随后 `data: [DONE]`
  - **首个字节前失败直接返回 HTTP 错误码**（如上游 401 → `502 upstream_error`），不会先回 200 再塞 SSE 错误帧；流中途失败仍以 OpenAI 风格错误帧 + `[DONE]` 收尾
- **非流式响应（`stream: false` 或缺省）**：返回标准 `chat.completion` JSON，`choices[0].message` 含 `content`、可选 `reasoning_content` 与原生 `tool_calls` 历史回传，并附带 `usage`。
- **长历史保护**：按 `YQ_API_MAX_CONTEXT_TOKENS`（默认 32768）预算从最旧一端裁剪，并自动丢弃失去配对的孤儿 `tool` 结果，避免上游 400。

**鉴权、多轮与断连取消**：

- **鉴权与 CORS**：配置 `--token` 或 `YQ_API_TOKEN` 后，`/v1/*` 强制校验 `Authorization: Bearer <token>`（缺失或错误返回 `401 invalid_api_key`）；多 Key 模式见下方 `[api]` 配置。**监听非回环地址且未配置任何令牌会直接拒绝启动**。全端点启用 CORS（`Access-Control-Allow-Origin: *`，允许 `GET, POST, OPTIONS` 与 `Authorization, Content-Type`）。
- **多 Key 与限流**（`~/.yunqiagent/config.toml`）：

```toml
[api]
requests_per_minute = 120          # 全局兜底（0 = 不限）

[[api.keys]]
key = "sk-hermes-local"
name = "hermes"                    # 用量归因名
requests_per_minute = 60           # 覆盖全局

[[api.keys]]
key = "sk-openclaw-local"
name = "openclaw"
```

  Key 可用 `Authorization: Bearer ...` 或 `X-API-Key: ...` 传递；超限返回 `429 rate_limit_exceeded`，用量流水记为 `api:<name>:<completion_id>`。
- **多轮 `messages`**：支持 `system` / `developer`（追加至动态区客户端指令，不污染固定前缀）、`user`、`assistant`、`tool`（保留 `tool_call_id`）及 OpenAI 内容数组中的 `text` 项；取最后一条非空 `user` 消息为本轮输入，其余作为历史上下文（`history_window >= 40`）。
- **并发与降级**：最多 16 并发请求（超限返回 `429 rate_limit_exceeded`）；启动时 PostgreSQL 连接超时 2s 自动降级无库模式继续运行；单轮记忆检索限时 300ms，超时自动跳过以保障首帧速度。
- **断连取消**：SSE 流绑定 `StopOnDrop` 守卫，客户端提前断连（Drop 响应流）时自动触发 `StopSignal`，立即中止上游 LLM 请求与工具循环并释放并发许可。

**验收脚本**（部署机上执行，真实上游首帧仍受 API Key 阻塞）：

```bash
# 流式首帧 p95 < 3000ms（默认 50 次）
YQ_API_TOKEN=local-secret python3 scripts/bench_api.py first-token --n 50
# 16 并发 × 200 次：只允许 200 / 429，不允许 5xx
YQ_API_TOKEN=local-secret python3 scripts/bench_api.py concurrency --n 200 --parallel 16
```

单测覆盖：`stream_options.include_usage`、`assistant.tool_calls` 历史回传、长历史裁剪与孤儿 tool 结果清理、首字节前失败返回 502、并发限流 429、非法 JSON 4xx。

> 本机已通过模拟上游端到端（首帧 `reasoning_content` ≈ 24ms、`content` ≈ 374ms）与上述错误语义测试；mc99 配置的 `api2.cxnnn.cn` 仍返回 401，真实首帧需换有效 Key 后复测。

### 记忆系统

四层结构：`user`（身份）/ `env`（工作）/ `skill`（程序）/ `session_summary`（归档）。
检索为 **RRF 三路融合**（向量 HNSW + 全文 tsvector + 时间衰减×importance），
`score = Σ weight_i / (k + rank_i)`，`k = 60`。

**中文检索与向量写入**（012 迁移 + `[llm]` 配置）：

- `memories.fts` 已切到 `chinese_zh`：装了 zhparser 就用中文分词，没装则自动
  `COPY = simple`（行为与旧版一致，迁移不会失败）。
- 配置 `embedding_model` 后，`memory add/replace` 会同步调用 `/v1/embeddings`
  写入 `vector(1024)`；调用失败只告警并写 NULL，不阻塞记忆写入。
- 存量记忆回填：`yunqiagent mem backfill-embeddings --batch 32`。

```toml
[llm]
embedding_model = "text-embedding-3-small"
# 可选：独立网关/密钥
# embedding_base_url = "https://api.openai.com/v1"
# embedding_api_key = "sk-..."
```

**记忆冲突**：`insert_checked` 会先做归一化去重；发现「高度相似但否定极性相反」
时不再覆盖，而是写入 `memory_conflicts`（pending），心跳清单会置顶提醒，
`yunqiagent mem conflicts` 可查看。

### MCP 外部工具（`yq-mcp`）

```toml
# ~/.yunqiagent/mcp_servers.toml
[[servers]]
name = "fs"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]

[[servers]]
name = "remote"
transport = "http"
url = "http://127.0.0.1:8080/mcp"
```

```bash
yunqiagent mcp list          # 连接并列出发现到的工具
yunqiagent mcp list --json   # 脚本消费
```

工具以 `mcp_<server>_<tool>` 命名；定义**只进动态区**（并补充到请求顶层
`tools` 数组），固定区前缀字节不变。调用超时默认 30s，stdio 子进程随客户端释放自动 kill。

### 审计回滚

危险操作（write/edit/bash）的审计现在持久化 `op_id` 与真实还原路径：

```bash
yunqiagent rollback write-20261205123045123
yunqiagent rollback 42            # 兼容 op_audit 自增 id
```

还原前会把当前目标改名为 `*.pre-rollback-<时间戳>` 保留安全副本；
新建文件的回滚同样是「移走」而不是直接删除。

## 数据库 Schema

| 表 | 用途 |
|---|---|
| `memories` | 分层记忆（分区表，含 vector(1024) + HNSW + tsvector + GIN） |
| `sessions` | 原始会话归档 |
| `memory_conflicts` | 记忆冲突待确认 |
| `heartbeat_log` | 心跳执行日志 |
| `op_audit` | 危险操作审计 + 备份记录 |

## 测试

```bash
cargo test --workspace
```

覆盖要点：KV-cache 前缀稳定性（多轮一致 + 反证）、五工具注册顺序、
QQ 触发判定与 200 字分片、RRF 打分与时间衰减、插件清单校验与能力越权拦截、
Agent 工具调用解析、配置回退。

## 许可

商用需授权，其余自由（建议 BSL 1.1 或自定义，待定）。
