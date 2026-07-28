# 第二周要点：Session 核心与 V2 运行时

> 本文档是你阅读代码前的概念地图。先读完本文，再按 `LEARNING_PLAN.md` Day 8–14 精读对应文件。
> 目标：理解 durable Session 的完整生命周期——opencode 的心脏。
> **前置**：开始前重读 `CONTEXT.md` 的 "Relationships" 段落与 `specs/v2/session.md`。

## 1. 为什么叫"durable Session"

opencode 的 Session 不是内存对象，而是**持久化在 SQLite 里的会话记录**。一次对话从用户输入到模型输出，会在数据库里留下一条不可变的事件流。这套设计的目标是：

- 进程崩溃后能重建对话状态。
- 多个客户端（TUI / Web / Desktop / SDK）能观察同一个 Session。
- 工具调用、provider 尝试、context 变更都能审计与重放。

所以第二周的核心问题是：**一条用户消息如何变成持久事件，又如何被"投影"回模型可见的历史**。V2 Session Core 的 6 条约束（根 `AGENTS.md`）是这套设计的宪法，务必先读。

## 2. 两个 Session 实现并存

opencode 目前有 V1 与 V2 两套 Session 实现，处于迁移过程中：

- **V1**（legacy）：`packages/opencode/src/session/`（`session.ts`、`prompt.ts`、`llm.ts`、`message.ts`、`tools.ts`、`compaction.ts`、`processor.ts` 等）。这是当前生产路径主力，TUI / Web 实际跑的代码。
- **V2**（in-progress）：`packages/core/src/session/`（`info.ts`、`schema.ts`、`sql.ts`、`store.ts`、`input.ts`、`prompt.ts`、`execution.ts`、`run-coordinator.ts`、`runner/`、`history.ts`、`projector.ts`、`compaction.ts`、`context-epoch.ts`、`event.ts`、`message.ts`）。这是设计目标，`CONTEXT.md` 与 `specs/v2/session.md` 描述的是 V2 的终态。

学习策略：**以 V2 设计文档为骨架，用 V1 代码补全"当前真实行为"**。`packages/opencode/src/event-v2-bridge.ts` 是 V1→V2 的影子桥，它为已可见的 V1 prompt 发布同样的 `Prompted` 事件。

## 3. Session 的领域模型与存储

### 3.1 核心字段

`packages/core/src/session/info.ts` / `schema.ts` 定义 Session 的领域信息；`sql.ts` 用 Drizzle 把它落表（schema 在 `packages/core/src/**/*.sql.ts`，迁移在 `packages/core`）。重点关注：

- **Session ID**：品牌类型 `SessionSchema.ID`，复用即"领养"已存在的 Session。
- **Location**：Session 绑定一个 Location（目录 + 可选 workspaceID）。省略 workspaceID 意为"隐式本地放置"。
- **Context Epoch**：当前上下文基线的不可变快照（详见第 7 节）。

### 3.2 Store 的读侧

`packages/core/src/session/store.ts` 是 process-global 的读侧。`SessionExecution`（第 5 节）只接收 Session ID，通过 `SessionStore.get(sessionID)` + `LocationServiceMap.get(session.location)` 找到放置位置——**没有任何层直接接收 Session 对象**。这是 V2 约束："Keep SessionExecution process-global and Session-ID based."

### 3.3 消息与 ID 复用语义

`SessionMessage.ID` 是 prompt 消息的品牌 ID。复用语义（`specs/v2/session.md`）：
- 复用 Session ID → 领养已有 Session。
- 复用 prompt 消息 ID → 仅当 Session、prompt、delivery mode 三者完全匹配时才是"精确重试"，返回同一张准入收据。
- 复用一个消息 ID 给另一个 Session / prompt / delivery → **失败**。

这套幂等性让客户端在网络抖动时安全重试同一个 prompt。

## 4. Prompt 准入与交付词汇

这是第二周最容易混淆的部分，因为它引入了一套"信箱"词汇。请反复对照 `CONTEXT.md` 的 "Language" 段。

### 4.1 准入与提升

