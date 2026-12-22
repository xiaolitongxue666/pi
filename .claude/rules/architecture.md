<!-- generated-from: .agent/rules/architecture.md -->

# 架构规则

- 本仓是 Pi Agent Harness monorepo。核心包：`packages/ai`、`packages/agent`、`packages/coding-agent`、`packages/tui`。
- 上游开发规则真源是根 `AGENTS.md`。本目录只放本地布局指针与摘要，不替代上游正文。
- 决策只写 `.agent/memory/decisions.md`。
- `packages/ai/src/models.generated.ts` 由 `packages/ai/scripts/generate-models.ts` 生成，不要手改生成物。

