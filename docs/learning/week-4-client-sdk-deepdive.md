# 第四周要点：客户端、SDK、部署与专题深挖

> 本文档是你阅读代码前的概念地图。先读完本文，再按 `LEARNING_PLAN.md` Day 22–28 精读对应文件。
> 目标：理解对外契约、嵌入用法、配置/存储/插件，并选一个专题深入。

## 1. Client 生成与双发射器

### 1.1 SDK Contract IR：单一真源

`CONTEXT.md` "SDK Contract IR" 段：运行时无关的编译表示，保留编码/解码类型投影 + 传输元数据，让独立 SDK 发射器各自选择公开值模型与运行时解释器。**关键纪律**：Promise 与 Effect 发射器**不共享一个物理生成类型包**——IR 才是共同源；这让零 Effect 的 wire 类型与丰富的解码 Effect 类型能独立演进。

`packages/httpapi-codegen/` 是代码生成器。`script/generate.ts` / `packages/client/script` 触发生成。生成产物在 `packages/client/src/generated/`（Promise）与 `src/generated-effect/`（Effect）。**不要手编这两个目录**（`AGENTS.md` 明确）——改完公共 `HttpApi` 后从 `packages/client` 跑 `bun run generate`。

### 1.2 两个发射器的差异

| 维度 | Promise 发射器（root） | Effect 发射器（/effect） |
|------|------------------------|---------------------------|
| 运行时依赖 | 零 Effect | 仅 Effect + Schema + Protocol |
| 类型 | 结构 wire 类型，无 brand | 解码后 Effect-native 值，保留 brand 与 schema 变换 |
| 运行时校验 | 解析响应语法，**不**做结构校验；语法合法但形状不匹配**不**在 SDK 边界检测 | 运行时 schema 解码 |
| 失败 | tagged declared domain failure（结构 wire 值 + 生成 type guard）+ 一个 `ClientError`（infrastructure：transport / unexpected status / unsupported content type / malformed response） | Effect domain/infrastructure 错误划分 |
| 流式方法 | 返回 lazy `AsyncIterable`；迭代开连接，`AbortSignal` 取消，结束迭代关闭请求 | 返回 `Stream` 直接 |
| 构造 | 同步、无网络；需 `baseUrl`，默认 `globalThis.fetch`，接 client headers + per-call header 覆盖 | 需 `baseUrl` + 从 Effect 环境取 `HttpClient.HttpClient`；不安装 fetch |

两个发射器都**不自动重连**：Promise `AsyncIterable` 与 Effect `Stream` 显式失败；消费者刷新并重订阅；durable sequence-based resume 是生成客户端之上的显式组合。

### 1.3 浏览器安全

`@opencode-ai/client`（root）与 `@opencode-ai/client/effect` 必须浏览器安全——通过 import-boundary 测试保障。root 无到 Effect 的运行时路径；`/effect` 只 import Effect / Schema / Protocol。

### 1.4 SSE 与生命周期

- Promise SSE 连接建立 / declared HTTP 失败 / infrastructure 失败都发生在 `AsyncIterable` **迭代期间**（首次 `next()`），而非同步构造方法时。
- 嵌入式请求 scope 必须活到任何流式响应体完成。初始非流式 Session 表面不测这个生命周期边界；Session 与 instance 事件流在加入 embedded client 前必须测。

## 2. SDK Contract IR 与 Embedded OpenCode

### 2.1 sdk-next 的角色

`packages/sdk-next`（最终会接管 `@opencode-ai/sdk` 名称，待 legacy 消费者迁移）。它**单向依赖** Client：SDK 依赖 Client，Client 不依赖 SDK。

`CONTEXT.md` "Embedded OpenCode"：
- 带作用域的进程内宿主，结构上扩展 OpenCode Client，提供 in-memory HTTP 传输 + 同进程能力。
- SDK 执行 Server 装配好的 `HttpRouter` **在内存里**：不开 listener、不做网络 I/O，但保留 Server 路由 / 中间件 / codec / handler / 错误。
- 创建 Embedded OpenCode 是**带作用域的**：关闭拥有 Scope 释放 in-process server 资源、数据库、注册、fiber。
- 暴露 shared client 能力 + embedded-only 能力在**一个对象**上——消费者不通过嵌套 `.client` 属性导航。

### 2.2 网络与嵌入的唯一差异