```
用户输入 → Admitted Prompt（已在 inbox，但尚未模型可见）
         → Prompt Promotion（原子地把 inbox 行变为 Session History 里的 user message）
```

- `SessionInput.admit`（`packages/core/src/session/input.ts`）是**内部原语**：写一行 durable `session_input`，发布 `PromptAdmitted` 事件。`admittedSeq` 是该事件在 Session 事件流里的序号，客户端可用它表示"排队中"的输入。
- 公共的 `sessions.prompt(...)` 是这个原语的封装：`resume` 省略或 `true` → 准入后调度 advisory wake；`resume: false` → 仅准入。
- `projectAdmitted` 在投影时原子地写 user message 并把 inbox 行标记为已提升——这是"准入"与"提升"的分界。

### 4.2 交付模式：steer vs queue

```
steer：在下一个 Safe Provider-Turn Boundary 提升（即使当前 drain 仍需继续）
queue ：FIFO 排队，直到 Session 否则会 idle 时才提升一条，然后重新评估继续性
```

关键规则：
- 当前 drain 需要继续时，steer 会插队提升；queue 不会。
- 提升任何新准入的 user input 会**重置所选 agent 的 provider-turn allowance**；一批 steer 在同一 boundary 提升，只重置一次。
- 这是为什么"context 变化不会唤醒 idle session"——提升发生在 boundary，而不是 source 变化时。

### 4.3 安全边界

"Safe Provider-Turn Boundary" = 紧接在一次 provider 调用之前、在 durable input 提升与工具结算之后的那个点。在这个 boundary：
- 先提升已准入的 prompt。
- 再结算完成的工具结果。
- 最后才把 context 变更作为 Mid-Conversation System Message 准入。
顺序很重要：user input / tool result 永远先于 context message。

## 5. SessionExecution：进程级协调

### 5.1 三个入口

`packages/core/src/session/execution.ts` 暴露三个方法（看 `Interface` 定义）：

| 方法 | 语义 |
|------|------|
| `resume(sessionID)` | 显式恢复：idle 时启动 forced drain，活跃时加入当前执行 |
| `wake(sessionID)` | 报告新记录的 durable inbox 工作，重复 wake 会**coalesce**；只有能提升 eligible input 时才调 provider |
| `interrupt(sessionID)` | 停止本进程拥有的活跃执行，等 runner 清理与结算；idle/缺失是 no-op；**保留** durable inbox 行供后续 wake/resume |

`active` 快照本进程拥有的 foreground Session drain 集合——这是 `sessions.active()` 的来源。注意：**background subagent / task 不会把父 Session 加进这个注册表**；进程重启后清空。

### 5.2 路由规则

```
SessionExecution.resume(sessionID)
  → SessionStore.get(sessionID)
  → LocationServiceMap.get(session.location)
  → SessionRunner.run({ sessionID, force? })
```

`SessionExecution` 与 `SessionStore` 是 process-global；`SessionRunner`、catalog、模型解析、工具注册、权限、文件系统都是 **per-Location 缓存**。省略 workspaceID = 隐式本地放置。

### 5.3 SessionRunCoordinator：串行化

`packages/core/src/session/run-coordinator.ts` 是一个泛型协调器（Key, E）：**对每个 key 串行执行，不同 key 可并发**。它的 `Entry` 结构含 `done` Deferred、`owner` Fiber、`pendingWake` 标志、`stopping` 标志。

读代码时重点理解 `settle`：
- drain 成功且 `pendingWake` 为真 → 重置 pendingWake，再跑一次 drain（coalesce 的一次回放）。
- 否则若有 pendingWake，建 successor entry 立即启动；没有则从 active map 删除。
- `interrupt` 置 `stopping=true`、`pendingWake=false`，中断 owner fiber。

这正是 V2 约束："local Session drains process-local until clustering is implemented. SessionRunCoordinator joins explicit same-Session resumes, coalesces prompt wakeups, and allows different Sessions to run concurrently."

### 5.4 故意延后的事

`specs/v2/session.md` 明确：**post-crash 续跑恢复被故意延后**。`wake` 不会推断"模糊的 provider 工作在 input 已提升后是否安全重试"。显式 `run` 可从 durable projected history 继续，但未来恢复 slice 必须建模 provider 歧义、所需续跑、队列提升、重试策略与可见恢复状态——**不能假设一个 durable 执行身份**，因为 Session 模型并不需要它。

