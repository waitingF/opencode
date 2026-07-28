# 第一周要点：宏观架构与入口链路

> 本文档是你阅读代码前的概念地图。先读完本文，再按 `LEARNING_PLAN.md` Day 1–7 精读对应文件。
> 目标：搞清"一次 `opencode` 启动到能对话"经历了什么。

## 1. 仓库分层与依赖方向

opencode 是一个 monorepo，由 32 个 `packages/*` 子包组成，用 Bun + Turbo 编排。理解架构的第一步是记住包之间的**依赖方向**——这是整个系统的骨架约束：

```
Schema (叶子，零依赖)
   ↑
Core / Protocol (依赖 Schema)
   ↑
Server (依赖 Core + Protocol)
   ↑
opencode (CLI / TUI，组装 Server + Core)

Client (依赖 Schema + Protocol，绝不依赖 Core/Server)
   ↑
sdk-next (依赖 Client + Core + Server，提供 Embedded OpenCode)
```

**关键纪律**（来自 `CONTEXT.md` "Client contract architecture"）：
- `Schema` 是轻量叶子包，公共记录用 `Schema.Struct` 平铺对象声明，同名的 inferred interface 让记录有可读的 TS 签名而无构造器/原型。
- `Protocol` 用 Schema 值组合出路径、载荷、信封、错误、游标和流；它**不能**传递依赖数据库、Drizzle、Session 执行、provider、watcher、原生模块或 WASM。
- `Server` 导入 Core 和 Protocol，托管 Protocol 的确切分组，拥有协议/领域适配。
- `Client` 的根 Promise 客户端零 Effect；`/effect` 导出依赖 Effect + Schema + Protocol；`sdk-next` 在 Client 之上组合带作用域的进程内宿主。

这套分层是后面所有设计的地基。当你读到某段代码"为什么绕一层"时，答案通常是：**保持依赖方向不破**。

## 2. CLI 入口与命令分发

### 2.1 三种运行形态

`CONTRIBUTING.md` 里"Understanding bun dev vs opencode"一段说清了开发态与生产态的等价关系。opencode 有三种主要运行形态，它们共享同一套 CLI 接口：

| 命令 | 形态 | 说明 |
|------|------|------|
| `opencode` / `bun dev` | TUI | 默认，SolidJS + opentui 的终端界面 |
| `opencode serve` / `bun dev serve` | Headless API | 端口 4096（默认）的 HTTP 服务 |
| `opencode web` / `bun dev web` | Server + Web | 启服务并打开 Web 界面 |

### 2.2 入口文件链

入口链很短：

1. `packages/opencode/src/index.ts` —— yargs 命令注册中心。这里 `.command(...)` 把每个子命令挂上去；`.middleware(...)` 设置全局环境变量（`AGENT`、`OPENCODE`、`OPENCODE_PID`），启动 `Heap`，处理 `--print-logs` / `--log-level` / `--pure`。最后 `process.exit()` 避免 MCP 子进程挂起。
2. `packages/opencode/src/cli/cmd/cmd.ts` —— 子命令定义的共享基础。
3. 各 `cli/cmd/*.ts` —— 具体命令实现（`serve.ts`、`tui.ts`、`run.ts` 等）。

### 2.3 bootstrap：实例上下文

大多数命令最终都会跑在某个目录上。`packages/opencode/src/cli/bootstrap.ts` 只有 11 行，但它是连接 CLI 与运行时的桥梁：

```ts
export async function bootstrap<T>(directory: string, cb: () => Promise<T>) {
  const ctx = await InstanceRuntime.load({ directory })
  try {
    return await context.provide(ctx, cb)
  } finally {
    await InstanceRuntime.disposeInstance(ctx)
  }
}
```

- `InstanceRuntime.load({ directory })` 按目录加载一个"实例运行时"（项目级服务集合）。
- `context.provide(ctx, cb)` 把这个上下文注入 AsyncLocalStorage，命令在回调里运行时能取到正确的实例服务。
- `disposeInstance` 清理。

**重点理解**：opencode 的"实例"是**按目录**的——每个打开的项目有自己的服务副本。这与 `packages/opencode/AGENTS.md` 的 `InstanceState`（基于 `ScopedCache` 按目录键）一致。两个打开的目录不应共享一份服务时，就需要 `InstanceState`。

## 3. TUI 渲染