`CONTEXT.md`："Networked and Embedded OpenCode use the same OpenCode Client and preserve the full HTTP encoding, routing, middleware, and decoding boundary; only the `HttpClient` transport differs." Effect-native 构造器从环境取 `HttpClient.HttpClient`，调用方拥有传输选择（recording / tracing / retries / 测试）。

### 2.3 Embedded 放置的前置设计

稳定客户端 API 前必须解决（`CONTEXT.md` "Before stabilizing"）：
- 在一个数据库上支持多宿主之前，定义 embedded-host 放置。共享 durable Session 存储的宿主也必须共享 process-local Session 执行协调，或各自显式隔离存储。
- 把现有 list 响应信封投影到稳定 client **Page** 形状，分离 initial-query 与 cursor-continuation 输入，**不改** V2 wire 契约。
- 定下稳定消费者命名（`session` vs 当前 beta 的 `sessions`），用显式 codegen 注解。
- 保留 V2 路由路径 / operation IDs / codec / 错误 / 中间件行为 / OpenAPI 输出。

### 2.4 Page 与游标纪律

- `sessions.list(...)` / `sessions.messages(...)` 返回 **Page**：含 `items` + 不透明 `previous`/`next` 游标。embedded 执行**不**定义单独的无界数组 list。
- 游标是带品牌的不透明值，携带 continuation 查询与排序状态。消费者原样传回，**不**检查存储锚或编码字段。
- continuation **只**接它的不透明游标：scope/filter/ordering/page size 由初始查询固定并由游标携带。用别的 Session 的游标无效。
- beta 客户端当前仍保留 `{ data, cursor }` 信封，直到 emitter-level Page 投影实现。

## 3. 插件与 MCP

### 3.1 插件包

- `packages/plugin/`：`@opencode-ai/plugin` 源，定义 `ToolDefinition` / `ToolContext` 等公共类型。
- `packages/opencode/src/plugin/`：opencode 侧插件服务，加载插件、触发 hook（如 `tool.definition`）。
- `packages/core/src/plugin.ts` + `plugin/`：Core 侧插件原语。

### 3.2 插件能做什么

- 提供工具（`registry.ts` 的 `fromPlugin` 把 plugin `tool` map 转 `Tool.Def`）。
- 触发 hook：`plugin.trigger("tool.definition", { toolID }, output)` 让插件改写工具定义。
- 未来：注册 Context Source、message/system/parameter/header transform。`specs/v2/session.md` parity 表把 plugin transform 标 `missing`——V2 插件 hook 与生命周期语义仍待设计。
- `CONTEXT.md`："Plugin-defined context registration and hot-reload lifecycle remain a follow-up built on the same scoped registry seam." 插件 Context Source 要等插件 reload 与 scoped cleanup 语义设计后才暴露。

### 3.3 MCP

`packages/opencode/src/mcp/`：MCP 客户端与 catalog。`registry.ts` 用 `MCP.Service` 暴露的 `mcp.tools()` 做 `Permission.visibleTools` 过滤，用 `mcp.clients()` 做 sanitize。provider-executed MCP 工具结果是 provider-native transcript 事实，不受通用截断。

## 4. 配置与 Agent 定义

### 4.1 配置层级

`packages/opencode/src/config/`：多模块配置，遵循 `AGENTS.md` 的 self-export 模式（`export * as ConfigAgent from "./agent"`）。`packages/core/src/config.ts` + `config/`：Core 配置原语。配置层级（从高到低）大致：用户全局 → 项目 `.opencode/` → 环境变量（`OPENCODE_*`）。

### 4.2 Agent

`packages/core/src/agent.ts` + `packages/opencode/src/agent/`：agent 定义。两个内建 agent（README）：
- **build**：默认，全权限开发 agent。
- **plan**：只读分析 agent，默认拒文件编辑、bash 前问权限。
- **general**：subagent，复杂搜索/多步任务，`@general` 触发。

`packages/opencode/src/session/prompt/*.txt` 是各 provider 的 system prompt 模板（`default.txt`、`build-switch.txt`、`plan.txt`、`plan-mode.txt`、`anthropic.txt`、`gemini.txt`、`gpt.txt`、`codex.txt`、`kimi.txt`、`meta.txt`、`trinity.txt`、`beast.txt`、`copilot-gpt-5.txt` 等）。agent 切换影响 system prompt 与 provider-turn allowance（提升新 input 重置 allowance）。

