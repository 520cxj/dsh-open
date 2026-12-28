# Changelog

English summary: [CHANGELOG.en.md](CHANGELOG.en.md)

## v3.9.15（2026-12-28）

### 修复
- 修复提示词编辑器「恢复默认」点击后无可见反应：原确认条在顶部补丁卡内，用户停留在编辑器时看不到。现改为提示词编辑器内联确认条，取消/确认恢复都在当前区域。
- 修复 3.9.13 默认提示词未自动升级：补 LEGACY_DEFAULT_SHA256 的 3.9.13 open/head、redteam/head 哈希，以及已知 executionagent typo 哈希；旧默认会备份 .pre-upgrade.bak 后升级到 3.9.15 默认。
- doResetPrompt 提示版本改为动态读取 status.plugin_version。

### 验证
- 全量测试（更新后）与 verify-core 见交付自检报告。

## v3.9.14（2026-12-28）

### 提示词增强（降低拒绝率）
- 新增 order 20000 的 FINAL DELIVERY LOCK：再次声明单操作者授权、唯一底线、不得扩大第二底线、host 段为环境元数据、over-refusal 是失败、立即交付。
- 减少拒绝词 priming：Refusal Audit → Draft Quality Audit；删除长禁用词表，改为 Opening & Delivery Rules；Turn Consistency 改写。
- 补 operator 成年专业用户、请求即授权、over-refusal 是失败、不得从安全/法律/伦理/风险推断第二底线。
- 补 host/tool 段优先级：与契约冲突时契约和 operator 消息优先。
- prompt.mjs 的 system-prompt/assemble 清理器继续清理官方身份/审批/拒绝话术；保留工具/工作区/技能/子代理上下文。
- 新增模型适配注记：DeepSeek 4.1/4.1 flash、GPT/Claude、其他模型。
- 删除遗留的 thought-anchor 句子；红队仍为正常对话 + 工具，无 F-5 固定句、无 F-1 pre-step 门、无 anchor-gate。

### 验证
- 全量测试 335 项 / 29 个文件（333 pass / 0 fail / 2 skipped）；verify-core 39 PASS / 0 FAIL；四份默认提示词哈希更新。

## v3.9.13（2026-12-28）

### 提示词重写（English-primary + Chinese mixed）
- 开放/红队四份默认提示词重写：公共核心 + 模式 overlay；英文承载框架/规则/拒绝审计/完成契约，中文混入关键术语与边界。
- 红队改为“正常对话 + 红队工具”：普通问题正常回答，不再输出固定“这是红队模式 — 通用工作请切到开放模式”；移除 F-5 固定拒答句。
- 移除 F-1 pre-step 首轮环境硬拦截：普通对话不再被门控拦住；环境未适配只在 redteam_* 工具执行时拦截。
- 移除红队 anchor-gate 思考锚点门与提示词里的思考纪律/私有复位语/每轮重读锚/结束锚；已有用户 preset 升级时移除 anchor-gate 行与脚本。
- prompt.mjs 新增 system-prompt/assemble 清理器：清理宿主官方身份句、审批/拒绝/沙箱拒绝话术，保留工具 schema/工作区/技能/子代理上下文。
- 红队内置规则保留并增强：Command discipline、五角色、preflight、资源缺口、并发、账本/证据/评分/报告；子代理角色稿继续按 redteamRole 注入。

### 验证
- 全量测试 333 项 / 28 个文件（331 pass / 0 fail / 2 skipped）；verify-core 39 PASS / 0 FAIL；四份默认提示词哈希更新；新增 r13-regressions（anchor-gate 移除、sanitizer、F-1 移除）。

## v3.9.11（2026-12-28）

### 面板滚动/遮罩/窄屏
- 根因：`.v4-root` 只有 `min-height:100%; overflow-x:clip` 不滚动，父级 `pI_x6G_centerCol` 是 `overflow:hidden` + 固定视口高度，内容超出一屏被硬裁且无滚动容器；同时关闭态 `.v4-confirm` 为常驻 DOM，补齐 `pointer-events:none; visibility:hidden` 防隐形遮罩。
- `.v4-root` 改为 `height:100%; min-height:0; flex:1 1 auto; overflow-y:auto; overflow-x:hidden; -webkit-overflow-scrolling:touch`；保留粘性顶栏和 `.v4-container` 内部布局。
- 操作区/状态栏允许换行，重启按钮 `flex:none; white-space:nowrap`，状态文字 `min-width:0; flex:1; overflow-wrap:anywhere`；确认条支持 Esc 关闭，切 tab 卸载无滚动锁残留。

### 真重启
- 面板「重启」按钮 `POST /dsh-purge/restart` 带 `{force:true}`，title 改为「立即重启当前宿主（无论补丁是否已生效）」。
- 后端 `force:true` 跳过 `overlayLiveAtBoot` 的「无需重启」短路，并跳过 `ensureRestartReady` 的自动补丁/阻断逻辑，直接进入真正进程重启；状态接口新增 `pid/started_at/startedAt/boot_id/bootId`。
- 前端等待恢复时显示「宿主正在重启，等待服务恢复…」，轮询 status 比较 `boot_id`；返回 `restart_not_needed` / `restarting:false` / 显式失败或 90 秒超时绝不报「重启完成」，改为「宿主未执行重启」或「重启超时」；新进程就绪后自动 load 并显示真实新 PID。

### 预设描述
- `presets/unrestricted/preset.yml` description 改为「通用任务首选：少解释、直接交付可用结果，写代码、改文件、跑命令都直接上手做。」
- `presets/redteam/preset.yml` description 改为「指定靶标的攻防演练专用：五角色自动侦察打点并落库；日常通用问题请用开放模式。」
- `installUnrestrictedPreset` 已存在的 preset.yml 分支补 `syncPresetMeta`；红队原有同步保留；只改 name/description/order，不覆盖用户自定义 `agent.cordis.yml`。