TUI 代码在 `packages/opencode/src/cli/cmd/tui/`，用 SolidJS 写声明式界面，由 [opentui](https://github.com/sst/opentui) 渲染到终端。共享 UI 组件在 `packages/ui`，更底层的渲染原语在 `packages/tui`。

要点：
- TUI 和 Web/Desktop 共享 `packages/app` 的组件设计思路，但 TUI 有独立的渲染后端。
- 调试 TUI 时若想让服务端断点生效，可能需要 `bun dev spawn`（服务跑在 worker 线程，断点可能映射不准）；也可分进程调试服务端再 `opencode attach`。

## 4. Server 启动与路由装配

### 4.1 两层 Server

注意 opencode 的"server"分两层，不要混淆：

- `packages/server/` —— **通用 HTTP 服务骨架**。提供 `api.ts`（把 Protocol 的 `HttpApi` 装配成 `HttpRouter`）、`handlers.ts`（合并所有 handler 层）、`middleware/`、`auth.ts`、`cors.ts`、`location.ts`、`pty-environment.ts`。它不含业务逻辑，只做协议/领域适配。
- `packages/opencode/src/server/` —— **opencode 自身的服务组装**。`server.ts` 启动监听、`routes/` 注册路由、`shared/` 共享件、`auth.ts` 认证、`event.ts` 事件投影、`projectors.ts`/`init-projectors.ts` 投影器、`global-lifecycle.ts` 生命周期、`mdns.ts` 局域网发现。

### 4.2 中间件链

一个 HTTP 请求经过的中间件链大致是：
```
监听 → CORS → Authorization → Location/SessionLocation 中间件 → SchemaErrorMiddleware → 分组 handler → 响应
```

`packages/server/src/location.ts` 提供 Location 解析；`packages/server/src/pty-environment.ts` 是服务端关注的 PTY 环境叠加（主机环境覆盖 + Core 强制的 `TERM`/`OPENCODE_TERMINAL`）。`CONTEXT.md` 明确："PTY Environment 是 server 而非 Core PTY 的关注点。"

### 4.3 handlers 的组织

`packages/server/src/handlers.ts` 用 `Layer.mergeAll(...)` 把 18 个 handler 层合并成一个。每个 handler 文件（`handlers/session.ts` 等）对应 Protocol 的一个分组。读 handler 时先看它的 `Layer.effect` 如何 yield 业务 Service，再看它如何把 Protocol 的请求Schema 解码、调用 Core、把结果编码回响应Schema。

## 5. Protocol 分组与 HttpApi

### 5.1 声明式 API 定义

opencode 用 Effect 的 `HttpApi`/`HttpApiGroup` 声明式定义 API（`packages/protocol/src/api.ts`）。`HttpApi.make("server").add(...)` 链式地把每个分组挂上去，并 `.annotateMerge(OpenApi.annotations(...))` 生成 OpenAPI 文档。

**关键设计**（`api.ts` 顶部注释）："Protocol 拥有中间件放置位置，而 Server 注入具体 key，这样 Core 服务标识留在下游。"

也就是说：Protocol 只声明"这个分组需要一个 Location 中间件"，但**不**导入 Core 的 `Location.Service`；Server 在装配时把具体的 `Context.Key` 注入。这让 Protocol 保持零 Core 依赖。

### 5.2 分组一览

`packages/protocol/src/groups/` 有 18 个分组文件，按领域划分：

| 分组 | 关注点 |
|------|--------|
| `session.ts` | Session CRUD / prompt / interrupt / active / events |
| `message.ts` | Session 消息列表 / 单条查询 |
| `event.ts` | 实例级 live 事件流 |
| `agent.ts` / `model.ts` / `provider.ts` | Agent / 模型 / Provider 元信息 |
| `permission.ts` | 权限决策与审批 |
| `fs.ts` | 文件读写 |
| `command.ts` | 命令执行 |
| `skill.ts` | 技能加载 |
| `pty.ts` | PTY 交互 |
| `question.ts` | 向用户提问 |
| `reference.ts` | 引用资源 |
| `location.ts` / `integration.ts` / `credential.ts` / `project-copy.ts` | 集成 / 凭证 / 项目拷贝 |
| `health.ts` | 健康检查 |

读 `groups/session.ts` 时重点关注：`sessions.prompt` 暴露 `resume?` 选项（`CONTEXT.md`："省略它保留持久准入 + advisory wake；`resume: false` 请求仅准入"）；`sessions.events({sessionID, after})` 是 durable 事件流，`events.subscribe()` 是实例级 live 流——二者 schema、重放保证、游标、生命周期都不同。

### 5.3 errors.ts

`packages/protocol/src/errors.ts` 定义可被多个分组复用的错误（如 `SessionNotFoundError`、`MessageNotFoundError`）。注意 `sessions.message` 对未知 Session 返回 `SessionNotFoundError`，对已知 Session 但缺失/归属不同的消息返回 `MessageNotFoundError` 而**不泄露跨 Session 归属**——这是公共边界的安全约束。

## 6. Schema 叶子层

`packages/core/src/schema.ts` 和 `packages/schema/` 是共享类型定义的家。这里的 schema 会被 Core、Protocol、Client 同时使用，所以**不能**依赖任何下游包。

要点：
- 多字段数据用 `Schema.Class`，单值类型用 `Schema.brand` 品牌。
- 公共记录是平铺 `Schema.Struct` 对象 + 同名 inferred interface，提供可读 TS 签名但无构造器/原型；union 仍用显式 type alias。
- 品牌 schema（如 `SessionSchema.ID`、`SessionMessage.ID`）让 ID 在类型层面不可互换——这是 opencode 大量"ID 复用即冲突"校验的类型基础。

## 7. 周末复盘要点

Day 7 你要产出一张"CLI → Server → Protocol → Core → Storage"调用时序图。建议：
- 用 `bun dev serve` 起服务，`curl http://localhost:4096/...` 手动调一次 session 列表。
- 在 `packages/server/src/handlers/session.ts` 的 list handler 打个断点或日志，观察中间件链顺序。
- 对照时序图确认你理解每一跳的"谁调谁、传什么"。

## 本周术语对照（CONTEXT.md 词典）

| 术语 | 含义 |
|------|------|
| OpenCode Client | 从公共 `HttpApi` 生成的 Promise 与 Effect API；Embedded OpenCode 通过 in-memory `HttpClient` 复用同一 router/handlers |
| Embedded OpenCode | 带作用域的进程内宿主，结构上扩展 Client，提供 in-memory HTTP 传输 + 同进程能力 |
| SDK Contract IR | 运行时无关的编译表示，保留编码/解码类型投影 + 传输元数据，供各发射器独立选择公开值模型 |
| Page | 有界有序结果，含 `items` + 不透明的 `previous`/`next` 游标 |
| PTY Environment | 主机提供的环境叠加，由 server 在创建 PTY 时应用 |