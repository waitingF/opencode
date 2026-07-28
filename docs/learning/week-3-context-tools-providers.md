# 第三周要点：System Context、工具、Provider

> 本文档是你阅读代码前的概念地图。先读完本文，再按 `LEARNING_PLAN.md` Day 15–21 精读对应文件。
> 目标：理解上下文如何组装、工具如何执行、Provider 如何适配。

## 1. System Context：把"系统提示"变成可组合的代数

### 1.1 为什么不叫 system prompt

`CONTEXT.md` 的 "Language" 段明确："Avoid: System prompt"。opencode 把传统"系统提示"拆成一组**独立观测、有类型、可比较、可渲染**的 Context Source。这样做的好处：

- 每个来源（环境事实、本地日期、AGENTS.md 指令、可用技能引导）独立加载与比较。
- 变化只在"安全边界"懒采样，避免无效唤醒。
- 变化产生一条 durable 的"中期系统消息"，而不是覆写整个 baseline。
- baseline 在一个 Context Epoch 内不可变，可被 provider cache 复用。

### 1.2 Source\<A> 接口

`packages/core/src/system-context/index.ts` 的 `Source<A>` 是核心抽象：

```ts
interface Source<A> {
  readonly key: Key                        // 稳定的命名空间身份：正则 + 品牌
  readonly codec: Schema.Codec<A, ...>    // JSON 编解码 + 等价比较
  readonly load: Effect<A | Unavailable>   // 观测当前值；Unavailable = 暂时不可观测
  readonly baseline: (current: A) => string
  readonly update: (previous: A, current: A) => string
  readonly removed?: (previous: A) => string  // 可选：动态 source 被移除时的文本
}
```

要点：
- `key` 是品牌字符串，正则 `^[a-z0-9][a-z0-9._-]*\/[a-z0-9][a-z0-9._/-]*$`——**稳定且命名空间化**，重复 key 立即失败。
- `Unavailable`（`Symbol.for("@opencode/SystemContext.Unavailable")`）≠ 移除。Unavailable = stale-while-revalidate，保留上次值、不发 update、replacement 等待而非构造不完整 baseline。
- `make<A>` 把 `A` 闭包成不透明 `SystemContext`，这样不同类型的 source 能统一组合。
- `combine` 按调用顺序合并，**拒绝重复 key**；Registry 按 contribution-key 稳定顺序评估，保证渲染确定性。

### 1.3 四个核心操作

```
initialize(ctx)        首次完整观测 → 产出 { baseline, snapshot }；Unavailable → InitializationBlocked
reconcile(ctx, prev)  观测一次 → 返回 Unchanged / Updated / ReplacementReady / ReplacementBlocked
replace(ctx, prev)     compaction 后渲染全新 generation；admitted context 不可用 → ReplacementBlocked
empty                  恒等上下文
```

读 `index.ts` 时注意：
- `observe` 用 `Effect.forEach(..., { concurrency: "unbounded" })` 并发加载所有 source。
- `reconcileObservation` 的关键分支：source 的 snapshot 不可解码 → `Incompatible` → 整体 `Replace`；previous 里有 source 而 entries 里没有且无 `removed` 文本 → `Replace`；否则收集 updates。
- `replaceObservation`：只要有 Unavailable source 在 previous 里有 snapshot → `ReplacementBlocked`；否则 `ReplacementReady` + 全新 initialize。

### 1.4 Registry 与 builtins

`packages/core/src/system-context/registry.ts` 是 Location-scoped 的注册表，按 contribution-key 顺序评估。`builtins.ts` 是内置 source：环境事实、host-local 日期、全局/向上项目 `AGENTS.md`、所选 agent 的可用技能引导。

`packages/core/src/instruction-context.ts` 把指令发现与 System Context 解耦：**指令发现、source 身份、持久化、文件加载属于指令服务**；System Context 只组合 effectful producer 并渲染已加载值。

### 1.5 关键约束（来自 CONTEXT.md）

