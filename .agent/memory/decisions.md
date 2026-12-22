# Project Memory (Compact)

1) **记忆真源** — 决策与例外只写本文件（≤25 条）。上游开发规则仍以根 `AGENTS.md` 为准。
2) **本地 fork** — origin `xiaolitongxue666/pi`，gitea `xiaolitongxue/pi`。默认分支 `main`。
3) **包边界** — `packages/ai` 统一多厂商 LLM API；`packages/agent` 运行时；`packages/coding-agent` 交互 CLI；`packages/tui` 终端 UI。
4) **生成模型表** — 不要手改 `packages/ai/src/models.generated.ts`，改 `packages/ai/scripts/generate-models.ts` 后再生。
5) **检查与测试** — 改代码后 `npm run check`。非 e2e 用 `./test.sh`。未要求时不跑 `npm test` / `npm run build`。
6) **并行会话 Git** — 只提交本会话改过的路径；禁止 `git add -A`、`git reset --hard`、`git stash`、`--no-verify`。
7) **依赖安全** — 直接依赖钉精确版本；安装默认 `--ignore-scripts`。
