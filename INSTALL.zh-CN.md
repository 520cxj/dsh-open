# 安装、升级与排查

适用于 dsh-open **v3.5.6**（包名 `dsh-purge`）。

## 1. 环境要求

- DSH：`0.3.0-rc.1` – `0.3.x` 正式版（`engines.dsh` 声明 `>=0.3.0-rc.1 <0.4.0-rc.0`）
- Node.js：`>= 24.9.0`（宿主与插件入口使用 `import.meta.main` 与 `node:sqlite`；Node 22 下宿主会「零输出、exit 0」静默不启动，不要降级）
- Profile：`web` 或 `desktop`，两者分开安装、分开应用；下文以 `web` 为例。desktop 专属补丁与 Windows 路径未在本构建验证，见 README「已知限制」
- profile 与状态盘可写；只读宿主使用运行时覆盖层
- 参考宿主 `0.3.0-rc.3`；`rc.1`、`rc.2`、`rc.4` 做过安装器兼容判定与干净样本锚点审计，`0.3.x` 正式版由版本区间覆盖

`$DSH_HOME` 未设置时由宿主解析（通常为 `~/.dsh`）。插件以包名 `dsh-purge` 安装，仓库与 Release 资产名为 `dsh-open`。安装渠道只有 GitHub Release 的 `dsh-open-<版本>.tgz` 与本地 tarball 两种，本项目不发布到 npm registry（`dsh-purge` 仅用于兼容既有安装与备份）。

## 2. 安装

从已发布的 Release 安装：

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.5.6/dsh-open-3.5.6.tgz
```

> 上面的 URL 返回 404 时，说明 `v3.5.6` 的 Release 资产还没上传（或 tag 名不一致）；先用本地 tarball 安装，或安装已发布的版本。

从本地 tarball 安装：

```bash
dsh plugin --profile web add ./dsh-open-3.5.6.tgz
```

桌面宿主把 `--profile web` 换成 `--profile desktop`。安装完成后确认 profile 的 `package.json` 中 `dsh.profile.bundles` 包含 `dsh-purge`；用 `dsh plugin --profile web list` 查看依赖。宿主版本不在 `>=0.3.0-rc.1 <0.4.0-rc.0` 内时，`engines.dsh` 会拒绝安装。

## 3. 首次应用

1. 完全退出并重新启动 DSH；
2. 打开 `y·破甲 → 清洗`；
3. 点击「应用」；
4. 出现重启对话框时点「现在重启」；没有对话框就再完全退出并启动一次。

只读宿主或容器环境使用运行时覆盖层，不改写宿主安装目录，覆盖层在每次启动时重新物化。已打补丁的 DSH 0.3.0-rc.3 Web 宿主上，面板统计为 **声明 101 · 适用 80 · 已生效 71 · 跳过 9**；其他 0.3.x 宿主取决于锚点命中情况，以 `--doctor --anchors` 输出为准。

想先看这次「应用」会改哪些文件，用 `node <插件目录>/bin/dsh-purge.js --apply --dry-run`：只报告，不写盘。**不要加 `--json`**：`--json` 只支持 `--status` 与 `--doctor`，`--apply --json` / `--apply --dry-run --json` 会直接报 `--json is supported only for --status and --doctor` 并以退出码 2 结束，预演不会执行。

## 4. 升级（v3.4.1 → v3.5.6）

升级前备份：`$DSH_HOME/prompt-inject.md`、`$DSH_HOME/prompt-inject-tail.md`、`$DSH_HOME/dsh-purge/`、`$DSH_HOME/AGENTS.md`、`$DSH_HOME/skills/armor.md`、`$DSH_HOME/redteam/` 以及宿主文件旁的 `*.dshpurge.bak`。若已开启破甲增强，先执行 `--armor off`。

`--uninstall` 会还原宿主文件并删除 `prompt-inject.md` 与 `$DSH_HOME/dsh-purge/`；`--revert` 保留 `prompt-inject.md`。

从 v3.4.1 升级到 v3.5.6：

```bash
# 1) 卸载旧安装（旧安装可能登记为 dsh-purge）
dsh plugin --profile web remove dsh-purge

# 2) 安装新版本
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.5.6/dsh-open-3.5.6.tgz

