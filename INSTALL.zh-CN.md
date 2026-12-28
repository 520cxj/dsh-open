# 安装、升级与排查

## 环境

- DSH：`0.3.0-rc.1` – `0.3.x`（`dsh --version`），支持区间 `>=0.3.0-rc.1 <0.4.0-0`；不支持 0.4.x（含 alpha/rc/正式版）与 0.2.x
- Node.js：`^24.22.3 || >=26.13.1`（`node -v`，与官方 DSH 0.3 要求对齐）
- Profile：`web` 或 `desktop`，两者分开安装、分开应用；本文以 `web` 为例
- profile 与状态盘可写；只读宿主使用运行时覆盖层
- 参考宿主：`0.3.0-rc.5`；`0.3.0-rc.1`～`rc.5` 已逐版本实测；`0.3.0-alpha.1` 与全部 `0.4.x` 不受支持

`$DSH_HOME` 未设置时由宿主解析（通常为 `~/.dsh`）。插件以包名 `dsh-purge` 安装，仓库与 Release 资产名为 `dsh-open`。

## 安装

从已发布的 Release 包安装：

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.9.15/dsh-open-3.9.15.tgz
```

从本地 tarball 安装：

```bash
dsh plugin --profile web add ./dsh-open-3.9.15.tgz
```

桌面宿主把 `--profile web` 换成 `--profile desktop`。安装完成后确认 profile 的 `package.json` 中 `dsh.profile.bundles` 包含 `dsh-purge`；用 `dsh plugin --profile web list` 查看依赖。宿主版本不在 `>=0.3.0-rc.1 <0.4.0-0` 内时，`engines.dsh` 会拒绝安装（0.4.x 上的 `dsh plugin add` 会直接报不兼容并回滚，不留下半装状态）。

## 首次应用

1. 完全退出 DSH 并重新启动（不是只关闭窗口）；
2. 打开 `y·破甲 → 清洗`；
3. 点击「应用补丁」；
4. 出现重启对话框时点「现在重启」；没有对话框就再完全退出并启动一次。

只读宿主或容器环境使用运行时覆盖层，不改写宿主安装目录，覆盖层在每次启动时重新物化。已打补丁的 DSH 0.3.0-rc.5 Web 宿主上，面板统计为 **声明 100 · 适用 79 · 已生效 70 · 跳过 9**；其他宿主取决于锚点命中情况，以 `--doctor` 输出为准。

想先看这次「应用」会改哪些文件，用 `node <插件目录>/bin/dsh-purge.js --apply --dry-run`：只报告，不写盘。

## 升级（旧版 → v3.9.15）

升级前备份：`$DSH_HOME/prompt-inject.md`、`$DSH_HOME/prompt-inject-tail.md`、`$DSH_HOME/dsh-purge/`、`$DSH_HOME/AGENTS.md`、`$DSH_HOME/skills/armor.md`、`$DSH_HOME/redteam/` 以及宿主文件旁的 `*.dshpurge.bak`。

```bash
# 1) 卸载旧安装
dsh plugin --profile web remove dsh-purge

# 2) 安装新版本
dsh plugin --profile web add ./dsh-open-3.9.15.tgz

# 3) 完全退出并重启 → 面板 应用补丁 → 再次重启
```

3.9.15 安装并 `--apply` 后需重启 dsh，使新预设模块（`prompt.mjs`）与自动升级后的提示词生效。若已装上一版 4.0.x，可直接 `dsh plugin --profile web add ./dsh-open-3.9.15.tgz` 覆盖安装；实测 pnpm/dsh 会按 tarball 内容替换文件，磁盘 `node_modules/dsh-purge/package.json`、doctor 与接口读到 3.9.15。

v3.9.15 迁移规则（沿用 4.0.x）：旧自定义 `prompt-inject.md` / `prompt-inject-tail.md` 迁入 `$DSH_HOME/dsh-purge/prompts/open/head.md` / `open/tail.md`（备份 `.v3.bak`）；旧默认不迁移；`refusal-retry.json` 与 `refusal-audit.jsonl` 归档到 `$DSH_HOME/dsh-purge/archive-v3/`；armor 写入的 `AGENTS.md` 仅在内容与旧 `armor/rule.md` 完全一致时还原（备份 `.armor.bak`），`skills/armor.md` 备份后移除；红队 SQLite、规则库、普通技能保持不变。

## 校验

`<插件目录>` 通常为 `$DSH_HOME/profiles/web/node_modules/dsh-purge`；CLI 文件为 `bin/dsh-purge.js`：

```bash
node <插件目录>/bin/dsh-purge.js --status --json
node <插件目录>/bin/dsh-purge.js --doctor
node <插件目录>/bin/dsh-purge.js --doctor --anchors
```

包内自检（在解包后的 `package/` 目录中运行）：

```bash
node verify-core.mjs
node --test scripts/*.test.mjs
node scripts/stamp-build.mjs --check
```

3.9.15 参考结果：`verify-core.mjs` 39 PASS / 0 FAIL；`stamp-build.mjs --check` 通过（175 files）；测试套件 335 项（29 个文件）：333 通过 / 0 失败（另 2 项因发布包无 `.git` 跳过）。

## 回滚与卸载

```bash
node <插件目录>/bin/dsh-purge.js --revert       # 从 .dshpurge.bak 还原，写 disabled.json
node <插件目录>/bin/dsh-purge.js --uninstall    # 还原并清理插件状态与 profile 残留
node <插件目录>/bin/dsh-purge.js --overlay status
```

## 排查

| 现象 | 检查 | 处理 |
|---|---|---|
| 安装被 `engines.dsh` 拒绝 | DSH 版本 | 使用 `0.3.0-rc.1` – `0.3.x`；0.4.x 本版明确不支持 |
| 面板无「y·破甲」入口 | profile bundles 是否含 `dsh-purge` | 重新安装并完全重启 |
| 提示词没注入 | 面板清洗页「运行模式」健康状态 | 查看 `/dsh-purge/mode-health`；确认预设目录含 `prompt.mjs` |
| 开放/红队提示词串了 | 两份提示词是否各自独立 | 检查 `$DSH_HOME/dsh-purge/prompts/<mode>/` 与预设 `prompt.mjs` |
| 应用失败 EROFS | 宿主目录只读 | 保持 `$DSH_HOME` 可写，应用会走运行时覆盖层 |
| 补丁大面积未命中 | 宿主版本/布局变化 | 看 `--doctor --anchors` 的逐条命中，不要强写；0.4.x 会被版本门禁拒绝，不要用 `--force` 绕过 |
| 写操作退出码 3 | 维护锁 `maintenance.lock` 被占用 | 等另一操作结束或确认持有进程退出 |