## 6. SessionRunner：一次 Provider Turn

### 6.1 接口

`packages/core/src/session/runner/index.ts` 极简：`run({ sessionID, force })` 是唯一方法。`force=true` 绕过"无 eligible input"守卫（但仍可能在 provider 尝试前因准备失败而中止）。

### 6.2 一次 turn 的步骤

`runner/llm.ts` 是实现主体（V1 侧是 `packages/opencode/src/session/llm.ts`）。一次 provider turn 大致：

1. **准备**：选 agent/model（provider-turn scoped），渲染 System Context baseline，组装历史。
2. **自动 compaction**：估算完整 model-visible request 与模型窗口 − reserve 比较，超预算且有可压缩的完整 turn → 压缩（第 8 节）。
3. **一次 `llm.stream(request)`**：V2 约束强调"one explicit `llm.stream(request)` per provider turn"。
4. **工具执行**：每个完整 local tool call 一旦确定就**立即**起结构化子执行；provider 流关闭后 await 所有已启动的工具 fiber；**续跑前重新加载 projected history 一次**。
5. **续跑判断**：若有新工具调用则续跑；否则 drain 结束。

### 6.3 关键不变量

- 工具结算事件携带**所属 assistant message ID**（provider-local call ID 跨 turn 可能重复）。
- 新进程开始时，runner 会把上一次进程残留为 `running` 的 local tool **durable 地标记为 `Tool execution interrupted`**——被遗弃的副作用从不静默重放。
- agent/model 切换在 boundary 之后生效，**不重启当前 turn、不替换 baseline**。
- provider-native reasoning/metadata 仅在历史 assistant model 与当前续跑 model 匹配时才重放；模型切换后可见 reasoning 降级为普通 assistant 文本，opaque metadata 省略。

## 7. Context Epoch 与 Mid-Conversation Message

### 7.1 三层概念

```
System Context = 多个 Context Source 组合而成的不可见载体
Baseline System Context = 一个 Context Epoch 开始时渲染的完整 System Context（不可变 provider-cache 前缀）
Context Snapshot = 模型不可见的 JSON 状态，用来比对每个 Source 与上次准入的值
Mid-Conversation System Message = 上下文变化时按时间顺序注入模型的"新有效状态"消息
```

### 7.2 Epoch 的开始与结束

`packages/core/src/session/context-epoch.ts` 是核心。Epoch 开始：
- 第一次完整观察初始化 baseline + snapshot（在任意 prompt 提升之前）。
- 若初始 context 暂时不可用 → 执行停止，prompt 保持 pending 可重试（**不**写一个不完整 baseline）。
- compaction 完成 → 下一次 provider 尝试直接渲染全新 baseline。
- Session 移动 → 清空 epoch，目标 Location 下次运行重新初始化。

Epoch 内：每个 boundary `reconcile` 一次，产出 `Unchanged` / `Updated`（一条 chronological 系统消息）/ `ReplacementReady` / `ReplacementBlocked`。`Updated` 的 snapshot 与消息**原子**推进。

### 7.3 为何 context 变化不唤醒 idle session

`CONTEXT.md` 一条关系："Context source changes never wake idle sessions; the next naturally scheduled Safe Provider-Turn Boundary loads and compares current values lazily." 也就是说，System Context 是**懒采样**在 boundary，而不是 source 变化时主动 push。这是设计意图：避免无效唤醒，也保证 baseline 的确定性。

### 7.4 降级语义

"Unavailable Context" 用 stale-while-revalidate：保留上次有效值，不发 update；或在首次成功加载前干脆省略。它与"成功加载到一个空值"不同——后者可发 removal 文本。

## 8. 自动 Compaction

`packages/core/src/session/compaction.ts`（V2）与 `packages/opencode/src/session/compaction.ts`（V1）。

### 8.1 触发

每次 provider turn 前，runner 估算完整 model-visible request，与"模型窗口 − reserve"比较。reserve = `max(请求/模型 output allowance, 配置的 compaction.buffer)`。超预算且有可压缩 turn → 压缩。