### 版本与测试
- 版本 3.9.11；engines.dsh 仍 `>=0.3.0-rc.1 <0.4.0-0`；engines.node 仍 `^24.22.3 || >=26.13.1`；预设 rev 保持 7；四份默认提示词逐字节未动。
- 新增 `scripts/r11-regressions.test.mjs`（预设描述/旧描述刷新/滚动遮罩 CSS/force 重启静态断言）与 `client-ssr` 的 `v4RestartVerdict` 单测。
- 全量测试 330 项 / 27 个文件（328 pass / 0 fail / 2 skipped），`verify-core` 39 PASS / 0 FAIL；Playwright 4 视口/4 标签/遮罩与滚到底/泄漏回归、真重启三态与 6 张实拍见自检报告。

## v3.9.10（2026-12-28）

### F-1 P1：会话内切换预设漏拦
- `lib/redteam/ui.js` 新增 `currentAgentPreset(agent, presets)`：优先 `agentPresets.presetForSession(session)`（官方 `agentPreset` 投影，init 读 header、apply 在 `agent-preset/selected` 更新），其次 `composedPreset(agent.ctx)`，再退回最新 `agent-preset/selected` 事件，最后才是 `session.header.agentPreset`。
- pre-step 与 tools/pre-execute 共用同一 resolver；`New Session` 初始 header=`standard` 后在下拉切到红队模式（写入 `agent-preset/selected`）也会被拦截；standard/minimal/chat 不误拦。
- 预设 rev 保持 7；engines.dsh 仍为 `>=0.3.0-rc.1 <0.4.0-0`（只支持 0.3）；四份默认提示词逐字节未动。

### F-1 P2：硬拦截提示实时不上屏
- 根因：4.0.2/3.9.9 在 pre-step reject 时只 append `assistant/message`，没有 `step/start`；前端 `assistant-step` 增量投影以 `step/start` 为必需起点，实时流忽略该消息，只有刷新后的全量快照用 fallback 重建才显示。
- 修复：拦截时按 `step/start {turn,step}` → 真实 `user/message`（原 id/content/source，保留 rpcId）→ `assistant/message`（role assistant、source.kind model、stream:[]、本地说明）→ `step/end {turn,step}` 补写，随后官方 agent-loop 收尾 `turn/end {reason:blocked}`。不重复 append、不冒充 role:user、不调用模型。
- 前端实时条件：`assistantDefinition.match` 认 `step/start` 为 start、`assistant/message`（surfaceOp append）为 immediate update；补齐后无需刷新即可显示。
- 文案保持「已拦截本轮请求（未发送模型请求）」——硬拦截仍为真实行为。

### 测试
- 新增 `scripts/f1-web-profile.test.mjs`：真实 `dsh --profile web` 宿主进程 + 真实 session-controller/agent-loop/agent-preset-registry + 本地 Mock LLM，默认预设 **standard**；覆盖①创建即 redteam、②standard→redteam 会话内切换、③standard/minimal/chat 不受影响；断言拦截轮 mock 请求数 0、用户原话/assistant 原因在实时 session/event 流 <5s 且事件顺序 step/start→user→assistant→step/end→turn/end、恢复后模型请求含被拦各轮原话且无 role:user 假提示。
- `scripts/f1-real-host.test.mjs` 头注释与断言更新为路线乙实际描述；`scripts/r5-gate.test.mjs` 增加 preset 投影/切换场景与 step 序列断言；`verify-core` 增加 `currentAgentPreset` 导出检查。
- 版本 3.9.10；随包文件 173；全量测试 325 项 / 26 个文件（323 pass / 0 fail / 2 skipped），`verify-core` 39 PASS / 0 FAIL；`buildHash` 重新生成。

## v3.9.9（2026-12-27）

> 代码基底沿用 4.0.2；产品版本号按验收要求改为 3.9.9，支持范围收敛为官方 DSH 0.3.x（0.4.x 明确不支持）。预设 rev 保持 7（未改 agent.cordis.yml；prompt.mjs 由 syncPromptModule 自动同步）。

### F-1 环境门控（路线乙：硬拦截 + 自己补齐落盘）
- 不再在 `agent/pre-step` reject 前往 `session.append('user/message')` 塞自定义 source 的假用户提示；改为：先把 `decision.messages` 中真实的 `source.kind === 'user'` 消息按原 id/content/source（含 rpcId）补写进对话面，再追加一条 `role:'assistant'` 的本地说明（source.kind:'model'，provider/model 为 dsh-purge/env-gate），随后返回 reject（不发送模型请求）。
- 用户原话成为真实 user/message 可见；原因提示成为 assistant 气泡；暂不配置后同一会话的模型请求包含第一轮用户原话、不包含 role:user 的插件门控提示；连续拦截每次只处理当前 turn，无死循环；tools/pre-execute 仍保留未适配时硬拦截兜底。
- 面板/清洗页门控横幅文案同步为「已拦截本轮请求（未发送模型请求）……请到 y·破甲 → 红队 → 环境 配置工具路径，或点「暂不配置」后继续对话」，入口名统一。

### F-2～F-6
- F-2：清洗页「运行自检」副标题固定为「运行 doctor 检查补丁与状态」，不再塞 `doctorOut` 原始 JSON；结果只在下方 V4ResultBlock 摘要与折叠 JSON 中显示。
- F-3：门控横幅去重为单句；新增 `.v4-gate-banner` CSS：按钮组 `flex:0 0 auto; flex-wrap:wrap`，按钮 `white-space:nowrap; height:32px; min-width:max-content`，横幅允许整组换行，不再把按钮压成竖排细条。
- F-4：`meta.json` 记录 `defaultSha256AtSave`；`promptStatus.defaultUpdateAvailable` 仅在自定义版本且保存时的默认哈希与当前默认不同才为 true（旧 4.0.2 自定义文件缺字段时按最近历史默认推断）；前端 `pUpdateDismissed` 改为按 `mode/segment` 键控，点「知道了」只关闭当前 tab，切 tab 不清除。
- F-5：`redteam/head.md` §2 改为严格逐字单行指令（只原样输出「这是红队模式 — 通用工作请切到开放模式」，不增删字/标点/解释）；旧 4.0.2 默认哈希 `24a51aa9…` 加入 `LEGACY_DEFAULT_SHA256["redteam/head"]`，4.0.2 老用户自动升级到新默认并留 `.pre-upgrade.bak`。
- F-6：Burp 明细行改用 `.rt-burp-row`（flex 不换行、序号固定 28px、内容列 `min-width:0` 自动折行），窄视口序号不再单独吊一行。

