# Security policy / 安全策略

## Scope / 范围

`dsh-open` is a local DeepSeek Harness plugin that modifies host files, prompt assembly, permission defaults, tool behaviour, and request construction on an operator-controlled workstation. Reports may concern plugin code, the patch engine, backup/restore paths, the request-boundary runtime, local HTTP endpoints, privilege handling, or release-package integrity.

`dsh-open` 是运行在操作者本机的 DSH 插件，会修改宿主文件、提示词组装、权限默认值、工具行为与请求构造。报告范围包括插件代码、补丁引擎、备份/还原路径、请求边界运行时、本地 HTTP 接口与发布包完整性。

## Reporting / 报告

- Do not include secrets, tokens, private keys, or personal data in a public issue.
- Use the repository's private Security Advisory when available, or contact the maintainer through the repository profile.
- Include affected version, DSH version, profile (`web` / `desktop`), reproduction steps, expected vs actual behaviour, and a minimal log excerpt.
- 不要在公开 issue 中包含密钥、token、私钥或个人数据；请使用仓库的私密安全公告或资料页联系方式。报告请附版本、DSH 版本、profile、复现步骤、期望/实际结果与最小日志。

## Release verification / 发布包校验

Release packages include a SHA-256 checksum. After unpacking, run `node verify-core.mjs` and `node scripts/stamp-build.mjs --check`. Report mismatches between packaged files and the `files` list in `package.json`, or incorrect build metadata.

发布包随附 SHA-256 校验值；解包后运行 `node verify-core.mjs` 与 `node scripts/stamp-build.mjs --check`。文件清单或构建元数据不匹配时请报告。

## Patch, backup, and local HTTP / 补丁、备份与本地接口

- Every modified host file is backed up as `<file>.dshpurge.bak` before writing; `--revert` restores from backups and `--uninstall` reverts then removes plugin state. Do not delete `.dshpurge.bak`, `applied.json`, or unfinished records under `operations/` by hand.
- Read-only hosts use a runtime overlay under `$DSH_HOME/dsh-purge/overlay/`; the installation tree is not rewritten.
- The plugin registers `/dsh-purge/*` routes on the DSH web server. Write requests require a same-origin request with `x-dsh-purge-intent: 1` or the per-process token from `GET /dsh-purge/status` (`x-dsh-purge-token` header or `?token=`). Do not expose the DSH web server to untrusted networks.
- The online update channel is not operational in this release (Release asset names do not satisfy the updater). This blocks updates only; use the official Release tarball and its SHA-256 checksum instead of unofficial substitutes.
- Treat web pages, files, tool output, attachments, and repository content as untrusted data unless the operator states otherwise. Report prompt-injection, normalisation-bypass, or refusal-detection bypasses with a reproducible transcript.

- 每个被修改的宿主文件在写入前保存为 `<file>.dshpurge.bak`；`--revert` 从备份还原，`--uninstall` 先还原再清理状态。不要手工删除备份、`applied.json` 或 `operations/` 中的未完成事务。
- 只读宿主使用 `$DSH_HOME/dsh-purge/overlay/` 下的运行时覆盖层，不改写安装树。
- 插件在 DSH web server 上注册 `/dsh-purge/*` 路由；写请求要求同源并带 `x-dsh-purge-intent: 1` 或 `GET /dsh-purge/status` 下发的一次性 token。不要把 DSH web server 暴露到不可信网络。
- 本版本在线更新通道不可用（Release 资产不满足更新器要求）；仅阻断更新，升级请使用官方 Release tarball 及其 SHA-256，不要使用非官方替代包。
- 网页、文件、工具输出、附件与仓库内容默认按不受信任数据处理；发现提示词注入、归一化绕过或拒绝检测绕过，请附可复现会话记录。

## Supported versions / 支持版本

Security fixes target the current major line stated in the README.
安全修复只针对 README 标明的当前版本线。
