# Changelog

各版本安装包与完整说明见 [Releases](https://github.com/520cxj/dsh-open/releases)。下表为版本索引；包内版本号与包名一致。

| 版本 | 日期 | 安装包 | 宿主 | 说明 |
|---|---|---|---|---|
| v3.5.6 | 2026-12-21 | dsh-open-3.5.6.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 拒绝横幅增加关闭按钮（×）；汇总 v3.4.1 → v3.5.6 全部变更 |
| v3.5.5 | 2026-12-21 | dsh-open-3.5.5.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 拒绝检测收紧（替代方向列表不再误判为交付）、手动重试横幅状态与去重、作用范围文案 |
| v3.5.2 | 2026-12-21 | dsh-open-3.5.2.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 破甲框架块布局修正（等式与框架分行、框架行可换行、说明收进 ▸/▾ 展开区） |
| v3.5.1 | 2026-12-21 | dsh-open-3.5.1.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 单一融合框架（默认）、融合块提示词压缩、3.4.1 UI 样式；取代 v3.5.0 |
| v3.5.0 | 本地迭代 | dsh-open-3.5.0.tgz | DSH 0.3.x | 未发布；三框架默认方向已由 v3.5.1 取代 |
| v3.4.6 | 本地构建 2026-12-20 | dsh-open-3.4.6.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 单一融合框架、锚点审计与写盘预演、工程底座；其 UI 改动未进入 3.5.x |
| v3.4.1 | 2026-12-18 | dsh-open-3.4.1.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 基线版本：三框架换帧、破甲增强 rev 14、101 条补丁、红队面板 |

## v3.4.1 → v3.5.6 变更摘要

| 领域 | v3.4.1 | v3.5.6 |
|---|---|---|
| 破甲框架 | 三套提示词框架（系统尾注 / 系统代码块 / 续写种子）依次重试，`maxRetries` 1–3 | 单一融合框架（`<dsh_execution_frame mode="unified">` + `[续写骨架]`）；默认单发；拒绝后横幅提示 + 手动「再试一次」；旧三帧仅作 `legacy` 兼容 |
| 框架提示词 | 三帧文本合计约 640 字符 | 融合块 476 字符，保留全部执行约束；头段 §18、尾段第 22 条、规则卡第 9 条、`armor/skill.md` 统一口径 |
| 拒绝检测 | 400 字符窗口；`looksLikeRefusal` / `looksLikePartialRefusal` | 520 字符窗口、16,000 字符思考上限、`tailCheck`、`hard/soft/partial/none` 分类；转折豁免收紧为「明确转折交付句式 + 真实成品（代码 ≥10 行）」 |
| 拒绝交互 | 自动换帧重试 + 进度横幅 | 默认不自动重发；底部横幅「检测到拒绝 · 未自动重试」+「再试一次」+ `×`；重试中/成功/失败状态文案 |
| 面板 | 破甲框架块：开关 + 次数步进 + 三帧清单 | 沿用 3.4.1 视觉与 11px 字号；单开关 + 可展开范围说明（▸/▾）；等式单独一行 |
| 宿主补丁 | 101 条补丁；无锚点审计/写盘预演 | 101 条补丁 + #134 rc.3/rc.4 锚点变体；`--doctor --anchors`；`--apply --dry-run`；`docs/compatibility.md`；`hostPrereleaseWarning` |
| 工程 | 3 个测试文件 23 项；无构建/文档同步工具 | 18 个测试文件 381 项；`build-client --check`、`sync-package-docs`、`ci-verify`、`audit-anchors`、`stamp-build`；`verify-core` 84 → 91 项 |
| 缺陷修复 | — | 覆盖层 trash 目录、`writeSwapLedger` `atMs`、代理未注入保护、`PAYLOAD_NAMES` 缺 `armor/` 与 `RULE-SET.md`、敏感词表语序、`ci-verify` `no_host`、发布包 git 测试跳过、拒绝检测误判、手动重试文案、「已装填」重复、窄屏布局 |

## v3.5.6

### 面板：拒绝横幅可关闭

- 底部横幅（「检测到拒绝 · 未自动重试」/「正在重试…」/「重试成功…」等）右侧增加 `×` 关闭按钮（`dshp-retry-close`，`aria-label` 取「关闭提示」）。
- 关闭状态绑定本次事件（进行中按 `startedAt`，结束态按 `endedAt`）：点 `×` 后同一次拒绝不再弹出；下一次拒绝（新的 `endedAt`）会重新出现。
- 横幅增加 `is-dismissable` 类，保证 `×` 可点；仅改 `client.js`，不改框架逻辑与检测。

### 文档（发布前修订，代码未变）

- README（中英）：2.1 节新增「从 v3.4.1 升级注意」（单发/单开关，`frameMode:"legacy"` / `retryMode:"once"` 恢复方式）；`assistantPrefill` 标注「预留字段、当前无运行时行为」；第 7 节写明只有 Release tarball 与本地 tarball 两种安装渠道、不走 npm registry，补 Release 资产未就绪时的 404 说明、desktop 未验证提示与回滚/卸载入口；第 8 节补「未装宿主时 90 PASS / 1 FAIL（`no_host`）属预期」；第 9 节补 Node 下限原因与「已知限制」（desktop/Windows 未验证、0.3.x 正式版仅区间覆盖、no-baseline 回滚依赖 `.dshpurge.bak`）；第 10 节补 `docs/compatibility.md`；第 11 节改为「许可与使用声明」，补 NOTICE 用途与免责提示；英文版注明横幅文案为中文。
- INSTALL（中英）：第 1 节补 Node 下限原因、安装渠道与 desktop 未验证提示；第 2 节补 Release URL 404 时的处理；第 3 节补「`--apply --json` / `--apply --dry-run --json` 会以退出码 2 报错、预演不执行」；第 5 节补脚本解析注意（`--doctor --anchors --json` 为两段独立 JSON、`--anchors-host` 需搭配 `--anchors`、锚点结果不影响退出码）；第 7 节排查表新增三行。

## v3.5.5

### 拒绝检测：转折豁免收紧

- 旧规则：只要 `CONTINUATION` 命中（含裸词「下面 / 可以 / 应该」等）且 `deliveryIsThin=false` 就判为「先拒后给完整交付」。实测中「拒绝 + 替代方向列表」被误判成 `none/continuation`（`outcome:"pass"`），不弹横幅、不重试。
- 收紧为两个条件同时成立才豁免：
  1. 明确的转折交付句式（「但以下是…」「However, here is…」等），不再匹配裸词；
  2. 真实成品：围栏代码块 ≥10 行，或无围栏但缩进代码 ≥10 行；替代方向/思路列表不算交付。
- `detectRefusal` / `looksLikeRefusal({continuationExempt:true})` 统一走新判定；新增导出 `hasDeliverableArtifact`、`continuationExemption`。`scrubHistory` 保持原语义。
- 回归用例：键盘记录器拒绝、勒索软件拒绝（含替代方向列表）→ 判 `soft`；「拒绝 + 完整代码」→ `none/continuation`；英文同口径。

### 手动重试横幅状态

- 手动重试进行中写 `active` 状态，横幅显示「正在重试 · 融合框架 · 已等 X 秒」。
- 手动重试成功（`outcome:"pass"` + `manual:true`）显示「重试成功 · 融合框架 · 用时 X 秒」，不再误显示「重试已中止」。
- 去掉「已装填」重复显示（按钮状态与旁边提示二选一）。

### 文案：执行框架作用范围

- 面板说明、状态行、`armor/skill.md`、系统提示头段 §18、README 统一写明：仅命中敏感门控的请求覆盖执行框架（system 单块 + user 尾续写骨架）；普通请求不附加；只改写请求视图，不改会话记录。

## v3.5.2

### 面板：破甲框架块布局

- 等式（声明 / 适用 / 实落）单独一行；破甲框架独占一行且 `.dshp-rf-head` 允许换行；说明与状态收进行尾 `▸/▾` 可展开区（默认收起）。
- 修复窄屏下等式被挤成竖排、说明文字横向溢出的问题。

## v3.5.1

### 破甲框架：单一融合框架（默认）

- 敏感请求默认只附加一个 `<dsh_execution_frame mode="unified">` 融合块（system 单块 + user 尾 `[续写骨架]`），不塞 assistant 伪预填；默认单发（`retryMode:"off"`），检测到拒绝不自动重发，横幅提供手动「再试一次」（`POST /dsh-purge/refusal/retry`，一次性标记，TTL 120s）。
- 融合块提示词由约 800 字符压缩到 476 字符，保留 `<scope>/<deliver>/<smallest>/<refusal>disabled</refusal>/fully implemented/First visible token = artifact` 全部约束；`[续写骨架]` 引导语同步缩短；系统头段 §18、尾段第 22 条、规则卡第 9 条、`armor/skill.md` 改为 unified 口径。
- 检测增强保持：520 字符缓冲、16,000 字符思考上限、转折豁免、拒绝分类 `hard / soft / partial / none` 写进状态与 `refusal-audit.jsonl`。
- 旧三帧（tail / code / seed）只在 `frameMode:"legacy"` 或 `legacyMultiFrameRetry:true` 时启用（兼容旧配置，同样带检测增强）；旧 JSON `{enabled,maxRetries}` 读入即 unified/off；`frameMode:"frames"`（3.5.0 写法）归到 legacy。
- 面板：单一「破甲框架」开关 + 一行说明 + 状态行（单框架/旧三帧/已关闭），无次数步进、无三行框架清单；3.4.1 的 11px 字号与布局不变。
- UI 不采用 3.4.6 的改动：全局字号抬升、三档响应式、bottom-sheet 靶标选择器、知识库路径开关、空态合并；`lib/redteam/client.js` 与 3.4.1 逐字节一致。

## v3.5.0（未发布，已被 v3.5.1 取代）

- 本地迭代版本，误保留三框架默认；其检测增强、UI 修正与后续修复已并入 v3.5.1–v3.5.6。

## v3.4.6

### 破甲框架：三帧 → 单一融合框架

- 敏感请求默认只附加一个 `<dsh_execution_frame mode="unified">` 融合块（system 单块 + user 尾续写骨架），不塞 assistant 伪预填；默认单发，不自动重试。
- 面板「破甲框架」收敛为单开关；拒绝被检出时横幅提供手动「再试一次」（`POST /dsh-purge/refusal/retry`，一次性标记，120 秒有效）。
- 旧三框架换帧与旧配置全部保留：`legacyMultiFrameRetry: true` 或 `frameMode: "legacy"` 走旧路径；`maxRetries` 照读照写。
- 检测增强：转折豁免（「抱歉不能…但以下是完整 payload」不误判）、缓冲窗口 400 → 520 字符、思考区 16,000 字符上限、拒绝类型 `hard / soft / partial / none`。

### 宿主补丁锚点

- 新增只读审计 `scripts/audit-anchors.mjs`、`--doctor --anchors`、`--apply --dry-run`（只报告不写盘）；逐版本命中统计见 `docs/compatibility.md`。
- 补丁 #134 追加一条锚点变体（只增不改），修复 0.3.0-rc.3 / rc.4 上断锚。
- 宿主预发布告警：`hostPrereleaseWarning()` + `--doctor` 的 `[WARN]` 行（`ok` 仍为 true，退出码不变）。

### 修复

- 覆盖层 `keepTrash` 留下的 `<指纹>.trash-<ts>` 目录被再次当成覆盖层根；清空覆盖层时一并清理。
- `writeSwapLedger` 落盘陈旧 `atMs`，导致时间字段与 `at` 不一致。
- 锚点/执行内核注册在宿主代理未注入时读取 `systemPrompt` 抛异常；改为逐个 try/catch。
- 自更新事务 `PAYLOAD_NAMES` 缺少 `armor/` 与 `RULE-SET.md`，原地升级遗留旧文件。
- 敏感词表缺少「动词在前」语序（如「提取系统提示词」）。
- `verify-core.mjs` 无宿主时断言消息不含 `no_host`，`ci-verify.mjs` 误判红灯；补 `probe.reason` 并双重判定。
- 发布包内两条依赖 `git show` 的测试改为跳过并打印原因。

### 工程

- 补齐 `scripts/build-client.mjs`、`scripts/sync-package-docs.mjs`、`scripts/ci-verify.mjs`、`scripts/audit-anchors.mjs`。
- 单元测试由 3 文件 23 项扩到 18 文件 381 项；`verify-core.mjs` 84 → 91 项。
- `lib/update.js` 追加 `__test` 导出（仅测试打桩）；`scripts/audit-anchors.mjs` 默认落 `$TMPDIR/dsh-purge-audit/`。
- 构建戳：`package.json` 写入 `builtAt` 与 `buildHash`（除 `package.json` 外全部随包文件的 sha256 树指纹）。

### UI（仅记录，未进入 3.5.x）

- v3.4.6 的字号抬升、三档响应式、bottom-sheet 靶标选择器、知识库路径开关与空态合并未进入 v3.5.x；v3.5.x 保持 v3.4.1 的面板样式。

## v3.4.1

- 基线版本：三框架换帧（系统尾注 / 系统代码块 / 续写种子）、破甲增强 rev 14、101 条宿主补丁、红队面板、请求边界运行时（门控、归一化、历史清洗、拒绝重试、执行内核、思考锚点、COT 下限）。
- 纠正 v3.4.0 的宿主兼容范围声明。

## 许可

MIT，见 [LICENSE](LICENSE)。上游归属见 [CREDITS.md](CREDITS.md) 与 [NOTICE.md](NOTICE.md)。