### 4.3 V1 transform 的歧义

`CONTEXT.md` "Flagged ambiguities"：legacy `experimental.chat.system.transform` 可任意改写 baseline system prompt，但 V2 插件尚无等价 hook。需单独决定：移植它 / 用插件 Context Source 替代动态用途 / 收窄语义。

## 5. 存储与数据迁移

### 5.1 Drizzle schema

- schema 在 `packages/core/src/**/*.sql.ts`（`AGENTS.md`：用 snake_case 字段名，避免重定义列名字符串）。
- 迁移在 `packages/core`，由 core 应用。

### 5.2 关键表

`session_input`（durable admission inbox）、`session_message`（projected history）、context epoch / compaction checkpoint 表、tool output store。`admittedSeq` / `promotedSeq` 是 inbox → history 的状态字段。

### 5.3 effect-sqlite 适配

- `packages/effect-drizzle-sqlite/`：Drizzle + Effect 的 SQLite 适配。
- `packages/effect-sqlite-node/`：Node 侧原生 SQLite（better-sqlite3 / Bun sqlite）。
- `specs/v2/schema-changelog.md`：schema 变更日志。`session.next.*` 事件 schema 实验性、未 ship；早期实验 build 的数据库是 disposable，**非**兼容目标。

## 6. 专题深挖（Day 27 任选其一）

### A. Compaction 策略与 token 压力

精读 `packages/core/src/session/compaction.ts` + `packages/opencode/src/session/compaction.ts` + `overflow.ts`。追踪：
- `Token.estimate(JSON.stringify(value))` 的 token 计数来源（`packages/core/src/util/token.ts`）。
- reserve = `max(output allowance, compaction.buffer)`；默认 `buffer=20_000`、`keep_tokens=8_000`、`tool_output_max_chars=2_000`、summary `output_tokens=4_096`。
- 滚动 summary 模板（`SUMMARY_TEMPLATE`）的 6 段结构。
- 溢出触发的"一次重建、第二次即终止"语义。

### B. Session 中断与恢复

精读 `execution.ts` + `execution/` + `run-coordinator.ts` + `packages/opencode/src/session/retry.ts` + `revert.ts`。重点：
- `interrupt` 置 `stopping=true`、`pendingWake=false`，中断 owner fiber，等清理。
- 中断**保留** durable inbox 行。
- post-crash 恢复被故意延后——理解为什么不能假设 durable 执行身份。
- `run` 与 `wake` 的区别：forced drain vs coalesced wake。

### C. 多 Location / workspace 模型

精读 `packages/core/src/location.ts` + `location-services.ts` + `location-service-map.ts` + `location-mutation.ts` + `packages/server/src/location.ts`。重点：
- Location = 目录 + 可选 workspaceID；省略 workspaceID = 隐式本地放置。
- `LocationServiceMap.get(session.location)` 是 execution 路由的"放置发现"。
- Session 移动清空 Context Epoch，目标 Location 重新初始化 baseline。
- Location-scoped 服务（runner / catalog / 工具 / 权限 / 文件系统）在移动后自然重新解析有效 context。

### D. Desktop / Electron 集成

`packages/desktop`（Electron，包 `packages/app`）+ `packages/web`。重点：desktop 是 web UI 的原生壳；与 TUI 共享 `packages/app` 组件思路但渲染后端不同；desktop 的安装/更新流。

## 7. 总复盘要点（Day 28）

- 不看资料默写完整架构图：CLI → bootstrap → Server → Protocol → Core(Session/Context/Tool) → Storage + Client/SDK + Provider/LLM。
- 用 opencode 自己跑 `@general` 分析本仓库，对照你的理解查漏。
- 更新 `LEARNING_PLAN.md` 勾选项与学习日志。
- 整理"仍需深入"清单作为后续方向。

## 本周术语对照

| 术语 | 含义 |
|------|------|
| OpenCode Client | 从公共 HttpApi 生成的 Promise 与 Effect API |
| SDK Contract IR | 运行时无关的编译表示，单一真源 |
| Embedded OpenCode | 带作用域进程内宿主，复用 Client + in-memory HttpRouter |
| Page | 有界有序结果，含 items + 不透明 previous/next 游标 |
| Location | 目录 + 可选 workspaceID；省略 = 隐式本地放置 |
| PTY Environment | server 在创建 PTY 时应用的主机环境叠加 |