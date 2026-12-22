<!-- generated-from: .agent/rules/testing.md -->

# 测试规范

- 改代码后跑 `npm run check`（不含测试）。
- 非 e2e：仓库根 `./test.sh`。不要直接跑完整 vitest（含会在有 endpoint/auth 环境变量时激活的 e2e）。
- 单测从包根跑：`node ../../node_modules/vitest/dist/cli.js --run test/specific.test.ts`。
- `packages/coding-agent/test/suite/` 用 `test/suite/harness.ts` 与 faux provider，不用真实 API Key。
- 上游禁止在未要求时跑 `npm run build` 或 `npm test`。