### 8.2 做了什么

Compaction 保留**完整 transcript 持久化**，但把其活动模型表示替换为一个 hidden checkpoint：含结构化滚动 summary + token-bounded 序列化近期 context。**provider-native assistant/reasoning/tool 消息不过边界**——避免签名/加密 reasoning 在前缀变化后失效。

### 8.3 事件与失败

- `session.next.compaction.started.1`：durable 标识本次尝试；delta 是 live-only 进度。
- `session.next.compaction.ended.1`：durable 存最终 summary + 序列化近期 context；**只有**这个完成事件投影一条 model-visible compaction 消息。
- 失败/中断 → 之前的历史边界保持活动。
- 下次 provider 尝试看到 completed compaction → 直接渲染 fresh Context Epoch baseline。

### 8.4 溢出触发

当 provider 在 durable assistant 输出或工具执行**之前**拒绝请求为 context overflow，runner 尝试**一次**溢出触发 compaction，即使本地估算没预测到压力。完成 checkpoint → 用剩余一次物理尝试重建同一逻辑 provider turn。第二次溢出 / compaction 不可用 / durable 输出后溢出 = 普通 terminal failure；恢复从不循环或重放部分副作用。

## 9. 事件与事件流

### 9.1 两种流

- `sessions.events({ sessionID, after })`：**durable** Session 事件流。校验 Session、重放 `after` 之后 durable 事件、继续新事件、排除 live-only 片段、SSE 传输（网络与 embedded 同）。一个 cursor = 一个持久化 aggregate sequence，重连安全。
- `events.subscribe()`：实例级 **live** 流。无重放保证，含连接/心跳/实例销毁生命周期事件。断连后 `ClientError`，消费者**刷新权威状态再显式开新订阅**——错过的不能补。

二者 schema、重放保证、游标、生命周期、失败行为都不同。Session ID **不是** `events.subscribe()` 的可选过滤器。

### 9.2 durable tail 唤醒

durable event tail 唤醒是 advisory 且 edge-triggered。每个活跃 tail 持有一个 capacity-1 dirty signal，wake 后重查 SQLite。重复提交在 tail 忙时 coalesce——因为 durable 行（而非内存通知）保留每个事件与序号。**先订阅 dirty signal 再重放历史**，重放切换时不会丢提交。

### 9.3 事件桥

`packages/opencode/src/event-manifest.ts` 定义事件清单；`event-v2-bridge.ts` 把 V1 事件桥接到 V2 事件流。`packages/core/src/event/` 是 V2 事件原语。

## 10. 周末复盘要点

Day 14 你要追踪一条 prompt 从 `sessions.prompt` 到 `llm.stream` 的完整路径，带文件名+函数名。建议：
- `bun dev` 跑一次真实对话，开 `--inspect`。
- 在 `SessionInput.admit`、`SessionExecution.resume`、`SessionRunCoordinator.run`、`SessionRunner.run`、`runner/llm.ts` 的 `llm.stream` 处各打断点。
- 注意 inbox 提升 → context reconcile → provider turn 的顺序，对照第 4.3 节的安全边界顺序。

## 本周术语对照

| 术语 | 含义 |
|------|------|
| Admitted Prompt | 已准入 inbox 但未进入 Session History 的 user input |
| Prompt Promotion | 原子消费 inbox 行 + 追加 model-visible user message |
| Provider Turn | 一次 provider 请求 + 从该请求投影的响应 |
| Session Drain | 一个进程内执行 span，提升 eligible input 并跑到无续跑；无 durable 身份/转录边界 |
| Context Epoch | 一份 baseline 保持不可变 provider-cache 基线的跨度 |
| Mid-Conversation System Message | 告知模型某 Context Source 新有效状态的 durable chronological 指令 |
| Safe Provider-Turn Boundary | provider 调用前、input 提升与工具结算后那个点 |
| Model Tool Output | Core 执行工具结果的有界投影，持久化在 Session 历史 |
| Managed Tool Output File | 工具输出目录下保留完整过大输出的临时文件 |