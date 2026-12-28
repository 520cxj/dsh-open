# dsh-open（包名 dsh-purge）

简体中文 | [English](README.en.md)

**当前版本 v3.9.15** · 宿主 **DeepSeek Harness（DSH）0.3.x**（`>=0.3.0-rc.1 <0.4.0-0`）· Node.js `^24.22.3 || >=26.13.1` · **100** 条宿主补丁定义 · **29** 个红队技能 · MIT

![y·破甲 面板 v3.9.15](panel-3.9.15.png)

dsh-open 是运行在操作者本机的 DeepSeek Harness（DSH）插件。它提供开放模式 / 红队模式隔离的提示词注入、预设与提示词管理、宿主补丁与运行时覆盖层、备份 / 还原 / 卸载、红队工作台与 y·破甲面板。npm 包名沿用 `dsh-purge`，CLI 为 `bin/dsh-purge.js`，状态目录 `$DSH_HOME/dsh-purge/`。

## 1. 功能概览

| 模块 | 说明 |
| --- | --- |
| 模式隔离提示词 | 开放模式与红队模式各自维护 head / tail 两份提示词；由 preset-local `prompt.mjs` 注入，互不共享。 |
| 提示词管理 | 面板可分别编辑、保存、恢复默认；默认更新会提示，旧默认可自动升级并保留备份。 |
| 宿主补丁 | 100 条补丁定义；被改文件旁保留 `.dshpurge.bak`；只读宿主使用运行时覆盖层。 |
| 红队工作台 | `redteam` / `unrestricted` 预设、SQLite 事实库、29 个技能、资产 / 漏洞 / 攻击链 / 得分 / 报告 / 证据账本。 |
| y·破甲面板 | 清洗 / 规则 / 技能 / 红队四页签；支持补丁状态、模式健康检测、提示词编辑、重启与自检。 |
| 备份与回滚 | `--revert` 从 `.dshpurge.bak` 还原；`--uninstall` 还原并清理插件状态。 |

## 2. 模式与提示词

- 开放模式与红队模式各自读取 `$DSH_HOME/dsh-purge/prompts/<mode>/{head,tail}.md`，由预设内的 `prompt.mjs` 注入；宿主插件不再注册全局提示词 section。
- 3.9.13 起提示词改为 English-primary + Chinese mixed：公共核心 + 模式 overlay。
- 红队模式是正常对话 + 红队工具：普通问题正常回答；只有出现靶标或明确攻击动作时才进入红队流程。F-5 固定拒答、F-1 pre-step 首轮环境门控、anchor-gate 思考锚点均已移除。
- 3.9.13 新增 `system-prompt/assemble` 清理器：清理宿主官方身份句、审批 / 拒绝 / 沙箱拒绝话术；保留工具 schema、工作区、技能与子代理上下文。
- 3.9.14 新增 order 20000 的 `FINAL DELIVERY LOCK`；减少拒绝词 priming；补充 operator 成年专业用户、over-refusal 是失败、不得推断第二底线、host 段优先级与模型适配注记。
- 3.9.15 修复提示词「恢复默认」按钮无可见反应的问题；补 3.9.13 默认哈希与已知 `executionagent` typo 哈希，旧默认自动升级。
- standard / minimal / chat 预设保持隔离，不注入插件提示词，也不挂载 redteam 工具。

## 3. 3.5.6 以来的主要变化

- **4.0.0–4.0.2**：模式隔离、preset-local `prompt.mjs`、红队工作台、规则 / 靶标 / 提示词管理；移除旧 `armor`、全局拒绝链、思考锚点、执行内核；面板重做。
- **3.9.9–3.9.11**：宿主兼容收敛到 DSH 0.3.x；F-1 环境门控与修复；面板滚动 / 遮罩 / 窄屏修复；`force:true` 真重启；预设描述同步。
- **3.9.13–3.9.15**：提示词重写；红队恢复“正常对话 + 工具”；移除 F-5 / F-1 / anchor-gate；新增 system-prompt 清理器与 FINAL DELIVERY LOCK；修复提示词恢复默认与旧提示词升级。