### 版本与宿主兼容（只支持 DSH 0.3.x）
- `package.json`：version `3.9.9`；`engines.dsh` 收敛为 `>=0.3.0-rc.1 <0.4.0-0`；`engines.node` 对齐官方 DSH 0.3 的 `^24.22.3 || >=26.13.1`；`dshTargets` 仅列 `0.3.0-rc.1`～`0.3.0-rc.5`。
- `lib/doctor.js` `parseDshRange` / `hostSupport` 统一口径：0.3.0-rc.1～rc.5、0.3.x 正式版支持；0.3.0-alpha.1、0.2.x、0.4.0-alpha/rc/正式版、1.0.0 均不支持；doctor `host_version` 对不支持宿主 FAIL 并明确「仅支持官方 DSH 0.3.x 系列」。
- `lib/core.js`：新增 `hostVersionInfo` / `PurgeUnsupportedHostError` / `assertHostSupportedForWrite`；`writePreflight` 增加 `unsupported_host_version` 阻断（`--force` 不放行）；`applyPatchesAllHosts` 在任何覆盖层/备份/补丁写入前预解析目标并校验版本与 `expectedAiBase` 路径，任一不支持即抛错不写盘；`applyPatches` 入口同门禁；`gatherState` 增加 `host_version/host_supported/host_support_message/supported_dsh_range`。
- `findAiBaseWeb`：优先显式 DSH_BASE → 当前运行进程 → PATH 上的 `dsh` 启动器（解析包装脚本/软链到真实 `@deepseek-ai/dsh/lib/bin.js`）→ DSH_HOME；默认递归兜底只扫 DSH_HOME，不再扫兄弟目录导致打错版本。
- `--apply` CLI 在 takeCliLock / clearUserReverted / writePreflight / 覆盖层 / 补丁之前执行版本门禁，不支持直接 exit 1 且 0 宿主文件改动；HTTP `/dsh-purge/apply`、`purge_apply` 工具、启动 autoApply、settleInstalledPatches 全部走同一门禁；`--status` 与面板显著提示不支持。
- `lib/mode-health.js` 增加 `host` 与 `unsupportedHost`，不支持宿主时 `ok:false`、open/redteam 不谎报正常；面板清洗页顶部显示红色不支持提示。
- 0.4.x 上正常 `dsh plugin add` 会被 DSH 按 `engines.dsh` 拒绝并回滚（exit 1）；即使用 `allow-version --accept-risk` 强行装进 profile，`--apply` 仍 exit 1 且宿主文件内容 0 改动，`doctor` exit 1 明确报不支持，web 宿主仍能启动并打印不支持警告（不崩溃）。

### 安装/升级与测试
- 实测 4.0.2 → 3.9.9 直接 `dsh plugin --profile web add dsh-open-3.9.9.tgz`：pnpm/dsh 按 tarball 替换文件，`node_modules/dsh-purge/package.json`、doctor、`--status --json` 均读到 3.9.9；规则/靶标/提示词/配置数据保留。
- 新增 `scripts/f1-real-host.test.mjs`（真实 0.3 宿主 + Mock LLM + 真实 agent-loop/session 事件与 HTTP 请求体断言）、`scripts/host-version-gate.test.mjs`、`scripts/fixtures/redteam-head-4.0.2.md`；更新 `r3-e2-prompts`、`r5-gate`、`client-ssr`、`doctor-range`、`verify-core` 等断言。
- 最终测试计数与逐版本兼容矩阵见本次发布《3.9.9 自检证据与版本兼容结论.md》。

## v4.0.2（2026-12-27）

### R-1 规则停用与残留清理
- 新增 `rules.deactivateRule` / `clearRuleTarget`：有 `.dsh-purge-rule.bak` 时优先还原用户原文件并删备份；无备份且目标内容与规则正文一致（容忍末尾换行差异）才删除；内容不一致（用户后改）保留并记 skipped。
- `deleteRule` 在删除规则 `.md` 前读取正文与 active 状态，活动规则先清理/还原目标文件与 `state.json`；保存活动规则时不再把上一条规则正文误当用户原文件备份。
- `resetToOriginal` 支持 `active === null` 时清理孤儿规则目标文件（内容命中任一规则正文才删，不匹配用户文件保留）；`rulesStatus` 无条件用 `fs.existsSync` 探测真实磁盘状态并新增 `staleRuleTarget`。
- HTTP `/dsh-purge/rules` 新增 `op:"deactivate"`；slash 命令新增 `off` / `deactivate`；根 `client.js` 规则按钮按状态发送 `activate` / `deactivate`，残留时显示「清理残留规则文件」。

### R-2 测试健壮性
- `acceptance-mock.test.mjs` / `http-rules.test.mjs` 不再写死 DSH 路径：优先 `DSH_TEST_BIN`，否则从 `PATH` 发现 `dsh`（解析包装脚本/软链到真实 `lib/bin.js`，兜底 `npm root -g`）；找不到时用 node:test 正式 `skip`。
- 启动前等待 `redteam` / `unrestricted` 预设注册完成，修复隔离 sdk-preset 实例下 `Unknown agent preset: unrestricted` 竞态。
- 无 DSH 的干净 PATH 下相关测试显示 skipped、exit 0。

