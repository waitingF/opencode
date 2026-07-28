# OpenCode 核心架构 30 天学习计划

> 目标：在一个月内系统性掌握 opencode 的核心架构和必要实现细节。
> 节奏：每天约 1.5–2 小时，共 28 天 + Day 0 准备。
> 所有文件路径均为仓库真实位置，可直接跳转。

## 进度总览

| 阶段 | 天数 | 状态 | 要点文档（先读再读代码） |
|------|------|------|--------------------------|
| 前置准备 | Day 0 | ⬜ 未开始 | 本文件 Day 0 段 |
| 第一周：宏观架构与入口链路 | Day 1–7 | ⬜ 未开始 | [`docs/learning/week-1-overview.md`](docs/learning/week-1-overview.md) |
| 第二周：Session 核心与 V2 运行时 | Day 8–14 | ⬜ 未开始 | [`docs/learning/week-2-session-runtime.md`](docs/learning/week-2-session-runtime.md) |
| 第三周：System Context、工具、Provider | Day 15–21 | ⬜ 未开始 | [`docs/learning/week-3-context-tools-providers.md`](docs/learning/week-3-context-tools-providers.md) |
| 第四周：客户端、SDK、部署与专题深挖 | Day 22–28 | ⬜ 未开始 | [`docs/learning/week-4-client-sdk-deepdive.md`](docs/learning/week-4-client-sdk-deepdive.md) |

图例：⬜ 未开始 / 🟡 进行中 / ✅ 已完成

> **学习方法**：每天先读当周要点文档对应小节，再精读代码；要点文档索引见 [`docs/learning/README.md`](docs/learning/README.md)。

---

## Day 0 — 前置准备

- [ ] 安装 Bun 1.3+，在仓库根目录执行 `bun install`
- [ ] 能成功运行 `bun dev`（在 `packages/opencode` 下）
- [ ] 通读 `README.md`
- [ ] 通读 `CONTRIBUTING.md`
- [ ] 通读 `AGENTS.md`（根目录，含风格指南与 V2 Session Core 约束）
- [ ] **通读 `CONTEXT.md`**（最重要——运行时领域语言词典）
- [ ] 浏览 `packages/` 32 个子目录，记住大致用途
- [ ] 记住核心依赖方向：
  - `Schema ← Core / Protocol ← Server`
  - `Client ← Schema / Protocol`
  - `sdk-next ← Client / Core / Server`

**产出**：本地 dev 环境可用；能口述依赖方向。

---

## 第一周：宏观架构与入口链路

> 目标：搞清"一次 `opencode` 启动到能对话"经历了什么。

### Day 1 — 包结构与依赖图

- [ ] 读根 `package.json`、`turbo.json`
- [ ] 读 `packages/opencode/package.json`
- [ ] 读 `packages/core/package.json`
- [ ] 读 `packages/protocol/package.json`
- [ ] 读 `packages/server/package.json`
- [ ] 读 `packages/client/package.json`
- [ ] 画一张包间依赖草图

**产出**：一张 32 包的依赖关系简图。

### Day 2 — CLI 入口与命令分发

- [ ] `packages/opencode/src/index.ts`
- [ ] `packages/opencode/src/node.ts`
- [ ] `packages/opencode/src/cli/bootstrap.ts`
- [ ] `packages/opencode/src/cli/cmd/cmd.ts`
- [ ] `packages/opencode/src/cli/cmd/serve.ts`
- [ ] `packages/opencode/src/cli/cmd/tui.ts`
- [ ] `packages/opencode/src/cli/cmd/run.ts`

**产出**：能描述 CLI 参数到子命令的派发路径。

### Day 3 — TUI 与 SolidJS 渲染

- [ ] `packages/opencode/src/cli/cmd/tui/` 目录全览
- [ ] `packages/tui/package.json` 与入口
- [ ] `packages/ui/package.json` 与入口
- [ ] 理解 opentui 集成方式

**产出**：能指出 TUI 渲染主循环所在文件。

### Day 4 — Server 启动与路由装配

