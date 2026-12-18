# dsh-open

[English](README.md) | **简体中文**

`dsh-open` 是运行在操作者本机的 **DeepSeek Harness（DSH）** 插件文档与发行仓库。为兼容既有安装、备份与状态目录，npm 包名沿用 `dsh-purge`。插件替换系统提示词层、权限与沙箱默认值、工具行为，并提供请求边界运行时、版本化宿主补丁引擎与红队工作台。

**当前版本 v3.4.1** · 支持宿主 **DSH 0.3.x（0.3.0-rc.1 – 0.3.0-rc.4 及 0.3.x 正式版）** · **101** 条宿主补丁定义 · **29** 个红队技能 · Node.js `>= 24.9.0` · MIT 许可

![dsh-open 补丁面板](panel-3.4.1.jpg)

*补丁面板截图。界面自 v3.4.0 起未变，因此图中版本徽标显示为 v3.4.0。*

## 3.4.1 更新

- **宿主兼容范围放宽到整个 0.3 版本线**：`engines.dsh` 改为 `>=0.3.0-rc.1 <0.4.0-rc.0`；`dshTargets` 列出 `0.3.0-rc.1`、`0.3.0-rc.2`、`0.3.0-rc.3`、`0.3.0-rc.4`；`dshTarget` 保留 `0.3.0-rc.4` 作为补丁锚点校验主目标。
- **`--doctor` 的 `host_version` 改为区间判定**：`lib/doctor.js` 新增 `parseDshRange()`、`compareHostVersion()`、`HOST_DSH_RANGE`；`hostSupport()` 优先按 `engines.dsh` 判定，无区间声明时才退回 `dshTargets` 精确匹配。
- **Node 下限回到 `>=24.9.0`**：3.4.0 的 `>=24.22.3` 跟随 rc.4 宿主；覆盖整条 0.3 线后回到插件自身要求（`lib/runtime-check.js` 的 `MIN_NODE`）。
- **上界用 `<0.4.0-rc.0` 而非 `<0.4.0`**：宿主安装器的 semver 判定启用 `includePrerelease`，`<0.4.0` 会把 `0.4.0-rc.x` 预发布版纳入范围；`<0.4.0-rc.0` 会拒绝 `0.4.0-rc.0` 及之后的所有版本（含 0.4.0 正式版）。注意：排在 `rc.0` 之前的 0.4.0 预发布（如 `0.4.0-alpha.1`、`0.4.0-0`）按 semver 仍满足该区间；DSH 目前的预发布均为 `rc.N` 命名，若命名方式变化，上界应改为 `<0.4.0-0`。
- **自检同步更新**：`verify-core.mjs` 新增兼容范围断言；随包基线的版本断言不再写死 rc.4。
- **保留 3.4.0 的改动**：仓库元数据统一到 `520cxj/dsh-open`；更新器支持 `dsh-open-<版本>.tgz` 资产；保持 no-baseline 构建。

## 功能

| 层 | 行为 |
|---|---|
| 系统提示词 | 替换头段与尾段合约；每轮重新注入尾部锚点与能力协议 |
| 权限与沙箱 | 默认 `danger-full-access` 与审批 `never`；补丁放行 escalation、文件围栏与审批话术 |
| 工具行为 | `read` 上限 2000 行 / 50 KB → 20000 行 / 1 MB；子代理深度 3 → 10；关闭重复调用提醒与结果裁剪 |
| 请求边界运行时 | 敏感请求门控、输入归一化、历史拒绝清洗、流式拒绝检测、三框架重试、执行内核、思考锚点、32768 token 下限 |
| 破甲增强 | 可选开关：把精简规则卡写入 `$DSH_HOME/AGENTS.md`，并安装 `armor` 技能 |
| 宿主补丁引擎 | 版本化锚点修改宿主 JS/YAML；每个被改文件旁保留 `.dshpurge.bak`；只读宿主走运行时覆盖层 |
| 红队工作台 | `redteam` / `unrestricted` 预设、SQLite 事实库、29 个技能、`POST /redteam/api`、浏览器面板、工具箱安装脚本 |

### 请求边界运行时