- 选定 agent 与 model 在 provider turn 开始时采样；boundary 之后的变化适用下一 turn，**不重启当前 turn**。
- 可用技能引导是一个 Context Source，agent 切换若改变引导 → 发 Mid-Conversation System Message，**保留当前 baseline**。
- 工具授权与 pending 权限请求保留发起调用的那个 provider turn 的 effective agent；后续 agent 切换不改该调用的策略。
- Context source 变化**从不唤醒 idle session**。

## 2. Context Epoch 与 Mid-Conversation Message 落地

第二周讲了 Epoch 概念，第三周看它如何落到 opencode 侧：

- `packages/opencode/src/session/instruction.ts`：指令服务 slice，观测全局与向上项目 `AGENTS.md` 聚合成一个 Context Source（在每个 Safe Provider-Turn Boundary）。`OPENCODE_DISABLE_PROJECT_CONFIG` 关闭项目指令，全局指令仍可用。
- `packages/opencode/src/session/system.ts`：system 消息装配与下发。
- `packages/opencode/src/session/reminders.ts`：steering / plan / build-switch / final-step 提醒。注意 `specs/v2/session.md` 的 parity 表把这些标为 `missing`——V2 尚未完整移植，学习时对照 V1 理解意图。

降级规则（`CONTEXT.md`）：Mid-Conversation System Message 在 provider 支持时降级为原生 chronological instruction role，否则用包裹的 chronological fallback。指令集变化时消息含**完整当前有序集**并显式 supersede 旧值；全部移除时发一条"之前加载的指令不再适用"的撤销消息。

## 3. Tool Registry：从定义到结算

### 3.1 双层注册

`packages/opencode/src/tool/registry.ts` 是 opencode 侧的 ToolRegistry 服务。`packages/core/src/tool/` 是 Core 侧的工具原语；`tool-output-store.ts` 是托管输出存储。

注册结构（`specs/v2/session.md` "Current Tool Registry Slice"）：
- `ApplicationTools`：进程级注册，所有 Location 共享。
- 每个 Location-scoped `ToolRegistry` 叠加 Location 注册、物化定义、拥有查找与结算。关闭 contribution scope → 移除定义并重建广告 catalog。

### 3.2 registry.ts 的状态机

读 `registry.ts` 重点：
- `State` 含 `custom`（插件/项目工具）、`builtin`（内建工具列表）、`task`、`read`（命名工具，供其他逻辑直接引用）。
- `InstanceState.make<State>(...)`：每个项目目录一份工具状态，`ScopedCache` 保证 run-once。
- `fromPlugin(id, def)`：插件工具仍公开 Zod args，在 registry 边界装箱，给 LLM 原始 JSON Schema；插件 `execute` 通过 `EffectBridge` 把 host 的 Effect `ask` 桥成 Promise。
- `tools(input)`：按 provider/model 过滤（如 GPT 系非 oss/4 用 `apply_patch` 而非 `edit`/`write`），再 `plugin.trigger("tool.definition", ...)` 让插件改写定义。

### 3.3 执行与结算五步

`CONTEXT.md` "Tool Registry enforces the final limit" 与 `specs/v2/tools.md`：trusted executor 捕获并执行授权；registry 做：
1. catalog 可见性过滤
2. 解码 input
3. 调用 retained handler
4. 验证 output
5. 把失败结算为 typed tool-result error

### 3.4 Model Tool Output 与 Managed File

