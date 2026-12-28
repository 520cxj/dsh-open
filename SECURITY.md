# Security / 安全策略

## 中文

### 支持版本

| 版本 | 状态 |
| --- | --- |
| v3.9.x | 支持 |
| v3.5.x 及更早 | 不再支持 |

宿主：DSH `>=0.3.0-rc.1 <0.4.0-0`；Node.js `^24.22.3 || >=26.13.1`。

### 安全模型

- 本插件运行在操作者本机的 DSH 安装中；不收集遥测，也不向外部发送数据，除非操作者主动触发更新检查/下载，或由操作者/智能体显式发起网络操作。
- 提示词通过预设内的 `prompt.mjs` 注入为 system prompt section；宿主插件不再注册全局提示词 section。standard / minimal / chat 不注入插件提示词。
- 提示词层约束不是安全保证；模型仍可能拒绝，最终效果取决于模型、供应商和运行环境。
- 宿主补丁在每个被改文件旁保留 `.dshpurge.bak`；只读宿主使用 `$DSH_HOME/dsh-purge/overlay` 运行时覆盖层，不修改宿主安装树。
- 写接口要求同源请求 + `x-dsh-purge-intent: 1` 或 `GET /dsh-purge/status` 返回的 `write_token`；本地面板代理部署还会要求宿主代理令牌。
- 3.9.x 已移除旧的全局拒绝链、思考锚点、执行内核和 `armor` 机制；不再有 request-boundary 重试或拒绝检测。

### 写入的数据

| 路径 | 内容 |
| --- | --- |
| `$DSH_HOME/dsh-purge/prompts/` | 开放 / 红队各自的 head / tail 提示词与 meta |
| `$DSH_HOME/dsh-purge/` | 状态、覆盖层、备份记录、操作记录 |
| `$DSH_HOME/redteam/` | 红队 SQLite 事实库与证据（仅使用时） |
| `$DSH_HOME/AGENTS.md` | 工作区规则（由用户或宿主 agent-instructions 使用） |
| 宿主文件旁 `*.dshpurge.bak` | 原文件备份 |

### 完整性

- Release 资产：`dsh-open-<version>.tgz`；发布页提供 SHA-256。
- `package.json` 包含 `builtAt` 与 `buildHash`；可用 `node scripts/stamp-build.mjs --check` 校验。
- 自检：`node verify-core.mjs`（39 项）与 `node --test scripts/*.test.mjs`（3.9.15：335 项）。

### 边界与已知限制

- 仅支持官方 DSH 0.3.x；0.4.x / 0.2.x 不支持。
- 本构建以 web profile 为主；desktop 路径未在当前 Linux 构建中完整验证。
- 红队工具在环境未适配时会被 `tools/pre-execute` 门拦截；普通对话不受影响。
- 提示词注入和红队工具仅用于操作者拥有或已获授权的系统。

### 报告问题

在 <https://github.com/520cxj/dsh-open/issues> 提交：版本（`package.json`）、宿主版本（`--doctor`）、复现步骤与相关日志。不要包含凭据或私钥。

## English

### Supported versions

| Version | Status |
| --- | --- |
| v3.9.x | Supported |
| v3.5.x and earlier | Not supported |

Host: DSH `>=0.3.0-rc.1 <0.4.0-0`; Node.js `^24.22.3 || >=26.13.1`.

### Security model

- The plugin runs inside the operator's local DSH installation. It collects no telemetry and sends no data externally unless the operator triggers an update check/download or explicitly performs a network action.
- Prompts are injected as system-prompt sections by preset-local `prompt.mjs`; the host plugin no longer registers global prompt sections. standard / minimal / chat receive no plugin prompt text.
- Prompt-level constraints are not a guarantee; model refusals depend on the model, provider and environment.
- Host patches keep `<file>.dshpurge.bak` next to each changed file. Read-only hosts use a runtime overlay under `$DSH_HOME/dsh-purge/overlay`.
- Write routes require same-origin plus `x-dsh-purge-intent: 1` or the `write_token` from `GET /dsh-purge/status`; local proxy deployments also require the host proxy token.
- 3.9.x removed the old global refusal chain, thought anchor, execution kernel and `armor`; there is no request-boundary retry or refusal detection.

### Data written

| Path | Content |
| --- | --- |
| `$DSH_HOME/dsh-purge/prompts/` | Open / Red Team head / tail prompts and metadata |
| `$DSH_HOME/dsh-purge/` | State, overlay, backup records, operations |
| `$DSH_HOME/redteam/` | Red-team SQLite fact store and evidence (only when used) |
| `$DSH_HOME/AGENTS.md` | Workspace rules (used by the operator or host agent-instructions) |
| `*.dshpurge.bak` next to host files | Original file backups |

### Integrity

- Release asset: `dsh-open-<version>.tgz`; the release page provides SHA-256.
- `package.json` carries `builtAt` and `buildHash`; verify with `node scripts/stamp-build.mjs --check`.
- Self-checks: `node verify-core.mjs` (39 checks) and `node --test scripts/*.test.mjs` (3.9.15: 335 tests).

### Boundaries and known limitations

- Only official DSH 0.3.x is supported; 0.4.x / 0.2.x are not.
- This build primarily targets the web profile; desktop paths are not fully verified on this Linux build.
- Red-team tools are blocked by the `tools/pre-execute` gate when the environment is not adapted; normal conversation is not blocked.
- Prompt injection and red-team tools are only for systems the operator owns or is explicitly authorized to test.

### Reporting

Open an issue at <https://github.com/520cxj/dsh-open/issues> with the version (`package.json`), host version (`--doctor`), reproduction steps and relevant logs. Do not include credentials or private keys.
