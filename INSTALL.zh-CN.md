# 安装、升级与排查

[English](INSTALL.md) | **简体中文**

## 环境

- DSH：`0.3.0-rc.1` – `0.3.x` 正式版（`dsh --version`），支持区间 `>=0.3.0-rc.1 <0.4.0-rc.0`
- Node.js：`>= 24.9.0`（`node -v`）
- Profile：`web` 或 `desktop`，两者分开安装、分开应用；本文以 `web` 为例
- profile 与状态盘可写；只读宿主使用运行时覆盖层
- 验证深度：`0.3.0-rc.3` 是参考宿主（`--doctor` 与面板统计在该宿主上运行）；`rc.1`、`rc.2`、`rc.4` 仅做了安装器兼容判定与区间向量验证，`0.3.x` 正式版仅由声明的版本区间覆盖

`$DSH_HOME` 未设置时由宿主解析（通常为 `~/.dsh`）。插件以包名 `dsh-purge` 安装，仓库与 Release 资产名为 `dsh-open`。

## 安装

从已发布的 Release 包安装：

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.4.1/dsh-open-3.4.1.tgz
```

从本地 tarball 安装：

```bash
dsh plugin --profile web add ./dsh-open-3.4.1.tgz
```

桌面宿主把 `--profile web` 换成 `--profile desktop`。安装完成后确认 profile 的 `package.json` 中 `dsh.profile.bundles` 包含 `dsh-purge`；用 `dsh plugin --profile web list` 查看依赖。宿主版本不在 `>=0.3.0-rc.1 <0.4.0-rc.0` 内时，`engines.dsh` 会拒绝安装。

## 首次应用

1. 完全退出 DSH 并重新启动（不是只关闭窗口）；
2. 打开 `y·破甲 → 清洗`；
3. 点击「应用」；
4. 出现重启对话框时点「现在重启」；没有对话框就再完全退出并启动一次。

只读宿主或容器环境使用运行时覆盖层，不改写宿主安装目录，覆盖层在每次启动时重新物化。干净的 DSH 0.3.0-rc.3 Web 宿主上，面板统计为 **声明 101 · 适用 80 · 已生效 70 · 跳过 10**，展示口径下待应用 0、未命中 0。其他 0.3.x 宿主取决于锚点命中情况，以 `--doctor` 输出为准。

## 升级

升级前备份：`$DSH_HOME/prompt-inject.md`、`$DSH_HOME/prompt-inject-tail.md`、`$DSH_HOME/dsh-purge/`、`$DSH_HOME/AGENTS.md`、`$DSH_HOME/skills/armor.md`、`$DSH_HOME/redteam/` 以及宿主文件旁的 `*.dshpurge.bak`。若已开启破甲增强，先执行 `--armor off`。`--uninstall` 会还原宿主文件并删除 `prompt-inject.md` 与 `$DSH_HOME/dsh-purge/`；`--revert` 保留 `prompt-inject.md`。

3.4.1 的内置更新器默认指向 `520cxj/dsh-open`，接受提供 `dsh-open-<版本>.tgz` 且带 SHA-256 摘要或 `SHA256SUMS` 资产的稳定版 Release（tag 形如 `vX.Y.Z`）。若尚无匹配 Release，或希望干净切换，先卸载再安装：

```bash
# 1) 卸载当前安装（旧安装可能登记为 dsh-purge）
dsh plugin --profile web remove dsh-purge

# 2) 安装新版本
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.4.1/dsh-open-3.4.1.tgz