这是第三周最易错的语义，务必对照 `CONTEXT.md` 的 6 条关系：
- **Model Tool Output**：Core 执行工具结果的**有界投影**，持久化在 Session 历史、可重放给模型。工具可语义塑形，但 Tool Registry 强制最终大小限制。
- **Managed Tool Output File**：工具输出目录下的临时文件，保留过大输出。文件可能过期，**有界 Model Tool Output 才是 durable 记录**。
- 一次工具结算收到一个聚合文本限制：配置的最大行数或 UTF-8 字节，先到为准。**provider 无关**；token 压力属于 context 组装与 compaction。
- 截断保留头尾。工具可在 registry 强制前用更有意义的策略。
- 截断的 Model Tool Output 在有界预览与 typed managed output path 中都标识完整文本；path 不改工具的已验证结构化结果。
- 保留 Managed File 失败**不**把成功工具变失败：Session 记录一个显式有损的有界输出（无 path），运维收到诊断。
- 一旦工具操作成功，截断其 Model Tool Output + 发布其一份 durable settlement 形成一个**中断安全完成区**——raw 过大成功从不在后续修正前发布。
- 结构化 only 结果超限时：已验证结构化值对 Session 消费者不变；模型重放用有界文本 JSON 预览 + 可选 managed path。
- **provider-executed 工具结果**是 provider-native transcript 事实，**不**受通用 Tool Registry 截断——需 provider-aware 修剪/compaction（有些 provider 要求精确结构化往返 payload）。

`truncate.ts` / `truncation-dir.ts` 是截断实现。Managed files 用全局唯一名字放在一个共享扁平目录，绝对路径可被普通工具读搜；其他绝对路径在 Location-scoped 文件系统授权之外。

## 4. 内建工具实现要点

读 `packages/opencode/src/tool/*.ts` 时，每个工具基本遵循同一形态（见 `tool.ts` 的 `Tool.init` 与 `InferDef`）：定义 `id` / `description` / `parameters`(Schema) / `execute(args, ctx)`。重点工具：

| 工具 | 关键约束 |
|------|----------|
| `read.ts` | 解析相对 Location 或 named reference 的路径；拒绝绝对路径/路径逃逸/symlink 逃逸；授权按 canonical resource identity；文件按行分页，目录按 offset+cursor 分页 |
| `edit.ts` / `write.ts` / `apply_patch.ts` | V2 `apply_patch` 支持 add/update/delete hunk；解析所有 hunk → 解析所有 mutation target → 批准 external dirs → 批准一批 edit → preflight 已批准 update/delete → 顺序提交；提交时失败留下已应用的前序操作 + 显式 partial 报告 |
| `shell.ts` | 不沙箱：spawn 的 shell 用宿主用户文件系统/进程/网络权限；structured external `workdir` 仍走 `external_directory` 授权检查；绝对参数的 best-effort 扫描只产 advisory 警告 |
| `task.ts` | 启动 subagent；`registry.ts` 的 `describeTask` 按 agent.permission 过滤可见 subagent |
| `skill.ts` | 权限检查的技能加载；技能 body 与 location 仅通过 `skill` 工具暴露 |
| `glob.ts` / `grep.ts` | 使用 `@opencode-ai/core/ripgrep` |
| `webfetch.ts` / `websearch.ts` | websearch 仅在 `opencode` provider 或 exa/parallel flag 时启用 |

## 5. Provider 适配与 LLM

### 5.1 包结构

- `packages/llm/`：LLM 抽象层，定义 `LLMRequest` / `LLMEvent` / `LLMClient` / `LLMError` / `Model`。这是 provider-neutral 的流式接口。
- `packages/core/src/provider.ts`：V2 provider 命名空间（`ID` / `AISDK` / `Native` / `Api` / `Request` / `Info`）。注意 `MutableApi`/`MutableInfo` 类型——provider 可被运行时变。
- `packages/core/src/aisdk.ts` / `models-dev.ts` / `catalog.ts` / `model.ts`：catalog 与模型解析。
- `packages/opencode/src/session/llm.ts` + `llm/`：opencode 侧的 LLM 服务，把 V1 模型 + agent + permission + plugin 组装成一次 `streamText`（AI SDK）调用，产出 `LLMEvent` 流。

### 5.2 三个 Catalog 域

`CONTEXT.md` 强调把以下三者**分开**：
- **Generation Controls**：provider-neutral 采样与输出控制，从模型元数据进入 Catalog 时与 provider 语义/兼容 wire 字段分离。
- **Model Request Options**：provider semantic 模型设置，从 Catalog 选中、经 Session variant 后由 LLM protocol adapter 编码。
- **兼容请求体字段**：provider 特有的兼容 wire 字段。