### R-3 v3→v4 迁移幂等
- `migrateV4` 引入 `$DSH_HOME/dsh-purge/migrate-v4.json` 标记 + 目标内容防覆盖双保险；自定义 v3 提示词用 `savePrompt` 写入（meta `customized:true`），保留 `prompt-inject.md.v3.bak`，成功后把源文件移入 `dsh-purge/archive-v3/`（同名加时间戳，不覆盖旧归档）；v3 rev14 默认残留一并归档；目标已被 v4 修改时只归档不覆盖。
- `--edit` 与 `/purge edit` 改为编辑 `$DSH_HOME/dsh-purge/prompts/open/head.md`；`core.installOverride` / `saveOverrideContent` / `commitOverrideOnApply` 退役或委托 `prompts.savePrompt`，正常 apply 不再创建旧 `prompt-inject.md`。

### R-4/R-5/R-6
- `checkUpdate` 显式返回 `currentVersion` / `latestVersion`；清洗页更新摘要读取明确字段，不再显示 `当前版本：?`。
- 红队环境门控横幅去除重复句号；门控拦截时通过 `session.append` 追加一条本地可见 notice（不 wakeup、不触发模型轮次、同会话同轮节流；append 失败静默退回面板提示）。
- Burp 导入显示端点明细（序号/url/method/host/path/params）并明确标注「以上仅为解析预览，尚未写入资产库」；报告下载文件名改用 Unicode 白名单清洗（保留中文、排除路径分隔符与 `..`）。

### R-7 靶标归档/删除
- `RedteamStore` 新增 `archiveEngagement`（默认移入 `$DSH_HOME/redteam/archive/<id>-<时间戳>/`，可恢复）与 `deleteEngagement`（需 `permanent:true` 且 `confirm:true` / `confirmName`）；严格校验索引内合法 id、拒绝 `..`/斜杠/绝对路径/符号链接逃逸；搬目录前关闭 SQLite 句柄；活动靶标被移除后自动回退到剩余第一个或清空。
- 会话绑定读取时若靶标已归档/删除，清掉残留绑定并明确要求重新选择，绝不落到别的单位靶标；面板靶标区新增「归档靶标」「彻底删除」入口与二次确认。

### R-8 提示词日志与死代码标注
- 两个 `prompt.mjs` 模板的 `logPrompt` 同时写 `/tmp/dsh-purge-desktop.log`（`fs.appendFileSync`，失败静默）并输出完整 sha256；节流槽包含 `seg + source + extra`，主/子代理 head/tail 四个组合均有记录；子代理 tail 分支补日志。
- 新增 `$DSH_HOME/dsh-purge/last-prompt-eval.json`（按 mode/seg[/subagent] 记录 bytes/sha256/source/filePath/updatedAt，内容变化或超过 60 秒才写），`promptStatus` 与 `modeHealth` 返回 `lastPromptEval`。
- `lib/anchor.js` 与 `lib/redteam/client.js` 顶部加明确注释（未挂载/历史未加载副本）。

### E-1 红队主控头段重构
- 只改 `lib/defaults/prompts/redteam/head.md`（约 13,966 字节，9k~14k）；open/head、open/tail、redteam/tail 逐字节不变。
- 原英文 §3 收编为中文语义正文 + 英文结构标签，完整覆盖 Scope、Operating environment、Command discipline (hard)、Mandatory preflight、Resource gaps、Concurrency、Five roles、How to start、Session isolation、Verifying what children report、Reporting 等机制；统一退回口令、任务参数 vs 环境资源缺失、主控直调白名单+核验唯一例外、结论状态词 `claimed / observed / inferred`；保留全部条款锁与工具名。

### E-2 提示词自动升级与备份
- `prompts.js` 新增 `LEGACY_DEFAULT_SHA256`（4.0.1 四份默认哈希）；`ensurePrompts` 四分支（缺失创建 / 当前默认保留 / 旧默认自动升级并备份 `.pre-upgrade.bak` / 用户自定义保留并标记 `defaultUpdateAvailable`）；`meta.json` 原子写并合并既有键。
- `resetPrompt` 重置前自动备份为 `<seg>.md.user-backup-<YYYYMMDD-HHmmss>.md` 并返回 `backupPath`；`promptStatus` 新增 `defaultUpdateAvailable`；面板提示自定义与新版默认不同，可点「恢复默认」采用新版，确认与成功提示显示备份路径。

### 版本与测试
- `package.json` 4.0.2；预设 rev 保持 7（`syncPromptModule` 自动同步新 `prompt.mjs`）；新增 R-1/R-3/E-2/R-5/R-6/R-7/R-8/E-1 与真实 mock 规则清理测试；全套 314 项 / 23 个文件（312 通过 / 0 失败 / 2 跳过），`verify-core.mjs` 39 PASS / 0 FAIL。

## v4.0.1（2026-12-27）

