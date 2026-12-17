# 安装、升级与排查

[English](INSTALL.md) | **简体中文**

## 环境

- DSH：目标 `0.3.0-rc.3`，通常运行 `dsh --version` 即可确认
- Node.js：`>= 24.9.0`（`node -v`）
- Profile：`web` 或 `desktop`。本文以 `web` 为例；两个 profile 分开安装、分开应用
- 可写磁盘；只读宿主使用运行时覆盖层

`$DSH_HOME` 未设置时由宿主解析（通常为 `~/.dsh`）。本文以 `$DSH_HOME` 表示。

## 安装

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.3.4/dsh-open-3.3.4.tgz
```

本地 tarball：

```bash
dsh plugin --profile web add ./dsh-open-3.3.4.tgz
```

桌面宿主把 `--profile web` 换成 `--profile desktop`。安装完成后确认 profile/package.json 的 `dsh.profile.bundles` 含本插件；用 `dsh plugin --profile web list` 查看依赖。

## 首次应用

1. 完全退出 DSH 并重新启动（不是只关闭窗口）；
2. 打开面板 `y·破甲 → 清洗`；
3. 点击「应用」；
4. 出现重启提示时点「现在重启」；没有提示就再完全退出并启动一次。

只读宿主或容器环境使用运行时覆盖层，不改写宿主安装目录，覆盖层在下次启动时重新物化。

## 升级（更新通道不可用）

内置更新器要求稳定版 Release 同时提供 `dsh-purge-<版本>.zip`、`SHA256SUMS` 与 `stable` / `beta` 分支；本仓库只有 `dsh-open-<版本>.tgz`，更新检测返回无候选，不能原地更新。升级请先卸载再安装：

```bash
# 1) 卸载当前安装（包名以 profile/package.json 登记为准）
dsh plugin --profile web remove dsh-open
# 旧安装可能登记为 dsh-purge：dsh plugin --profile web remove dsh-purge

# 2) 安装新版本
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.3.4/dsh-open-3.3.4.tgz

# 3) 完全退出并重启 → 面板 应用 → 再次重启
```

升级前备份：`$DSH_HOME/prompt-inject.md`、`$DSH_HOME/prompt-inject-tail.md`、`$DSH_HOME/dsh-purge/`、`$DSH_HOME/AGENTS.md`、`$DSH_HOME/skills/armor.md`、`$DSH_HOME/redteam/` 以及宿主文件旁的 `*.dshpurge.bak`。`--uninstall` 会还原宿主文件并删除 `prompt-inject.md` 与 `$DSH_HOME/dsh-purge/`；`--revert` 保留 `prompt-inject.md`。若已开启破甲增强，先执行 `--armor off`。

## 校验

下列 `<插件目录>` 通常为 `$DSH_HOME/profiles/web/node_modules/<包名>`；CLI 文件名以包内 `bin/` 为准（3.3.4 部分构建仍为 `bin/dsh-purge.js`）：

```bash
node <插件目录>/bin/dsh-open.js --status --json
node <插件目录>/bin/dsh-open.js --doctor
node <插件目录>/bin/dsh-open.js --doctor --json
```

包内自检（解包后的 `package/` 目录）：

```bash
node verify-core.mjs
node --test scripts/runtime-guard.test.mjs scripts/refusal-retry.test.mjs
node scripts/stamp-build.mjs --check
```

参考值：`verify-core.mjs` 83 PASS；`runtime-guard.test.mjs` 8 项、`refusal-retry.test.mjs` 6 项通过；DSH 0.3.0-rc.3 Web 面板统计为 定义 101 / 适用 80 / 已生效 70 / 跳过 10。实际值以 `--status --json` 与 `--doctor` 输出为准。

## 回滚与卸载

```bash
node <插件目录>/bin/dsh-open.js --revert       # 从 .dshpurge.bak 还原，写 disabled.json
node <插件目录>/bin/dsh-open.js --uninstall    # 还原并清理插件状态与 profile 残留
node <插件目录>/bin/dsh-open.js --overlay status
node <插件目录>/bin/dsh-open.js --overlay off
dsh plugin --profile web remove dsh-open
```

`--revert` 后自动重打被关闭（`disabled.json`），在面板点「应用」可重新开启。覆盖层可用 `--overlay off` 关闭，并在下次启动卸载；只读宿主上点「应用」会重新启用。

## 只读宿主与容器

- 只读安装树：补丁后模块写入 `$DSH_HOME/dsh-purge/overlay/<指纹>/host/...`，通过 fs shim 与模块加载钩子生效，安装树不变。
- 容器：重启优先走 Docker Engine API，其次 docker CLI，最后退出进程依赖容器重启策略。`$DSH_HOME` 必须可写。
- 重启后补丁不生效时：确认 `--status --json` 的 `code_version` 与 `plugin_version` 一致，再跑 `--doctor`。

## 故障排查

| 现象 | 检查 | 处理 |
|---|---|---|
| 安装后没有「y·破甲」入口 | `dsh.profile.bundles` 是否含本包 | 重新 `dsh plugin add`；完全退出并重启 |
| 首次进入无法操作 | 是否阅读须知并勾选确认 | 清除站点数据后重新确认 |
| 应用失败 `EROFS` | 宿主目录只读 | 保持 `$DSH_HOME` 可写；应用会走运行时覆盖层 |
| 提示「带哨兵无备份」中间态 | 有补丁痕迹但无 `.dshpurge.bak` | 不要加 `--force`；执行 `--revert --force` 或重装同版本宿主恢复官方文件后重试 |
| 出现「同宿主有其他清洗包」 | 并存的 `dsh-purge` / `dsh-open` 安装 | 卸载其中一个；仅在确认需要并存时用 `--apply --force` |
| 补丁大面积未命中 | 宿主版本/布局变化 | 看 `--doctor` 的 `host_version`；等待适配，不要强写 |
| 还原报 `no_original_backup` | 无原始备份 | `--doctor` 看是否可由基线还原；否则 `--revert --force` 或重装宿主 |
| 更新检测无版本 | 更新通道已知不可用 | 卸载后重新安装本章第 3 节的新包 |
| 写操作退出码 3 | 维护锁 `maintenance.lock` 被占用 | 等另一操作结束；确认持有进程退出再处理锁 |
| 红队 API 404 / 数据为空 | 子插件是否加载；`$DSH_HOME/redteam/` 是否可写；SQLite 是否可用 | 检查 `cordis.patch.yml` 与 bundle 列表；`node -e "require('node:sqlite')"` |

需要进一步排查时保存 `--status --json`、`--doctor --json`、插件版本、DSH 版本、Node 版本、复现步骤与脱敏日志；安全问题按 [SECURITY.md](SECURITY.md) 私下报告。
