# OpenCode 学习要点文档索引

> 每周学习前先读对应的要点文档，再按 `LEARNING_PLAN.md` 精读代码。
> 所有要点文档基于仓库真实代码与 `CONTEXT.md` / `specs/v2/` 规约编写。

## 文档清单

| 周次 | 文档 | 核心问题 |
|------|------|----------|
| 前置 | [`../LEARNING_PLAN.md`](../../LEARNING_PLAN.md) | 28 天日程与每日勾选清单 |
| 第一周 | [`week-1-overview.md`](week-1-overview.md) | 一次 `opencode` 启动到能对话经历了什么？ |
| 第二周 | [`week-2-session-runtime.md`](week-2-session-runtime.md) | durable Session 的完整生命周期是什么？ |
| 第三周 | [`week-3-context-tools-providers.md`](week-3-context-tools-providers.md) | 上下文如何组装、工具如何执行、Provider 如何适配？ |
| 第四周 | [`week-4-client-sdk-deepdive.md`](week-4-client-sdk-deepdive.md) | 对外契约、嵌入用法、专题深挖怎么做？ |

## 使用方法

1. **每天开始前**：读当天所在周的要点文档对应小节（每篇按 Day 划分了小节）。
2. **读代码时**：对照要点文档里的"关键约束"与"术语对照"，遇到歧义查 `CONTEXT.md`。
3. **每天结束后**：回 `LEARNING_PLAN.md` 勾选 checkbox，在学习日志表追加一行。
4. **每周末**：做要点文档末尾的"复盘要点"产出。

## 关键参考（随时查阅）

| 主题 | 位置 |
|------|------|
| 领域语言词典 | `CONTEXT.md` |
| 风格指南与 V2 约束 | `AGENTS.md` |
| Effect 规则 | `packages/opencode/AGENTS.md` |
| V2 设计规约 | `specs/v2/*.md` |
| 公开文档 | `packages/docs/` |
| OpenAPI | `packages/docs/openapi.json` |
