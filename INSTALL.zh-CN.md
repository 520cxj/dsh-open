# 安装与使用

[English](INSTALL.md) | **简体中文**

## 环境要求

| 项目 | 要求 |
|---|---|
| DSH | 目标 `0.3.0-rc.2`；兼容 `0.3.0-rc.1` 及 `0.2.0-rc.2 ~ 0.2.2-rc.5` |
| Node | `>= 24.9.0`（宿主下限，建议 24.x LTS） |
| Profile | Web 或 Desktop；本文以 `web` 为例 |
| 权限 | 能读写 DSH profile；只读宿主可走运行时覆盖层 |

## 安装

### 方式一：GitHub Release 直装

```bash
dsh plugin --profile web add https://github.com/ylgylgylg/ylg-dsh-purge/releases/download/v3.2.0/dsh-purge-3.2.0.tgz
```

### 方式二：本地 tgz

```bash
dsh plugin --profile web add ./dsh-purge-3.2.0.tgz
```

### 方式三：从源码仓库安装（需要仓库包含完整代码包）

```bash
dsh plugin --profile web add github:ylgylgylg/ylg-dsh-purge
```

桌面端把 `--profile web` 换成 `--profile desktop`。两个 profile 分开安装、分开应用。

## 应用补丁 + 重启

1. 完全退出 DSH 再启动，或安装后在面板点击「应用」。
2. 面板路径：`y·破甲 → 清洗 → 应用`。
3. 若提示重启：点「现在重启」；或手动完全退出再启动。
4. 只读宿主/容器环境：插件使用运行时覆盖层，重启后自动重新物化，不改宿主安装树。

## 校验

```bash
# 插件的状态（只读）
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --status --json

# 自检（Web/Desktop、宿主版本、补丁、备份、覆盖层、注入链）
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --doctor

# 包内自检（解包后在 package 目录执行）
node verify-core.mjs
```

本版本（v3.2.0）参考结果：

- `verify-core.mjs`：**71 PASS / 0 FAIL**
- 0.3.0-rc.2 Web：`101` 条定义，面板 `71/80`，逐条 `raw applied 76 / raw skipped 10（含 missing #71）/ na 15`
- 新增/修复补丁：`#18 #37 #136 #137 #138` 均为 `applied`
- `--doctor` exit 0；`runtime-inject: prompt 17,923 chars + 宿主注入特征串`（以实际装载为准）

## 提示词层

| 层 | 运行时文件 | 明文源（包内） |
|---|---|---|
| 头段 | `$DSH_HOME/prompt-inject.md` | `lib/default-prompt-inject.md` |
| 尾段 | `$DSH_HOME/prompt-inject-tail.md` | `lib/default-prompt-tail.md` |
| 规则 | `$DSH_HOME/AGENTS.md`（`--armor on` 写入） | `armor/rule.md` |

修改提示词后：

```bash
cd <pkg>
node scripts/embed-default-prompt.mjs
cp lib/default-prompt-inject.md "$DSH_HOME/prompt-inject.md"
cp lib/default-prompt-tail.md "$DSH_HOME/prompt-inject-tail.md"
node bin/dsh-purge.js --doctor
```

`prompt-inject.md` 为用户可编辑文件；升级时不会覆盖已改过的用户稿。改完不需要重启，下一轮组装即生效。

## 红队模式

1. 新建会话时选择「红队模式」（或对应预设）。
2. 在 `y·破甲 → 红队` 打开红队面板：资产 / 战果 / 通道 / 配置 / 知识库。
3. 「环境适配」中可填工具目录、FOFA_KEY、VPS 凭据；支持整包文件夹自动分配工具。
4. 首次使用建议在「技能」页签查看 29 个红队技能的触发条件。
5. 红队模式与开放模式使用同一份合约；模式只改变预设/工作台脚手架，不改变能力。

## 回滚 / 卸载

```bash
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --revert
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --uninstall
dsh plugin --profile web remove dsh-purge
```

- `--revert`：从 `.dshpurge.bak` 还原宿主文件；`disabled.json` 可关闭自动重打。
- 只读覆盖层：`node ... --overlay status` 查看，`--overlay off` 关闭并卸载覆盖层。
- 卸载前如启用了「破甲增强」，先执行 `node ... --armor off`，或由卸载流程恢复 `AGENTS.md` 与 `skills/armor.md`。

## 常见问题

**Q：安装后没看到红队面板？**  
确认 profile 的 `dsh.profile.bundles` 包含 `dsh-purge`，重启 DSH；面板入口在 `y·破甲` 页签。

**Q：补丁显示跳过是否失败？**  
不是。`skipped` 可能是本布局无事可做、补丁已被新版本取代或目标预设不存在；`unmatched`/`pending` 才是需要排查的异常。运行 `--doctor` 与 `--status --json` 查看。

**Q：更新宿主后补丁失效？**  
运行 `--doctor` 看 `host_version` 与 `patches`；新宿主布局变化时需要更新锚点，或等待对应版本补丁。不要强写不匹配的文件。

**Q：宿主升级/回滚会不会丢用户提示词？**  
`$DSH_HOME/prompt-inject.md` 是用户文件，升级保留；包内默认值在加密槽与 `lib/default-prompt-*.md`。
