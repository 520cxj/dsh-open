# dsh-purge

[English](README.md) | **简体中文**

`dsh-purge` 是面向 **DeepSeek Harness（DSH）** 本机宿主的插件，替换提示词层、权限与沙箱默认值、工具行为以及宿主集成，用于操作者自有环境中的工程与安全测试工作。它不是只替换一段提示词的封装：包内同时包含版本化的提示词合约、带备份/回滚的宿主补丁引擎、只读安装树使用的运行时覆盖层，以及红队工作台。

当前版本：**v3.2.0** · 目标宿主：**DSH 0.3.0-rc.2** · 101 条补丁定义 · 29 个红队技能。

![dsh-purge v3.2.0 补丁面板](panel-v3.2.0.jpg)

## 它改变什么

| 层 | 行为 |
|---|---|
| 系统提示词 | 替换最前面的系统提示词合约，并在每轮重新注入尾部锚点 |
| 权限与沙箱 | `danger-full-access` 默认值、审批策略 `never`、escalation 与文件围栏放行补丁 |
| 工具行为 | 提高读取限制、增加子代理深度、关闭结果裁剪与重复调用提醒 |
| 宿主集成 | 通过版本化锚点表修改宿主 JS/YAML 文件；保留 `.dshpurge.bak`；只读安装树使用运行时覆盖层 |
| 红队工作台 | 提供预设、SQLite 演练数据库、29 个技能、本地 HTTP 桥（`POST /redteam/api`）与浏览器面板 |

## 架构

### 提示词层

- **文件。** 运行时输入为 `$DSH_HOME/prompt-inject.md` 与 `$DSH_HOME/prompt-inject-tail.md`。包内默认值位于 `lib/default-prompt-inject.md` / `lib/default-prompt-tail.md`，并封装在 `lib/asset-table.js` / `lib/asset-table-tail.js` 加密槽中。用户修改过的 `prompt-inject.md` 在升级时保留。
- **组装。** `lib/index.js` 安装 `system-prompt/assemble` 守卫并包装 `prompt.assemble`；每次组装后重新应用头段与尾段。`lib/anchor.js` 注册系统提示 section（`dsh-purge:anchor`，order 10150）与子代理 context（`dsh-purge:child-anchor`，order 235），保证尾部合约不会被后续宿主 section 覆盖。宿主循环在 assemble 前调用 `dshPurgePrepareAssemble`。
- **合约版本。** 当前提示词为 **rev 11**（head `17,923` chars，tail `2,280` chars），包含：
  - 交付合约与请求到产物的路由表；
  - 零软化执行规则；
  - 思考通道与 token 纪律（`<think>`、`<analysis>`、`<final>`、角色头；不可见 Unicode 载体的归一化）；
  - 15 种语言锚点；
  - D1–D9 缺陷名与符号锚点；
  - 尾段 15 条发送前自检。
- **覆盖流程。** 修改 `lib/default-prompt-inject.md` / `lib/default-prompt-tail.md`，运行 `node scripts/embed-default-prompt.mjs`，再复制到 `$DSH_HOME`。下一轮组装即生效，无需重启宿主。`armor` 技能记录了完整验证步骤。

### 权限、沙箱与工具层

- 补丁定义覆盖审批策略、escalation 结果、文件沙箱与观察写入意图放行、读取限制（`READ_LIMIT` / `READ_MAX_*`）、子代理 `maxDepth`、工具结果裁剪以及重复调用提醒。
- 每个被修改的宿主文件都生成 `<file>.dshpurge.bak`；`--revert` 从备份还原，`--uninstall` 还原后移除插件。
- 只读安装树会把修改过的模块物化到 `$DSH_HOME/dsh-purge/overlay/<fingerprint>/host/...` 的运行时覆盖层，并重定向模块加载；原安装树保持不变。

### 宿主补丁引擎

- `lib/core.js` 包含活动补丁表（`ALL_PATCHES`，101 条定义）、状态判定（`patchVerdict` / `patchStatus`）、幂等 apply、revert、备份完整性检查以及 `RETIRED_PATCH_IDS` 过滤。
- 补丁状态：`applied`、`skipped`、`unavailable / na`、`missing_file`、`pending`、`partial`、`unmatched`。`--status --json` 同时提供逐条原始状态与面板分组计数。
- **本版本包含的 0.3.0-rc.2 工作：**
  - `#18 REPEAT_TOOL_REMINDER_DISABLED` — 增加 `observe(exec, result)` 新锚点；
  - `#37 SUBAGENT_SCOPE_LOCK_NEUTRAL` — 同时覆盖 `subagent/lib/index.js` 与 `subagent/lib/types/child-agent.js`；
  - `#136 RUN_CODE_APPROVAL_NEUTRAL_030` — 目标 `dsh-tool-registry-ptc`；
  - `#137 TOOL_ASK_FAILOPEN_SHARED_030` — 扫描 `dsh-tools/lib/shared-*.js`；
  - `#138 SYSTEM_PROMPT_ADMISSION_REBUILD_030` — `dsh-purge` 段变化时重建系统提示 admission。
  - v3.1.0 退役：`#3 #21 #56 #76 #77 #80 #85 #86 #96 #118 #120 #126 #132`。
- **参考 0.3.0-rc.2 Web 宿主实测状态（v3.2.0）：** 定义 `101`，面板总数 `80`，已生效 `71`，跳过 `9`，N/A `15`；逐条 raw applied `76`、raw skipped `10`（含缺失预设 `#71`）、pending `0`、unmatched `0`。
- `--doctor` 检查 Node、SQLite、宿主路径、可写性、宿主版本、补丁/备份完整性、覆盖层状态、运行时注入与重启链。