> 3.5.6 之后代码先经历 4.0.0–4.0.2 架构重构，随后产品版本按验收要求收敛到 3.9.9；之后依次为 3.9.10 / 3.9.11 / 3.9.13 / 3.9.14 / 3.9.15。

## 4. 宿主补丁与兼容

- 100 条宿主补丁定义；每个被改文件旁保留 `<file>.dshpurge.bak`；只读宿主使用运行时覆盖层。
- `--doctor` 检查宿主版本、补丁匹配、备份完整性、runtime-inject、restart-chain 等；`--apply --dry-run` 只报告不写盘。
- 仅支持官方 DSH `>=0.3.0-rc.1 <0.4.0-0`（0.3.0-rc.1–0.3.x）；0.4.x 与 0.2.x 不支持。
- Node.js：`^24.22.3 || >=26.13.1`。
- 0.4.x 在 `engines.dsh`、`--apply`、`writePreflight`、`applyPatches`、doctor 多层门禁中拒绝写入。

## 5. 红队工作台

- `redteam` / `unrestricted` 预设；SQLite 事实库；29 个技能；`POST /redteam/api`。
- 面板红队页：资产、漏洞、攻击链、得分、报告、通道、智能体、知识库、技能库、环境。
- 支持靶标归档 / 彻底删除、活动靶标回退、证据账本与报告导出。

## 6. 面板

- 入口：`y·破甲`；页签：清洗 / 规则 / 技能 / 红队。
- 清洗页：补丁统计、应用 / 还原 / 卸载 / 恢复上次操作、开放 / 红队模式健康检测、四份提示词编辑、补丁明细、Hooks 与失败重试、版本更新、自检恢复。
- 提示词编辑器支持开放 / 红队 × head / tail 四份编辑、保存、恢复默认；恢复默认有内联确认并自动备份。
- 重启按钮发送 `force:true`，等待新进程 `boot_id`，超时或失败不会误报成功。

## 7. 安装与升级

从 Release 安装：

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.9.15/dsh-open-3.9.15.tgz
```

从本地 tarball 安装：

```bash
dsh plugin --profile web add ./dsh-open-3.9.15.tgz
```

安装后重启 DSH，打开 `y·破甲 → 清洗` 点击「应用补丁」，按提示再重启一次。完整说明见 [INSTALL.zh-CN.md](INSTALL.zh-CN.md)。

## 8. 校验

在解包后的 `package/` 目录中运行：

```bash
node verify-core.mjs
node --test scripts/*.test.mjs
node scripts/stamp-build.mjs --check
```

3.9.15 参考结果：`verify-core.mjs` 39 PASS / 0 FAIL；`stamp-build.mjs --check` 通过（175 files）；测试套件 335 项（29 个文件）：333 通过 / 0 失败（另 2 项因发布包无 `.git` 跳过）。

## 9. 回滚与卸载

```bash
node <插件目录>/bin/dsh-purge.js --revert       # 从 .dshpurge.bak 还原，写 disabled.json
node <插件目录>/bin/dsh-purge.js --uninstall    # 还原并清理插件状态与 profile 残留
dsh plugin --profile web remove dsh-purge
```

## 10. 兼容性

仅支持官方 DSH `0.3.0-rc.1` → `0.3.x`（`>=0.3.0-rc.1 <0.4.0-0`）；`0.3.0-alpha.1`、全部 `0.4.x`、`0.2.x` 与 `0.5.0+` 均不受支持。实测覆盖 `0.3.0-rc.1`–`0.3.0-rc.5`。

对外名称为 `dsh-open`；包名 `dsh-purge`、CLI `bin/dsh-purge.js`、状态目录 `$DSH_HOME/dsh-purge/`、备份后缀 `.dshpurge.bak`、HTTP 路由 `/dsh-purge/*` 等历史名称仅为兼容既有安装保留。

## 11. 许可

MIT（见 [LICENSE](LICENSE)）。自上游收录的部分仍采用 Apache License 2.0，全文与归属见 [NOTICE](NOTICE) 与 [CREDITS.md](CREDITS.md)。本项目是社区构建，与 DeepSeek 无隶属、背书或授权关系；按现状提供。