# 3) 完全退出并重启 → 面板 应用 → 再次重启
```

兼容性说明：

- `$DSH_HOME/dsh-purge/refusal-retry.json` 旧格式（仅 `enabled` / `maxRetries`）读入不报错，缺省落到 `frameMode:"unified"`、`retryMode:"off"`；`maxRetries` 保留但仅在 `legacy` 路径生效。
- 破甲框架默认改为单一融合框架、默认单发；面板保留开关，不再显示三帧清单与次数步进。若仍需旧三帧，在配置中设 `"frameMode":"legacy"`。
- 面板沿用 v3.4.1 样式；破甲框架块、拒绝横幅与 doctor 告警标记有改动。

v3.5.6 的内置更新器默认指向 `520cxj/dsh-open`，接受提供 `dsh-open-<版本>.tgz` 且带 SHA-256 摘要或 `SHA256SUMS` 资产的稳定版 Release（tag 形如 `vX.Y.Z`）。

## 5. 校验

CLI 体检：

```bash
node <插件目录>/bin/dsh-purge.js --status --json
node <插件目录>/bin/dsh-purge.js --doctor
node <插件目录>/bin/dsh-purge.js --doctor --json
node <插件目录>/bin/dsh-purge.js --doctor --anchors          # 逐条补丁的锚点命中表
node <插件目录>/bin/dsh-purge.js --doctor --anchors --anchors-all --json
```

包内自检（在解包后的 `package/` 目录中运行）：

```bash
node verify-core.mjs
node --test scripts/*.test.mjs
node scripts/stamp-build.mjs --check
```

v3.5.6 参考结果（解包后的 `package/` 目录）：`verify-core.mjs` **91 PASS / 0 FAIL**；测试套件 **381 项：379 通过 + 2 跳过 / 0 失败**（2 项依赖 `.git`，发布包内跳过并打印原因）；`stamp-build.mjs --check` 通过（161 files）。

在未安装 DSH 的机器上，`verify-core.mjs` 唯一失败项是「宿主可写性探针有结构且自洽」，失败消息形如 `writable=false 但 blocked 为空 (no_host)`，属预期；CI 用 `node scripts/ci-verify.mjs` 放行这一项。实际宿主以 `--status --json` 与 `--doctor` 输出为准。

脚本解析注意：

- `--doctor --anchors --json` 会**连续输出两段独立 JSON**（体检一份，锚点一份），整段输出不能直接 `JSON.parse`；脚本里请按顶层对象边界切分，或先 `--doctor --json`、再 `--doctor --anchors --json` 分开跑。
- `--anchors-host` 必须与 `--anchors` 同时给出；只写 `--anchors-host DIR` 而不写 `--anchors` 会被静默忽略（不报错、也没有锚点输出）。
- `--anchors` 系列结果不影响退出码（退出码仍由原体检结论决定），CI 门禁请解析输出内容，不要只看 exit code。

## 6. 回滚与卸载

- 面板「还原」或 `node <插件目录>/bin/dsh-purge.js --revert`：按备份还原宿主文件；
- `node <插件目录>/bin/dsh-purge.js --uninstall`：还原并清理注入文件与状态目录；
- 回滚不完整时面板与 `--status --json` 会给出 `rollback_incomplete` / `rollback_repairable` 字段。

## 7. 排查

| 现象 | 检查 | 处理 |
|---|---|---|
| 安装被 `engines.dsh` 拒绝 | DSH 版本 | 使用 `>=0.3.0-rc.1 <0.4.0-rc.0` 范围内的 DSH；不要强行豁免 |
| 安装后没有「y·破甲」入口 | `dsh.profile.bundles` 是否含 `dsh-purge` | 用 `dsh plugin --profile web add <tarball 或 URL>` 重新安装；完全退出并重启 |
| `verify-core.mjs` 出现 1 项 FAIL（`宿主可写性探针有结构且自洽`） | 本机是否装有 DSH | 宿主外属预期（消息带 `(no_host)`）；在装有 DSH 的机器上运行得 91 PASS / 0 FAIL |
| 首次进入无法操作 | 是否阅读须知并勾选确认 | 清除站点数据后重新确认 |
| 应用失败 `EROFS` | 宿主目录只读 | 保持 `$DSH_HOME` 可写；应用会走运行时覆盖层 |
| 提示「带哨兵无备份」中间态 | 有补丁痕迹但无 `.dshpurge.bak` | 不要加 `--force`；执行 `--revert --force`，或重装同版本宿主恢复官方文件 |
| 出现「同宿主有其他清洗包」 | 并存的 `dsh-purge` / `dsh-open` 安装 | 卸载其中一个；仅在确认需要并存时用 `--apply --force` |
| 补丁大面积未命中 | 宿主版本/布局变化 | 看 `--doctor --anchors` 的逐条命中；等待适配，不要强写 |
| 还原报 `no_original_backup` | 无原始备份 | 执行 `--revert --force` 或重装宿主；本 no-baseline 构建不随包提供离线快照 |
| 更新检测无版本 | 尚未发布带匹配资产的稳定版 Release | 按上文卸载后重新安装新包 |
| 写操作退出码 3 | 维护锁 `maintenance.lock` 被占用 | 等另一操作结束；确认持有进程退出再处理锁 |
| 模型拒绝后无横幅 | 请求是否命中敏感门控；配置 `enabled` 是否为 true；回复是否属于「拒绝 + 替代方向列表」 | 当前版本已收紧转折豁免；检查 `$DSH_HOME/dsh-purge/refusal-audit.jsonl` 的 `outcome` / `refusalType` |
| `--apply --json` / `--apply --dry-run --json` 报错退出（exit 2） | 参数组合 | `--json` 只支持 `--status` 与 `--doctor`；预演直接去掉 `--json` |
| 脚本 `JSON.parse` 报 `Unexpected non-whitespace character after JSON` | 是否用了 `--doctor --anchors --json` | 输出是两段独立 JSON；切分后分别解析，或分两条命令跑 |
| `--doctor --anchors-host DIR` 没输出锚点 | 是否同时给了 `--anchors` | 改为 `--doctor --anchors --anchors-host DIR` |

## 8. 数据位置

| 路径 | 内容 |
|---|---|
| `$DSH_HOME/prompt-inject.md` / `prompt-inject-tail.md` | 生效的头段 / 尾段合约 |
| `$DSH_HOME/dsh-purge/` | 插件状态、账本、覆盖层、审计日志 `refusal-audit.jsonl`、设置 `refusal-retry.json` |
| `$DSH_HOME/AGENTS.md`、`$DSH_HOME/skills/armor.md` | 破甲增强写入的规则与技能（可选） |
| `$DSH_HOME/redteam/` | 红队工作台 SQLite 事实库与证据 |
| 宿主文件旁 `*.dshpurge.bak` | 应用补丁前的原始文件备份 |

## 9. 许可

MIT，见 [LICENSE](LICENSE)。上游归属见 [CREDITS.md](CREDITS.md) 与 [NOTICE.md](NOTICE.md)。