- [ ] `packages/opencode/src/server/server.ts`
- [ ] `packages/opencode/src/server/routes/`
- [ ] `packages/opencode/src/server/shared/`
- [ ] `packages/server/src/api.ts`
- [ ] `packages/server/src/routes.ts`
- [ ] `packages/server/src/handlers.ts`
- [ ] `packages/server/src/handlers/`
- [ ] `packages/server/src/middleware/`

**产出**：能描述一个 HTTP 请求从监听到 handler 的中间件链。

### Day 5 — Protocol 分组与 HttpApi

- [ ] `packages/protocol/src/api.ts`
- [ ] `packages/protocol/src/groups/session.ts`
- [ ] `packages/protocol/src/groups/message.ts`
- [ ] `packages/protocol/src/groups/event.ts`
- [ ] `packages/protocol/src/errors.ts`
- [ ] 浏览其余 `groups/*.ts`（agent / command / credential / fs / health / integration / location / model / permission / project-copy / provider / pty / question / reference / skill）

**产出**：理解 `HttpApi` 声明式定义如何映射到路由。

### Day 6 — Schema 叶子层

- [ ] `packages/core/src/schema.ts`
- [ ] `packages/schema/` 目录
- [ ] 理解 `Schema.Struct` 共享记录、品牌类型（`Schema.brand`）
- [ ] 理解 same-name inferred interface 模式

**产出**：能解释 Schema 叶子层为何不能依赖 Core/Server。

### Day 7 — 周末复盘

- [ ] 画一张"CLI → Server → Protocol → Core → Storage"调用时序图
- [ ] 用 `bun dev serve` 启动服务
- [ ] 用 `curl` 手动调用一次 session 列表接口
- [ ] 回顾本周未懂的点，列清单留待后续

**产出**：完整时序图 + 一份疑问清单。

---

## 第二周：Session 核心与 V2 运行时

> 目标：理解 durable Session 的完整生命周期——opencode 的心脏。
> **前置**：先重读 `CONTEXT.md` 的 "Relationships" 段落，再读 `specs/v2/session.md`。

### Day 8 — V2 Session 领域模型

- [ ] `specs/v2/session.md`
- [ ] `packages/core/src/session/info.ts`
- [ ] `packages/core/src/session/schema.ts`
- [ ] `packages/core/src/session/sql.ts`
- [ ] `packages/core/src/session/store.ts`
- [ ] `packages/core/src/session/error.ts`

**产出**：能列出 Session 的核心持久化字段与存储层抽象。

### Day 9 — Prompt 准入与交付词汇

- [ ] `packages/core/src/session/input.ts`
- [ ] `packages/core/src/session/prompt.ts`
- [ ] 重读 `CONTEXT.md` 中 Admitted Prompt / Promotion / Steering / Queue 的定义
- [ ] `specs/v2/session.md` 中 delivery mode 段落

**产出**：能解释 steering 与 queue 在 promotion 时机上的差异。

### Day 10 — SessionExecution 进程级协调

- [ ] `packages/core/src/session/execution.ts`
- [ ] `packages/core/src/session/execution/`（全目录）
- [ ] `packages/core/src/session/run-coordinator.ts`
- [ ] 理解 drain / wake / 中断语义
- [ ] 重读 `AGENTS.md` 中 "V2 Session Core" 的 6 条约束

**产出**：能描述一次 drain 从 wake 到 idle 的状态流转。

### Day 11 — SessionRunner 与 Provider Turn

- [ ] `packages/core/src/session/runner/index.ts`
- [ ] `packages/core/src/session/runner/llm.ts`
- [ ] `packages/core/src/session/runner/model.ts`
- [ ] `packages/core/src/session/runner/to-llm-message.ts`
- [ ] `packages/core/src/session/runner/max-steps.ts`
- [ ] `packages/core/src/session/runner/publish-llm-event.ts`

**产出**：能指出"一次 `llm.stream(request)` 调用"发生在哪个文件、哪一行附近。

### Day 12 — History 投影与 Compaction