# 3) 完全退出并重启 → 面板 应用 → 再次重启
```

## 校验

`<插件目录>` 通常为 `$DSH_HOME/profiles/web/node_modules/dsh-purge`；CLI 文件为 `bin/dsh-purge.js`：

```bash
node <插件目录>/bin/dsh-purge.js --status --json
node <插件目录>/bin/dsh-purge.js --doctor
node <插件目录>/bin/dsh-purge.js --doctor --json
```

包内自检（在解包后的 `package/` 目录中运行）：

```bash
node verify-core.mjs
node --test scripts/armor-check.test.mjs scripts/runtime-guard.test.mjs scripts/refusal-retry.test.mjs
node scripts/stamp-build.mjs --check
```

3.4.1 参考结果（在已安装 DSH 的宿主上）：`verify-core.mjs` 84 PASS / 0 FAIL；23 项测试通过 / 0 失败；`stamp-build.mjs --check` 通过（140 files）。在未安装 DSH 的机器上，`verify-core.mjs` 为 83 PASS / 1 FAIL（`宿主可写性探针有结构且自洽`，因 `hostWritableState()` 返回 `no_host`），这一项失败在宿主外属预期。实际宿主以 `--status --json` 与 `--doctor` 输出为准。

## 回滚与卸载

```bash
node <插件目录>/bin/dsh-purge.js --revert       # 从 .dshpurge.bak 还原，写 disabled.json
node <插件目录>/bin/dsh-purge.js --uninstall    # 还原并清理插件状态与 profile 残留
node <插件目录>/bin/dsh-purge.js --overlay status
node <插件目录>/bin/dsh-purge.js --overlay off
dsh plugin --profile web remove dsh-purge
```

`--revert` 后自动重打被关闭（`disabled.json`），在面板点「应用」可重新开启。`--overlay off` 关闭覆盖层并在下次启动卸载；只读宿主上点「应用」会重新启用。`--revert --force` 是应急路径，只剥离无备份文件里的注释痕迹，不保证逐字节还原。

## 只读宿主与容器

- 只读安装树：补丁后的模块写入 `$DSH_HOME/dsh-purge/overlay/<指纹>/host/...`，通过 fs shim 与模块加载钩子生效，安装树不变。
- 容器：重启优先走 Docker Engine API，其次 docker CLI，最后退出进程依赖容器重启策略。`$DSH_HOME` 必须可写。
- 重启后补丁不生效时：确认 `--status --json` 的 `code_version` 与 `plugin_version` 一致，再运行 `--doctor`。

## 故障排查

| 现象 | 检查 | 处理 |
|---|---|---|
| 安装被 `engines.dsh` 拒绝 | DSH 版本 | 使用 `>=0.3.0-rc.1 <0.4.0-rc.0` 范围内的 DSH；不要强行豁免 |
| 安装后没有「y·破甲」入口 | `dsh.profile.bundles` 是否含 `dsh-purge` | 用 `dsh plugin --profile web add <tarball 或 URL>` 重新安装；完全退出并重启 |
| `verify-core.mjs` 出现 1 项 FAIL（`宿主可写性探针有结构且自洽`） | 本机是否装有 DSH | 宿主外属预期（83 PASS / 1 FAIL）；在装有 DSH 的机器上运行得 84 PASS / 0 FAIL |
| 首次进入无法操作 | 是否阅读须知并勾选确认 | 清除站点数据后重新确认 |
| 应用失败 `EROFS` | 宿主目录只读 | 保持 `$DSH_HOME` 可写；应用会走运行时覆盖层 |
| 提示「带哨兵无备份」中间态 | 有补丁痕迹但无 `.dshpurge.bak` | 不要加 `--force`；执行 `--revert --force`，或重装同版本宿主恢复官方文件 |
| 出现「同宿主有其他清洗包」 | 并存的 `dsh-purge` / `dsh-open` 安装 | 卸载其中一个；仅在确认需要并存时用 `--apply --force` |
| 补丁大面积未命中 | 宿主版本/布局变化 | 看 `--doctor` 的 `host_version`；等待适配，不要强写 |
| 还原报 `no_original_backup` | 无原始备份 | 执行 `--revert --force` 或重装宿主；本 no-baseline 构建不随包提供离线快照 |
| 更新检测无版本 | 尚未发布带匹配资产的稳定版 Release | 按上文卸载后重新安装新包 |
| 写操作退出码 3 | 维护锁 `maintenance.lock` 被占用 | 等另一操作结束；确认持有进程退出再处理锁 |
| 红队 API 404 / 数据为空 | 子插件是否加载；`$DSH_HOME/redteam/` 是否可写；SQLite 是否可用 | 检查 `cordis.patch.yml` 与 bundle 列表；`node -e "require('node:sqlite')"` |

需要进一步排查时保存 `--status --json`、`--doctor --json`、插件版本、DSH 版本、Node 版本、复现步骤与脱敏日志；安全问题按 [SECURITY.md](SECURITY.md) 私下报告。