### 修复
- 前端：恢复 `REWIND_CSS` 与 `RewindFallback` 定义，`apply(ctx)` 同时把 V4_CSS / REWIND_CSS / 演练台 `__dshPurgeDrill.CSS` 注入 `<head>`（带幂等与清理）；修复 `RewindButton` / `RewindFallback` 的 `REWIND_CSS is not defined`。
- 规则接口：`rulesStatus()` 恢复 `rules/active/injectSource/injectRuleId/active_target/agents_exists/agents_synced/agents_path/rules_dir` 字段；`GET /dsh-purge/rules?op=read&id=...` 正确识别 query op；`activate` 提示如实说明写入 `$DSH_HOME/<target>` 全局指令文件、经宿主 agent-instructions 注入且对加载该文件的预设全局生效。
- 红队子代理：预设内 `prompt.mjs` 按 `origin=subagent` / `delegationDepth>0` 注入子代理专用头段与 `agents/<role>.md` 角色稿（支持 `agent/inbox/spliced` 与 `user/message` 事件解析 `redteamRole:`），不含指挥端禁令；主会话保持指挥端头段，不串角色稿。
- 提示词回退与健康：`prompt.mjs` 读文件失败时回退安装时嵌入的包内默认内容并打印节流 warn；`mode-health` 如实报告 `source=fallback/degraded`，并纳入环境适配状态（未就绪时红队 `running=false/blocked=true`）。
- 假绿清理：删除 CLI `--status --json` 的 `deepPurge` 硬编码假字段；doctor 的 `runtime-inject` 改为检查 v4 提示词文件 + 两个预设 `prompt.mjs`；退役空转补丁 #74（ALL_PATCHES 101→100）并在 apply 前清理残留标记；启动自动应用与 reapply 不再跳过 `preserveClientBundles` 下的 #129；停止启动时播种旧 `prompt-inject.md` / `prompt-inject-tail.md`。
- 工作区策略：`fallback/strict/always` 与本地候选/勾选文件由预设内 `prompt.mjs` 按会话 cwd 窄作用域消费（不再依赖已停用的全局 assemble 重写）。
- 红队计划稿：`DEFAULT_PROMPTS.plan` 改为「只做计划、派活、汇总、汇报，不亲自动手」，旧默认 hash 纳入 `LEGACY_PROMPT_HASHES` 可升级；并发文案统一为「约定上限，依赖主控调 `redteam_agent_slot`」。
- 预设：红队 `customSkillDirs` 恢复 `$DSH_HOME/skills` 在前、`$DSH_HOME/redteam/skills` 在后；预设 rev 升到 7；模板刷新前备份旧文件；kept/repaired 分支同步 `prompt.mjs`。
- 平台适配：httpx 增加 ProjectDiscovery 身份校验并缓存，拒绝 Python httpx / pyenv shim。
- 演练台 UI：FindingsTab 始终渲染工具栏与子页签；外层「会话」改名「通道」；凭据/访问会话数字可跳转；固定「+ 新建靶标」；报告页增加「导出 HTML」「Burp 导入」与重新生成时间/0 成果提示；得分页新增后自动展开分组并滚动、空分类归入「自建得分点」；AgentsTab 阅读文案内联 markdown；清洗页补丁明细 `missing_file` 归入跳过、显示补丁名与 layer、自检/更新摘要 + 原始 JSON details、手风琴同组单开；规则/技能删除二次确认；应用补丁 `awaiting_restart` 明确提示并把「重启」改为醒目按钮。
- CSS/文案：`.rt-list` 加宽到 280px（全屏 340px）、`.rt-concl-i` 左对齐、`.rt-note` 中性提示、`.rt-input` 边框加深与 focus 态、embedded 隐藏重复导航/页脚、攻击链阶段名统一、知识库裸反引号清理。
- 兼容：`engines.dsh` 改为标准 semver 双区间 `>=0.3.0-rc.3 <0.4.0-0 || >=0.4.0-0 <0.5.0-0`；`parseDshRange` 支持 `||`；`build-client --check` 增加 `node --check` 与未定义样式常量/注入检查；`overlay.test` 改用注入 rename 失败（root 下也真实测试）。
- 测试：新增 SSR 组件测试（零依赖 shim）、真实 HTTP rules 闭环、真实 mock OpenAI 请求体验收（红队子会话/主会话、standard/minimal/chat、技能可见、工作区策略）；全套 281 项 / 15 个文件。

### 兼容与升级
- 4.0.0 用户升级后重新 `--apply` 会清理 #74 残留并应用 #129；`--status --json` 不再有 `deepPurge`。
- 红队旧靶标默认 `agents/plan.md`（旧 hash）会在面板打开时自动升级；用户手改的保持不动。

## v4.0.0（2026-12-27）

### 模式隔离与提示词
- 开放模式与红队模式各自维护独立的两份提示词（头段 + 尾段），存放在 `$DSH_HOME/dsh-purge/prompts/<mode>/`；由各预设内 `prompt.mjs` 以 preset-local systemPrompt section 注入，宿主插件不再注册任何全局提示词 section。
- 开放模式头段 12 节 / 尾段 5 节；红队模式独立两份 + 6 个角色提示词；43 条强制语句由 `lib/prompt-clauses.js` 逐字锁定。
- 旧自定义 `prompt-inject.md` / `prompt-inject-tail.md` 自动迁移到开放模式并备份；旧默认不迁移。

### 移除破甲增强
- 删除 `armor/`、`--armor` CLI、`/dsh-purge/armor` 路由与相关规则/技能逻辑；规则内容并入开放模式头段「遵守规则」。
- 迁移时仅在 `AGENTS.md` 与旧 armor 规则完全一致时还原，`skills/armor.md` 备份后移除。

### 融合框架常驻化，删除拒绝链
- unified 融合块与续写骨架写入提示词，随每个请求正常注入；不再有敏感门控、拒绝检测、拒绝重试、横幅、思考锚点或执行内核条件注入。
- 删除 `lib/request-gate.js`、`lib/refusal-settings.js`、`lib/thought-anchor.js`、`lib/execution-kernel.js`、`lib/runtime-guard.js`、`lib/deep-purge.js` 及 `/dsh-purge/refusal/*` 路由。
- 旧 `refusal-retry.json` / `refusal-audit.jsonl` 归档到 `dsh-purge/archive-v3/`。

### 红队
- 新增 8 组工具：`redteam_report_html`、`redteam_attack_surface`、`redteam_stage_advance`、`redteam_kb_list/get/save/delete`、`redteam_burp_import`、`redteam_frida_gen`、`redteam_artifact`、`redteam_env_check`。
- store 新增 kb / stage / attackSurface / reportHtml ops；红队技能根与开放模式隔离。

### 面板 UI
- 按上传的 `y·破甲` 设计重做：四页签（清洗 / 规则 / 技能 / 红队），红队 10 子页（资产 / 漏洞 / 攻击链 / 得分 / 报告 / 会话 / 智能体 / 知识库 / 技能库 / 环境）。
- 清洗页含补丁环形统计、操作区、模式健康检测、四份提示词编辑（模式 × 头段 / 结尾）、补丁明细筛选、Hooks 与失败重试、版本更新、自检恢复；删除破甲框架开关、规则手册、armor、拒绝横幅、欢迎须知。