共享 ingestion adapter 把 legacy 与 models.dev AI-SDK-shaped options 分区后路由。

### 5.3 一次 llm.stream 的位置

V2 约束："Preserve one explicit `llm.stream(request)` call per provider turn and reload projected history before durable continuation." 在 V1 里这个调用在 `packages/opencode/src/session/llm.ts` 的 `stream` 实现（`streamText` + `wrapLanguageModel`）；V2 在 `packages/core/src/session/runner/llm.ts`。续跑前 reload 历史——不桥接 legacy `SessionPrompt.loop`、不把编排委托给内存工具循环。

### 5.4 Native Continuation Metadata

`CONTEXT.md`：opaque protocol-shaped data（reasoning signature / provider-hosted item id）附在 assistant content上，用于原生续跑。durable 历史保留它；provider-turn 投影仅在**成功的精确 originating provider/model 匹配**时包含它。失败 turn 与不兼容模型省略 opaque metadata；非空可见 reasoning 在模型切换后降级为普通 assistant 文本。这个保守关系仅在 recorded provider 测试确立兼容后才能放宽。

## 6. 权限与安全

### 6.1 双层权限

- `packages/core/src/permission.ts` + `permission/` + `policy.ts`：V2 权限原语与策略。
- `packages/opencode/src/permission/`：opencode 侧的权限服务（含 V1 `PermissionV1.Ruleset` 桥接）。
- `packages/server/src/auth.ts` / `packages/opencode/src/server/auth.ts` / `packages/opencode/src/auth/`：HTTP 认证与凭证。

### 6.2 决策路径

一次工具调用权限决策：
1. 取发起 provider turn 的 effective agent（agent 切换不改已发调用策略）。
2. 合并 agent.permission + 调用方 permission（V1 ruleset）。
3. `Permission.evaluate(action, name, ruleset)` → `allow` / `ask` / `deny`。
4. `ask` 时默认走项目级 saved approval；无规则匹配时 `ask`（bash 默认）。

`registry.ts` 的 `describeTask` / `describeCodeMode` / `tools` 都用 `Permission.evaluate` / `Permission.visibleTools` 过滤。Session 省略 `agent` 时用默认 `build` agent——**不许**在权限静默评估空 agent 策略时让调用方观察到 `build` 模型行为。

## 7. 周末复盘要点

Day 21 你要写一个最小自定义工具并验证。建议：
- 仿 `tool/skill.ts` 结构：导出一个 `ToolDefinition`（id / description / args(zod) / execute）。
- 放到项目 `tools/` 或 `.opencode/tools/` 目录（`registry.ts` 用 `Glob.scanSync("{tool,tools}/*.{js,ts}")` 发现）。
- `bun dev` 启动，在对话里调用它，观察 `Tool.execute` span 的 attributes（tool.name / session.id / message.id / tool.call_id）。
- 验证 `truncate.output` 是否对长输出生效。

## 本周术语对照

| 术语 | 含义 |
|------|------|
| System Context | 由零或多个 Context Source 组成的不可见载体 |
| Context Source | 一个独立观测的有类型值，含 stable key / codec / infallible loader / 纯 baseline+update renderer / 可选 removal renderer |
| System Context Registry | Location-scoped 的有序 scoped producer 注册表 |
| Mid-Conversation System Message | 告知模型某 Context Source 新有效状态的 durable chronological 指令 |
| Context Snapshot | 可覆写的模型不可见 JSON 状态，比对每个 Source 与上次准入值 |
| Unavailable Context | 暂时无法观测；保留上次有效值不发 update，或首次成功加载前省略 |
| Model Tool Output | Core 工具结果的有界投影，持久化在 Session 历史 |
| Managed Tool Output File | 工具输出目录下保留完整过大输出的临时文件 |
| Model Request Options | provider-semantic 模型设置，经 Catalog 选中后由 LLM adapter 编码 |
| Generation Controls | provider-neutral 采样/输出控制，与 provider 语义分离 |
| Native Continuation Metadata | 附在 assistant 内容上的 opaque protocol 数据，用于原生续跑 |