- [ ] `packages/core/src/session/history.ts`
- [ ] `packages/core/src/session/projector.ts`
- [ ] `packages/core/src/session/compaction.ts`
- [ ] `packages/core/src/session/context-epoch.ts`
- [ ] `packages/core/src/session/message.ts`
- [ ] `packages/core/src/session/message-updater.ts`

**产出**：能解释 Context Epoch 的开始与结束条件。

### Day 13 — 事件与事件流

- [ ] `packages/core/src/session/event.ts`
- [ ] `packages/core/src/event/` 目录
- [ ] `packages/opencode/src/server/event.ts`
- [ ] `packages/opencode/src/event-manifest.ts`
- [ ] `packages/opencode/src/event-v2-bridge.ts`
- [ ] 对照 `CONTEXT.md` 中 durable event stream vs live stream 的区别

**产出**：能说出 `sessions.events` 与 `events.subscribe` 的三点差异。

### Day 14 — 周末复盘

- [ ] 用 `bun dev` 跑一次真实对话
- [ ] 结合日志/断点，追踪一条 prompt 从 `sessions.prompt` 到 `llm.stream` 的完整路径
- [ ] 把路径上每个关键函数记录下来

**产出**：一条带文件名+函数名的完整调用链笔记。

---

## 第三周：System Context、工具、Provider

> 目标：理解上下文如何组装、工具如何执行、Provider 如何适配。

### Day 15 — System Context 代数

- [ ] `packages/core/src/system-context/index.ts`
- [ ] `packages/core/src/system-context/registry.ts`
- [ ] `packages/core/src/system-context/builtins.ts`
- [ ] `packages/core/src/instruction-context.ts`
- [ ] 对照 `CONTEXT.md` 中 `SystemContext.make / combine / initialize / reconcile / replace` 的语义

**产出**：能描述一个 Context Source 从 loader 到 model-visible text 的渲染流程。

### Day 16 — Context Epoch 与 Mid-Conversation Message

- [ ] 重读 `packages/core/src/session/context-epoch.ts`
- [ ] `packages/opencode/src/session/instruction.ts`
- [ ] `packages/opencode/src/session/system.ts`
- [ ] `packages/opencode/src/session/reminders.ts`
- [ ] 对照 `CONTEXT.md` 中 "Safe Provider-Turn Boundary" 的 6 条规则

**产出**：能解释为什么 context 变化不会唤醒 idle session。

### Day 17 — Tool Registry 与执行

- [ ] `packages/opencode/src/tool/registry.ts`
- [ ] `packages/opencode/src/tool/tool.ts`
- [ ] `packages/opencode/src/tool/schema.ts`
- [ ] `packages/opencode/src/tool/truncate.ts`
- [ ] `packages/opencode/src/tool/truncation-dir.ts`
- [ ] `packages/core/src/tool/` 目录
- [ ] `packages/core/src/tool-output-store.ts`
- [ ] 对照 `CONTEXT.md` 中 "Model Tool Output" 与 "Managed Tool Output File" 的约束

**产出**：能描述工具结果从执行到 model-visible 的截断与落盘策略。

### Day 18 — 内建工具实现

- [ ] `packages/opencode/src/tool/read.ts`
- [ ] `packages/opencode/src/tool/edit.ts`
- [ ] `packages/opencode/src/tool/write.ts`
- [ ] `packages/opencode/src/tool/shell.ts` + `shell/`
- [ ] `packages/opencode/src/tool/glob.ts`
- [ ] `packages/opencode/src/tool/grep.ts`
- [ ] `packages/opencode/src/tool/task.ts`
- [ ] `packages/opencode/src/tool/todo.ts`
- [ ] `packages/opencode/src/tool/webfetch.ts`
- [ ] `packages/opencode/src/tool/skill.ts`

**产出**：挑选 2 个工具，画出"参数校验 → 执行 → 输出截断"流程。

### Day 19 — Provider 适配与 LLM