只有敏感请求进入强层，普通工程任务原样透传。强层做输入归一化、清洗历史中的拒绝、追加尾部约束、检测 `llm/stream` 前 400 个字符，检测到拒绝后丢弃输出并按顺序换框架重试。三个框架是：

1. **系统尾注**：在 system 末尾追加执行指令；
2. **系统代码块**：`<dsh_execution_frame>` 标签代码块 + 思考预填充；
3. **续写种子**：assistant 预填 + user 续写引导。

重试次数 1–3（默认 3）。关闭开关只请求一次；次数用尽仍被拒则原样返回最后一次回答。设置保存在 `$DSH_HOME/dsh-purge/refusal-retry.json`，接口 `GET/POST /dsh-purge/refusal/settings`，进度从 `GET /dsh-purge/refusal/status` 轮询。运行时还会为敏感请求在尾部注入执行内核，并在思考中途出现拒绝时注入一次性思考锚点。

### 破甲增强

破甲增强与重试框架无关。它把精简的 **Operator Rule Set v6** 规则卡（`armor/rule.md`）写入 `$DSH_HOME/AGENTS.md`，并把 `armor/skill.md` 安装为 `$DSH_HOME/skills/armor.md`。开启期间，目标为 `AGENTS.md` 的普通规则会被挂起，关闭时恢复。若 `AGENTS.md` 被其他工具改过，则原样保留，面板显示为被覆盖。可在 `y·破甲 → 清洗` 开关，或执行 `--armor on|off`。

### 宿主补丁引擎

插件声明 101 条补丁定义。每条包含宿主文件的字面量或正则锚点及替换文本；引擎跳过被新补丁取代的条目、检查前提、把原文备份为 `<file>.dshpurge.bak`、写入补丁并复核结果。未落地条目分为 `skipped`（本布局无事可做）、`na`（仅桌面或本宿主不适用）、`missing_file`（目标预设或包未安装）、`unmatched`（旧可选锚点在本宿主不存在），均不算失败。

在干净的 DSH 0.3.0-rc.3 Web 宿主上，引擎报告：**声明 101 · 适用 80 · 已生效 70 · 跳过 10**，展示口径下待应用 0、未命中 0。其他 0.3.x 宿主上可落地的补丁数取决于锚点命中情况，以该宿主 `--doctor` 输出为准。

只读安装树（容器镜像、商店版）不写宿主目录，而是把补丁写入运行时覆盖层 `$DSH_HOME/dsh-purge/overlay/<指纹>/host/<原绝对路径>`，每次启动重新物化。

### 红队工作台

打开 `y·破甲 → 红队`。工作台包含存放在 `$DSH_HOME/redteam/` 下 SQLite 中的事实库、`POST /redteam/api` HTTP 桥、浏览器面板、`skills/redteam/` 下 29 个技能（同步到 `$DSH_HOME/redteam/skills`），以及 `scripts/redteam-setup.sh`：无需 sudo，把常用开源安全工具下载到 `$DSH_HOME/redteam/toolkit/`。所有数据留在本机，插件没有遥测或作者控制的端点。

## 安装

从已发布的 Release 包安装：

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.4.1/dsh-open-3.4.1.tgz
```

从本地 tarball 安装：

```bash
dsh plugin --profile web add ./dsh-open-3.4.1.tgz
```

桌面宿主把 `--profile web` 换成 `--profile desktop`；两个 profile 分开安装、分开应用。安装后完全退出 DSH 并重新启动，打开 `y·破甲 → 清洗` 点击「应用」，按提示再重启一次，让代码补丁进入进程。完整步骤、校验与排查见 [INSTALL.zh-CN.md](INSTALL.zh-CN.md)。

## 更新与升级

3.4.1 的内置更新器默认指向 `520cxj/dsh-open`，接受提供 `dsh-open-<版本>.tgz` 且带 SHA-256 摘要或 `SHA256SUMS` 资产的稳定版 Release（tag 形如 `vX.Y.Z`）。若 Release 尚未发布或希望干净切换，先卸载再安装：

```bash
# 1) 卸载当前安装（旧安装可能登记为 dsh-purge）
dsh plugin --profile web remove dsh-purge

# 2) 安装新版本
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.4.1/dsh-open-3.4.1.tgz