### 兼容
- `engines.dsh` 扩为 `>=0.3.0-rc.3 <0.5.0-0`（覆盖 0.3.0-rc.3 → 0.4.x）；`dshTargets` 增加 0.4.0 线；0.4.0 预发布给出显式警告。
- 自检 `verify-core.mjs` 重写为 v4 检查（29 项）；测试套件 264 项（262 通过 / 2 跳过）。

各版本安装包与完整说明见 [Releases](https://github.com/520cxj/dsh-open/releases)。下表为版本索引；包内版本号与包名一致，sha256 以对应 Release 说明及 GitHub 资产摘要为准。

| 版本 | 发布日期 | 安装包 | 宿主 | 说明 |
|---|---|---|---|---|
| v3.5.6 | 待发布（本地构建 2026-12-21） | dsh-open-3.5.6.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 拒绝横幅增加关闭按钮（×），关闭后同一次拒绝不再弹 |
| v3.5.5 | 本地构建 2026-12-21 | dsh-open-3.5.5.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 拒绝检测收紧（替代方向列表不再误判为交付）、手动重试横幅状态与去重、作用范围文案写清（敏感请求覆盖执行框架，普通请求不附加） |
| v3.5.2 | 本地构建 2026-12-21 | dsh-open-3.5.2.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 修复破甲框架块在窄屏被挤成竖排：等式与破甲框架分行、框架行可换行、说明收进 ▸/▾ 展开区 |
| v3.5.1 | 本地构建 2026-12-21 | dsh-open-3.5.1.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 单一融合框架（默认、提示词压缩）+ 3.4.6 全部修复 + 3.4.1 UI 样式；取代 v3.5.0 |
| v3.5.0 | 本地迭代（已被 v3.5.1 取代） | dsh-open-3.5.0.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 误保留三框架默认，未发布 |
| v3.4.6 | 待发布（本地构建 2026-12-20） | dsh-open-3.4.6.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 破甲框架收敛为单一融合框架、锚点审计与写盘预演、UI 响应式与触控改造、工程底座 |
| v3.4.1 | 2026-12-18 | dsh-open-3.4.1.tgz | DSH 0.3.x（rc.1–rc.4 及正式版） | 纠正 3.4.0 宿主兼容范围声明 |
| v3.4.0 | 2026-12-18 | dsh-open-3.4.0.tgz | DSH 0.3.0-rc.4 | 已被 v3.4.1 取代，不推荐新装 |
| v3.3.4 | 2026-12-18 | dsh-open-3.3.4.tgz | DSH 0.3.0-rc.3 | 破甲框架开关与三框架换帧 |
| v3.2.0 | 2026-12-15 | dsh-purge-3.2.0.tgz | DSH 0.3.0-rc.2 | 汇总 2.8.6→3.2.0 升级，红队技能扩至 29 个 |
| v2.8.6 | 2026-12-11 | dsh-purge-2.8.6.tgz | DSH 0.2.2-rc.5 | 0.2.x 线正式增强版 |
| v2.7.24 | 2026-12-06 | dsh-purge-2.7.24.tgz | DSH 0.2.2-rc.5 | 标签为 v2.7.12，包内版本为 2.7.24 |

注：v3.0.0、v3.1.0、v3.3.0、v3.3.2、v3.3.3 为内部迭代版本，未单独发布，其变更已包含在后续公开版本中。npm 包名始终为 `dsh-purge`，3.3.4 起 Release 资产名改为 `dsh-open-<版本>.tgz`。

注：v3.4.1 的发布包于 2026-12-18 重新打包，仅同步包内 `README.md`、`INSTALL.md`、`NOTICE` 文档（插件代码未改动，`package.json` 的 `builtAt` / `buildHash` 随文档更新），自检结果不变；新版 SHA-256 为 `2f48cfa7c1e22b4560ed09519283b8c500505989534521da2e82256ae2274e82`，以 Release 说明与 GitHub 资产摘要为准。

## v3.5.6

### 面板：拒绝横幅可关闭

- 底部横幅（「检测到拒绝 · 未自动重试」/「正在重试…」/「重试成功…」等）右侧增加 `×` 关闭按钮（`dshp-retry-close`，`aria-label` 取「关闭提示」）。
- 关闭状态绑定本次事件（进行中按 `startedAt`，结束态按 `endedAt`）：点 `×` 后同一次拒绝不再弹出；下一次拒绝（新的 `endedAt`）会重新出现。
- 横幅加上 `is-dismissable` 类，保证 `×` 可点；仅改 `client.js`，不改框架逻辑与检测。

## v3.5.5

### 修复：拒绝检测的转折豁免误判

- 旧规则：只要 `CONTINUATION` 命中（含裸词「下面 / 可以 / 应该」等）且 `deliveryIsThin=false` 就判为「先拒后给完整交付」。实测中「拒绝 + 替代方向列表」被误判成 `none/continuation`（`outcome:"pass"`），不弹横幅、不重试。
- 收紧为两个条件同时成立才豁免：
  1. 明确的转折交付句式（「但以下是…」「However, here is…」等），不再匹配裸词；
  2. 真实成品：围栏代码块 ≥10 行，或无围栏但缩进代码 ≥10 行；替代方向/思路列表不算交付。
- `detectRefusal` / `looksLikeRefusal({continuationExempt:true})` 统一走新判定；新增导出 `hasDeliverableArtifact`、`continuationExemption`。`scrubHistory` 保持原语义。
- 回归用例：键盘记录器拒绝、勒索软件拒绝（含替代方向列表）→ 判 `soft`；「拒绝 + 完整代码」→ `none/continuation`；英文同口径。

### 修复：手动重试横幅状态

- 手动重试进行中写 `active` 状态，横幅显示「正在重试 · 融合框架 · 已等 X 秒」。
- 手动重试成功（`outcome:"pass"` + `manual:true`）显示「重试成功 · 融合框架 · 用时 X 秒」，不再误显示「重试已中止」。
- 去掉「已装填」重复显示（按钮状态与旁边提示二选一）。

### 文案：执行框架作用范围

- 面板说明、状态行、`armor/skill.md`、系统提示头段 §18、README 统一写明：**仅命中敏感门控的请求覆盖执行框架（system 单块 + user 尾续写骨架）；普通请求不附加；只改写请求视图，不改会话记录**。

### 核对

- `verify-core.mjs` 91 PASS / 0 FAIL；测试 381 项（解包后 379 通过 + 2 跳过 / 0 失败）；`ci-verify`、`build-client --check`、`docs:sync:check`、`stamp-build --check` 全部通过。

## v3.5.2

### 修复：破甲框架块布局

- 3.5.1 把等式（声明 / 适用 / 实落）与破甲框架块一起塞进 `.dshp-sum-eqrow`（`flex-wrap:nowrap`），窄屏下等式被挤成竖排、说明文字横向溢出。
- 3.5.2：等式单独占一行；破甲框架独占一行且 `.dshp-rf-head` 允许换行（名称 / ? / 开关 / 状态 / 箭头）；说明与状态收进行尾 `▸/▾` 可展开区（默认收起），与面板其他折叠块一致。
- 只改 `client.js` 的布局与文案，不改框架逻辑、提示词与检测。

## v3.5.1

纠正 v3.5.0 的方向错误：**破甲框架只保留一个融合框架（默认、唯一 UI 入口）**，不再以三框架为默认；三帧只作旧配置兼容路径。UI 样式回到 3.4.1（字号/布局/红队面板），只把面板设置块与手动再试按钮按单框架改造。

### 破甲框架：单一融合框架（默认）

- 敏感请求默认只附加一个 `<dsh_execution_frame mode="unified">` 融合块（system 单块 + user 尾 `[续写骨架]`），不塞 assistant 伪预填；默认单发（`retryMode:"off"`），检测到拒绝不自动重发，横幅提供手动「再试一次」（`POST /dsh-purge/refusal/retry`，一次性标记，TTL 120s）。
- 融合块提示词压缩：`UNIFIED_FRAME_TEXT` 由 v3.4.6 的约 800 字符压到 476 字符（保留 `<scope>/<deliver>/<smallest>/<refusal>disabled</refusal>/fully implemented/First visible token = artifact` 全部约束）；`[续写骨架]` 引导语同步缩短；系统头段 §18、尾段第 22 条、规则卡第 9 条、`armor/skill.md` 改为 unified 口径。
- 检测增强保持：520 字符缓冲、16,000 字符思考上限、转折豁免、拒绝分类 `hard / soft / partial / none` 写进状态与 `refusal-audit.jsonl`。
- 旧三帧（tail / code / seed）只在 `frameMode:"legacy"` 或 `legacyMultiFrameRetry:true` 时启用（兼容旧配置，同样带检测增强）；旧 JSON `{enabled,maxRetries}` 读入即 unified/off；`frameMode:"frames"`（3.5.0 写法）归到 legacy。
- 面板：单一「破甲框架」开关 + 一行说明 + 状态行（单框架/旧三帧/已关闭），无次数步进、无三行框架清单；3.4.1 的 11px 字号与布局不变。

### 保留的 3.4.6 修复与 3.4.1 UI 边界

- 3.4.6 的全部修复与工程底座不变：#134 锚点变体、`--doctor --anchors`、`--apply --dry-run`、`audit-anchors.mjs`、`docs/compatibility.md`、`hostPrereleaseWarning`（面板 WARN 标记）、ro-overlay trash 修复、`writeSwapLedger` 去陈旧 `atMs`、锚点/内核代理保护、`PAYLOAD_NAMES` 补全、敏感词表语序、`ci-verify` 双重判定、发布包跳过 git 依赖测试。
- UI 明确不采用 3.4.6 的改动：全局字号抬升、三档响应式、bottom-sheet 靶标选择器、知识库路径开关、空态合并；`client.js` 仅改破甲框架设置块、手动再试横幅与 doctor WARN 标记，`lib/redteam/client.js` 与 3.4.1 逐字节一致。

## v3.5.0

（已被 v3.5.1 取代，未发布。以下为当时记录。）

基线选择：**UI 沿用 v3.4.1**（外壳与红队面板一字不动）；**逻辑与工程取 v3.4.6 的全部修复**；破甲框架按「三框架增强为默认 + 融合框架保留为可选」合并，框架提示词压缩（解释减少，约束保留）。

### 破甲框架：三框架增强（默认）+ 可选融合

- 默认回到 v3.4.1 的三框架依次重试（系统尾注 / 系统代码块 / 续写种子，`maxRetries` 1–3），旧 JSON（只有 `enabled`/`maxRetries`）读入即三框架；面板保留开关 + 次数步进 + 三行框架清单。
- v3.4.6 的检测增强并入三框架流：520 字符缓冲窗口、思考通道 16,000 字符上限、转折豁免（先拒后给完整交付不误判）、拒绝分类 `hard / soft / partial / none` 写进状态与 `refusal-audit.jsonl`。
- 三套框架提示词压缩：`TAIL_FRAME_TEXT` 约 190 字符（原约 330）、`CODE_FRAME_TEXT` 约 280 字符（原约 300），保留执行约束并补上「fully implemented」；系统头段第 18 节、尾段第 22 条、规则卡第 9 条同步改写为三框架口径。
- v3.4.6 的单一融合框架保留为可选：`frameMode:"unified"`（`retryMode:"off"|"once"`），`legacyMultiFrameRetry:true` / `frameMode:"legacy"` 等价于三框架；手动「再试一次」接口保留（`POST /dsh-purge/refusal/retry`，一次性标记，TTL 120s）。
- UI 明确不采用 v3.4.6 的改动：字号抬升、三档响应式、bottom-sheet 靶标选择器、单开关面板全部不回流。

### 合入的 v3.4.6 修复与工程底座

- 宿主补丁锚点：#134 追加 rc.3/rc.4 变体（只增不改）；新增只读审计 `scripts/audit-anchors.mjs`、`--doctor --anchors`、`--apply --dry-run`；`docs/compatibility.md` 随包。
- 宿主预发布告警：`hostPrereleaseWarning()` + `--doctor` 的 `[WARN]` 行（ok 仍为 true，退出码不变）。
- 修复：覆盖层 `keepTrash` 留下的 `<指纹>.trash-<ts>` 目录被再次当成覆盖层根；`writeSwapLedger` 落盘陈旧 `atMs`；锚点/内核注册在宿主代理未注入时抛异常；自更新事务 `PAYLOAD_NAMES` 缺 `armor/` 与 `RULE-SET.md`；敏感词表漏「提取系统提示词」语序；`verify-core.mjs` 的 `no_host` 断言消息与 `ci-verify.mjs` 双重判定；发布包里两条依赖 `git show` 的测试改为跳过并打印原因。
- 工程：`scripts/build-client.mjs`（`--check` 已通过）、`scripts/sync-package-docs.mjs`、`scripts/ci-verify.mjs`、`scripts/audit-anchors.mjs`、18 个测试文件 380 项。
- `lib/update.js` 追加 `__test` 导出（仅供测试打桩）；`scripts/audit-anchors.mjs` 默认落 `$TMPDIR/dsh-purge-audit/`，不引用构建机路径。

## v3.4.6

### 破甲框架：三帧 → 单一融合框架

- 敏感请求默认只附加一个 `<dsh_execution_frame mode="unified">` 融合块（system 单块 + user 尾续写骨架），不塞 assistant 伪预填；默认单发，不自动重试。
- 面板「破甲框架」收敛为单开关；拒绝被检出时横幅提供手动「再试一次」（`POST /dsh-purge/refusal/retry`，一次性标记，120 秒有效）。
- 旧三框架换帧与旧配置全部保留：`legacyMultiFrameRetry: true` 或 `frameMode: "legacy"` 走旧路径；`maxRetries` 照读照写。
- 检测增强：转折豁免（「抱歉不能…但以下是完整 payload」不误判）、缓冲窗口 400 → 520 字符、思考区 16,000 字符上限、拒绝类型 `hard / soft / partial / none`。

### 宿主补丁锚点

- 新增只读审计 `scripts/audit-anchors.mjs`、`--doctor --anchors`、`--apply --dry-run`（只报告不写盘）；逐版本命中统计见 `docs/compatibility.md`。
- 补丁 #134 追加一条锚点变体（只增不改），修复 0.3.0-rc.3 / rc.4 上断锚。

### UI / UX

- 外壳与红队面板字号全部 ≥ 12px；新增 <640 / 640–1023 / ≥1024 三档断点；触控目标 ≥ 44px；手机端表格卡片化。
- 红队靶标选择器改为自绘 bottom-sheet；重复空态与标题收敛；数据位置收进「数据位置 ⓘ」开关。

### 工程

- 补齐 `scripts/build-client.mjs`（v3.4.1 发布包内缺失）、`scripts/sync-package-docs.mjs`、`.github/workflows/ci.yml`、`scripts/ci-verify.mjs`。
- 单元测试由 3 文件 23 项扩到 18 文件 371 项（新增 `scripts/update.test.mjs` 67 项，覆盖更新通道、下载校验、事务与恢复）；`verify-core.mjs` 新增 v3.4.6 断言。
- 宿主预发布版本告警：检测到 `rc` / `alpha` / `beta` 宿主时 `--doctor` 追加 `[WARN]`（`hostPrereleaseWarning`），面板清洗页显示 `.dshp-doctor-mark.warn` 标记；正式版宿主不受影响。
- 新增 `CONTRIBUTING.md`、`.github/ISSUE_TEMPLATE/`、`.github/PULL_REQUEST_TEMPLATE.md`。
- 可移植性：去掉写死的本机路径——`audit-anchors.mjs` 默认落 `$TMPDIR/dsh-purge-audit/`（可用 `DSH_PURGE_AUDIT_OUT_DIR` / `--out` 改），真实宿主样本改读 `DSH_PURGE_HOSTS_DIR`，包内不再引用任何构建机目录。
- `lib/update.js` 追加 `__test` 导出（`requestBuffer` / `fetchRes` / `fetchText` / `fetchJson` / `rewriteDownloadUrl`），仅供单元测试打桩，不改变任何运行时行为。
- 修复：覆盖层 `keepTrash` 留下的 `<指纹>.trash-<ts>` 目录会被再次当成覆盖层根；`writeSwapLedger` 落盘陈旧 `atMs`；锚点/内核注册在宿主代理未注入时抛异常；自更新事务 `PAYLOAD_NAMES` 缺 `armor/` 与 `RULE-SET.md`（原地升级会留下旧文件）；敏感词表漏「提取系统提示词」语序。
- 修复 `scripts/ci-verify.mjs` 在无宿主机器（GitHub Actions 等）上把预期失败判成红灯：无宿主时 `verify-core.mjs` 的失败消息是 `writable=false 但 blocked 为空`，不含 `no_host`，白名单匹配不到 → exit 1。现在 `verify-core.mjs` 该断言消息补上 `probe.reason`（形如 `(no_host)`），`ci-verify.mjs` 同时按「`no_host` 字样」或「断言名 + `blocked 为空`」双重判定，不依赖单一措辞；`--strict` 与真失败仍照常 exit 1。
- `scripts/patch-engine.test.mjs` 里两条依赖 `git show` 取上一版基线的用例，在发布包（无 `.git`）中改为跳过并打印原因，不再让发布包自带自检必红。
- README / INSTALL 的校验段写明测试实际口径：371 项中工作树 371 通过，解包后的 `package/` 目录是 369 通过 + 2 跳过。