- [ ] `packages/llm/` 目录全览
- [ ] `packages/core/src/provider.ts`
- [ ] `packages/core/src/aisdk.ts`
- [ ] `packages/core/src/model.ts`
- [ ] `packages/core/src/catalog.ts`
- [ ] `packages/core/src/models-dev.ts`
- [ ] `packages/opencode/src/session/llm.ts` + `llm/`
- [ ] 对照 `CONTEXT.md` 中 "Model Request Options"、"Generation Controls"、"Native Continuation Metadata"

**产出**：能解释 Catalog 如何把 models.dev 数据分区为 generation controls / model request options / 兼容字段。

### Day 20 — 权限与安全

- [ ] `packages/core/src/permission.ts` + `permission/`
- [ ] `packages/core/src/policy.ts`
- [ ] `packages/opencode/src/permission/`
- [ ] `packages/server/src/auth.ts`
- [ ] `packages/opencode/src/server/auth.ts`
- [ ] `packages/opencode/src/auth/`

**产出**：能描述一次工具调用的权限决策路径。

### Day 21 — 周末复盘

- [ ] 参照 `tool/skill.ts` 的结构，写一个最小自定义工具
- [ ] 在本地 `bun dev` 注册并验证它能在对话中被调用
- [ ] 记录遇到的问题与解决方式

**产出**：一个可运行的自定义工具 + 注册笔记。

---

## 第四周：客户端、SDK、部署与专题深挖

> 目标：理解对外契约、嵌入用法，并选一个专题深入。

### Day 22 — Client 生成与双发射器

- [ ] `packages/client/` 目录全览
- [ ] `packages/client/src/generated/`（Promise 客户端）
- [ ] `packages/client/src/generated-effect/`（Effect 客户端）
- [ ] `packages/httpapi-codegen/` 目录
- [ ] `CONTRIBUTING.md` 中 `bun run generate` 流程
- [ ] 对照 `CONTEXT.md` 中 "SDK Contract IR"、"Promise emitter"、"Effect emitter" 段落

**产出**：能解释为什么 Promise 与 Effect 发射器可以共享 IR 但暴露不同类型。

### Day 23 — SDK Contract IR 与 Embedded OpenCode

- [ ] `packages/sdk-next/` 目录全览
- [ ] `packages/sdk/`（legacy，对比）
- [ ] `CONTEXT.md` 中 "Embedded OpenCode" 全部段落
- [ ] 理解 in-memory `HttpClient` 如何复用 Server 的 `HttpRouter`

**产出**：能描述 Embedded OpenCode 与网络模式的唯一差异点。

### Day 24 — 插件与 MCP

- [ ] `packages/plugin/` 目录
- [ ] `packages/opencode/src/plugin/`
- [ ] `packages/opencode/src/mcp/`
- [ ] `packages/core/src/plugin.ts` + `plugin/`
- [ ] 理解插件如何注册 Context Source 与工具

**产出**：能写出一个插件的最小骨架（注册一个工具或 Context Source）。

### Day 25 — 配置与 Agent 定义

- [ ] `packages/opencode/src/config/` 目录
- [ ] `packages/core/src/agent.ts` + `config/`
- [ ] `packages/opencode/src/agent/`
- [ ] `packages/opencode/src/session/prompt/*.txt`（各 provider 的 system prompt 模板）
  - `default.txt`、`build-switch.txt`、`plan.txt`、`plan-mode.txt`
  - `anthropic.txt`、`gemini.txt`、`gpt.txt`、`codex.txt`、`kimi.txt`、`meta.txt`、`trinity.txt`、`beast.txt`

**产出**：能解释 agent 切换如何影响 system prompt 与 provider-turn allowance。

### Day 26 — 存储与数据迁移

- [ ] `packages/core/src/database/`
- [ ] `packages/core/src/**/*.sql.ts`（Drizzle schema，搜索 `sqliteTable`）
- [ ] `packages/opencode/migration/`
- [ ] `packages/effect-drizzle-sqlite/`
- [ ] `packages/effect-sqlite-node/`
- [ ] `specs/v2/schema-changelog.md`

**产出**：能列出 Session 相关的核心表与字段。

### Day 27 — 专题深挖（任选其一）