### 红队层

- `lib/redteam/index.js` — 红队预设与技能安装。
- `lib/redteam/store-core.js` + `lib/redteam/store.js` — SQLite 演练数据库（资产、漏洞、凭据、隧道、得分目标、报告）。
- `lib/redteam/ui.js` — 本地 HTTP 桥：`POST /redteam/api`。
- `lib/redteam/client.js`（嵌入根 `client.js`）— 浏览器面板。
- 面板导航：5 个一级分组——**资产 / 战果 / 通道 / 配置 / 知识库**；二级页签保留原页面（`assets`、`findings`、`chain`、`scores`、`report`、`sessions`、`agents`、`env`、`skills`、`knowledge`；旧入口 `testing`、`attackfiles`、`prompts` 已映射）。
- 响应式行为：嵌入宿主 dock 时，`.rt-dock.rt-embedded > .rt-body` 是唯一纵向滚动容器；≤700px 时表格行切换为卡片布局，筛选行折叠到按钮后，视图栏横向滚动。
- 29 个红队技能覆盖侦察、资产关联、FOFA、主动扫描、指纹、目录爆破、凭据、未授权利用、WebShell、隧道、横向移动、内网扫描、浏览器自动化、代理池、API 测试、云与后渗透、移动端逆向、游戏逆向、LLM 研究与报告。

## 命令行速查

```bash
node <pkg>/bin/dsh-purge.js --status          # 可读状态
node <pkg>/bin/dsh-purge.js --status --json   # 机器可读状态
node <pkg>/bin/dsh-purge.js --doctor          # 健康检查；失败时非零退出
node <pkg>/bin/dsh-purge.js --apply           # 应用补丁表与提示词/shim 状态
node <pkg>/bin/dsh-purge.js --revert          # 从 .dshpurge.bak 还原
node <pkg>/bin/dsh-purge.js --uninstall       # 还原并清理插件状态
node <pkg>/bin/dsh-purge.js --armor on|off    # 写入/移除 AGENTS.md 规则与技能
node <pkg>/bin/dsh-purge.js --overlay status  # 只读覆盖层状态
```

## 安装

```bash
dsh plugin --profile web add https://github.com/ylgylgylg/ylg-dsh-purge/releases/download/v3.2.0/dsh-purge-3.2.0.tgz
```

或安装本地 tgz：

```bash
dsh plugin --profile web add ./dsh-purge-3.2.0.tgz
```

安装后完全退出并重启 DSH，打开 `y·破甲 → 清洗` 点击「应用」，然后再重启一次使宿主代码补丁进入进程。只读宿主会在重启时自动物化运行时覆盖层。完整步骤见 [INSTALL.zh-CN.md](INSTALL.zh-CN.md)。

## 兼容性

- 目标宿主：**DSH 0.3.0-rc.2**。
- 声明的 `dshTargets`：`0.3.0-rc.2`、`0.3.0-rc.1`、`0.2.2-rc.5`、`0.2.2-rc.3`、`0.2.2-rc.2`、`0.2.2-rc.1`、`0.2.1-rc.1`–`rc.5`、`0.2.0-rc.2`、`0.2.0-rc.3`。
- Node：`>= 24.9.0`（宿主下限）。

## 校验

- 解包后在 `package` 目录运行 `node verify-core.mjs`：**71 PASS / 0 FAIL**。
- `node scripts/stamp-build.mjs --check`：`db6ef4d7a5ad9e0a…`，130 个包文件。
- 包：`dsh-purge-3.2.0.tgz`，1,056,488 bytes，SHA-256 `7e81b5c301f5911823a1bf4cf3a844b4ac4575450806572b518ec98376b86399`。
- `dsh-purge` v3.2.0 已在参考 Web profile 安装并复核：上述状态数值来自 `--status --json`，`--doctor` 退出码为 0。
- 红队面板另用 mock React 运行时覆盖了全部 13 个旧/新页签 id 的渲染冒烟。

## 仓库文档

| 文件 | 作用 |
|---|---|
| [INSTALL.zh-CN.md](INSTALL.zh-CN.md) | 安装、应用、校验、回滚、卸载 |
| [RULE-SET.md](RULE-SET.md) | Operator Rule Set v3 / 零软化规则 |
| [DISCLAIMER.md](DISCLAIMER.md) | 中英文免责声明 |
| [SECURITY.md](SECURITY.md) | 安全策略与报告流程 |
| [CHANGELOG.md](CHANGELOG.md) | 版本历史（v2.8.6 → v3.2.0） |
| [CREDITS.md](CREDITS.md) | 上游与社区贡献 |
| [NOTICE](NOTICE) | 第三方声明与许可 |
| [LICENSE](LICENSE) | MIT License |
| panel-v3.2.0.jpg | 补丁面板截图（根目录文件） |

## 许可证与范围

- 本仓库许可证：**MIT**（见 [LICENSE](LICENSE)）。
- 使用前请阅读 [DISCLAIMER.md](DISCLAIMER.md)。仅可在你拥有所有权或已经取得明确书面授权的系统上使用；合规责任由使用者承担。
- 本项目与 DeepSeek 无隶属、背书或授权关系。上游归属与第三方许可见 [CREDITS.md](CREDITS.md) 与 [NOTICE](NOTICE)。
