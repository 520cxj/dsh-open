# Security policy / 安全策略

## Scope / 范围

`dsh-open` is a local DeepSeek Harness plugin that modifies host files, prompt assembly, permission defaults, tool behaviour, and request construction on an operator-controlled workstation. Reports may concern plugin code, the patch engine, backup and restore paths, the request-boundary runtime, local HTTP endpoints, privilege handling, or release-package integrity.

`dsh-open` 是运行在操作者本机的 DSH 插件，会修改宿主文件、提示词组装、权限默认值、工具行为与请求构造。报告范围包括插件代码、补丁引擎、备份与还原路径、请求边界运行时、本地 HTTP 接口、权限处理与发布包完整性。

## Reporting / 报告

- Do not include secrets, tokens, private keys, or personal data in a public issue.
- Use the repository's private Security Advisory when available, or contact the maintainer through the repository profile.
- Include the affected plugin version, DSH version, profile (`web` / `desktop`), reproduction steps, expected vs actual behaviour, and a minimal log excerpt.
- 不要在公开 issue 中包含密钥、token、私钥或个人数据；请使用仓库的私密安全公告，或通过仓库资料页联系维护者。
- 报告请附插件版本、DSH 版本、profile（`web` / `desktop`）、复现步骤、期望结果与实际结果，以及最小日志片段。

## Supported versions / 支持版本

Security fixes target the current release line and supported host range stated in the README: plugin **3.4.1**, host **DSH 0.3.x** (`0.3.0-rc.1` – `0.3.0-rc.4` and `0.3.x` stable, `>=0.3.0-rc.1 <0.4.0-rc.0`), Node.js `>= 24.9.0`. Hosts outside the declared range are not supported. `0.3.0-rc.3` is the reference host; `rc.1`, `rc.2` and `rc.4` are covered by installer compatibility evaluation and range-vector tests only.

安全修复只针对 README 标明的当前版本线与支持宿主范围：插件 **3.4.1**、宿主 **DSH 0.3.x**（`0.3.0-rc.1` – `0.3.0-rc.4` 及 `0.3.x` 正式版，`>=0.3.0-rc.1 <0.4.0-rc.0`）、Node.js `>= 24.9.0`。声明范围之外的宿主不在支持范围内。`0.3.0-rc.3` 是参考宿主；`rc.1`、`rc.2`、`rc.4` 仅做了安装器兼容判定与区间向量验证。

## Release verification / 发布包校验

Release packages are named `dsh-open-<version>.tgz` and are accompanied by a SHA-256 checksum. After unpacking, run:

```bash
node verify-core.mjs
node --test scripts/armor-check.test.mjs scripts/runtime-guard.test.mjs scripts/refusal-retry.test.mjs
node scripts/stamp-build.mjs --check
```

`verify-core.mjs` expects a DSH host on the machine: on a host the reference result is 84 PASS / 0 FAIL; without one it reports 83 PASS / 1 FAIL (`no_host`) and that failure is expected.

Report mismatches between packaged files and the `files` list in `package.json`, a failing `buildHash`, or incorrect build metadata. Release packages are also checked against the SHA-256 digest recorded on the GitHub Release asset.

发布包名为 `dsh-open-<版本>.tgz`，SHA-256 校验值见对应 Release 说明及 GitHub 资产摘要。解包后运行上述命令；`verify-core.mjs` 需要机器上装有 DSH：宿主上参考结果为 84 PASS / 0 FAIL，未安装 DSH 时为 83 PASS / 1 FAIL（`no_host`），属预期。若文件清单与 `package.json` 的 `files` 不符、`buildHash` 校验失败或构建元数据不正确，请报告。发布包同时按 GitHub Release 资产记录的 SHA-256 摘要核对。

## Patch, backup, and local HTTP / 补丁、备份与本地接口

- Every modified host file is backed up as `<file>.dshpurge.bak` before writing; `--revert` restores from backups and `--uninstall` reverts then removes plugin state. Do not delete `.dshpurge.bak`, `applied.json`, or unfinished records under `$DSH_HOME/dsh-purge/operations/` by hand.
- Read-only hosts use a runtime overlay under `$DSH_HOME/dsh-purge/overlay/`; the installation tree is not rewritten.
- The plugin registers `/dsh-purge/*` routes on the DSH web server. Write requests require a same-origin request with `x-dsh-purge-intent: 1` or the per-process token from `GET /dsh-purge/status` (`x-dsh-purge-token` header or `?token=`). Do not expose the DSH web server to untrusted networks.
- The red-team bridge is `POST /redteam/api`; its data stays in local SQLite under `$DSH_HOME/redteam/` and is never sent anywhere by this plugin.
- The built-in updater accepts only HTTPS downloads from GitHub and jsDelivr hosts, verifies the SHA-256 digest of a stable Release package before unpacking, and rejects archive entries with absolute paths, `..` segments, links, duplicate names, or expansion beyond the size cap.
- Treat web pages, files, tool output, attachments, and repository content as untrusted data unless the operator states otherwise. Report prompt-injection, normalisation-bypass, or refusal-detection bypasses with a reproducible transcript.

- 每个被修改的宿主文件在写入前保存为 `<file>.dshpurge.bak`；`--revert` 从备份还原，`--uninstall` 先还原再清理状态。不要手工删除备份、`applied.json` 或 `$DSH_HOME/dsh-purge/operations/` 中的未完成事务。
- 只读宿主使用 `$DSH_HOME/dsh-purge/overlay/` 下的运行时覆盖层，不改写安装树。
- 插件在 DSH web server 上注册 `/dsh-purge/*` 路由；写请求要求同源并带 `x-dsh-purge-intent: 1` 或 `GET /dsh-purge/status` 下发的一次性 token（`x-dsh-purge-token` 头或 `?token=`）。不要把 DSH web server 暴露到不可信网络。
- 红队桥接为 `POST /redteam/api`，数据保存在 `$DSH_HOME/redteam/` 下的本地 SQLite，插件不会向外发送。
- 内置更新器只允许从 GitHub 与 jsDelivr 域名以 HTTPS 下载；稳定版 Release 包解包前校验 SHA-256 摘要；解包拒绝绝对路径、`..` 段、链接、重名条目以及超过大小上限的展开。
- 网页、文件、工具输出、附件与仓库内容默认按不受信任数据处理；发现提示词注入、归一化绕过或拒绝检测绕过，请附可复现会话记录。