- [ ] **A. Compaction 策略与 token 压力**：精读 `compaction.ts`、`overflow.ts`、`history.ts`；追踪 token 计数来源
- [ ] **B. Session 中断与恢复**：精读 `execution/`、`run-coordinator.ts`、`retry.ts`、`revert.ts`
- [ ] **C. 多 Location / workspace 模型**：精读 `packages/core/src/location.ts`、`location-services.ts`、`location-service-map.ts`、`location-mutation.ts`、`packages/server/src/location.ts`
- [ ] **D. Desktop / Electron 集成**：`packages/desktop/`、`packages/app/`、`packages/web/`

**产出**：一份专题笔记（约 500 字 + 关键代码引用）。

### Day 28 — 总复盘

- [ ] 不看任何资料，默写一张完整架构图（CLI → Server → Core → Storage + Client/SDK + Provider/Tool）
- [ ] 用 opencode 自己跑一次 `@general` subagent 分析本仓库
- [ ] 对照你的理解查漏补缺
- [ ] 更新本文件中所有未勾选项的状态
- [ ] 整理一份"仍需深入"的清单作为后续学习方向

**产出**：一张手绘/电子架构图 + 后续学习清单。

---

## 学习方法备忘

1. **先看导出再看实现**：opencode 用 `export * as Foo from "."` 自导出模式，先扫文件末尾的命名空间投影。
2. **跟随 Effect 风格**：第二周前必读 `packages/opencode/AGENTS.md` 的 "opencode Effect rules" 与 `specs/effect/migration.md`。
3. **用运行验证理解**：`bun dev serve` 起服务，`bun dev` 起 TUI，`--inspect=ws://localhost:6499/` 挂调试器断点单步跟踪。
4. **测试即文档**：`packages/core/test/`、`packages/opencode/test/` 里的用例是理解边界行为的最佳材料。
5. **CONTEXT.md 随身带**：遇到术语歧义先查 `CONTEXT.md` 的 "Language" 段，它是领域语言的权威词典。
6. **每周复盘必做**：不复盘等于白学；复盘产出是检验理解的最直接方式。

---

## 关键参考索引

| 主题 | 位置 |
|------|------|
| 领域语言词典 | `CONTEXT.md` |
| 风格指南与 V2 约束 | `AGENTS.md` |
| Effect 规则 | `packages/opencode/AGENTS.md` |
| V2 设计规约 | `specs/v2/*.md` |
| 数据库指南 | `packages/opencode/AGENTS.md` |
| 公开文档 | `packages/docs/` |
| OpenAPI | `packages/docs/openapi.json` |
| 性能基准 | `perf/` |
| 生成脚本 | `script/generate.ts` |

---

## 学习日志

> 每天完成后在此追加一行：日期 / 天数 / 用时 / 要点 / 疑问

| 日期 | 天数 | 用时 | 要点 | 疑问 |
|------|------|------|------|------|
|      | Day 0 |      |      |      |
|      | Day 1 |      |      |      |
|      | Day 2 |      |      |      |
|      | Day 3 |      |      |      |
|      | Day 4 |      |      |      |
|      | Day 5 |      |      |      |
|      | Day 6 |      |      |      |
|      | Day 7 |      |      |      |
|      | Day 8 |      |      |      |
|      | Day 9 |      |      |      |
|      | Day 10 |      |      |      |
|      | Day 11 |      |      |      |
|      | Day 12 |      |      |      |
|      | Day 13 |      |      |      |
|      | Day 14 |      |      |      |
|      | Day 15 |      |      |      |
|      | Day 16 |      |      |      |
|      | Day 17 |      |      |      |
|      | Day 18 |      |      |      |
|      | Day 19 |      |      |      |
|      | Day 20 |      |      |      |
|      | Day 21 |      |      |      |
|      | Day 22 |      |      |      |
|      | Day 23 |      |      |      |
|      | Day 24 |      |      |      |
|      | Day 25 |      |      |      |
|      | Day 26 |      |      |      |
|      | Day 27 |      |      |      |
|      | Day 28 |      |      |      |
