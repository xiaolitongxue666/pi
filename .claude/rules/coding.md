<!-- generated-from: .agent/rules/coding.md -->

# 编码规范

- TypeScript。根配置检查的代码只用可擦除语法（无 parameter properties、`enum`、`namespace`、`import =`、`export =`）。
- 禁止 `any`（除非绝对必要）。禁止 inline / dynamic import，只用顶层 import。
- 外部 API 类型以 `node_modules` 为准，不要猜。
- 键位必须可配置，默认写入 `DEFAULT_EDITOR_KEYBINDINGS` 或 `DEFAULT_APP_KEYBINDINGS`。
- 直接外部依赖钉死精确版本。依赖与 lockfile 变更按代码审查。
- 完整上游约定见根 `AGENTS.md`。