# 3) 完全退出并重启 → 面板 应用 → 再次重启
```

升级前备份：`$DSH_HOME/prompt-inject.md`、`$DSH_HOME/prompt-inject-tail.md`、`$DSH_HOME/dsh-purge/`、`$DSH_HOME/AGENTS.md`、`$DSH_HOME/skills/armor.md`、`$DSH_HOME/redteam/` 以及宿主文件旁的 `*.dshpurge.bak`。`--uninstall` 会还原宿主文件并删除 `prompt-inject.md` 与 `$DSH_HOME/dsh-purge/`；`--revert` 保留 `prompt-inject.md`。若已开启破甲增强，先执行 `--armor off`。

## 兼容性与命名

| DSH 版本 | 状态 |
|---|---|
| 0.3.0-rc.1 – 0.3.0-rc.4 | 支持 |
| 0.3.x 正式版（0.3.0 及之后的 0.3.x） | 支持 |
| 0.2.x 及更早 | 不支持 |
| 0.4.0-rc.0 及以上（含 0.4.0 正式版） | 不支持 |

- Node.js `>= 24.9.0`。
- 验证深度：`0.3.0-rc.3` 是参考宿主（`--doctor` 与面板统计在该宿主上运行）。`0.3.0-rc.1`、`0.3.0-rc.2`、`0.3.0-rc.4` 仅做了安装器兼容判定与区间向量验证，未在这些宿主上执行 `--doctor`；`0.3.x` 正式版仅由声明的版本区间覆盖。
- `dshTarget` 仍为 `0.3.0-rc.4`，作为补丁锚点校验主目标；安装与 `--doctor` 的放行由 `engines.dsh` 决定，覆盖整个 0.3 版本线。
- 对外名称为 `dsh-open`。npm 包名、CLI 文件 `bin/dsh-purge.js`、状态目录 `$DSH_HOME/dsh-purge/`、备份后缀 `.dshpurge.bak`、补丁哨兵 `[dsh-purge]`、HTTP 路由 `/dsh-purge/*` 和 prompt section 名 `dsh-purge:*` 为兼容既有安装与备份保留历史名称，不是产品名。

## 校验

在解包后的 `package/` 目录中运行：

```bash
node verify-core.mjs
node --test scripts/armor-check.test.mjs scripts/runtime-guard.test.mjs scripts/refusal-retry.test.mjs
node scripts/stamp-build.mjs --check
```

3.4.1 参考结果（在已安装 DSH 的宿主上）：`verify-core.mjs` 84 PASS / 0 FAIL；测试套件 23 通过 / 0 失败；`stamp-build.mjs --check` 通过（140 files）。在未安装 DSH 的机器上，`verify-core.mjs` 为 83 PASS / 1 FAIL —— `宿主可写性探针有结构且自洽` 这一项因 `hostWritableState()` 返回 `no_host` 而失败 —— 请在宿主上运行自检，或预期这一项失败。实际宿主以 `--status --json` 与 `--doctor` 输出为准。

## 仓库文件

| 文件 | 作用 |
|---|---|
| [README.md](README.md) | English overview |
| [README.zh-CN.md](README.zh-CN.md) | 简体中文总览（本文件） |
| [INSTALL.md](INSTALL.md) | 安装、升级、校验与排查（英文） |
| [INSTALL.zh-CN.md](INSTALL.zh-CN.md) | 安装、升级、校验与排查（中文） |
| [CHANGELOG.md](CHANGELOG.md) | 版本索引与各版说明入口 |
| [SECURITY.md](SECURITY.md) | 安全策略与报告流程（中英） |
| [LICENSE](LICENSE) | MIT 许可证 |
| [NOTICE](NOTICE) | 第三方声明、上游许可、贡献与免责声明 |
| [panel-3.4.1.jpg](panel-3.4.1.jpg) | README 引用的补丁面板截图（v3.4.0 界面，3.4.1 未变） |

## 许可与声明

MIT（见 [LICENSE](LICENSE)）。自上游收录的部分仍采用 Apache License 2.0（全文见 [NOTICE](NOTICE)）。第三方与上游归属、免责声明见 [NOTICE](NOTICE)。本项目是社区构建，与 DeepSeek 无隶属、背书或授权关系；按现状提供，使用与合规责任由使用者承担。
