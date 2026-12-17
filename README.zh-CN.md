# dsh-open

[English](README.md) | **简体中文**

`dsh-open` 是 DeepSeek Harness（DSH）本机宿主的插件文档与发行说明仓库。插件替换提示词层、权限与沙箱默认值、工具行为，并提供请求边界运行时、宿主补丁引擎和红队工作台。

当前版本 **v3.3.4** · 目标宿主 **DSH 0.3.0-rc.3** · 宿主补丁定义 **101 条** · Node.js `>= 24.9.0` · MIT 许可

![dsh-open 补丁面板](panel-v3.3.4.jpg)

## 更新与升级

**在线更新通道不可用。** 内置更新器只接受稳定版 Release（tag 形如 `vX.Y.Z`），且要求资产 `dsh-purge-<版本>.zip`、`SHA256SUMS` 与 `stable` / `beta` 分支；本仓库只发布 `dsh-open-<版本>.tgz`，因此更新检测返回无候选，原地更新无法完成。升级必须先卸载再安装：

```bash
dsh plugin --profile web remove dsh-open      # 旧安装登记名可能为 dsh-purge
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.3.4/dsh-open-3.3.4.tgz
# 完全退出并重启 DSH → y·破甲 → 清洗 → 应用 → 再重启一次
```

桌面宿主把 `--profile web` 换成 `--profile desktop`。升级前备份 `$DSH_HOME/prompt-inject.md`、`$DSH_HOME/prompt-inject-tail.md`、`$DSH_HOME/dsh-purge/` 与 `$DSH_HOME/redteam/`；`--uninstall` 会删除头段文件与 `$DSH_HOME/dsh-purge/`。

## 功能

| 层 | 行为 |
|---|---|
| 系统提示词 | 替换首尾提示词合约，每轮重注尾部锚点与能力协议 |
| 权限与沙箱 | 默认 `danger-full-access`、审批 `never`，放行 escalation 与文件围栏 |
| 工具行为 | 调整读取上限、子代理深度、结果裁剪与重复调用提醒 |
| 请求边界运行时 | 敏感请求门控、输入归一化、历史拒绝清洗、流式拒绝检测、三框架重试、执行内核、思考锚点 |
| 宿主补丁引擎 | 版本化锚点表修改宿主 JS/YAML；保留 `.dshpurge.bak`；只读宿主走运行时覆盖层 |
| 红队工作台 | 预设、SQLite 数据、29 个技能、`POST /redteam/api` 与浏览器面板 |

**破甲/重试框架**：检测到拒绝后丢弃该次输出，按顺序在三套框架（系统尾注 / 系统代码块 / 续写种子）之间切换重发，次数 1–3（默认 3）；关闭后只请求一次，次数用完原样返回最后一次回答。它只影响重试，与「破甲增强」（`AGENTS.md` 规则 + `armor` 技能）无关。

## 安装

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.3.4/dsh-open-3.3.4.tgz
```

安装后完全退出并重启 DSH，打开 `y·破甲 → 清洗` 点击「应用」，再重启一次。完整步骤、校验与故障排查见 [INSTALL.zh-CN.md](INSTALL.zh-CN.md)。

## 兼容性与命名

- 目标宿主 DSH `0.3.0-rc.3`；`dshTargets` 声明 `0.3.0-rc.3`、`0.3.0-rc.2`、`0.3.0-rc.1`、`0.2.2-rc.5` 至 `0.2.2-rc.1`、`0.2.1-rc.1`–`rc.5`、`0.2.0-rc.2`、`0.2.0-rc.3`。
- 对外名称为 `dsh-open`。状态目录 `$DSH_HOME/dsh-purge/`、备份后缀 `.dshpurge.bak`、补丁哨兵 `[dsh-purge]`、HTTP 路由 `/dsh-purge/*` 和 prompt section 名 `dsh-purge:*` 为兼容既有安装保留，不作为产品名使用。

## 校验

```bash
node verify-core.mjs
node --test scripts/runtime-guard.test.mjs scripts/refusal-retry.test.mjs
node scripts/stamp-build.mjs --check
```

## 仓库文件

| 文件 | 作用 |
|---|---|
| [README.md](README.md) | English overview |
| [README.zh-CN.md](README.zh-CN.md) | 本文 |
| [INSTALL.md](INSTALL.md) | 英文安装、升级、校验与排查 |
| [INSTALL.zh-CN.md](INSTALL.zh-CN.md) | 安装、升级、校验与排查 |
| [SECURITY.md](SECURITY.md) | 安全策略与报告流程（中英） |
| [LICENSE](LICENSE) | MIT 许可证 |
| [NOTICE](NOTICE) | 第三方声明、上游许可、贡献与免责声明 |
| `panel-v3.3.4.jpg` | 补丁面板截图 |

## 许可与声明

MIT（见 [LICENSE](LICENSE)）。第三方与上游归属、免责声明见 [NOTICE](NOTICE)。本项目与 DeepSeek 无隶属、背书或授权关系；按现状提供，使用风险与合规责任由使用者承担。
