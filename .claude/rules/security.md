<!-- generated-from: .agent/rules/security.md -->

# 安全约束

- 仓库不放 API Key、token、私钥。
- 本地安装用 `npm install --ignore-scripts`；干净安装用 `npm ci --ignore-scripts`。未经用户要求不跑 lifecycle scripts。
- Pre-commit 默认阻止 lockfile 提交，除非 `PI_ALLOW_LOCKFILE_CHANGE=1`。
- Pi 默认以启动用户权限运行，没有内置文件系统/进程/网络沙箱。

